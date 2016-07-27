1. InitState
   - 초기화 필요
     - ConInfo
     - pContext
     - PacketManager
     - PacketCast class(존재할 시)
   - 초기화 필요 X
     - State: Singleton으로 object call 시 자동으로 초기화

1. LoginState
   1. ID, Password 순차적으로 입력 받음
   1. packet object 생성
   1. 입력받은 값을 패킷의 멤버에 저장
   1. sending
   1. receiving
   1. 받은 결과에 따라 다음 스테이트 결정.

1. LobbyState
   1. packet object 생성
   1. sending
   1. receiving
   1. 메뉴 선택 입력 받음
   1. 입력 받은 값에 따라
      1. packet object 생성('방목록 불러오기' 등)
      1. 계속 진행('방만들기' 등) -> packet object 생성
   1. sending
   1. receiving
   1. 받은 결과에 따라 다음 스테이트 결정.

1. CreateRoomState
   1. 방 이름 입력 받음.
   1. packet object 생성
   1. 입력받은 값을 패킷의 멤버에 저장
   1. sending
   1. receiving
   1. 받은 결과에 따라 다음 스테이트 결정.

1. ChatState <br>
2개의 쓰레드(sending / receiving)를 사용해서 프로세스 절차가 기존과 달라짐. sending thread 에서는 사용자의 input 받아 sending 하는 프로세스 돌아가고, receiving thread에서는 receiving 하고 받은 packet 처리하는 프로세스가 돌아감.
   //rev
   1. 사용자의 입력을 받음(채팅, 또는 메뉴 선택)
   1. packet object 생성
   1. 입력 받은 값을 packet의 멤버에 저장
   1. sending
   1. 
   
1. ExitState
   1. 해제할 resource가 있으면 해제.
   1. resource 정리



//rev
1. PacketManager class
   - received queue, sending queue 두개의 큐 가짐.
   - packet received, packet sending 두개의 member var. 가짐.
   - sending(), receiving() 선언, 정의. sending() 안에서 packet::serialize call.

1. Packet class
   - information var.: 각 packet 별로 포함하는 정보들.  
   - serialize(): 멤버 필드 information var.을 serialize.하여 stringstream으로 변환
   - deserialize(): stringstream을 멤버 필드 information var.으로 변환
   - process(): packet이 처리하려는 작업을 정의. packet이 만들어지는 과정과는 상관이 없고, packet이 목적지에 도착한 후, 거기서 수행해야할 작업들이 정의됨.

1. State class
    - run()
    - 

1. Client의 대략적인 work flow
   1. 사용자의 입력 받음
   1. 필요한 packet object 생성.
   1. 입력 받은 정보를 packet의 member로 복사.
   1. packet object를 PM 멤버 packet sending에 set.
   1. PM::sending()
      >- packet sending을 Packet::serialize 후 sending queue에 넣음. sending queue의 packet 들은 자동으로 순차적으로 sending 됨.
   1. PM::receiving() 
      >- received queue에 packet이 있을 경우 자동으로 순차적으로 packet을 순서에 따라 처리. received queue가 비어있을 경우 기다렸다가 packet이 queue에 차는 즉시 packet receving에 set. Packet::deserialize. 
      >- ? 
      >   - packet이 도착한게 없을 시 block시키나? 
      >   - 도착한게 있는데, 기다리던 packet이 아닐 경우 처리?
   1. packet received의 packet 종류를 보고, 만약 기대하던 packet이 아닌 경우 그대로 drop(만약 받은 packet이 이전 state와 관련된 packet라면, 이 packet의 process는 이전 state와 관련된 process이므로, 이 packet process를 진행해선 안되기 때문). 기대하던 packet이라면 PM::process 실행
      >- Client에서 직접 packet received에 접근해 packet id를 체크하는 방식은 좋지 못할 것 같은데.. encapsulation 위배. PM::process에 param.로 기대하는 packet type id를 list로 넘겨주는 방식은 어떨까?
      >- exptectedPacketReceived의 list를 누가 가지고 있어야 하나..? state? PM?<br>
      state가 public으로 가지고 있는게 맞는 듯. 그리고 PM::dropPacketReceived 로 packet을 drop. 
   1. Packet::process 결과에 따라 다음 state가 결정됨
 