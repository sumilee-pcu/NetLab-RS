# Lab 11 — 정답 설정 예시

## HQ_R 전체 설정
```
hostname HQ_R
interface FastEthernet0/0
 ip address 172.16.0.1 255.255.255.0
 no shutdown
interface FastEthernet0/1
 ip address 10.0.12.1 255.255.255.252
 no shutdown
interface FastEthernet0/2
 ip address 10.0.13.1 255.255.255.252
 no shutdown
interface FastEthernet1/0
 ip address 8.8.8.2 255.255.255.252
 no shutdown
!
ip route 10.1.0.0 255.255.255.0 10.0.12.2
ip route 10.2.0.0 255.255.255.0 10.0.13.2
ip route 0.0.0.0 0.0.0.0 8.8.8.1
```

## Branch1_R 전체 설정
```
hostname Branch1_R
interface FastEthernet0/0
 ip address 10.1.0.1 255.255.255.0
 no shutdown
interface FastEthernet0/1
 ip address 10.0.12.2 255.255.255.252
 no shutdown
!
ip route 172.16.0.0 255.255.255.0 10.0.12.1
ip route 10.2.0.0 255.255.255.0 10.0.12.1
ip route 0.0.0.0 0.0.0.0 10.0.12.1
```

## Branch2_R 전체 설정
```
hostname Branch2_R
interface FastEthernet0/0
 ip address 10.2.0.1 255.255.255.0
 no shutdown
interface FastEthernet0/1
 ip address 10.0.13.2 255.255.255.252
 no shutdown
!
ip route 172.16.0.0 255.255.255.0 10.0.13.1
ip route 10.1.0.0 255.255.255.0 10.0.13.1
ip route 0.0.0.0 0.0.0.0 10.0.13.1
```

## 예상 show ip route (HQ_R)
```
HQ_R# show ip route
Codes: C - connected, S - static ...

Gateway of last resort is 8.8.8.1 to network 0.0.0.0

     8.0.0.0/30 is subnetted, 1 subnets
C       8.8.8.0/30 is directly connected, FastEthernet1/0
     10.0.0.0/30 is subnetted, 2 subnets
C       10.0.12.0 is directly connected, FastEthernet0/1
C       10.0.13.0 is directly connected, FastEthernet0/2
     10.0.0.0/24 is subnetted, 2 subnets
S       10.1.0.0 [1/0] via 10.0.12.2
S       10.2.0.0 [1/0] via 10.0.13.2
C    172.16.0.0/24 is directly connected, FastEthernet0/0
S*   0.0.0.0/0 [1/0] via 8.8.8.1
```

## 토의 문제 해설

1. **기본 경로가 마지막으로 검색되는 이유:**
   최장 프리픽스 매칭(LPM) 원리에 따라 0.0.0.0/0은 프리픽스 길이가 0(가장 짧음)이므로 다른 모든 경로와 일치하지 않을 때만 사용됨. "Gateway of Last Resort"라고도 불림.

2. **Branch 수 증가 시 정적 라우팅 문제:**
   - 각 라우터에 경로를 수동으로 추가해야 함 (관리 부담 급증)
   - 링크 장애 시 자동 절체(Failover) 불가
   - 새 네트워크 추가 시 모든 관련 라우터 설정 변경 필요
   → 이런 이유로 규모 확장 시 동적 라우팅 프로토콜(OSPF, EIGRP)을 사용

3. **명령어 차이:**
   - `show ip route`: 라우팅 테이블 전체 출력 (Connected, Static, Dynamic 모두)
   - `show ip route static`: 정적 경로만 필터링하여 출력
