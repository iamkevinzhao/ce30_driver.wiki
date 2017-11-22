## struct Channel

- 感光元数据

#### 定义文件

- ce30_driver/packet.h

#### 命名空间

- ce30_driver

#### 基类

- 无

#### 成员函数

**Channel**

```c++
Channel();
```

**说明**

- 构造函数

**参数**

- 无

**返回值** 

- 无

---

**DistanceMax**

```c++
static float DistanceMax();
```

**说明**

- 最大探测距离， 单位 米

**参数**

- 无

**返回值**

- 最大探测距离，单位 米

---

**DistanceMin**

```c++
static float DistanceMin();
```

**说明**

- 最小探测距离， 单位 米

**参数**

- 无

**返回值**

- 最小探测距离，单位 米

#### **成员变量**

**distance**

```c++
float distance;
```

- 探测距离，单位 米

**amplitude**

```c++
float amplitude;
```

- 光强