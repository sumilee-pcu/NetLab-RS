# Lab 13 — 정답 설정 예시

## 파트 A — DHCP 정답

### R0 전체 설정
```
hostname R0
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
interface FastEthernet0/1
 ip address 10.0.12.1 255.255.255.252
 no shutdown
!
ip dhcp excluded-address 192.168.1.1 192.168.1.10
ip dhcp excluded-address 192.168.2.1 192.168.2.10
!
ip dhcp pool LAN1
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 8.8.8.8
 lease 7
!
ip dhcp pool LAN2
 network 192.168.2.0 255.255.255.0
 default-router 192.168.2.1
 dns-server 8.8.8.8
 lease 7
!
ip route 192.168.2.0 255.255.255.0 10.0.12.2
```

### R1 전체 설정
```
hostname R1
interface FastEthernet0/0
 ip address 10.0.12.2 255.255.255.252
 no shutdown
interface FastEthernet0/1
 ip address 192.168.2.1 255.255.255.0
 ip helper-address 10.0.12.1
 no shutdown
```

### 예상 DHCP 할당 결과
```
R0# show ip dhcp binding
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
192.168.1.11     0060.4783.AAAA         --                      Automatic
192.168.2.11     0060.4783.BBBB         --                      Automatic
```

## 파트 B — HSRP 정답

### R_Active 전체 설정
```
hostname R_Active
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 standby 1 ip 192.168.1.254
 standby 1 priority 110
 standby 1 preempt
 no shutdown
```

### R_Standby 전체 설정
```
hostname R_Standby
interface FastEthernet0/0
 ip address 192.168.1.2 255.255.255.0
 standby 1 ip 192.168.1.254
 standby 1 priority 90
 standby 1 preempt
 no shutdown
```

### 예상 show standby brief (정상 상태)
```
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Fa0/0       1    110 P Active   local           192.168.1.2     192.168.1.254
```

### HSRP 상태 기록 정답

| 시점 | R_Active 상태 | R_Standby 상태 | 실제 Active |
|------|-------------|--------------|-----------|
| 초기 | Active | Standby | R_Active |
| R_Active shutdown 후 | — | Active | R_Standby |
| R_Active 복구 후 (Preempt) | Active | Standby | R_Active |

## 토의 문제 해설

1. **DHCP DORA 메시지 주소:**

| 메시지 | 출발지 | 목적지 |
|--------|--------|--------|
| Discover | 0.0.0.0 | 255.255.255.255 (브로드캐스트) |
| Offer | DHCP 서버 IP | 255.255.255.255 또는 클라이언트 MAC |
| Request | 0.0.0.0 | 255.255.255.255 (브로드캐스트) |
| Acknowledge | DHCP 서버 IP | 클라이언트 IP (유니캐스트) |

2. **Preempt 없을 때 문제:**
   R_Active가 복구되어도 R_Standby가 계속 Active 역할 유지.
   Priority가 높은 R_Active가 Standby로 남게 되어 의도한 역할 분담이 무너짐.
   → Preempt 설정 시: 높은 Priority를 가진 라우터가 복구되면 자동으로 Active 역할 탈환.

3. **HSRP vs VRRP:**

| 구분 | HSRP | VRRP |
|------|------|------|
| 표준 | Cisco 독자 | IEEE 표준 (RFC 5798) |
| 가상 MAC | 0000.0c07.acXX | 0000.5e00.01XX |
| 그룹 번호 | 0~255 | 1~255 |
| Active 명칭 | Active | Master |
| 멀티벤더 | 불가 | 가능 |
