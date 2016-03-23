# data structure
## packet exchanging in TCP protocols
packet header | packet stream
---|---
int | PacketStream
PacketStream 의 크기 | 보내는 데이터들 
## packet stream : packet in PacketStreamQueue
packet type | contents
---|---
PType | std::stringstream 
packet의 type | request에 따른 data. element 간의 boundary는 delimiter 사용해 구분
## request : request which is disassembled from packet 

# Sending   // rev sending process 가 어떻게 일어나는지..
## Schema
1. (some request occurs)
1. 

## Specification
### serializing process


# Receiving
## Schema
1. (packet arrives to tcp (internal) buffer.) >> Data form : byte stream
1. byte stream에서 packet header extracting & interpreting 하여 정해진 바이트만큼 tcp (internal) buffer에서 bytestream을 읽어온 후, packet stream으로 바꿔 PacketStreamQueue class에 넣음 >> Data form : PacketStream
1. packet stream에서 packet type extracting & interpreting 하여 packet type과 stringstream을 RequestHandling class에 넣음. >> Data form : RequestHandling
1. request 처리

## Specification    //rev specification. 각 프로세스에서 수행되는 작업들을 함수로 정리
### 
### deserializing process
packet stream은 PacketStreamQueue object에 보관되어 있음.