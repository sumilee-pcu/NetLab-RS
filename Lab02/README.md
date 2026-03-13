# Lab 02 — OSI 모델과 TCP/IP

## 학습 목표
1. Packet Tracer Simulation 모드에서 각 OSI 계층의 PDU를 관찰할 수 있다.
2. 데이터 캡슐화(Encapsulation) 및 역캡슐화(Decapsulation) 과정을 설명할 수 있다.
3. TCP와 UDP의 차이를 패킷 구조에서 확인할 수 있다.
4. 계층별 헤더 필드의 의미를 설명할 수 있다.

---

## 토폴로지

```
PC0 ─── SW0 ─── R0 ─── SW1 ─── Server0
```

| 장비 | IP 주소 | 서브넷 마스크 | 게이트웨이 |
|------|---------|-------------|-----------|
| PC0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| R0 Fa0/0 | 192.168.1.1 | 255.255.255.0 | — |
| R0 Fa0/1 | 192.168.2.1 | 255.255.255.0 | — |
| Server0 | 192.168.2.100 | 255.255.255.0 | 192.168.2.1 |

---

## 사전 지식

### OSI 7계층과 PDU 이름
| 계층 | 이름 | PDU |
|------|------|-----|
| 7 | Application | Data |
| 6 | Presentation | Data |
| 5 | Session | Data |
| 4 | Transport | Segment (TCP) / Datagram (UDP) |
| 3 | Network | Packet |
| 2 | Data Link | Frame |
| 1 | Physical | Bit |

### 캡슐화 과정
```
[Application Data]
→ [TCP Header | Application Data]          ← Transport Layer
→ [IP Header | TCP Header | Data]           ← Network Layer
→ [Eth Header | IP Header | TCP Header | Data | FCS]  ← Data Link
```

---

## 실습 절차

### Step 1. 토폴로지 구성
1. Lab01과 동일하게 장비를 배치·연결합니다.
2. Server0을 배치하고 **Services** 탭에서 **HTTP** 서비스를 **On**으로 설정합니다.
3. 라우터 R0 인터페이스 IP를 설정합니다.

**R0 설정:**
```
hostname R0
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
interface FastEthernet0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
```

### Step 2. Simulation 모드 설정
1. 화면 오른쪽 하단 **Simulation** 버튼 클릭
2. **Event List Filters** → **Edit Filters** 클릭
3. **ICMP**, **TCP**, **HTTP** 체크박스만 남기고 나머지 해제

### Step 3. ICMP(ping) 패킷 계층 분석
1. PC0 → **Desktop** → **Command Prompt**
2. `ping 192.168.2.100` 실행 (Simulation 모드에서)
3. 패킷이 이동을 멈추면 봉투 아이콘 클릭
4. **Inbound/Outbound PDU Details** 탭에서 각 계층 헤더 확인

**확인 항목:**
- Layer 2: Source MAC / Destination MAC
- Layer 3: Source IP / Destination IP / TTL
- Layer 4: 해당 없음 (ICMP는 Network Layer 프로토콜)

### Step 4. HTTP(TCP) 패킷 계층 분석
1. PC0 → **Desktop** → **Web Browser**
2. URL 입력창에 `http://192.168.2.100` 입력 후 Go 클릭
3. Simulation 창에서 TCP SYN 패킷 클릭 → PDU Details 확인

**확인 항목:**
- Layer 4 TCP 헤더: Source Port / Destination Port(80) / Sequence Number / Flags
- Layer 3 IP 헤더: Source IP / Destination IP
- Layer 2 Ethernet 헤더: Source MAC / Destination MAC

### Step 5. TCP 3-Way Handshake 관찰
Auto Capture 진행 후 이벤트 목록에서 다음 순서 확인:

| 순서 | 방향 | 패킷 | 설명 |
|------|------|------|------|
| 1 | PC0 → Server0 | TCP SYN | 연결 요청 |
| 2 | Server0 → PC0 | TCP SYN-ACK | 연결 수락 |
| 3 | PC0 → Server0 | TCP ACK | 연결 확립 |
| 4 | PC0 → Server0 | HTTP GET | 데이터 요청 |

---

## 계층별 헤더 기록 표

실습 중 관찰한 값을 아래 표에 기록하세요.

| 헤더 필드 | ICMP 패킷 | HTTP 패킷 |
|----------|----------|----------|
| Source MAC | | |
| Destination MAC | | |
| Source IP | | |
| Destination IP | | |
| Protocol (IP) | | |
| Source Port | — | |
| Destination Port | — | |
| TCP Flags | — | |

---

## 토의 문제
1. PC0에서 Server0으로 패킷이 전달될 때, R0를 통과하면서 변경되는 헤더 필드는 무엇인가?
2. UDP와 TCP의 차이점을 신뢰성 측면에서 설명하시오.
3. TTL 값이 왜 라우터를 거칠 때마다 1씩 감소하는가?
