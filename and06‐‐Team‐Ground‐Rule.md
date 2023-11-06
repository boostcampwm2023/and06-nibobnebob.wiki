# 팀 그라운드 룰

### 전체 일정

**→ 11/6(월)  ~  12/15(금)** 

### 전체회의

→ **오프라인 전체 미팅: 2주 1회**

11/13(월)  11/22(수)  12/06(수)

→ **온라인 전체 미팅: 1주에 한번 → 오프라인 주차와 겹칠때는, 그주 상황 봐가면서 미팅**

→ **모든 회의에서 한명씩 번갈아 가며 회의록 작성!!**

### 지각관리

- 온라인 / 오프라인 회의 포함

**→ 돈 걷기 (회식비로 Flex)**

- 30분당 5천원 (총무가 지각비 관리)
- **총무 : J155_최근혁**

### 소통규칙

- 의견에 대한 반박은 적극적으로, 하지만 꼭 이유까지 함께
- 의견이 대립될때는, 다수결로 한다

### Commit Convention

- **feat** : 새로운 기능과 관련된 것
- **fix** : 버그(에러) 수정
- **docs** : Readme 수정
- **style** :
    - 안드로이드 → values 폴더 구현/수정 (theme, color 파일)
    - 웹백엔드→ 코드의 변화와 관련없는 포맷이나 세미콜론을 놓친 것 등
- **refactor** : 코드의 구조 개선(모듈화) / 기능의 변경이 없어야함
- **test** : test 코드 추가 및 수정
- **chore**
    - 안드로이드 → build.gradle 수정
    - 웹백엔드 →  package.json / packagelock.json 수정

### Github 협업 규칙

<aside>
💡 **main 브랜치** : 배포 version
**dev 브랜치** : 개발 version
**기능별 branch :**

</aside>

→ **작업 순서**

- 작업 내용을 TODO List로 담은 Issue를 생성
- 작업 내용을 접두사로 branch 생성
    - fix/login
    - feat/signup  등등
    - 전역에 대한 작업이면 refactor/global 이런식
- commit 할때 issue tracking 하기
    - commit message 앞에 #{이슈번호} 붙이기
- 작업 완료시 dev branch 로 pull request

**→ merge 규칙**

- 급건 / 중요도 낮은 건은 선 merge 후 보고
- 핵심 로직은 모든 contributor 가 review 후, 마지막 사람이 merge

**→ Review Time**

<aside>
💡 매일 모든 팀원이 Pull Request 확인
슬랙에 건의사항 있으면 확인

</aside>

- 오전 : 10:30 ~ 12:00
- 밤 : 22:00 ~ 24:00