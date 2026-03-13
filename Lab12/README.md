# Lab 12 — OSPF 동적 라우팅

## 학습 목표
1. OSPF를 설정하고 이웃(Neighbor) 관계가 형성되는 것을 확인할 수 있다.
2. OSPF 라우팅 테이블에서 경로 정보를 분석할 수 있다.
3. OSPF Cost 값의 계산 방법을 이해한다.
4. OSPF Area와 단일 영역(Single Area) 구성을 설명할 수 있다.

---

## 시나리오

3개의 지사 네트워크를 OSPF Area 0으로 동적 라우팅 연결합니다.
라우터가 자동으로 네트워크 경로를 학습하므로, 정적 경로 없이도 전체 통신이 가능해집니다.

---

## 토폴로지

```
PC0(192.168.1.x) ─── R0 ─── R1 ─── R2 ─── PC2(192.168.3.x)
                              │
                             PC1(192.168.2.x)
```

```
R0 Fa0/0 ─ 192.168.1.0/24  (LAN)
R0 Fa0/1 ─ 10.0.12.0/30    (→R1)

R1 Fa0/0 ─ 10.0.12.0/30    (→R0)
R1 Fa0/1 ─ 10.0.23.0/30    (→R2)
R1 Fa0/2 ─ 192.168.2.0/24  (LAN)

R2 Fa0/0 ─ 10.0.23.0/30    (→R1)
R2 Fa0/1 ─ 192.168.3.0/24  (LAN)
```

| 장비 | 인터페이스 | IP 주소 | 마스크 |
|------|----------|---------|--------|
| PC0 | NIC | 192.168.1.10 | /24 | GW: 192.168.1.1 |
| R0 | Fa0/0 | 192.168.1.1 | /24 |
| R0 | Fa0/1 | 10.0.12.1 | /30 |
| R1 | Fa0/0 | 10.0.12.2 | /30 |
| R1 | Fa0/1 | 10.0.23.1 | /30 |
| R1 | Fa0/2 | 192.168.2.1 | /24 |
| PC1 | NIC | 192.168.2.10 | /24 | GW: 192.168.2.1 |
| R2 | Fa0/0 | 10.0.23.2 | /30 |
| R2 | Fa0/1 | 192.168.3.1 | /24 |
| PC2 | NIC | 192.168.3.10 | /24 | GW: 192.168.3.1 |

---

## 사전 지식

### OSPF 기본 개념
- **Link State** 알고리즘: 네트워크 전체 토폴로지를 수집 후 SPF 알고리즘으로 최단 경로 계산
- **Area**: OSPF 네트워크를 계층적으로 분리. Area 0(백본)이 필수
- **Process ID**: 라우터 내부 식별용 (라우터 간 일치 불필요)
- **Cost**: 100Mbps / 링크속도. Fast Ethernet = 100/100 = 1

### OSPF 이웃 관계 형성 조건
1. 같은 서브넷에 연결
2. 같은 Area ID
3. 같은 Hello/Dead 타이머
4. 같은 인증 정보 (설정 시)

### OSPF 명령어 문법
```
router ospf [process-id]
 network [network-address] [wildcard-mask] area [area-id]
```
> Wildcard mask = 서브넷 마스크의 반전
> 예: /24 → 255.255.255.0 → wildcard: 0.0.0.255

---

## 실습 절차

### Step 1. 토폴로지 구성 및 인터페이스 IP 설정
Lab10과 동일한 토폴로지를 구성합니다 (정적 경로 없이).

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
 ip address 10.0.23.1 255.255.255.252
 no shutdown
interface FastEthernet0/2
 ip address 192.168.2.1 255.255.255.0
 no shutdown
```

**R2:**
```
hostname R2
interface FastEthernet0/0
 ip address 10.0.23.2 255.255.255.252
 no shutdown
interface FastEthernet0/1
 ip address 192.168.3.1 255.255.255.0
 no shutdown
```

### Step 2. OSPF 설정 전 라우팅 테이블 확인
```
R0# show ip route
! Connected 네트워크만 존재 확인
```

### Step 3. OSPF 설정
**R0:**
```
configure terminal
router ospf 1
 network 192.168.1.0 0.0.0.255 area 0
 network 10.0.12.0 0.0.0.3 area 0
end
```

**R1:**
```
configure terminal
router ospf 1
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0
 network 192.168.2.0 0.0.0.255 area 0
end
```

**R2:**
```
configure terminal
router ospf 1
 network 10.0.23.0 0.0.0.3 area 0
 network 192.168.3.0 0.0.0.255 area 0
end
```

### Step 4. OSPF 이웃 관계 확인
```
R0# show ip ospf neighbor
```
예상 출력:
```
Neighbor ID     Pri   State           Dead Time   Address         Interface
10.0.23.1       1     FULL/DR         00:00:36    10.0.12.2       FastEthernet0/1
```

### Step 5. OSPF 라우팅 테이블 확인
```
R0# show ip route ospf
```
또는:
```
R0# show ip route
```
→ O (OSPF)로 학습된 경로 확인, [110/X]에서 110은 OSPF AD

### Step 6. OSPF 상태 상세 확인
```
R1# show ip ospf
R1# show ip ospf interface FastEthernet0/0
R1# show ip ospf database
```

확인 항목:
- Router ID
- Area 정보
- Hello/Dead 인터벌
- Cost 값

### Step 7. 통신 테스트
```
PC0> ping 192.168.2.10     ! R0→R1 경유
PC0> ping 192.168.3.10     ! R0→R1→R2 경유
PC1> ping 192.168.3.10     ! R1→R2 경유
```

### Step 8. OSPF 동적 수렴(Convergence) 테스트
1. R0에서 Fa0/1 포트 shutdown:
```
R0(config)# interface FastEthernet0/1
R0(config-if)# shutdown
```
2. OSPF가 자동으로 경로를 재계산하는지 확인
3. 포트 복구 후 라우팅 테이블 재확인

---

## 기록 양식

### OSPF 이웃 테이블 기록
| 라우터 | Neighbor ID | State | Interface |
|--------|------------|-------|----------|
| R0 | | | |
| R1 | | | |
| R2 | | | |

### OSPF 라우팅 테이블 분석 (R0)
| 목적지 | 코드 | AD | Cost | Next-Hop |
|--------|------|----|----|---------|
| 192.168.1.0/24 | C | 0 | | — |
| 192.168.2.0/24 | O | 110 | | |
| 192.168.3.0/24 | O | 110 | | |

---

## 토의 문제
1. OSPF에서 Router ID는 어떻게 결정되는가? (우선순위 순서)
2. OSPF Cost가 Fast Ethernet은 1, Gigabit Ethernet은 얼마인가? 계산 공식과 함께 설명하시오.
3. OSPF와 정적 라우팅을 비교하여 각각의 장단점을 서술하시오.
