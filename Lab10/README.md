# Lab 10 — Routing 개념

## 학습 목표
1. 라우팅 테이블의 구성 요소를 읽고 해석할 수 있다.
2. 패킷이 라우터를 경유하는 경로를 `traceroute`로 추적할 수 있다.
3. 최장 프리픽스 매칭(Longest Prefix Match) 원리를 설명할 수 있다.
4. `show ip route`의 각 코드(C, S, O 등)의 의미를 설명할 수 있다.

---

## 토폴로지

```
PC0 ──── SW0 ──── R0 ──── R1 ──── R2 ──── SW2 ──── PC2
                  │              │
                 SW1            ...
                  │
                 PC1
```

구체적인 연결:
```
PC0(192.168.1.10) ─ SW0 ─ R0(Fa0/0:192.168.1.1)
                           R0(Fa0/1:10.0.12.1) ─── R1(Fa0/0:10.0.12.2)
                                                     R1(Fa0/1:10.0.23.1) ─── R2(Fa0/0:10.0.23.2)
                                                                               R2(Fa0/1:192.168.3.1) ─ PC2(192.168.3.10)
PC1(192.168.2.10) ─ SW1 ─ R1(Fa0/2:192.168.2.1)
```

| 장비 | 인터페이스 | IP 주소 | 마스크 |
|------|----------|---------|--------|
| PC0 | NIC | 192.168.1.10 | /24 | GW: 192.168.1.1 |
| PC1 | NIC | 192.168.2.10 | /24 | GW: 192.168.2.1 |
| PC2 | NIC | 192.168.3.10 | /24 | GW: 192.168.3.1 |
| R0 | Fa0/0 | 192.168.1.1 | /24 |
| R0 | Fa0/1 | 10.0.12.1 | /30 |
| R1 | Fa0/0 | 10.0.12.2 | /30 |
| R1 | Fa0/1 | 10.0.23.1 | /30 |
| R1 | Fa0/2 | 192.168.2.1 | /24 |
| R2 | Fa0/0 | 10.0.23.2 | /30 |
| R2 | Fa0/1 | 192.168.3.1 | /24 |

---

## 사전 지식

### 라우팅 테이블 읽기
```
R0# show ip route
Codes: C - connected, S - static, O - OSPF, R - RIP,
       B - BGP, i - IS-IS, D - EIGRP ...

Gateway of last resort is not set

C    192.168.1.0/24 is directly connected, FastEthernet0/0
C    10.0.12.0/30   is directly connected, FastEthernet0/1
S    192.168.2.0/24 [1/0] via 10.0.12.2
     └─코드  └─네트워크/마스크  └─AD/Metric  └─Next-Hop
```

### AD(Administrative Distance)
| 라우팅 소스 | AD 값 |
|-----------|------|
| Connected | 0 |
| Static | 1 |
| OSPF | 110 |
| RIP | 120 |

→ AD 값이 낮을수록 우선순위 높음

---

## 실습 절차

### Step 1. 토폴로지 구성 및 IP 설정
1. 라우터 3대(R0, R1, R2), 스위치 3대(SW0, SW1, SW2), PC 3대 배치·연결
2. 각 장비에 위 표의 IP 주소 설정

**R0 설정:**
```
hostname R0
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
interface FastEthernet0/1
 ip address 10.0.12.1 255.255.255.252
 no shutdown
```

**R1 설정:**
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
```

**R2 설정:**
```
hostname R2
interface FastEthernet0/0
 ip address 10.0.23.2 255.255.255.252
 no shutdown
interface FastEthernet0/1
 ip address 192.168.3.1 255.255.255.0
 no shutdown
```

### Step 2. 라우팅 테이블 확인 (정적 경로 설정 전)
```
R0# show ip route
R1# show ip route
R2# show ip route
```
→ Connected(C) 네트워크만 있음 확인

### Step 3. 정적 경로 추가
**R0:**
```
ip route 192.168.2.0 255.255.255.0 10.0.12.2
ip route 192.168.3.0 255.255.255.0 10.0.12.2
ip route 10.0.23.0 255.255.255.252 10.0.12.2
```

**R1:**
```
ip route 192.168.1.0 255.255.255.0 10.0.12.1
ip route 192.168.3.0 255.255.255.0 10.0.23.2
```

**R2:**
```
ip route 192.168.1.0 255.255.255.0 10.0.23.1
ip route 192.168.2.0 255.255.255.0 10.0.23.1
ip route 10.0.12.0 255.255.255.252 10.0.23.1
```

### Step 4. 라우팅 테이블 재확인
```
R0# show ip route
```
→ S (Static) 경로 추가됨 확인

### Step 5. 통신 테스트
```
PC0> ping 192.168.2.10    ! R1 경유
PC0> ping 192.168.3.10    ! R0→R1→R2 경유
PC1> ping 192.168.3.10    ! R1→R2 경유
```

### Step 6. traceroute로 경로 추적
**PC0 Command Prompt:**
```
tracert 192.168.3.10
```
예상 출력:
```
Tracing route to 192.168.3.10...
  1   <1 ms   192.168.1.1    ← R0
  2   <1 ms   10.0.12.2      ← R1
  3   <1 ms   10.0.23.2      ← R2
  4   <1 ms   192.168.3.10   ← PC2
```

### Step 7. 라우팅 테이블 분석 기록

R0의 라우팅 테이블을 보고 아래 표를 완성하세요:

| 목적지 네트워크 | 코드 | Next-Hop | 출력 인터페이스 |
|--------------|------|---------|--------------|
| 192.168.1.0/24 | C | — | |
| 10.0.12.0/30 | C | — | |
| 192.168.2.0/24 | S | | |
| 192.168.3.0/24 | S | | |

---

## 토의 문제
1. R0의 라우팅 테이블에 192.168.3.0/24가 없으면 PC0에서 PC2로 ping이 가는가?
2. 최장 프리픽스 매칭(LPM)이란 무엇인가? 예를 들어 설명하시오.
3. `show ip route`에서 `[1/0]`의 의미는? (1과 0이 각각 무엇을 의미하는지)
