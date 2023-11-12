개발일지
## 📢2023-11-07
> api 설계 생각하기 ( 엔드포인트, 응답 생각하기 )

> user의 login api 설계시 social-login 부분을 따로 만들어야 하는가?

관리 측면 및 코드 재사용성 측면에서 하나로 하되, social-provider 컬럼을 추가하여 관리하는 것이 효율적이라 판단하여 login 만 사용하도록 작성.
            
> login, signup 같은 엔드포인트를 작성할 때 'kebab-case'로 작성하는 방법과 'camel-case'방법 중 어떤 방법을 채택할까?

우선 kebab-case를 채택하는 것이 일반적인만큼 이 방법을 채택, 너무 길어지는 경우에만 넣고 짧을 경우 빼도록 규칙정하기.

<br>
<br>

## 📢2023-11-09
> ### 고민사항

 #### DB 관련 작업을 featureList에 추가해야하는가? 추가한다면 비기능적인 부분인가? 추가하여 DB를 FeatureList의 title로 정한다면, 각각의 다른 기능들에서는 DB entity, schema같은 부분들의 설계를 고려해야 하는가?

- DB 관련 작업을 featureList에 추가한다면, 각 기능 별 task에서는 DB를 통해 작업하는 부분을 제외시켜야 할지 고민이 되었다.

    - 결과 : featureList에 있는 DB 부분을 통해 DB 쪽 스토리를 만들고 이 부분에서 공통적으로 진행할 erd, schema 설계등의 작업을 하고, 다른 기능에 대한 스토리에서 각각에 필요한 DB 조회나 업데이트 등의 기능을 task로 적기로 결정

<br>

#### 단일 엔드포인트 처리, 분리된 엔드포인트

-  /api/user/follow-list의 단일 엔드포인트 에서 팔로우 / 언팔로우 처리
-  [post] /api/user/follow 와 [post] /api/user/unfollow와 같이 같은 메서드이지만 url을 다르게 작성하여 분리된 엔드포인트에서의 처리
-  [post]  /api/user/follow-list/{userId}  와 [delete]  /api/user/follow-list/{userId} 와 같이 같은 url이지만 다른 메서드로 엔드포인트 분리.

    - 결과 : 3번 채택

    - 이유 : 단일 엔드포인트 처리로 두 기능을 처리 가능하기에 단순하지만, 같은 메서드이면서 같은 url이라면 어떤 동작을 수행하는지 명확하게 알기 어렵다. RESTful API에 맞게 같은 url을 사용하더라도 HTTP메서드를 다르게 하여 엔드포인트의 동작을 다르게 하여 엔드포인트를 구분하는 기준으로 정하는 것이 좋다고 판단하였음.
<br>

#### 사용자에대한 get, post, put, delete 요청에 대한 엔드포인트 형태

-  put /api/user/{userId}
-  put /api/user

   - 결과: b채택

   - jwt 형식을 사용할 때 payload에 userid를 넣어준다면 엔드포인트에 넣어주지 않고 동작할 수 있다고 판단함

<br>

> ### 비기능적 FeatureList 추가 ( DB, 배포, API 문서화, 보안, 로깅 )

![image](https://github.com/boostcampwm2023/and06-nibobnebob/assets/114638557/33c84d3d-2c22-403f-8552-f827871450db)

<br>

> ### 배포

- https://guide.ncloud-docs.com/docs/devtools-devtools-4-3

- VPC : Virtual Private Cloud [ 클라우드 컴퓨팅 환경에서 사용자가 정의한 가상 네트워크 ]

<br>

> ### Api 문서 작성 시작

- [https://www.notion.so/API-LIST-bda2face2c8741bdaf5a39fdee6a31c7?pvs=4](https://www.notion.so/API-LIST-bda2face2c8741bdaf5a39fdee6a31c7?pvs=21)

<br>

> ### 개발 프로세스

#### 기술 스택

- 프레임워크 : NestJS
    - IOC
    - 의존성 주입
    - https://github.com/nestjs/typescript-starter
- 프로그래밍 언어 : TypeScript
- 테스트 : Jest
    - DB: https://www.npmjs.com/package/pg-mem
    - 외부 API : mocking
- logger : Winston
    - 규칙 정하기
- RESTful API
- DB : MongoDB, **PostgreSQL**, MySQL
    - 설계 툴 : https://dbdiagram.io/home
- Web Server : NginX, Apache

<br>

> ### 네이버 api - Geocode

- https://api.ncloud-docs.com/docs/ai-naver-mapsgeocoding-geocode

- [[https://developers.naver.com/docs/serviceapi/search/local/local.md#지역](https://developers.naver.com/docs/serviceapi/search/local/local.md#%EC%A7%80%EC%97%AD)](https://developers.naver.com/docs/serviceapi/search/local/local.md#%EC%A7%80%EC%97%AD)

- 카카오 음식점 api

- https://developers.kakao.com/docs/latest/ko/local/dev-guide#search-by-category
