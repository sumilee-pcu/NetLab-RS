# Lab 03 — 정답 및 해설

## R0 설정
```
hostname R0
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
```

## 예상 출력

### PC0 ARP 테이블 (ping 후)
```
Internet Address    Physical Address    Type
192.168.1.1        0001.4200.abcd      dynamic
192.168.1.20       0060.3ef1.1234      dynamic
```

### SW0 MAC 주소 테이블
```
          Mac Address Table
-------------------------------------------
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    0001.4200.abcd    DYNAMIC     Fa0/24
   1    0060.3ef1.1234    DYNAMIC     Fa0/2
   1    00d0.b4ab.5678    DYNAMIC     Fa0/1
```

### R0 ARP 테이블
```
Protocol  Address          Age  Hardware Addr   Type   Interface
Internet  192.168.1.10     1    00d0.b4ab.5678  ARPA   FastEthernet0/0
Internet  192.168.1.20     0    0060.3ef1.1234  ARPA   FastEthernet0/0
```

## 토의 문제 해설

1. **브로드캐스트로 ARP 요청을 보내는 이유:**
   PC0은 192.168.1.20의 MAC 주소를 모르기 때문에 유니캐스트로 보낼 수 없다. 같은 네트워크의 모든 장비에게 "이 IP 주소를 가진 장비야, 네 MAC 주소를 알려줘"라고 물어봐야 한다.

2. **다른 네트워크와 통신 시 ARP 목적지:**
   다른 네트워크로 가는 패킷은 반드시 기본 게이트웨이(라우터)를 통해야 한다. 따라서 PC0은 목적지 IP(192.168.2.x)가 아닌, **기본 게이트웨이(192.168.1.1)의 MAC 주소**를 ARP로 요청한다.

3. **ARP 스푸핑:**
   공격자가 위조된 ARP Reply를 보내어 피해자의 ARP 테이블에 잘못된 MAC 주소를 등록시키는 공격. 중간자 공격(MITM)에 악용됨.
   방어: Dynamic ARP Inspection(DAI), 정적 ARP 항목 설정, VLAN 분리.
