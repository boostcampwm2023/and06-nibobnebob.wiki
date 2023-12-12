<br>

### 어플 특성상 위치 권한과 GPS ON 여부에 따라 홈화면에서의 flow 가 달라진다. 
---

<br>

> 홈 - 지도

- 홈 지도 화면에서는 위치 권한이 있어야 유저의 위치 트래킹 기능이 정상적으로 제공될 수 있기 때문에, setting 창으로 이동시켜 허용된 상태가 아닌 권한을 요청하도록 구현했다.

<br>

![Group 2608573 (1)](https://github.com/boostcampwm2023/and06-nibobnebob/assets/82799840/3b7eca32-8b82-4ba0-9f4f-bb1f1cd1d69b)

<br>

> 홈 - 검색

- 홈 지도 화면에서 접근 가능한 음식점 검색 화면에서는, 유저가 현 위치를 제공하지 않아도 검색 기능을 사용할 수 있도록 권한 허용과 관련한 Toast message 만을 제공하도록 구현했다.

<br>

![Group 2608574](https://github.com/boostcampwm2023/and06-nibobnebob/assets/82799840/1b23a848-d6c8-4af4-8e97-47d278dce3c7)

<br><br>


## 📕 권한 처리 방법 정리

### 개요

권한은 시간권한 / 런타임 권한 / 특별권한 등 다양한 유형으로 분류됨

우리가 코드상으로 다루게 될 권한들은 런타임 권한에 속함

- 앱에서 제한된 데이터에 추가로 엑세스 할때
- 시스템과 다른앱에 더 큰 영향을 미치는 작업 실행할때

### 권한 원칙

- 권한이 이전에 부여되었다고 가정하지 말것
    - 사용자에게 권한요청을 안해도 사용할수 있는 경우가 대다수임(갤러리접근, 카메라 접근 등)
    - 하지만 권한요청 플로우는 꼭 설정해 놓을 것
- 최소 개수의 권한만 요청할것
    - 딱 필요한 권한만 요청할것
- 최대한 앱의 사용 사례 흐름에서, 늦게 권한을 요청할 것
    - 미리 권한요청을 받지 말고, 권한이 필요한 행동을 할때 권한요청을 받을것
- 권한 필요 작업 실행할 때마다, 권한이 부여되었는지 확인해야함

### 권한 선언

- manifest 파일에 uses-permission 을 통해 선언한다
- 하드웨어를 선택사항으로 선언
    - CAMERA 와 같은 일부 권한은, 해당 관련 하드웨어를 보유하고 있는 기기에서만 엑세스 하도록 허용
    - uses-feature 에서 camera required 를 false 로 놓으면, 카메라가 없는 기기도 앱 다운 가능
    - uses-feature 에서 camera required 를 true로 놓거나 선언하지 않으면, 카메라 없는 기기는 앱다운 못하게 막힘

```xml
	<manifest ...>
            <application>
                ...
            </application>
            <uses-feature android:name="android.hardware.camera"android:required="false" />
        <manifest>
```

- API 레벨 별 권한 선언
    - uses-permission-sdk-23 과 같은 방식으로, 특정 API 레벨 이상을 실행하는 기기에만 권한을 선언할 수 있다
    

### 권한 요청 로직 플로우

- manifest 에 권한 선언
- 특정 작업시 필요한 권한을, 작업 진행 직전에 호출되도록 설계
- 사용자가 이미 런타임 권한을 부여했는지 확인
    - `ContextCompat.checkSelfPermission()`
    - 권한 필요 작업 실행할 때마다, 권한 있는지 확인
- 앱에서, 권한 요청에 대한 근거 표시 (UI 요소)
- 런타임 권한 요청
    - `ActivityCompat.requestPermissions`
- 런타임 권한 부여 선택 여부, 사용자 응답 확인 `onRequestPermissionResult`