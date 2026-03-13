# Lab 01 — 정답 설정 예시

## R0 전체 설정
```
hostname R0
!
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
interface FastEthernet0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
!
ip route 192.168.2.0 255.255.255.0 10.0.0.2
```

## R1 전체 설정
```
hostname R1
!
interface FastEthernet0/0
 ip address 10.0.0.2 255.255.255.252
 no shutdown
!
interface FastEthernet0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
!
ip route 192.168.1.0 255.255.255.0 10.0.0.1
```

## 예상 show ip route 출력 (R0)
```
R0# show ip route
Codes: C - connected, S - static ...

C    10.0.0.0/30 is directly connected, FastEthernet0/1
C    192.168.1.0/24 is directly connected, FastEthernet0/0
S    192.168.2.0/24 [1/0] via 10.0.0.2
```

## 예상 ping 결과 (PC0 → PC2)
```
Pinging 192.168.2.10 with 32 bytes of data:
Reply from 192.168.2.10: bytes=32 time<1ms TTL=126
Reply from 192.168.2.10: bytes=32 time<1ms TTL=126
Reply from 192.168.2.10: bytes=32 time<1ms TTL=126
Reply from 192.168.2.10: bytes=32 time<1ms TTL=126
Ping statistics for 192.168.2.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

## 토의 문제 해설
1. 스위치 없이 라우터에 직접 연결하면 포트 수 제약이 생기고, 스위치의 MAC 학습 기능이 없어 라우터가 단순 허브처럼 동작한다.
2. PC0 → SW0 → R0 → R1 → SW1 → PC2
3. 라우터에 정적 경로가 없으면 목적지 네트워크를 모르므로 `Destination host unreachable` 오류 발생.
