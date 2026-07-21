# 实战：多线程 Web 服务器

!!! note "项目目标"
    从零实现一个 HTTP 服务器：
    - 监听 TCP 连接，解析 HTTP 请求
    - 返回 HTML 页面（支持不同路由）
    - 用**线程池**处理并发连接
    - 优雅关闭（graceful shutdown）

    综合运用：网络编程、智能指针、并发、trait 对象、生命周期。

## 第一步：单线程版本——监听 TCP

```rust title="src/main.rs"
use std::io::{BufRead, BufReader};
use std::net::TcpListener;

fn main() {
    let listener = TcpListener::bind("127.0.0.1:7878").unwrap();

    for stream in listener.incoming() {
        let stream = stream.unwrap();
        handle_connection(stream);
    }
}

fn handle_connection(stream: std::net::TcpStream) {
    let buf_reader = BufReader::new(&stream);
    let http_request: Vec<_> = buf_reader
        .lines()
        .map(|line| line.unwrap())
        .take_while(|line| !line.is_empty()) // 读到空行说明请求头结束
        .collect();

    println!("请求：{http_request:#?}");
}
```

运行后用浏览器访问 `http://127.0.0.1:7878`，就能看到请求头和请求体。

## 第二步：返回 HTTP 响应

```rust
use std::fs;
use std::io::prelude::*;
use std::net::TcpStream;

fn handle_connection(mut stream: TcpStream) {
    let buf_reader = BufReader::new(&stream);
    let request_line = buf_reader.lines().next().unwrap().unwrap();

    let (status_line, filename) = if request_line == "GET / HTTP/1.1" {
        ("HTTP/1.1 200 OK", "hello.html")
    } else {
        ("HTTP/1.1 404 NOT FOUND", "404.html")
    };

    let contents = fs::read_to_string(filename).unwrap();
    let length = contents.len();
    let response = format!("{status_line}\r\nContent-Length: {length}\r\n\r\n{contents}");
    stream.write_all(response.as_bytes()).unwrap();
}
```

创建 `hello.html` 和 `404.html` 在项目根目录。

!!! warning "单线程的问题"
    如果一个请求处理很慢（比如 `thread::sleep(10秒)`），后续所有请求都要排队——这就是为什么要线程池。

## 第三步：线程池

### 设计思路

```mermaid
flowchart LR
    A["TcpListener"] -->|新连接| B["ThreadPool"]
    B --> C["Worker 1"]
    B --> D["Worker 2"]
    B --> E["Worker 3"]
    B --> F["Worker 4"]
    C -->|处理| G["HTTP 响应"]
    D -->|处理| G
    E -->|处理| G
    F -->|处理| G
```

- `ThreadPool` 持有 N 个 `Worker`（每个 Worker 是一个线程）。
- 主线程把"任务"（闭包）通过 channel 发给 Worker。
- Worker 从 channel 取出任务执行。

### 实现 ThreadPool

```rust title="src/lib.rs"
use std::sync::{mpsc, Arc, Mutex};
use std::thread;

type Job = Box<dyn FnOnce() + Send + 'static>;

pub struct ThreadPool {
    workers: Vec<Worker>,
    sender: Option<mpsc::Sender<Job>>,
}

impl ThreadPool {
    /// 创建线程池
    ///
    /// # Panics
    ///
    /// size 为 0 时 panic
    pub fn new(size: usize) -> ThreadPool {
        assert!(size > 0);

        let (sender, receiver) = mpsc::channel();
        let receiver = Arc::new(Mutex::new(receiver)); // 多线程共享 receiver

        let mut workers = Vec::with_capacity(size);
        for id in 0..size {
            workers.push(Worker::new(id, Arc::clone(&receiver)));
        }

        ThreadPool { workers, sender: Some(sender) }
    }

    pub fn execute<F>(&self, f: F)
    where
        F: FnOnce() + Send + 'static,
    {
        let job = Box::new(f);
        self.sender.as_ref().unwrap().send(job).unwrap();
    }
}

impl Drop for ThreadPool {
    fn drop(&mut self) {
        drop(self.sender.take()); // 关闭 channel，通知 worker 退出
        for worker in &mut self.workers {
            println!("关闭 worker {}", worker.id);
            if let Some(thread) = worker.thread.take() {
                thread.join().unwrap();
            }
        }
    }
}

struct Worker {
    id: usize,
    thread: Option<thread::JoinHandle<()>>,
}

impl Worker {
    fn new(id: usize, receiver: Arc<Mutex<mpsc::Receiver<Job>>>) -> Worker {
        let thread = thread::spawn(move || {
            loop {
                // 从 channel 取任务
                let message = receiver.lock().unwrap().recv();
                match message {
                    Ok(job) => {
                        println!("Worker {id} 收到任务");
                        job();
                    }
                    Err(_) => {
                        println!("Worker {id} 退出");
                        break;
                    }
                }
            }
        });
        Worker { id, thread: Some(thread) }
    }
}
```

