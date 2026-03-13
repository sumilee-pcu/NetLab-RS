# Lab 05 — VLAN 네트워크 분리

## 학습 목표
1. VLAN을 생성하고 이름을 할당할 수 있다.
2. Access Port에 VLAN을 할당할 수 있다.
3. 동일 VLAN 간 통신과 다른 VLAN 간 통신 차이를 실험으로 확인할 수 있다.
4. VLAN이 브로드캐스트 도메인을 분리하는 원리를 설명할 수 있다.

---

## 시나리오

한 회사의 사무실 네트워크를 구성합니다.
- **영업팀** (VLAN 10): 같은 네트워크로 파일 공유
- **개발팀** (VLAN 20): 영업팀과 완전히 분리된 네트워크

보안상 두 팀은 스위치 레벨에서 완전히 격리되어야 합니다.

---

## 토폴로지

```
          ┌──────────────────────────────┐
          │            SW0               │
          │ Fa0/1  Fa0/2  Fa0/3  Fa0/4  │
          └──┬──────┬──────┬──────┬─────┘
             │      │      │      │
            PC0    PC1    PC2    PC3
         (VLAN10)(VLAN10)(VLAN20)(VLAN20)
         영업팀  영업팀  개발팀  개발팀
```

| 장비 | VLAN | IP 주소 | 서브넷 마스크 |
|------|------|---------|-------------|
| PC0 | 10 (영업) | 192.168.10.10 | 255.255.255.0 |
| PC1 | 10 (영업) | 192.168.10.20 | 255.255.255.0 |
| PC2 | 20 (개발) | 192.168.20.10 | 255.255.255.0 |
| PC3 | 20 (개발) | 192.168.20.20 | 255.255.255.0 |

---

## 실습 절차

### Step 1. 장비 배치 및 연결
1. 2960 스위치(SW0) 1대, PC 4대 배치
2. 케이블 연결:
   - PC0 → SW0 Fa0/1
   - PC1 → SW0 Fa0/2
   - PC2 → SW0 Fa0/3
   - PC3 → SW0 Fa0/4
3. PC IP 주소 설정 (게이트웨이 설정 불필요)

### Step 2. VLAN 설정 전 통신 테스트
설정 전에 모든 PC가 통신 가능한지 확인합니다.

PC0 → PC2 ping (다른 팀, 지금은 통신됨):
```
ping 192.168.20.10
```
→ 지금은 성공하지만 VLAN 설정 후에는 차단됩니다.

### Step 3. VLAN 생성
**SW0 CLI:**
```
enable
configure terminal

! VLAN 생성
vlan 10
 name SALES
!
vlan 20
 name DEV
!
end

! VLAN 확인
show vlan brief
```

예상 출력:
```
VLAN Name                             Status    Ports
---- -------------------------------- --------- ------
1    default                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/4 ...
10   SALES                            active
20   DEV                              active
```

### Step 4. Access Port 할당
```
configure terminal

! 영업팀 포트 (VLAN 10)
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
!
! 개발팀 포트 (VLAN 20)
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 20
!
interface FastEthernet0/4
 switchport mode access
 switchport access vlan 20
!
end
```

### Step 5. VLAN 할당 확인
```
SW0# show vlan brief
```
예상 출력:
```
VLAN Name                             Status    Ports
---- -------------------------------- --------- ------
1    default                          active    ...
10   SALES                            active    Fa0/1, Fa0/2
20   DEV                              active    Fa0/3, Fa0/4
```

### Step 6. VLAN 내부 통신 테스트
**PC0 → PC1 (같은 VLAN 10 — 성공해야 함):**
```
ping 192.168.10.20
```
→ 성공 확인

**PC2 → PC3 (같은 VLAN 20 — 성공해야 함):**
```
ping 192.168.20.20
```
→ 성공 확인

### Step 7. VLAN 간 통신 차단 확인
**PC0 → PC2 (다른 VLAN — 차단되어야 함):**
```
ping 192.168.20.10
```
→ 실패 확인 (Request timeout)

**PC0 → PC3 (다른 VLAN — 차단되어야 함):**
```
ping 192.168.20.20
```
→ 실패 확인

### Step 8. 브로드캐스트 도메인 분리 확인 (Simulation)
1. Simulation 모드에서 ARP 필터 활성화
2. PC0에서 PC2로 ping 시도
3. ARP 브로드캐스트가 VLAN 10 내부(Fa0/1, Fa0/2)에만 전달되고,
   VLAN 20(Fa0/3, Fa0/4)으로는 전달되지 않음을 확인

---

## 기록 양식

| 통신 테스트 | 설정 전 | 설정 후 | 이유 |
|-----------|--------|--------|------|
| PC0 → PC1 | 성공/실패 | 성공/실패 | |
| PC2 → PC3 | 성공/실패 | 성공/실패 | |
| PC0 → PC2 | 성공/실패 | 성공/실패 | |
| PC1 → PC3 | 성공/실패 | 성공/실패 | |

---

## 토의 문제
1. VLAN을 사용하지 않고 같은 스위치에 연결된 두 그룹을 분리하려면 어떻게 해야 하는가?
2. VLAN 10의 PC0이 VLAN 20의 PC2와 통신하려면 무엇이 필요한가?
3. VLAN ID는 어떤 범위를 사용할 수 있으며, 예약된 VLAN은 무엇인가?
