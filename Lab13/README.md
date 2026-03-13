# Lab 13 — 네트워크 운영과 고가용성

## 학습 목표
1. DHCP 서버를 라우터에 구성하고 PC가 자동으로 IP를 할당받는 것을 확인할 수 있다.
2. DHCP Relay를 설정하여 원격 네트워크에서 DHCP를 사용할 수 있다.
3. HSRP를 설정하여 라우터 이중화(게이트웨이 이중화)를 구현할 수 있다.
4. Active 라우터 장애 시 Standby 라우터가 자동으로 역할을 인계받는 것을 확인할 수 있다.

---

## 파트 A — DHCP 구성

### 시나리오
R0 라우터가 두 개의 LAN에 대한 DHCP 서버 역할을 합니다.
- LAN1 (192.168.1.0/24): R0에 직접 연결
- LAN2 (192.168.2.0/24): R1을 통해 연결 (DHCP Relay 사용)

### 토폴로지 A

```
PC0(DHCP)──SW0──R0──(10.0.12.0/30)──R1──SW1──PC1(DHCP)
```

| 장비 | 인터페이스 | IP 주소 | 마스크 |
|------|----------|---------|--------|
| R0 | Fa0/0 (LAN1) | 192.168.1.1 | /24 |
| R0 | Fa0/1 (→R1) | 10.0.12.1 | /30 |
| R1 | Fa0/0 (→R0) | 10.0.12.2 | /30 |
| R1 | Fa0/1 (LAN2) | 192.168.2.1 | /24 |
| PC0 | NIC | DHCP 자동 할당 | — |
| PC1 | NIC | DHCP 자동 할당 | — |

### 실습 절차 A

#### A-1. 인터페이스 IP 설정
**R0:**
```
hostname R0
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
interface FastEthernet0/1
 ip address 10.0.12.1 255.255.255.252
 no shutdown
```

**R1:**
```
hostname R1
interface FastEthernet0/0
 ip address 10.0.12.2 255.255.255.252
 no shutdown
interface FastEthernet0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
```

#### A-2. DHCP 서버 설정 (R0)
```
R0(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.10
R0(config)# ip dhcp excluded-address 192.168.2.1 192.168.2.10

R0(config)# ip dhcp pool LAN1
R0(dhcp-config)# network 192.168.1.0 255.255.255.0
R0(dhcp-config)# default-router 192.168.1.1
R0(dhcp-config)# dns-server 8.8.8.8
R0(dhcp-config)# lease 7
R0(dhcp-config)# exit

R0(config)# ip dhcp pool LAN2
R0(dhcp-config)# network 192.168.2.0 255.255.255.0
R0(dhcp-config)# default-router 192.168.2.1
R0(dhcp-config)# dns-server 8.8.8.8
R0(dhcp-config)# exit
```

#### A-3. DHCP Relay 설정 (R1)
LAN2의 DHCP 요청을 R0로 전달:
```
R1(config)# interface FastEthernet0/1
R1(config-if)# ip helper-address 10.0.12.1
```

R0에 정적 경로 추가 (LAN2 방향):
```
R0(config)# ip route 192.168.2.0 255.255.255.0 10.0.12.2
```

#### A-4. PC DHCP 설정
PC0, PC1 모두 IP Configuration에서 **DHCP** 선택
→ 자동으로 IP 주소 할당되는지 확인

#### A-5. DHCP 할당 확인
**R0 CLI:**
```
show ip dhcp binding
show ip dhcp pool
show ip dhcp conflict
```

예상 출력:
```
R0# show ip dhcp binding
IP address       Client-ID              Lease expiration        Type
192.168.1.11     0060.XXXX.XXXX         --                      Automatic
192.168.2.11     0060.YYYY.YYYY         --                      Automatic
```

---

## 파트 B — HSRP (고가용성 게이트웨이)

### 시나리오
두 개의 라우터(R_Active, R_Standby)를 HSRP로 묶어 가상 IP를 공유합니다.
PC들은 가상 IP를 게이트웨이로 사용하므로, 라우터 한 대가 장애를 일으켜도 자동으로 계속 통신할 수 있습니다.

### 토폴로지 B

```
PC0(GW: 192.168.1.254) ──┐
PC1(GW: 192.168.1.254) ──┤ SW0 ──┬── R_Active(192.168.1.1) ─── Internet
                                   └── R_Standby(192.168.1.2) ─── Internet

HSRP 가상 IP: 192.168.1.254
```

| 장비 | IP 주소 | HSRP 역할 |
|------|---------|----------|
| R_Active Fa0/0 | 192.168.1.1 | Active (Priority 110) |
| R_Standby Fa0/0 | 192.168.1.2 | Standby (Priority 90) |
| 가상 IP (VIP) | 192.168.1.254 | — |

### 실습 절차 B

#### B-1. 라우터 기본 설정
**R_Active:**
```
hostname R_Active
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
```

**R_Standby:**
```
hostname R_Standby
interface FastEthernet0/0
 ip address 192.168.1.2 255.255.255.0
 no shutdown
```

#### B-2. HSRP 설정
**R_Active:**
```
interface FastEthernet0/0
 standby 1 ip 192.168.1.254
 standby 1 priority 110
 standby 1 preempt
```

**R_Standby:**
```
interface FastEthernet0/0
 standby 1 ip 192.168.1.254
 standby 1 priority 90
 standby 1 preempt
```

#### B-3. HSRP 상태 확인
```
R_Active# show standby
R_Active# show standby brief
```
예상 출력:
```
R_Active# show standby brief
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Fa0/0       1    110 P Active   local           192.168.1.2     192.168.1.254
```

#### B-4. PC 게이트웨이 설정
PC0, PC1의 Default Gateway를 **192.168.1.254** (HSRP 가상 IP)로 설정

#### B-5. 장애 시뮬레이션
1. PC0에서 지속적으로 ping 실행:
```
ping 8.8.8.8 -t       (또는 Packet Tracer에서 반복 ping)
```
2. R_Active의 Fa0/0를 shutdown:
```
R_Active(config)# interface FastEthernet0/0
R_Active(config-if)# shutdown
```
3. R_Standby가 Active 역할을 인계받는지 확인:
```
R_Standby# show standby brief
```
4. PC의 ping이 끊김 없이(또는 매우 짧은 중단 후) 계속되는지 확인

#### B-6. 원상 복구
```
R_Active(config-if)# no shutdown
```
→ Preempt 설정으로 인해 R_Active가 다시 Active 역할 복귀 확인

---

## 기록 양식

### DHCP 할당 결과

| PC | 할당된 IP | 서브넷 마스크 | 게이트웨이 | DNS |
|----|---------|------------|---------|-----|
| PC0 | | | | |
| PC1 | | | | |

### HSRP 상태 기록

| 시점 | R_Active 상태 | R_Standby 상태 | 실제 Active |
|------|-------------|--------------|-----------|
| 초기 | | | |
| R_Active shutdown 후 | | | |
| R_Active 복구 후 | | | |

---

## 토의 문제
1. DHCP DORA 과정(Discover→Offer→Request→Acknowledge) 각 메시지의 목적지 주소(브로드캐스트/유니캐스트)는 무엇인가?
2. HSRP Preempt 옵션을 설정하지 않으면 어떤 문제가 생기는가?
3. HSRP와 VRRP의 차이점은 무엇인가?
