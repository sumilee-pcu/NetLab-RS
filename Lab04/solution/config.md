# Lab 04 — 정답 및 해설

## 예상 MAC 주소 테이블 (전체 통신 후)

```
SW0# show mac address-table
          Mac Address Table
-------------------------------------------
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    00d0.ba12.aaaa    DYNAMIC     Fa0/1   ← PC0
   1    00d0.ba12.bbbb    DYNAMIC     Fa0/2   ← PC1
   1    00d0.ba12.cccc    DYNAMIC     Fa0/3   ← PC2
   1    00d0.ba12.dddd    DYNAMIC     Fa0/4   ← PC3
```

## 기록 양식 예시 답안

| 통신 전후 | Fa0/1 | Fa0/2 | Fa0/3 | Fa0/4 |
|----------|-------|-------|-------|-------|
| 통신 전 | 없음 | 없음 | 없음 | 없음 |
| PC0↔PC3 ping 후 | PC0 MAC | 없음 | 없음 | PC3 MAC |
| 전체 통신 후 | PC0 MAC | PC1 MAC | PC2 MAC | PC3 MAC |

## 토의 문제 해설

1. **알 수 없는 MAC으로 프레임 수신 시:**
   수신 포트를 제외한 모든 포트로 Flooding(플러딩). 동시에 Source MAC은 해당 포트에 학습.

2. **MAC Flooding 공격:**
   공격자가 대량의 위조 Source MAC 프레임을 보내 테이블을 가득 채움. 테이블이 포화 상태가 되면 스위치가 허브처럼 동작(모든 포트 flooding)하여 트래픽 도청이 가능해짐.
   방어책: Port Security (`switchport port-security maximum 1`)

3. **충돌 도메인 비교 (4포트 기준):**
   - 허브: 충돌 도메인 1개 (모든 장비가 하나의 도메인 공유)
   - 스위치: 충돌 도메인 4개 (각 포트가 독립적인 충돌 도메인)
   → 스위치는 포트별로 충돌 도메인을 분리하여 충돌 발생률을 대폭 감소시킴.

## Port Security 설정 (보너스)
```
SW0(config)# interface FastEthernet0/1
SW0(config-if)# switchport mode access
SW0(config-if)# switchport port-security
SW0(config-if)# switchport port-security maximum 1
SW0(config-if)# switchport port-security violation shutdown
```
