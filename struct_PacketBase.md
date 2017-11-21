## struct PacketBase

#### 定义文件

- ce30_driver/packet.h

#### 命名空间

- ce30_driver

#### 基类

- 无

#### 成员函数

**~PacketBase**

```
virtual ~PacketBase();
```

**说明**

- 析构函数

**参数**

- 无

返回值

- 无

#### 成员变量

**stamp**

```c++
std::chrono::high_resolution_clock::time_point stamp;
```

- 收到该包时的时间戳

**data**

```
std::vector<unsigned char> data;
```

- 数据包