> 하나의 액티비티 안에서 프래그먼트간의 이동을 지원해주는 것이 목적인 라이브러리.

<br>

→ **activity 간 이동 대신 소수의 activity + 여러 개의 fragment 로 구현한 이유?**

```txt
💡 팀원들 모두 Navigation Component 를 많이 사용해보지 않아 제대로 경험해보고 싶었고, activity 보다 가벼운 fragment 여러 개를 구현하여 설계하는 
Single Activity Architecture 를 적용해보고 싶어서 구현해보았다. 실제로 사용하면서 런타임 에러가 매우 불친절했고, 화면이 많아질수록 관리해야 할 코드가 
늘어나 구현 과정에서 어려움을 겪기도 했다. 하지만 동시에, 그래프로 화면 전환을 관리하면서 많은 화면을 그림 그리듯이 구성할 수 있었고, 
safe args 나 popUpTo 옵션을 사용할 때는 간단하게 원하는 동작을 구현할 수 있어서 편리했다.
```

<br>

**→ safe args 적용한 이유?**

```txt
💡 action 이 시작된 각 Destination 에 대해 클래스가 생성된다. 원래라면, action 에서 id 로 액션을 정의하기 때문에 잘못된 액션을 전달할 가능성이 있지만, 
객체로 생성해서 전달하면 잘못 전달할 위험이 없기 때문에 사용이 권장된다. 
또한 fragment 간 이동하면서 간단한 데이터를 전달해야 하는 경우, 컴파일 타임에 오류를 감지할 수 있어 type 안전성이 보장되기 때문에 safe args 를 적용하여 
navigation 을 구현했다.
```

<br><br>

**Navigation graph**
---

- destination 은 activity / fragment 에 해당.
    - activity 는 최종 지점이 될 수는 있지만, action 이 출발할 수는 없음.
- `pop` 옵션
    - `popUpTo` : backstack 에서 어디까지 이동할 것인지 결정 → 설정한 destination 이 나올 때까지 backstack 을 pop.
    - `popUpToInclusive` : 위에서 지정한 fragment 를 pop 할지 여부를 boolean 으로 설정.

<br>

**NavHost**
---
- graph 로부터 destination 을 보여주는 빈 컨테이너. frame / container 라고 생각하면 됨.
- 속성
    - `android:name`  구현 클래스의 이름을 포함
    - `android:navGraph`  위에서 만든 graph 와 연결
    - `android:defaultNavHost`  true 일 경우, `NavHostFragment`가 시스템 뒤로 가기 버튼을 가져감. 즉 스택에 쌓여서 뒤로가기 버튼을 눌렀을 때 이전 destination 으로 돌아감.

<br>

**NavController**
---
- NavHost 가 이를 가지고 있음.
- 유저가 앱 내에서 이동할 때 `NavHost` 의 컨텐츠를 조정함. `NavController` 는 `NavHost` 에게 적절한 목적지를 표시해주는 것.

<br>

**BottomNavigation 과 연결**
---
- `menu` 폴더를 생성하여 bottom navigation 파일을 생성.

```kotlin
<item
   android:id="@+id/nav_setting"
   android:icon="@android:drawable/ic_menu_preferences"
   android:title="설정"/>
```

```txt
🔑 `id` 는 반드시 navigation graph 에서 선언한 `fragment id` 와 동일하게 설정해야 연동됨.
```
<br>

**`navigateUp` vs `popBackStack`**
---
- Navigation 기본 원칙
    - Up 버튼으로 앱이 종료되면 안됨
    - app task 안에서 up & back 동일하게 동작해야함.
- 성공적으로 다른 destination 으로 pop back 되었는지 여부를 boolean 으로 반환
- `popBackStack`
    - Back 버튼의 액션을 함
    - 시작 fragment 에서 수동으로 이 메서드를 call 했을 때, 상위 fragment 가 없기 때문에 아무 일도 일어나지 않음. 하지만 값 자체는 false 를 반환하면서 다음 동작 시 에러를 발생시킴
            
    ```kotlin
    findNavController().popBackStack() // false 를 반환하면
    findNavController().getCurrentDestination() // null 을 반환하면서 다음 동작에 영향을 줌
    ```
            
    - 위로 버튼에서는 `navigateUp` 쓰는게 일반적이지만, 시작 fragment 가 아니면 `popBackStack` 쓰는 경우도 있음. 시작 fragment 에서 사용될 확률이 존재한다면, false 인 경우 activity 를 finish 해주는 코드를 추가적으로 작성하기도 함.
- `navigateUp`
    - `popBackStack` 과 동작 자체는 같지만 up 의 액션을 함
    - 위와 같이 시작 fragment 에서 수동으로 이 메서드를 call 했을 때, 아무 일도 일어나지 않음. 하지만 다음 동작을 계속해도 에러를 발생시키지 않음.
