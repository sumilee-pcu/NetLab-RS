# Lab 01 — 네트워크와 데이터 통신

## 학습 목표
1. Packet Tracer에서 기본 네트워크 토폴로지를 구성할 수 있다.
2. PC·스위치·라우터의 역할 차이를 설명할 수 있다.
3. `ping` 명령으로 종단 간 연결성을 검증할 수 있다.
4. 패킷 흐름을 Simulation 모드로 관찰할 수 있다.

---

## 토폴로지

```
PC0 ─────┐
          SW0 ──── R0 ──── R1 ──── SW1 ─────┐
PC1 ─────┘                                  PC2
```

| 장비 | 인터페이스 | IP 주소 | 서브넷 마스크 |
|------|-----------|---------|--------------|
| PC0 | NIC | 192.168.1.10 | 255.255.255.0 |
| PC1 | NIC | 192.168.1.20 | 255.255.255.0 |
| R0 | Fa0/0 (→SW0) | 192.168.1.1 | 255.255.255.0 |
| R0 | Fa0/1 (→R1) | 10.0.0.1 | 255.255.255.252 |
| R1 | Fa0/0 (→R0) | 10.0.0.2 | 255.255.255.252 |
| R1 | Fa0/1 (→SW1) | 192.168.2.1 | 255.255.255.0 |
| PC2 | NIC | 192.168.2.10 | 255.255.255.0 |

> 기본 게이트웨이: PC0·PC1 → `192.168.1.1` / PC2 → `192.168.2.1`

---

## 사전 지식

- **Host(PC):** 데이터를 생성·소비하는 최종 장치
- **Switch:** 같은 네트워크 내에서 MAC 주소 기반으로 프레임 전달
- **Router:** 서로 다른 네트워크를 IP 주소 기반으로 연결
- **패킷:** 헤더(제어 정보) + 페이로드(실제 데이터) 구조

---

## 실습 절차

### Step 1. 장비 배치 및 케이블 연결
1. Packet Tracer를 열고 **Network Devices** 에서 다음 장비를 작업 공간에 배치합니다.
   - 2960 스위치 × 2 (SW0, SW1)
   - 2911 라우터 × 2 (R0, R1)
   - PC × 3 (PC0, PC1, PC2)
2. 케이블 연결 (모두 **Straight-through** 사용, Router↔Router 는 **Cross-over** 또는 자동 감지):
   - PC0 → SW0 Fa0/1
   - PC1 → SW0 Fa0/2
   - SW0 Fa0/24 → R0 Fa0/0
   - R0 Fa0/1 → R1 Fa0/0
   - R1 Fa0/1 → SW1 Fa0/24
   - SW1 Fa0/1 → PC2

### Step 2. PC IP 주소 설정
각 PC를 클릭 → **Desktop** 탭 → **IP Configuration**

| PC | IP Address | Subnet Mask | Default Gateway |
|----|-----------|-------------|-----------------|
| PC0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC1 | 192.168.1.20 | 255.255.255.0 | 192.168.1.1 |
| PC2 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |

### Step 3. 라우터 기본 설정
**R0** 클릭 → CLI 탭:
```
enable
configure terminal
hostname R0
!
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
interface FastEthernet0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
!
ip route 192.168.2.0 255.255.255.0 10.0.0.2
end
```

**R1** CLI:
```
enable
configure terminal
hostname R1
!
interface FastEthernet0/0
 ip address 10.0.0.2 255.255.255.252
 no shutdown
!
interface FastEthernet0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
!
ip route 192.168.1.0 255.255.255.0 10.0.0.1
end
```

### Step 4. 연결성 검증
PC0의 **Command Prompt**에서 실행:
```
ping 192.168.1.20     # 같은 네트워크 내 PC1
ping 192.168.1.1      # 기본 게이트웨이(R0)
ping 192.168.2.10     # 다른 네트워크 PC2 (라우터 경유)
```

### Step 5. Simulation 모드로 패킷 흐름 관찰
1. 우측 하단 **Simulation** 탭 클릭
2. PC0에서 PC2로 `ping` 전송 후 **Auto Capture** 실행
3. 각 단계에서 장비 위 봉투 아이콘 클릭 → PDU 정보 확인

---

## 검증 명령 (라우터)

```
show ip interface brief          ! 인터페이스 상태 확인
show ip route                    ! 라우팅 테이블 확인
```

---

## 토의 문제
1. 스위치가 없고 PC들이 라우터에 직접 연결되었다면 동작 방식은 어떻게 달라지는가?
2. PC0에서 PC2로 ping 시 거치는 장비를 순서대로 나열하시오.
3. 라우터에 정적 경로를 추가하지 않으면 PC0→PC2 통신은 어떻게 되는가?
