# Lab 10 — 정답 및 해설

## 전체 라우터 설정

### R0
```
hostname R0
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
interface FastEthernet0/1
 ip address 10.0.12.1 255.255.255.252
 no shutdown
ip route 192.168.2.0 255.255.255.0 10.0.12.2
ip route 192.168.3.0 255.255.255.0 10.0.12.2
ip route 10.0.23.0 255.255.255.252 10.0.12.2
```

### R1
```
hostname R1
interface FastEthernet0/0
 ip address 10.0.12.2 255.255.255.252
 no shutdown
interface FastEthernet0/1
 ip address 10.0.23.1 255.255.255.252
 no shutdown
interface FastEthernet0/2
 ip address 192.168.2.1 255.255.255.0
 no shutdown
ip route 192.168.1.0 255.255.255.0 10.0.12.1
ip route 192.168.3.0 255.255.255.0 10.0.23.2
```

### R2
```
hostname R2
interface FastEthernet0/0
 ip address 10.0.23.2 255.255.255.252
 no shutdown
interface FastEthernet0/1
 ip address 192.168.3.1 255.255.255.0
 no shutdown
ip route 192.168.1.0 255.255.255.0 10.0.23.1
ip route 192.168.2.0 255.255.255.0 10.0.23.1
ip route 10.0.12.0 255.255.255.252 10.0.23.1
```

## 라우팅 테이블 분석 정답 (R0)

| 목적지 네트워크 | 코드 | Next-Hop | 출력 인터페이스 |
|--------------|------|---------|--------------|
| 192.168.1.0/24 | C | — | FastEthernet0/0 |
| 10.0.12.0/30 | C | — | FastEthernet0/1 |
| 192.168.2.0/24 | S | 10.0.12.2 | FastEthernet0/1 |
| 192.168.3.0/24 | S | 10.0.12.2 | FastEthernet0/1 |

## 토의 문제 해설

1. **라우팅 테이블 항목 없으면?**
   목적지 네트워크에 대한 경로가 없으면 라우터가 패킷을 폐기(Drop)하고 출발지에 ICMP Destination Unreachable 전송. PC0에서 PC2로 ping 실패.

2. **최장 프리픽스 매칭(LPM):**
   라우팅 테이블에서 목적지 IP와 가장 많은 비트가 일치하는(가장 구체적인) 경로를 선택.
   예: 목적지 `192.168.1.100`에 대해
   - `192.168.1.0/24` (24비트 일치)
   - `192.168.0.0/16` (16비트 일치)
   - `0.0.0.0/0` (0비트 일치)
   → /24가 가장 구체적이므로 선택됨.

3. **[1/0]의 의미:**
   - 1: AD(Administrative Distance) = 정적 경로
   - 0: Metric(경로 비용) = 정적 경로는 기본 metric 0
   - 형식: [AD/Metric]
