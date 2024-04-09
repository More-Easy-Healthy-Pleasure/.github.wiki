# 🌱 농림축산식품부 공공데이터 활용 창업경진대회

제 9회 농림축산식품부 공공데이터 활용 창업경진대회 위키입니다.        
해당 위키에서는 Git Merge 전략, 변수 명명 규칙 등 그라운드 룰을 확인하실 수 있습니다.       

## 📗 Ground Rule

### ❗ Git 

#### 1. Merge 전략

- `Squash and Merge` 전략 사용
    - Merge시 [Source Branch명] Action : Short Description 형태로 작성해야 함.
        
        예) [Feature/Setting] ADD : JPA 라이브러리 설치

#### 2. branch 관리

- 3단계의 Branch 구조
    - Feature
        - 풀스택으로 개발하기 때문에 기능별 브런치를 따로 둬서 개발
    - Develop
        - 배포 전, 피처 브런치에서 개발한 내역들을 한 곳에 모아두는 브런치
        - 버그 발견으로 인한 Hot Fix 작업은 이 곳에서 진행
    - Main (Deploy)
        - 배포 시 사용하는 브런치

---

### ❗명명규칙

### 명명 규칙

- `camel case(카멜 규칙)`
    - 메서드, 변수, 훅은 모든 문자의 첫 자는 소문자로 표기하고 나머지는 대문자를 연결하는 Camel Case를 사용

- `pascal case(파스칼 규칙)`
    - 컴포넌트가 들어있는 폴더명, 파일명, 컴포넌트명, 스타일 컴포넌트, 클래스의 경우 Pascal Case를 사용



