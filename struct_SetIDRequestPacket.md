## struct SetIDRequestPacket

- 设置雷达ID请求包

#### 定义文件

- ce30_driver/packet.h

#### 命名空间

- ce30_driver

#### 基类

- RequestPacket -> [PacketBase](struct_PacketBase)

#### 成员函数

**SetIDRequestPacket**

```c++
SetIDRequestPacket(const int8_t& id);
```

**说明**

- 构造函数

**参数**

- `id` ：欲设置的ID

返回值

- 无