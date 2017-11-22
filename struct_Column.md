## struct Column

- 数据块

#### 定义文件

- ce30_driver/packet.h

#### 命名空间

- ce30_driver

#### 基类

- 无

#### 成员函数

**ParsedPacket**

```c++
Column();
```

**说明**

- 构造函数

**参数**

- 无

返回值

- 无

#### 成员变量

**azimuth**

```c++
float azimuth;
```

- 该数据块所在列的横向偏射角，单位 角度（关于数据块的概念，详见[通信协议](https://github.com/codincodee/ce30_driver/blob/master/doc/ce30_udp_protocol.md)）

**channels**

```
std::vector<Channel> channels;
```

- 该数据块的所有感光元数据（详见[Channel](struct_Channel)）
- 关于感光元数据的概念，详见[通信协议](https://github.com/codincodee/ce30_driver/blob/master/doc/ce30_udp_protocol.md)