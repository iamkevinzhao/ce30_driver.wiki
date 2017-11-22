## class UDPSocket

- UDP收发接口

#### 定义文件

- ce30_driver/udp_socket.h

#### 命名空间

- ce30_driver

#### 基类

- 无

#### 成员函数

**UDPSocket**

```c++
UDPSocket(const std::string& ip = "192.168.1.80", uint16_t port = 2368);
```

**说明**

- 构造函数

**参数**

- `ip` ：传感器地址
- `port` ：传感器端口

**返回值**

- 无

------

**~UDPSocket** 

```c++
~UDPSocket();
```

**说明**

- 析构函数

**参数**

- 无

返回值

- 无

---

**Connect**

```c++
Diagnose Connect();
```

**说明**

- 建立Socket

**参数**

- 无

**返回值**

- Diagnose诊断
- 当返回`Diagnose::connect_successful` 时，代表成功；详见[Diagnose](enum_class_Diagnose)

---

**GetPacket**

```c++
Diagnose GetPacket(PacketBase& pkt, const double time_offset = 0.0);
```

**说明**

- 接收包
- 调用前需先成功执行`Connect` 函数

**参数**

- `pkt` ：以[PacketBase](struct_PacketBase)为基类的包类型，如[Packet](struct_Packet)、[VersionResponsePacket](struct_VersionResponsePacket)等
- `time_offset` （暂不支持）：时间戳偏移量，单位 秒

**返回值**

- Diagnose诊断
- 当返回`Diagnose::receive_successful` 时，代表成功；详见[Diagnose](enum_class_Diagnose)

---

**SendPacket**

```c++
Diagnose SendPacket(const PacketBase& packet);
```

**说明**

- 发送包
- 调用前需先成功执行`Connect` 函数

**参数**

- `pkt` ：以[PacketBase](struct_PacketBase)为基类的包类型，如[StartRequestPacket](struct_StartRequestPacket)、[VersionRequestPacket](struct_VersionRequestPacket)等

**返回值**

- Diagnose诊断
- 当返回`Diagnose::send_successful` 时，代表成功；详见[Diagnose](enum_class_Diagnose)