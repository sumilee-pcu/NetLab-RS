# Lab 06 — 정답 설정 예시

## SW0 전체 설정
```
hostname SW0
vlan 10
 name SALES
vlan 20
 name DEV
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
interface FastEthernet0/23
 switchport mode trunk
interface FastEthernet0/24
 switchport mode trunk
 switchport trunk native vlan 99
```

## SW1 전체 설정
```
hostname SW1
vlan 10
 name SALES
vlan 20
 name DEV
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
interface FastEthernet0/24
 switchport mode trunk
 switchport trunk native vlan 99
```

## R0 전체 설정
```
hostname R0
interface FastEthernet0/1
 no shutdown
!
interface FastEthernet0/1.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
!
interface FastEthernet0/1.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
```

## 토의 문제 해설

1. **Native VLAN 불일치:**
   CDP(Cisco Discovery Protocol) 경고 메시지가 발생하고, Native VLAN 트래픽이 잘못된 VLAN으로 넘어갈 수 있어 보안 취약점(VLAN Hopping)이 생김.

2. **Router-on-a-Stick 단점 및 개선:**
   - 단점: 물리적 링크 1개를 모든 VLAN이 공유 → 병목현상, 라우터 CPU 부하
   - 개선: L3 스위치(Multi-layer Switch)를 사용하여 스위치 내부에서 Inter-VLAN Routing 처리 (SVIs 사용)

3. **Trunk 특정 VLAN 허용:**
```
SW0(config-if)# switchport trunk allowed vlan 10,20
SW0(config-if)# switchport trunk allowed vlan add 30   ! 추가
SW0(config-if)# switchport trunk allowed vlan remove 30 ! 제거
```
