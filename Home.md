# ChocAn Project

Welcome to the ChocAn wiki!

## [Requirement Analysis](Requirement Analysis)

### 架构

![](https://raw.githubusercontent.com/wiki/daiker0330/ChocAn/architecture.png)

## 分工参考

### 网络通信(网络层)

- 负责人

王云帆

- 内容

客户端,服务器间通信, 服务器端架构

- 实现

网络通信底层底层Windows Socket传输消息, 高层使用完成端口进行封装, 使用线程池多线程技术提高性能

### 数据库设计(模型层)

- 负责人

杜伦

- 内容

E/R图, 关系模式, 基本表, 创建数据库, 创建视图

- 实现

推荐ODBC, 也可另行选择

### UI设计(视图层)

- 负责人

杨佳伟

- 内容

终端UI设计, 确定UI所需调用的各类接口

- 实现

WPF

### 工作流逻辑(控制层)

- 负责人

张天博

- 内容

终端工作流逻辑及相关编码, 服务器端工作流逻辑及相关编码, 系统各部分接口设计

- 实现

C++

### 测试

- 负责人

柯伟辰

- 内容

整合各部分文档, 设计各部分测试样例

- 实现

待定