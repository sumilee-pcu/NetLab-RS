# Lab 12 — 정답 설정 예시

## R0 전체 설정
```
hostname R0
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
interface FastEthernet0/1
 ip address 10.0.12.1 255.255.255.252
 no shutdown
!
router ospf 1
 network 192.168.1.0 0.0.0.255 area 0
 network 10.0.12.0 0.0.0.3 area 0
```

## R1 전체 설정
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
!
router ospf 1
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0
 network 192.168.2.0 0.0.0.255 area 0
```

## R2 전체 설정
```
hostname R2
interface FastEthernet0/0
 ip address 10.0.23.2 255.255.255.252
 no shutdown
interface FastEthernet0/1
 ip address 192.168.3.1 255.255.255.0
 no shutdown
!
router ospf 1
 network 10.0.23.0 0.0.0.3 area 0
 network 192.168.3.0 0.0.0.255 area 0
```

## 예상 show ip route (R0)
```
R0# show ip route
     10.0.0.0/30 is subnetted, 2 subnets
C       10.0.12.0 is directly connected, FastEthernet0/1
O       10.0.23.0 [110/2] via 10.0.12.2, FastEthernet0/1
C    192.168.1.0/24 is directly connected, FastEthernet0/0
O    192.168.2.0/24 [110/2] via 10.0.12.2, FastEthernet0/1
O    192.168.3.0/24 [110/3] via 10.0.12.2, FastEthernet0/1
```

## 예상 show ip ospf neighbor (R0)
```
R0# show ip ospf neighbor
Neighbor ID     Pri   State       Dead Time   Address     Interface
192.168.2.1     1     FULL/DR     00:00:38    10.0.12.2   FastEthernet0/1
```
> Neighbor ID = R1의 Router ID (highest interface IP 또는 Loopback)

## 기록 양식 정답 (OSPF 라우팅 테이블 R0)

| 목적지 | 코드 | AD | Cost | Next-Hop |
|--------|------|----|----|---------|
| 192.168.1.0/24 | C | 0 | 0 | — |
| 192.168.2.0/24 | O | 110 | 2 | 10.0.12.2 |
| 192.168.3.0/24 | O | 110 | 3 | 10.0.12.2 |

> Cost 계산: Fast Ethernet(100Mbps) = 100M/100M = 1
> 192.168.2.0: Fa0/1(1) + Fa0/2(1) = 2
> 192.168.3.0: Fa0/1(1) + Fa0/1(1) + Fa0/1(1) = 3

## 토의 문제 해설

1. **OSPF Router ID 결정 순서:**
   1. `router-id` 명령으로 수동 설정한 값
   2. Loopback 인터페이스 중 IP 주소가 가장 높은 값
   3. 활성화된 물리 인터페이스 중 IP 주소가 가장 높은 값

2. **OSPF Cost 계산:**
   - 공식: Cost = 참조 대역폭(기본 100Mbps) / 링크 대역폭
   - Fast Ethernet(100Mbps): 100M / 100M = **1**
   - Gigabit Ethernet(1Gbps): 100M / 1000M = **0.1 → 1** (최솟값 1)
   - 참조 대역폭 변경: `auto-cost reference-bandwidth 1000` (Gbps 기준)
   - 이 경우 Gigabit = 1000M/1000M = 1, Fast Ethernet = 1000M/100M = 10

3. **OSPF vs 정적 라우팅 비교:**

| 구분 | 정적 라우팅 | OSPF |
|------|-----------|------|
| 설정 | 수동 | 자동 학습 |
| 장애 대응 | 수동 수정 필요 | 자동 재계산(수렴) |
| 리소스 | 적음 | CPU/메모리 사용 |
| 보안 | 높음 | 인증 설정 필요 |
| 적합 규모 | 소규모 | 중·대규모 |
