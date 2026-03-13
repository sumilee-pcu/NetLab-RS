# Lab 04 — Switch 동작 원리

## 학습 목표
1. 스위치의 MAC 주소 학습(Learning) 과정을 단계별로 관찰할 수 있다.
2. Flooding, Forwarding, Filtering 동작의 차이를 설명할 수 있다.
3. MAC 주소 테이블(`show mac address-table`)을 분석할 수 있다.
4. 허브(Hub)와 스위치(Switch)의 충돌 도메인 차이를 설명할 수 있다.

---

## 토폴로지

```
PC0 ─── Fa0/1 ┐
PC1 ─── Fa0/2 ┤  SW0  ├ Fa0/4 ─── PC3
PC2 ─── Fa0/3 ┘
```

| 장비 | IP 주소 | 서브넷 마스크 |
|------|---------|-------------|
| PC0 | 192.168.1.10 | 255.255.255.0 |
| PC1 | 192.168.1.20 | 255.255.255.0 |
| PC2 | 192.168.1.30 | 255.255.255.0 |
| PC3 | 192.168.1.40 | 255.255.255.0 |

---

## 사전 지식

### 스위치 3가지 핵심 동작
| 동작 | 조건 | 설명 |
|------|------|------|
| **Learning** | 프레임 수신 시 항상 | Source MAC을 포트와 함께 테이블에 저장 |
| **Flooding** | 목적지 MAC 모를 때 | 수신 포트 제외 모든 포트로 전달 |
| **Forwarding** | 목적지 MAC 알 때 | 해당 포트로만 전달 |
| **Filtering** | 동일 세그먼트일 때 | 불필요한 포트로 전달 차단 |

### MAC 주소 테이블 구조
```
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    00d0.XXXX.XXXX    DYNAMIC     Fa0/1
   1    00e0.XXXX.XXXX    DYNAMIC     Fa0/2
```
- **DYNAMIC**: 자동 학습 (기본 300초 후 삭제)
- **STATIC**: 관리자가 수동 설정

---

## 실습 절차

### Step 1. 토폴로지 구성
1. 2960 스위치(SW0) 1대, PC 4대를 배치합니다.
2. 케이블 연결 (PC → 스위치 Straight-through):
   - PC0 → SW0 Fa0/1
   - PC1 → SW0 Fa0/2
   - PC2 → SW0 Fa0/3
   - PC3 → SW0 Fa0/4
3. 각 PC에 IP 주소를 설정합니다 (게이트웨이 불필요).

### Step 2. 초기 MAC 테이블 확인
**SW0 CLI:**
```
enable
show mac address-table
```
→ 초기 상태에서 테이블이 비어 있음을 확인

### Step 3. MAC 주소 학습 관찰 (Simulation 모드)
1. **Simulation** 모드 전환, **ICMP** 필터만 활성화
2. PC0 Command Prompt:
```
ping 192.168.1.40
```
3. 각 단계에서 스위치 동작 관찰:
   - **1단계:** SW0이 PC0의 ARP Request(Broadcast) 수신 → Flooding
   - **2단계:** PC0의 MAC을 Fa0/1에 학습
   - **3단계:** PC3의 ARP Reply 수신 → Fa0/4에서 PC3 MAC 학습

### Step 4. 학습 후 MAC 테이블 확인
통신 후 Realtime 모드에서:
```
SW0# show mac address-table
```
→ PC0, PC3의 MAC 주소가 각 포트에 등록됨 확인

### Step 5. 전체 통신 후 테이블 확인
PC1, PC2에서도 ping을 수행한 후:
```
ping 192.168.1.10     ← PC1에서 PC0으로
ping 192.168.1.40     ← PC2에서 PC3으로
```
```
SW0# show mac address-table
SW0# show mac address-table count
```

### Step 6. Filtering 동작 확인 (Simulation 모드)
1. Simulation 모드에서 PC0→PC3 ping 재실행
2. 이번에는 MAC 테이블에 PC3 항목이 있으므로:
   - SW0이 Fa0/4로만 전달 (Forwarding)
   - PC1(Fa0/2), PC2(Fa0/3)로는 전달하지 않음 (Filtering)
3. Simulation 이벤트에서 이를 확인

### Step 7. MAC 주소 테이블 초기화
```
SW0# clear mac address-table dynamic
SW0# show mac address-table
```
→ 테이블이 비워지는 것 확인

---

## 기록 양식

| 통신 전후 | Fa0/1 | Fa0/2 | Fa0/3 | Fa0/4 |
|----------|-------|-------|-------|-------|
| 통신 전 | 없음 | 없음 | 없음 | 없음 |
| PC0↔PC3 ping 후 | | | | |
| 전체 통신 후 | | | | |

---

## 토의 문제
1. 스위치가 처음 알 수 없는 목적지 MAC으로 프레임을 받으면 어떻게 동작하는가?
2. MAC 주소 테이블이 가득 찬 경우(MAC Flooding 공격) 스위치는 어떻게 동작하는가?
3. 허브와 스위치를 사용할 때 충돌 도메인(Collision Domain) 수가 각각 어떻게 다른가? (4 포트 기준)
