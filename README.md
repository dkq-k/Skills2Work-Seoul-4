# Skills2Work-Seoul-4

## Cloud Computing Fundamentals & Cloud Service Hands-on
---

## 1. 클라우드 컴퓨팅 개요

### 정의 및 배경
* **정의**: 인터넷 네트워크를 통해 컴퓨팅 리소스를 **온디맨드(On-demand)** 방식으로 제공받고, 사용한 만큼 비용을 지불하는 서비스.
* **배경**: 서비스 규모 확장에 따른 데이터 센터 구축의 초기 비용 및 관리 부담을 줄이기 위해 등장.
* **핵심 기술**: 물리 서버를 논리적으로 분할하여 효율을 높이는 **가상화(Virtualization)** 기술을 기반으로 하며, 이를 통해 생성된 가상 컴퓨터를 **VM(Virtual Machine)**이라고 함.

### 서비스 모델 분류 (Cloud Service Models)
1. **IaaS (Infrastructure as a Service)**: 가상 서버, 스토리지 등 기초 인프라 제공 (사용자가 OS 관리).
2. **PaaS (Platform as a Service)**: 개발 및 실행 환경(Runtime)까지 제공하여 코드에만 집중 가능.
3. **SaaS (Software as a Service)**: 완성된 소프트웨어를 웹을 통해 바로 이용 (예: 호텔 서비스 이용).

---

## 2. AWS (Amazon Web Services)

### 인프라 구조
* **리전(Region)**: 서비스가 제공되는 전 세계 물리적 거점.
* **가용 영역(AZ, Availability Zone)**: 리전 내 물리적으로 100km 이상 격리된 데이터 센터 집합으로, 재해 발생 시 서비스 중단을 막는 **고가용성**을 보장.

### 주요 서비스
* **EC2 (Elastic Compute Cloud)**: 가상 서버 인스턴스 (IaaS).
* **S3 (Simple Storage Service)**: 객체 스토리지 서비스 (버킷 단위 관리).
* **Lambda**: 서버 관리 없이 코드만 실행하는 서버리스 서비스.
* **SQS/SNS**: 시스템 간 비동기 메시지 중계 및 알림 서비스.
* **ARN (Amazon Resource Name)**: AWS 내 모든 자원을 고유하게 식별하는 이름 형식.

---

## 3. Microsoft Azure

### 관리 체계 및 특징
* **관리 계층**: 테넌트(Tenant) > 구독(Subscription) > 리소스 그룹(Resource Group) > 리소스 순의 체계적인 계층 구조.
* **VM 시리즈**: 업무 목적에 따라 세분화된 사양 제공 (D: 범용, F: 연산 최적화, N: GPU 최적화 등).
* **강점**: 기업용 솔루션 및 MS 오피스 365 등 기존 에코시스템과의 강력한 연동성.

---

## 4. 보안 및 권한 관리 (IAM)

AWS의 **IAM(Identity and Access Management)**은 "누가 어떤 리소스에 접근할 수 있는가"를 정의하는 핵심 보안 서비스.

* **루트 계정 (Root User)**: 모든 권한을 가진 계정으로, 보안상 실무 사용을 지양하고 권한이 제한된 IAM 사용자 사용을 권장.
* **사용자(User)**: 실제 작업을 수행하는 개별 인원.
* **그룹(Group)**: 동일한 권한을 가진 사용자들을 묶어 관리 효율성 증대.
* **정책(Policy)**: 무엇을 할 수 있는지 정의한 JSON 형식의 문서.
* **역할(Role)**: 특정 서비스(예: EC2)나 외부 사용자에게 부여하는 임시 신분증(통행증).

---

## 5. 실습 환경 (Environment)

실제 클라우드 비용 발생을 방지하고 보안을 유지하기 위해 아래 도구들을 활용하여 로컬 에뮬레이션 환경을 구축.

* **Docker**: 가상화 컨테이너 기술을 활용해 실습 환경의 일관성 유지.
* **LocalStack**: 로컬 환경에서 AWS 환경을 시뮬레이션하여 실제 과금 없이 CLI 실습 가능.
* **AWS CLI**: 터미널 명령어를 통해 클라우드 자원을 제어하는 인터페이스.

---

## 6. 주요 실습 과정 (Hands-on)

### S3(Storage) 실습
* **버킷 생성**: `aws s3 mb s3://my-test-bucket`
* **파일 업로드**: `aws s3 cp local-file.txt s3://my-test-bucket`
* **파일 조회**: `aws s3 ls s3://my-test-bucket`

### SQS(Message Queue) 실습
* **큐 생성**: `aws sqs create-queue --queue-name my-queue`
* **메시지 전송**: `aws sqs send-message --queue-url [URL] --message-body "Hello LocalStack"`
* **메시지 수신**: `aws sqs receive-message --queue-url [URL]`

### 인프라 연동 실습
* **Python(Boto3)** 라이브러리를 활용하여 생성된 S3 버킷의 데이터를 읽어와 웹 화면에 출력하는 간단한 웹 서버 구현 및 리소스 연동 확인.

---

## 7. 실습
* 클라우드는 단순한 서버 임대를 넘어 **확장성, 고가용성, 비용 효율성**을 극대화하는 기술을 배웠음
* **IAM**을 통한 세밀한 권한 관리가 클라우드 보안의 시작과 끝임을 파악했음.
* 로컬 에뮬레이터(**LocalStack**)를 활용해 인프라 구성을 사전에 검증하는 프로세스를 경험함.
