# -github
github만드는 법 알려줘!
# GitHub 사용법

## 1. GitHub란?
GitHub는 소프트웨어 개발 및 버전 관리를 위한 플랫폼으로, 코드의 버전을 관리하고 협업할 수 있는 도구입니다.

## 2. Git과 GitHub 차이점
- **Git**: 분산 버전 관리 시스템 (소스 코드의 변경사항을 기록하고 관리)
- **GitHub**: Git을 기반으로 한 클라우드 호스팅 서비스 (온라인 저장소 관리)

## 3. GitHub 시작하기

### 3.1 GitHub 계정 만들기
1. [GitHub 웹사이트](https://github.com)로 이동
2. 회원가입 후 로그인

### 3.2 새로운 레포지토리 만들기
1. GitHub 대시보드에서 "New repository" 클릭
2. 레포지토리 이름, 설명 입력 후 "Create repository" 클릭

### 3.3 로컬 Git 저장소 설정하기
1. 터미널에서 프로젝트 폴더로 이동
2. `git init` 명령어로 Git 저장소 초기화
3. `git remote add origin <repository URL>` 명령어로 GitHub 원격 저장소 연결

### 3.4 코드 커밋 및 푸시하기
1. `git add .` 명령어로 모든 변경사항 스테이지
2. `git commit -m "메시지"` 명령어로 커밋 생성
3. `git push origin master` 명령어로 GitHub에 푸시

## 4. GitHub 기본 명령어

### 4.1 Git 클론 (GitHub에서 로컬로 복사)
```bash
git clone <repository URL>
