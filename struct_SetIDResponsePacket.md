## struct SetIDResponsePacket

- 设置雷达ID响应包

#### 定义文件

- ce30_driver/packet.h

#### 命名空间

- ce30_driver

#### 基类

- [PacketBase](struct_PacketBase)

#### 成员函数

**SetIDResponsePacket**

```c++
SetIDResponsePacket();
```

**说明**

- 构造函数

**参数**

- 无

返回值

- 无

------

**Successful**

```c++
bool Successful() const;
```

**说明**

- ID是否设置成功

**参数**

- 无

返回值

- 设置成功返回`true` ；否则返回`false`

