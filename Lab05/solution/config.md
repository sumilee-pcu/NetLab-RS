# Lab 05 — 정답 설정 예시

## SW0 전체 설정
```
hostname SW0
!
vlan 10
 name SALES
!
vlan 20
 name DEV
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
!
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 20
!
interface FastEthernet0/4
 switchport mode access
 switchport access vlan 20
```

## 예상 show vlan brief 출력
```
VLAN Name                             Status    Ports
---- -------------------------------- --------- ------
1    default                          active    Fa0/5, Fa0/6 ...
10   SALES                            active    Fa0/1, Fa0/2
20   DEV                              active    Fa0/3, Fa0/4
1002 fddi-default                     active
1003 token-ring-default               active
1004 fddinet-default                  active
1005 trnet-default                    active
```

## 기록 양식 정답

| 통신 테스트 | 설정 전 | 설정 후 | 이유 |
|-----------|--------|--------|------|
| PC0 → PC1 | 성공 | 성공 | 같은 VLAN 10 |
| PC2 → PC3 | 성공 | 성공 | 같은 VLAN 20 |
| PC0 → PC2 | 성공 | 실패 | 다른 VLAN — L2 차단 |
| PC1 → PC3 | 성공 | 실패 | 다른 VLAN — L2 차단 |

## 토의 문제 해설

1. **VLAN 없이 그룹 분리:** 물리적으로 별도의 스위치를 사용해야 함. 비용과 관리 복잡성이 증가. VLAN은 하나의 스위치로 논리적 분리를 가능하게 함.

2. **VLAN 간 통신을 위해 필요한 것:** 라우터(또는 L3 스위치). VLAN 간 통신은 L3(IP) 계층의 라우팅이 필요하다. 이를 Inter-VLAN Routing이라 하며, Lab 06에서 다룸.

3. **VLAN ID 범위:**
   - 0, 4095: 예약 (사용 불가)
   - 1: 기본 VLAN (삭제 불가)
   - 2~1001: 일반 VLAN (사용 가능)
   - 1002~1005: 레거시 미디어용 예약
   - 1006~4094: Extended VLAN (VTP Transparent 모드에서만)
