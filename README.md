# NetLab-RS — 라우팅·스위칭 실습 교재

> **대응 교재:** 『라우팅·스위칭 네트워크 실무』(Sumi Lee, 부크크)
> **실습 도구:** Cisco Packet Tracer 8.x 이상
> **대상:** 네트워크 인프라 입문자, 폴리텍 정보통신 과정 수강생

---

## 구성

| 장 | 실습 폴더 | 핵심 주제 |
|----|-----------|-----------|
| 1장 | [Lab01](./Lab01/) | 네트워크와 데이터 통신 — 기본 구성 및 연결 확인 |
| 2장 | [Lab02](./Lab02/) | OSI 모델과 TCP/IP — 패킷 캡처 및 계층 분석 |
| 3장 | [Lab03](./Lab03/) | 네트워크 주소 체계 — MAC 주소·IP 주소·ARP 확인 |
| 4장 | [Lab04](./Lab04/) | Switch 동작 원리 — MAC 주소 테이블 학습 관찰 |
| 5장 | [Lab05](./Lab05/) | VLAN 네트워크 분리 — VLAN 생성 및 Access Port 설정 |
| 6장 | [Lab06](./Lab06/) | Trunk와 VLAN 통신 — Trunk 링크 및 Router-on-a-Stick |
| 7장 | [Lab07](./Lab07/) | Spanning Tree Protocol — Root Bridge 선출 및 루프 방지 |
| 8장 | [Lab08](./Lab08/) | IP Address 구조 — 클래스 및 서브넷 마스크 이해 |
| 9장 | [Lab09](./Lab09/) | Subnetting과 네트워크 설계 — VLSM 설계 실습 |
| 10장 | [Lab10](./Lab10/) | Routing 개념 — 라우팅 테이블 분석 |
| 11장 | [Lab11](./Lab11/) | Static Routing — 정적 경로 및 기본 경로 설정 |
| 12장 | [Lab12](./Lab12/) | OSPF 동적 라우팅 — OSPF 구성 및 이웃 관계 확인 |
| 13장 | [Lab13](./Lab13/) | 네트워크 운영과 고가용성 — DHCP·HSRP 구성 |

---

## 실습 환경 준비

### Cisco Packet Tracer 설치
1. [Cisco Networking Academy](https://www.netacad.com) 회원 가입 (무료)
2. **Resources → Download Packet Tracer** 에서 최신 버전 설치

### 폴더 구조
```
Lab0x/
├── README.md        # 실습 지시서 (목표·토폴로지·절차·검증)
└── solution/
    └── config.md    # 완성 설정 예시
```

### 실습 진행 방법
1. 각 Lab 폴더의 `README.md`를 먼저 읽고 목표를 파악합니다.
2. Packet Tracer에서 토폴로지 다이어그램에 따라 장비를 배치·연결합니다.
3. 실습 절차에 따라 명령을 입력합니다.
4. 검증 명령으로 결과를 확인합니다.
5. 막힐 경우 `solution/config.md`를 참고합니다.

---

## 참고 명령어 빠른 색인

| 명령어 | 용도 |
|--------|------|
| `show ip interface brief` | 인터페이스 IP 및 상태 요약 |
| `show mac address-table` | MAC 주소 테이블 확인 |
| `show vlan brief` | VLAN 목록 확인 |
| `show interfaces trunk` | Trunk 포트 확인 |
| `show spanning-tree` | STP 상태 확인 |
| `show ip route` | 라우팅 테이블 확인 |
| `show ip ospf neighbor` | OSPF 이웃 확인 |
| `show standby brief` | HSRP 상태 확인 |
| `ping` / `traceroute` | 연결성 검증 |

---

*문의: sumilee@pcu.ac.kr*
