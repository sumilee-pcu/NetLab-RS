# Lab 03 — 네트워크 주소 체계

## 학습 목표
1. MAC 주소와 IP 주소의 구조와 역할 차이를 설명할 수 있다.
2. ARP(Address Resolution Protocol) 동작 과정을 관찰할 수 있다.
3. ARP 테이블을 확인하고 항목의 의미를 해석할 수 있다.
4. 스위치의 MAC 주소 테이블과 ARP 테이블의 차이를 설명할 수 있다.

---

## 토폴로지

```
PC0 (192.168.1.10) ──┐
                      SW0 ──── R0 (Fa0/0: 192.168.1.1)
PC1 (192.168.1.20) ──┘
```

---

## 사전 지식

### MAC 주소 구조 (48비트)
```
OUI (24비트)          Device ID (24비트)
00:1A:2B           :  3C:4D:5E
└─ 제조사 식별 ──────   └─ 장치 고유 번호
```
- 16진수 12자리로 표기 (콜론 또는 하이픈 구분)
- L2(데이터 링크) 계층에서 사용

### IP 주소 구조 (32비트)
```
Network 부분        Host 부분
192.168.1    .      10
└─ 네트워크 식별 ─    └─ 호스트 식별
```

### ARP 동작 과정
```
PC0                              PC1
 │ ARP Request (Broadcast)       │
 │ "192.168.1.20의 MAC은?"       │
 │──────────────────────────────>│ (모든 장비에 전송)
 │                               │
 │       ARP Reply (Unicast)     │
 │ "내 MAC은 AA:BB:CC:DD:EE:FF"  │
 │<──────────────────────────────│
```

---

## 실습 절차

### Step 1. 토폴로지 구성 및 IP 설정
1. SW0, R0, PC0, PC1을 배치하고 연결합니다.
2. PC0: IP `192.168.1.10`, Mask `255.255.255.0`, GW `192.168.1.1`
3. PC1: IP `192.168.1.20`, Mask `255.255.255.0`, GW `192.168.1.1`
4. R0 설정:
```
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
```

### Step 2. MAC 주소 확인
**PC0 → Desktop → Command Prompt:**
```
ipconfig /all
```
→ Physical Address (MAC 주소) 기록: `____:____:____:____:____:____`

**SW0 → CLI:**
```
show interfaces FastEthernet0/1
```
→ Hardware is ... address is `__________________________`

### Step 3. ARP 테이블 확인 (통신 전)
**PC0 Command Prompt:**
```
arp -a
```
→ 처음에는 비어 있거나 항목이 없음을 확인

### Step 4. ARP 동작 관찰 (Simulation 모드)
1. **Simulation** 모드로 전환
2. **Edit Filters** → **ARP** 만 체크
3. PC0 Command Prompt에서:
```
ping 192.168.1.20
```
4. 첫 번째 단계 (ARP Request) 확인:
   - 봉투 클릭 → **PDU Details** → Layer 2 헤더 확인
   - Destination MAC: `FFFF.FFFF.FFFF` (브로드캐스트)
5. ARP Reply 패킷 확인:
   - Source MAC: PC1의 MAC 주소
   - Destination MAC: PC0의 MAC 주소 (유니캐스트)

### Step 5. ARP 테이블 확인 (통신 후)
**PC0 Command Prompt (Realtime 모드로 전환 후):**
```
arp -a
```
예상 출력:
```
  Internet Address      Physical Address      Type
  192.168.1.1           00d0.xxxx.xxxx        dynamic
  192.168.1.20          00e0.xxxx.xxxx        dynamic
```

**SW0 CLI:**
```
show mac address-table
```
→ 어떤 포트에 어떤 MAC 주소가 있는지 확인

### Step 6. ARP 캐시 비교
라우터와 PC의 ARP 테이블을 비교합니다.

**R0 CLI:**
```
show arp
```

---

## 기록 양식

| 장비 | MAC 주소 | IP 주소 |
|------|---------|---------|
| PC0 | | 192.168.1.10 |
| PC1 | | 192.168.1.20 |
| R0 Fa0/0 | | 192.168.1.1 |

| ARP 테이블 항목 (PC0 관찰) | 결과 |
|--------------------------|------|
| 192.168.1.20에 대한 MAC | |
| 192.168.1.1에 대한 MAC | |

---

## 토의 문제
1. PC0이 처음 PC1과 통신할 때 ARP 요청을 왜 브로드캐스트로 보내는가?
2. PC0이 다른 네트워크(예: 192.168.2.x)에 있는 장비와 통신할 때, ARP 요청의 목적지는 무엇인가?
3. ARP 스푸핑(ARP Spoofing) 공격이란 무엇이며, 어떻게 방어할 수 있는가?
