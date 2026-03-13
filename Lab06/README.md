# Lab 06 — Trunk와 VLAN 통신

## 학습 목표
1. Trunk 포트를 설정하여 여러 스위치 간 VLAN 트래픽을 전달할 수 있다.
2. 802.1Q VLAN 태그의 구조를 설명할 수 있다.
3. Router-on-a-Stick(서브인터페이스)으로 Inter-VLAN Routing을 구성할 수 있다.
4. Native VLAN의 개념과 주의사항을 설명할 수 있다.

---

## 시나리오

두 층으로 이루어진 사무실 네트워크입니다.
- 1층(SW0)과 2층(SW1) 각각에 영업팀(VLAN 10)과 개발팀(VLAN 20) PC가 있습니다.
- 층간 하나의 링크(Trunk)로 모든 VLAN 트래픽을 전달합니다.
- 라우터 R0을 통해 VLAN 10 ↔ VLAN 20 통신을 허용합니다.

---

## 토폴로지

```
PC0(V10) ─ Fa0/1 ─┐            ┌─ Fa0/1 ─ PC2(V10)
PC1(V20) ─ Fa0/2 ─┤ SW0 ───── SW1 ├─ Fa0/2 ─ PC3(V20)
                   Fa0/24   Fa0/24
                    (Trunk)  (Trunk)
                       │
                    Fa0/1(Trunk)
                       │
                      R0
                   Fa0/1.10 → VLAN 10 GW
                   Fa0/1.20 → VLAN 20 GW
```

| 장비 | VLAN | IP 주소 | 게이트웨이 |
|------|------|---------|----------|
| PC0 | 10 | 192.168.10.10 | 192.168.10.1 |
| PC1 | 20 | 192.168.20.10 | 192.168.20.1 |
| PC2 | 10 | 192.168.10.20 | 192.168.10.1 |
| PC3 | 20 | 192.168.20.20 | 192.168.20.1 |
| R0 Fa0/1.10 | 10 | 192.168.10.1 | — |
| R0 Fa0/1.20 | 20 | 192.168.20.1 | — |

---

## 사전 지식

### 802.1Q VLAN 태그 구조
```
[Destination MAC | Source MAC | 802.1Q Tag | EtherType | Data | FCS]
                               └─────────────────────┘
                               TPID(2B) + TCI(2B)
                               0x8100   PCP(3b) DEI(1b) VLAN ID(12b)
```

### Trunk vs Access Port
| 구분 | Access | Trunk |
|------|--------|-------|
| 사용 VLAN | 1개 | 복수 |
| 태그 | 없음 | 있음 (802.1Q) |
| 연결 장비 | PC, 서버 | 스위치, 라우터 |

### Native VLAN
- Trunk에서 **태그 없이** 전달되는 VLAN
- 기본값: VLAN 1
- 보안: Native VLAN을 사용하지 않는 VLAN 번호로 변경 권장

---

## 실습 절차

### Step 1. 토폴로지 구성
1. 2960 스위치 2대(SW0, SW1), 2911 라우터 1대(R0), PC 4대 배치
2. 케이블 연결:
   - PC0 → SW0 Fa0/1
   - PC1 → SW0 Fa0/2
   - SW0 Fa0/24 → SW1 Fa0/24 (Trunk 링크)
   - SW1 Fa0/1 → PC2
   - SW1 Fa0/2 → PC3
   - SW0 Fa0/23 → R0 Fa0/1 (또는 Gig0/0)
3. PC IP 주소 및 게이트웨이 설정 (위 표 참조)

### Step 2. 스위치 VLAN 및 Access Port 설정
**SW0 CLI:**
```
enable
configure terminal
hostname SW0
!
vlan 10
 name SALES
vlan 20
 name DEV
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
!
end
```

**SW1 CLI:**
```
enable
configure terminal
hostname SW1
!
vlan 10
 name SALES
vlan 20
 name DEV
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
!
end
```

### Step 3. Trunk 포트 설정
**SW0 — SW1 사이 Trunk:**

SW0:
```
configure terminal
interface FastEthernet0/24
 switchport mode trunk
 switchport trunk native vlan 99
end
show interfaces trunk
```

SW1:
```
configure terminal
interface FastEthernet0/24
 switchport mode trunk
 switchport trunk native vlan 99
end
show interfaces trunk
```

**SW0 — R0 사이 Trunk:**

SW0:
```
configure terminal
interface FastEthernet0/23
 switchport mode trunk
end
```

### Step 4. Router-on-a-Stick 설정 (R0)
```
enable
configure terminal
hostname R0
!
interface FastEthernet0/1
 no shutdown
!
! VLAN 10 서브인터페이스
interface FastEthernet0/1.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
!
! VLAN 20 서브인터페이스
interface FastEthernet0/1.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
!
end
```

### Step 5. Trunk 상태 확인
```
SW0# show interfaces trunk
```
예상 출력:
```
Port        Mode         Encapsulation  Status        Native vlan
Fa0/23      on           802.1q         trunking      1
Fa0/24      on           802.1q         trunking      99

Port        Vlans allowed on trunk
Fa0/23      1-4094
Fa0/24      1-4094
```

### Step 6. 통신 테스트

**같은 VLAN, 같은 스위치:**
```
PC0 → PC2  (둘 다 VLAN 10, 다른 스위치)  → 성공
PC1 → PC3  (둘 다 VLAN 20, 다른 스위치)  → 성공
```

**다른 VLAN (라우터 경유):**
```
PC0 → PC1  (VLAN 10 → VLAN 20)           → 성공
PC0 → PC3  (VLAN 10 → VLAN 20)           → 성공
```

### Step 7. Simulation 모드 — VLAN 태그 관찰
1. Simulation 모드, ICMP 필터
2. PC0 → PC3 ping 수행
3. Trunk 링크를 통과하는 프레임의 PDU 클릭
4. Layer 2 헤더에서 **802.1Q VLAN Tag** 필드 확인

---

## 토의 문제
1. Native VLAN이 일치하지 않을 때 발생하는 문제는 무엇인가?
2. Router-on-a-Stick의 단점은 무엇이며, 어떻게 개선할 수 있는가?
3. Trunk 포트에서 특정 VLAN만 허용하려면 어떤 명령을 사용하는가?
