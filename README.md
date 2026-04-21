# Red Hat Developers

> Red Hat 개발자용 라이선스 등록 방법을 설명한다.

---

## Red Hat 개발자용 라이선스 등록 방법

### Step 1. Red Hat Developers 계정 생성

- [Red Hat Developers](https://developers.redhat.com/) 웹사이트에 접속 후 Register Account
- 계정 생성 후 이메일 인증

### Step 2. Subscription 활성화

- [Download Red Hat Enterprise Linux (RHEL)](https://developers.redhat.com/products/rhel/download) 웹사이트에 접속
- Activate your subscription 클릭
- 로그인 후 RHEL Server ISO 다운로드
  - VMWARE Workstation Pro 에서 아직 10 이상 버전을 선택하는 옵션이 없어 9.7 버전으로 다운로드

### Step 3. VMWare Workstation Pro 설치

- 브로드컴 공식 웹사이트 접속 후 Register 진행
- 등록한 계정으로 로그인 후 좌측 Software 탭 클릭
- VMWare Cloud Foundation → My Downloads 이동
- Free Software Downloads available HERE 클릭
- VMWare Workstation Pro 다운로드 및 설치

### Step 4. RHEL Server ISO 파일을 이용하여 가상 머신 생성

- VMWare Workstation Pro 실행 후 Create a New Virtual Machine 클릭
- Installer disc image file (iso) 선택 후 RHEL Server ISO 파일 선택
- 가상 머신 이름 및 저장 위치 설정

### Step 5. OS 설치

- 가상 머신 실행 후 Install Red Hat Enterprise Linux 9.7 선택
- 언어 및 키보드 설정
- Root 사용자 계정 설정 및 시스템 저장소 설정 후 설치 진행
- 설치 완료 후 Reboot Now 클릭하여 시스템 재부팅