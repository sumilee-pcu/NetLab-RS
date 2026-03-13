# Lab 07 — 정답 및 해설

## SW1을 Root Bridge로 설정
```
SW1(config)# spanning-tree vlan 1 priority 4096
```
또는 매크로 명령 사용:
```
SW1(config)# spanning-tree vlan 1 root primary
! (이 명령은 현재 Root Bridge Priority - 4096을 자동 설정)
```

## 예상 show spanning-tree 출력 (SW1이 Root인 경우)

### SW1 (Root Bridge)
```
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    4097
             Address     0001.C7A1.AAAA
             This bridge is the root
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    4097   (priority 4096 sys-id-ext 1)
             Address     0001.C7A1.AAAA

Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- ----------------
Fa0/1               Desg FWD 19        128.1    P2p
Fa0/23              Desg FWD 19        128.23   P2p
Fa0/24              Desg FWD 19        128.24   P2p
```

### SW0 (Non-Root)
```
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    4097
             Address     0001.C7A1.AAAA
             Cost        19
             Port        23 (FastEthernet0/23)
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec

Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- ----------------
Fa0/1               Desg FWD 19        128.1    P2p
Fa0/23              Root FWD 19        128.23   P2p
Fa0/24              Altn BLK 19        128.24   P2p
```

## 포트 역할 다이어그램 (SW1이 Root)

```
PC0 ─ SW0(Fa0/1:Desg) ─ Fa0/23:Root ──── Fa0/23:Desg ─ SW1(Fa0/1:Desg) ─ PC1
                         Fa0/24:Altn/BLK ── Fa0/24:Desg
```

## 토의 문제 해설

1. **브로드캐스트 스톰 발생 과정:**
   - PC가 ARP 요청(브로드캐스트) 전송
   - SW0이 SW1로 전달, SW1이 다시 SW0으로 전달 (루프)
   - 프레임이 루프를 따라 무한 복제·순환
   - 네트워크 대역폭 100% 점유, 모든 장비 CPU 과부하 → 네트워크 마비

2. **Root Bridge 선출 기준:**
   - 1차: Bridge Priority 값이 낮은 스위치 (기본 32768)
   - 2차 (Priority 동일): MAC 주소 값이 낮은 스위치
   - Bridge ID = Priority(16bit) + MAC Address(48bit)

3. **RSTP(802.1w) 개선점:**
   - 포트 상태: Blocking/Listening/Learning/Forwarding 4단계 → Discarding/Learning/Forwarding 3단계
   - Convergence 시간: STP 30~50초 → RSTP 1~2초 이내
   - Proposal/Agreement 메커니즘으로 즉각적인 포트 상태 전환
   - Edge Port(PortFast): PC 연결 포트는 STP 과정 생략하여 즉시 Forwarding
