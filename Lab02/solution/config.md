# Lab 02 — 정답 및 해설

## R0 설정
```
hostname R0
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
interface FastEthernet0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
```

## 계층별 헤더 기록 표 (예시 답안)

| 헤더 필드 | ICMP 패킷 | HTTP(TCP) 패킷 |
|----------|----------|--------------|
| Source MAC | PC0의 MAC | PC0의 MAC (R0로 전송 시 R0 Fa0/0 MAC) |
| Destination MAC | R0 Fa0/0 MAC | R0 Fa0/0 MAC |
| Source IP | 192.168.1.10 | 192.168.1.10 |
| Destination IP | 192.168.2.100 | 192.168.2.100 |
| Protocol (IP) | ICMP (1) | TCP (6) |
| Source Port | — | 임의 포트 (예: 1025) |
| Destination Port | — | 80 (HTTP) |
| TCP Flags | — | SYN(0x02), SYN-ACK(0x12), ACK(0x10) |

## 토의 문제 해설

1. **R0를 통과할 때 변경되는 필드:**
   - Layer 2 (Ethernet): Source MAC → R0 Fa0/1의 MAC, Destination MAC → Server0의 MAC 으로 교체
   - Layer 3 (IP): TTL 값이 1 감소 (128 → 127)
   - IP 주소(Source, Destination)는 변경되지 않음

2. **UDP vs TCP:**
   - TCP: 연결 지향, 순서 보장, 재전송, 흐름 제어 — 신뢰성 높음 (HTTP, FTP)
   - UDP: 비연결, 오버헤드 낮음, 빠름 — 신뢰성 낮음 (DNS, 스트리밍)

3. **TTL 감소 이유:** 라우팅 루프 발생 시 패킷이 무한 순환하는 것을 방지. TTL=0이 되면 라우터가 패킷을 폐기하고 ICMP Time Exceeded 메시지를 출발지에 전송.
