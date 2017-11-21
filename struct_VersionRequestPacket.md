## struct VersionRequestPacket

#### 定义文件

- ce30_driver/packet.h

#### 命名空间

- ce30_driver

#### 基类

- RequestPacket -> [PacketBase](struct_PacketBase)

#### 成员函数

**Packet**

```
Packet();
```

**说明**

- 构造函数

**参数**

- 无

返回值

- 无

------

**Parse**

```c++
std::unique_ptr<ParsedPacket> Parse();
```

**说明**

- 解析该包

**参数**

- 无

**返回值**

- 指向解析包[ParsedPacket](struct_ParsedPacket)的unique_ptr；若解析失败，则unique_ptr无效