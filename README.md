# 高并发订单处理原型系统（C++）

> 一个基于生产者-消费者模型的多线程订单处理模拟器，用于理解金融交易系统中的并发控制与线程安全机制。

## 📌 项目背景

在证券、基金等金融核心系统（如恒生 O45 柜台）中，订单处理需满足：
- **高并发**：每秒数千笔订单
- **低延迟**：微秒级响应
- **强一致性**：避免数据竞争与丢失

本项目通过 C++ 实现一个轻量级原型，验证多线程同步机制在订单队列场景下的正确性与稳定性。

## 🔧 技术栈

- **语言**：C++11
- **并发模型**：`std::thread` + `std::mutex` + `std::condition_variable`
- **编译环境**：Linux (Ubuntu/WSL) + g++
- **关键特性**：
  - 线程安全的共享订单队列
  - 条件变量避免忙等待（Busy Waiting）
  - RAII 自动管理锁资源（`std::unique_lock`）
  - 优雅退出机制（避免线程泄漏）

## 🚀 快速运行

```bash
# 1. 克隆项目（或手动创建 main.cpp）
git clone <your-repo-url>
cd order-processing-demo

# 2. 编译（必须加 -pthread）
g++ -std=c++11 -pthread main.cpp -o order_sim

# 3. 运行
./order_sim
