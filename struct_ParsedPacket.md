## struct ParsedPacket

- 雷达测量数据解析包

#### 定义文件

- ce30_driver/packet.h

#### 命名空间

- ce30_driver

#### 基类

- 无

#### 成员函数

**ParsedPacket**

```c++
ParsedPacket();
```

**说明**

- 构造函数

**参数**

- 无

返回值

- 无

#### 成员变量

**time_stamp**

```c++
double time_stamp;
```

- 传感器发出该包的时间戳，单位 秒
- 该时间戳基于传感器时间计时
- 每隔一个小时从零计时

**columns**

```
std::vector<Column> columns;
```

- 该包内所有数据块（关于数据块的概念，详见[通信协议](https://github.com/codincodee/ce30_driver/blob/master/doc/ce30_udp_protocol.md)）