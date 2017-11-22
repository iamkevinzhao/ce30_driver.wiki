## struct GetIDResponsePacket

- 获取雷达ID响应包

#### 定义文件

- ce30_driver/packet.h

#### 命名空间

- ce30_driver

#### 基类

- [PacketBase](struct_PacketBase)

#### 成员函数

**GetIDResponsePacket**

```c++
GetIDResponsePacket();
```

**说明**

- 构造函数

**参数**

- 无

返回值

- 无

------

**ID**

```c++
int32_t ID() const;
```

**说明**

- 获取设备ID

**参数**

- 无

返回值

- 设备ID