### 关键技术点解析

| 知识点 | 用在了哪里 |
| --- | --- |
| `Box<dyn FnOnce() + Send>` | trait 对象存储"可调用一次的任务"，能跨线程发送 |
| `Arc<Mutex<Receiver>>` | 多个 Worker 共享同一个 channel 接收端 |
| `Option<JoinHandle>` | `Drop` 时 `take()` 取出所有权，`join` 等待线程结束 |
| `Option<Sender>` | `Drop` 时先关闭 sender，Worker 的 `recv()` 收到 `Err` 后退出 |
| `FnOnce` | 任务只执行一次，所以用 `FnOnce` 而不是 `Fn` |

## 第四步：使用线程池

```rust title="src/main.rs"
use minigrep::ThreadPool; // 假设你的 crate 叫 minigrep
use std::fs;
use std::io::prelude::*;
use std::net::{TcpListener, TcpStream};
use std::thread;
use std::time::Duration;

fn main() {
    let listener = TcpListener::bind("127.0.0.1:7878").unwrap();
    let pool = ThreadPool::new(4);

    // 只处理 10 个请求后优雅关闭（演示用；生产环境去掉 take）
    for stream in listener.incoming().take(10) {
        let stream = stream.unwrap();
        pool.execute(|| {
            handle_connection(stream);
        });
    }

    println!("服务器关闭");
}

fn handle_connection(mut stream: TcpStream) {
    let buf_reader = std::io::BufReader::new(&stream);
    let request_line = buf_reader.lines().next().unwrap().unwrap();

    let (status_line, filename) = match &request_line[..] {
        "GET / HTTP/1.1" => ("HTTP/1.1 200 OK", "hello.html"),
        "GET /sleep HTTP/1.1" => {
            thread::sleep(Duration::from_secs(5));
            ("HTTP/1.1 200 OK", "hello.html")
        }
        _ => ("HTTP/1.1 404 NOT FOUND", "404.html"),
    };

    let contents = fs::read_to_string(filename).unwrap();
    let length = contents.len();
    let response = format!("{status_line}\r\nContent-Length: {length}\r\n\r\n{contents}");
    stream.write_all(response.as_bytes()).unwrap();
}
```

访问 `/sleep` 会模拟慢请求（5 秒），同时访问 `/` 仍然秒回——多线程并发起作用了。

## 优雅关闭的原理

```mermaid
sequenceDiagram
    participant M as Main线程
    participant P as ThreadPool
    participant W as Worker

    M->>P: drop(pool)
    P->>P: drop(sender) 关闭 channel
    P->>W: join 等待退出
    W->>W: recv() 返回 Err
    W->>W: 打印退出日志，跳出循环
    W-->>P: 线程结束
    P-->>M: 全部 worker 已退出
```

1. `ThreadPool::drop` 先 `drop(sender)`，关闭 channel。
2. 每个 Worker 的 `recv()` 收到 `Err`，打印退出日志，`break` 跳出循环。
3. `join()` 等待所有 Worker 线程真正结束。
4. 所有 Worker 退出后，`main` 继续执行。

## 项目总结

| 知识点 | 用在了哪里 |
| --- | --- |
| TCP 网络编程 | `TcpListener`、`TcpStream` |
| HTTP 协议基础 | 解析请求行、构造响应头 |
| 智能指针 | `Box<dyn FnOnce>` 存任务、`Arc<Mutex<>>` 共享 receiver |
| 并发 | `thread::spawn`、`mpsc::channel`、`Mutex` 互斥 |
| Trait 对象 | `Box<dyn FnOnce() + Send>` 异构任务存储 |
| 生命周期 | `+ 'static` 确保任务闭包活得足够久 |
| RAII | `Drop` 实现优雅关闭 |

## 小结

- 线程池 = N 个 Worker + 一个 channel 分发任务。
- `Box<dyn FnOnce() + Send>` 是"任意可跨线程执行的一次性任务"的标准写法。
- `Arc<Mutex<T>>` 是"多线程共享可变数据"的标准组合。
- 优雅关闭 = 关闭 channel + `join` 等待线程退出。

至此实战项目完成。你已经掌握了 Rust 从入门到进阶的全部核心知识——接下来可以去写自己的项目了！
