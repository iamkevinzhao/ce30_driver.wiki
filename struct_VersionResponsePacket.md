## struct VersionResponsePacket

- 获取版本号响应包

#### 定义文件

- ce30_driver/packet.h

#### 命名空间

- ce30_driver

#### 基类

- [PacketBase](struct_PacketBase)

#### 成员函数

**VersionResponsePacket**

```c++
VersionResponsePacket();
```

**说明**

- 构造函数

**参数**

- 无

返回值

- 无

---

**GetVersionString**

```c++
std::string GetVersionString() const;
```

**说明**

- 获取版本字符串

**参数**

- 无

返回值

- 版本字符串