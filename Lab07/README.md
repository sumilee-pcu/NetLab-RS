# Lab 07 — Spanning Tree Protocol (STP)

## 학습 목표
1. 스위치 루프가 발생시키는 브로드캐스트 스톰 현상을 이해한다.
2. STP의 Root Bridge 선출 과정을 실험으로 확인할 수 있다.
3. 각 스위치 포트의 STP 역할(Root, Designated, Blocked)을 분석할 수 있다.
4. Root Bridge를 의도적으로 지정하기 위해 Priority 값을 변경할 수 있다.

---

## 시나리오

이중화(Redundancy)를 위해 두 스위치를 두 개의 링크로 연결했습니다.
STP 없이는 루프가 발생하므로, STP가 자동으로 하나의 링크를 논리적으로 차단합니다.
Root Bridge 선출 과정과 차단 포트를 확인하고, 직접 Root Bridge를 변경해봅니다.

---

## 토폴로지

```
PC0 ─── Fa0/1 ─ SW0 ─ Fa0/23 ───────── Fa0/23 ─ SW1 ─ Fa0/1 ─── PC1
                 SW0 ─ Fa0/24 ───────── Fa0/24 ─ SW1
                         (이중 링크 — 루프 구조)
```

| 장비 | IP 주소 | 서브넷 마스크 |
|------|---------|-------------|
| PC0 | 192.168.1.10 | 255.255.255.0 |
| PC1 | 192.168.1.20 | 255.255.255.0 |

> Bridge Priority 기본값: 32768 (모든 스위치 동일)
> 동일 Priority 시 MAC 주소가 낮은 스위치가 Root Bridge

---

## 사전 지식

### STP Bridge ID 구성
```
Bridge ID = Bridge Priority (16bit) + MAC Address (48bit)
예: 32768.0001.C7A1.B4D0
```

### STP 포트 역할
| 역할 | 설명 |
|------|------|
| Root Port | Root Bridge 방향으로 가장 경로 비용이 낮은 포트 |
| Designated Port | 세그먼트에서 Root Bridge 방향으로 트래픽을 전달하는 포트 |
| Blocked Port | 루프 방지를 위해 차단된 포트 (BPDU만 수신) |

### STP 포트 상태 변화
```
Blocking → Listening(15s) → Learning(15s) → Forwarding
```

### STP 경로 비용 (IEEE 802.1D)
| 속도 | 비용 |
|------|------|
| 10 Mbps | 100 |
| 100 Mbps | 19 |
| 1 Gbps | 4 |

---

## 실습 절차

### Step 1. 토폴로지 구성 (루프 포함)
1. 2960 스위치 2대(SW0, SW1), PC 2대 배치
2. 케이블 연결:
   - PC0 → SW0 Fa0/1
   - PC1 → SW1 Fa0/1
   - SW0 Fa0/23 → SW1 Fa0/23 **(첫 번째 링크)**
   - SW0 Fa0/24 → SW1 Fa0/24 **(두 번째 링크 — 루프 생성)**
3. PC IP 주소 설정

### Step 2. STP 상태 확인 (설정 없이)
Packet Tracer에서 스위치를 연결하면 STP가 자동으로 동작합니다.

**SW0 CLI:**
```
enable
show spanning-tree
```

**출력에서 확인할 항목:**
- This bridge is the root (Root Bridge 여부)
- Bridge ID Priority / Address
- Root ID Priority / Address
- 각 포트의 Role / Status / Cost

### Step 3. Root Bridge 식별
두 스위치에서 모두 `show spanning-tree`를 실행하여:
```
SW0# show spanning-tree
SW1# show spanning-tree
```
→ "This bridge is the root"가 표시된 스위치가 Root Bridge

Root Bridge MAC 주소 기록: `____:____:____:____:____:____`

### Step 4. Blocked Port 확인
Root Bridge가 아닌 스위치에서:
```
show spanning-tree
```
→ 포트 중 `BLK` 상태인 포트 확인
→ `show spanning-tree detail` 로 세부 내용 확인

### Step 5. STP 포트 역할 다이어그램 작성

아래 표에 각 포트 역할을 기입하세요:

```
PC0 ─ SW0(Fa0/1:____) ─ Fa0/23:____ ──── Fa0/23:____ ─ SW1(Fa0/1:____) ─ PC1
                        Fa0/24:____        Fa0/24:____
```

| 포트 | Role | Status |
|------|------|--------|
| SW0 Fa0/1 | | |
| SW0 Fa0/23 | | |
| SW0 Fa0/24 | | |
| SW1 Fa0/1 | | |
| SW1 Fa0/23 | | |
| SW1 Fa0/24 | | |

### Step 6. Root Bridge 수동 변경
SW1을 Root Bridge로 강제 지정합니다.

**SW1 CLI:**
```
configure terminal
spanning-tree vlan 1 priority 4096
end
show spanning-tree
```
→ SW1이 "This bridge is the root"가 되는지 확인

**SW0 CLI:**
```
show spanning-tree
```
→ SW0에 Root Port가 생성되고 포트 역할이 변경됨을 확인

### Step 7. STP Convergence 시간 관찰
SW1에서 포트 Fa0/23을 shutdown 했다가 no shutdown으로 복구:
```
configure terminal
interface FastEthernet0/23
 shutdown
!
! 잠시 후
!
 no shutdown
end
```
→ Blocked 포트가 Forwarding으로 전환되는 데 걸리는 시간 확인 (약 30~50초)

---

## 토의 문제
1. STP가 없을 때 브로드캐스트 스톰이 발생하는 과정을 설명하시오.
2. Root Bridge는 어떤 기준으로 선출되는가? (동일 Priority인 경우)
3. RSTP(Rapid STP, 802.1w)는 기존 STP와 비교했을 때 어떤 점이 개선되었는가?
