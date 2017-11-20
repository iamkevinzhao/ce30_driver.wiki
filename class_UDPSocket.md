## class UDPSocket

#### 定义文件

- ce30_driver/udp_socket.h

#### 命名空间

- ce30_driver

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

```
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

```
Diagnose Connect();
```

**说明**

- 建立Socket

**参数**

- 无

**返回值**

- Diagnose诊断；关于Diagnose，[详见](enum_class_Diagnose)

---

