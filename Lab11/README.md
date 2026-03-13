# Lab 11 — Static Routing

## 학습 목표
1. 정적 경로(Static Route)를 다양한 방법으로 설정할 수 있다.
2. 기본 경로(Default Route)를 설정하고 적용할 수 있다.
3. Floating Static Route로 장애 대비 경로를 구성할 수 있다.
4. 정적 라우팅의 적합한 사용 시나리오를 설명할 수 있다.

---

## 시나리오

본사(HQ)와 두 개의 지사(Branch1, Branch2) 네트워크를 정적 라우팅으로 연결합니다.
- 인터넷 연결은 기본 경로(Default Route) 사용
- 이중 경로를 통한 Floating Static Route 구성

---

## 토폴로지

```
        [Internet]
            │
           ISP(8.8.8.0/30)
            │
           HQ_R
     ┌──────┴──────┐
  Branch1_R    Branch2_R
  (10.1.0.0/24) (10.2.0.0/24)

HQ LAN: 172.16.0.0/24
Branch1: 172.16.0.0/24 경유 → 10.1.0.0/24
Branch2: 172.16.0.0/24 경유 → 10.2.0.0/24
```

### 상세 주소 계획

| 장비 | 인터페이스 | IP 주소 | 마스크 |
|------|----------|---------|--------|
| HQ_R | Fa0/0 (HQ LAN) | 172.16.0.1 | /24 |
| HQ_R | Fa0/1 (→Branch1) | 10.0.12.1 | /30 |
| HQ_R | Fa0/2 (→Branch2) | 10.0.13.1 | /30 |
| HQ_R | Fa1/0 (→ISP) | 8.8.8.2 | /30 |
| Branch1_R | Fa0/0 (LAN) | 10.1.0.1 | /24 |
| Branch1_R | Fa0/1 (→HQ) | 10.0.12.2 | /30 |
| Branch2_R | Fa0/0 (LAN) | 10.2.0.1 | /24 |
| Branch2_R | Fa0/1 (→HQ) | 10.0.13.2 | /30 |
| ISP_R | Fa0/0 (→HQ) | 8.8.8.1 | /30 |
| HQ_PC | NIC | 172.16.0.10 | /24 | GW: 172.16.0.1 |
| Branch1_PC | NIC | 10.1.0.10 | /24 | GW: 10.1.0.1 |
| Branch2_PC | NIC | 10.2.0.10 | /24 | GW: 10.2.0.1 |

---

## 실습 절차

### Step 1. 토폴로지 구성 및 인터페이스 IP 설정

**HQ_R:**
```
hostname HQ_R
interface FastEthernet0/0
 ip address 172.16.0.1 255.255.255.0
 no shutdown
interface FastEthernet0/1
 ip address 10.0.12.1 255.255.255.252
 no shutdown
interface FastEthernet0/2
 ip address 10.0.13.1 255.255.255.252
 no shutdown
interface FastEthernet1/0
 ip address 8.8.8.2 255.255.255.252
 no shutdown
```

**Branch1_R:**
```
hostname Branch1_R
interface FastEthernet0/0
 ip address 10.1.0.1 255.255.255.0
 no shutdown
interface FastEthernet0/1
 ip address 10.0.12.2 255.255.255.252
 no shutdown
```

**Branch2_R:**
```
hostname Branch2_R
interface FastEthernet0/0
 ip address 10.2.0.1 255.255.255.0
 no shutdown
interface FastEthernet0/1
 ip address 10.0.13.2 255.255.255.252
 no shutdown
```

**ISP_R:**
```
hostname ISP_R
interface FastEthernet0/0
 ip address 8.8.8.1 255.255.255.252
 no shutdown
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
```

### Step 2. 정적 경로 설정 (3가지 방법)

**방법 1: Next-Hop IP 사용 (일반적)**
```
HQ_R(config)# ip route 10.1.0.0 255.255.255.0 10.0.12.2
HQ_R(config)# ip route 10.2.0.0 255.255.255.0 10.0.13.2
```

**방법 2: 출구 인터페이스 사용**
```
HQ_R(config)# ip route 10.1.0.0 255.255.255.0 FastEthernet0/1
```

**방법 3: Next-Hop IP + 출구 인터페이스 (권장)**
```
HQ_R(config)# ip route 10.1.0.0 255.255.255.0 FastEthernet0/1 10.0.12.2
```

**Branch1_R 설정:**
```
ip route 172.16.0.0 255.255.255.0 10.0.12.1
ip route 10.2.0.0 255.255.255.0 10.0.12.1
```

**Branch2_R 설정:**
```
ip route 172.16.0.0 255.255.255.0 10.0.13.1
ip route 10.1.0.0 255.255.255.0 10.0.13.1
```

### Step 3. 기본 경로(Default Route) 설정
HQ_R에서 인터넷 방향 기본 경로 설정:
```
HQ_R(config)# ip route 0.0.0.0 0.0.0.0 8.8.8.1
```

Branch 라우터에서도 인터넷을 위한 기본 경로:
```
Branch1_R(config)# ip route 0.0.0.0 0.0.0.0 10.0.12.1
Branch2_R(config)# ip route 0.0.0.0 0.0.0.0 10.0.13.1
```

### Step 4. 라우팅 테이블 확인
```
HQ_R# show ip route
HQ_R# show ip route static
```
→ S* 로 기본 경로, S 로 정적 경로 확인

### Step 5. 통신 테스트
```
HQ_PC> ping 10.1.0.10        ! HQ → Branch1
HQ_PC> ping 10.2.0.10        ! HQ → Branch2
Branch1_PC> ping 10.2.0.10   ! Branch1 → Branch2 (HQ 경유)
HQ_PC> ping 1.1.1.1          ! 인터넷 (기본 경로 사용)
```

### Step 6. Floating Static Route 설정 (이중화)

Branch1과 Branch2 사이에 직접 링크를 추가하고,
HQ 경유 경로가 실패할 경우를 대비한 백업 경로를 설정합니다.

> (이 단계는 추가 인터페이스가 필요한 경우 선택 실습)

```
! Branch1에서 Branch2로 직접 경로 (AD 5, 기본보다 높아서 평소엔 미사용)
Branch1_R(config)# ip route 10.2.0.0 255.255.255.0 [직접링크IP] 5
```

```
Branch1_R# show ip route
! 주경로 다운 시 Floating Route가 라우팅 테이블에 나타남
```

### Step 7. 설정 저장
```
HQ_R# write memory
Branch1_R# write memory
Branch2_R# write memory
```

---

## 토의 문제
1. 기본 경로(`0.0.0.0/0`)가 라우팅 테이블에서 마지막으로 검색되는 이유는?
2. Branch가 10개 이상으로 늘어나면 정적 라우팅 관리의 어떤 문제가 생기는가?
3. `show ip route static` 명령과 `show ip route` 명령의 차이는 무엇인가?
