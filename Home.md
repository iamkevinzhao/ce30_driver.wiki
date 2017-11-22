## CE30驱动开发库

#### 版本号

- v1.0.0
- [历史版本](历史版本) 
- [未来版本](未来版本) 

#### 推荐配置

- Ubuntu 16.04 x86_64
- Boost 1.65.0
- CMake 2.8.1
- GCC 7.2
- C++11

#### 应用示例

```c++
#include <ce30_driver/udp_socket.h>
#include <iostream>

using namespace std;
using namespace ce30_driver;

int main() {
  // 建立Socket
  UDPSocket socket;
  if (socket.Connect() != Diagnose::connect_successful) {
    cerr << "Connection Failed" << endl;
    return -1;
  }
  
  // 发出数据接收请求
  StartRequestPacket start_request;
  socket.SendPacket(start_request);
  
  while (true) {
   	// 接收数据包
    Packet packet;
    if (socket.GetPacket(packet) != Diagnose::receive_successful) {
      continue;
    }
    
    // 解析数据包
    unique_ptr<ParsedPacket> parsed = packet.Parse();
    if (parsed) {
      // 打印所有列
      for (Column& column : parsed->columns) {
        // 打印列数据
        
        // 打印横向角
        cout << column.azimuth << endl;
        
        // 打印列上的每个感光元数据
        for (Channel& channel : column.channels) {
          // 打印（距离，光强）
          cout << "(" << channel.distance << ", " << channel.amplitude << ") ";
        }
        cout << endl;
      }
    } else {
      cerr << "Unable to Parse" << endl;
    }
  }
}
```

#### 接口描述

- [class UDPSocket](class_UDPSocket)
- [enum class Diagnose](enum_class_Diagnose)
- [struct PacketBase](struct_PacketBase)
- [struct Packet](struct_Packet)
- [struct ParsedPacket](struct_ParsedPacket)
- [struct Column](struct_Column)
- [struct Channel](struct_Channel)
- [class Scan](class_Scan) （暂未开放）
- [struct VersionRequestPacket](struct_VersionRequestPacket)
- [struct VersionResponsePacket](struct_VersionResponsePacket)
- [struct SetIDRequestPacket](struct_SetIDRequestPacket)
- [struct SetIDResponsePacket](struct_SetIDResponsePacket)
- [struct GetIDRequestPacket](struct_GetIDRequestPacket)
- [struct GetIDResponsePacket](struct_GetIDResponsePacket)
- [struct StampSyncRequestPacket](struct_StampSyncRequestPacket) （暂未开放）
- [struct StampSyncResponsePacket](struct_StampSyncResponsePacket) （暂未开放）
- [struct StartRequestPacket](struct_StartRequestPacket) 
- [struct StopRequestPacket](struct_StopRequestPacket) （暂未开放）
- [function GetVersion](function_GetVersion) （暂未开放）
- [function GetDeviceID](function_GetDeviceID) （暂未开放）
- [function SetDeviceID](function_SetDeviceID) （暂未开放）

#### 附录

- [通信协议](通信协议)