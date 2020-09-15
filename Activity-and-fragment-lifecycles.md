## 알 수 있는 것들..

> activity 와 fragment 의 lifecycle 을 배울 수 있다.  
> 복잡한 lifecycle 상황을 어떻게 다룰지  
> app 의 lifecycle 을 이해하기위해 log 를 남기는 법  
> Android Jetpack 의 lifecycle library 학습 ➡️ lifecycle event 를 잘 다루는 법

- [Lifecycles and logging](https://codelabs.developers.google.com/codelabs/kotlin-android-training-lifecycles-logging/)
- [ Complex lifecycle situations](https://codelabs.developers.google.com/codelabs/kotlin-android-training-complex-lifecycle/)

```
[Activity lifecycle]
activity 가 lifeTime (생존시간?) 동안 될수있는 상태의 집합
lifecycle 은 activity 가 최초로 생성되었을때 부터 system 이 소멸시키고 해당 activity 의 리소스를 회수할때까지를 의미한다.

[Fragment lifecycle]
activity 와 유사하다.

💯  activity 가 lifecycle 의 상태변화에 적절하게 행동하지 않으면..
1. 버그 발생
2. 유저의 앱사용 혼란
3. 안드로이드 시스템의 리소스를 많이 잡아먹음
```

## 선수지식

__onCreate() 매소드가 하는일__
```
1. 엑티비티가 시작할때 호출된다.  
2. 대부분의 초기화가 진행
    2-1. activity 의 ui 를 inflate 하기위해 setContetView(int) 호출
    2-2. 프로그램에 따라서 ui 의 widget 과 상호작용하기위해 findViewById(int) 호출
    2-3. 표시되는 데이터에대한 검색을 하기위해 manageQuery(android.net.Uri, 
         java.lang.String[], java.lang.String, java.lang.String[], java.lang.String) 호출
```

> 예시앱을 정보를 logging 하며 Logcat 의 출력시킨다.  
> lifecycle 콜백 매소드들을 override 하고 activity 의 상태 변화를 기록에 남겨본다.  
> activity 가 '시작, 정지, 다시시작' 할때 log 를 남긴다.  
> Timber 라이브러리 사용해보기  
> fragment 상태에 따라서 log 남겨보기  

## LifeCycle ?

__Activity LifeCycle 과 해당하는 콜백__
![Activity lifecycle and callback](https://user-images.githubusercontent.com/33623130/93046575-11f43b00-f695-11ea-8885-d48fbeceaf48.png)

__Fragment LifeCycle 과 해당하는 콜백__
![Fragment lifecycle and callback](https://user-images.githubusercontent.com/33623130/93046626-3ea85280-f695-11ea-8395-f5e0a34e491d.png)

> 언제 콜백함수들이 호출되는지, 각 콜백함수가 무엇을 하는지  

## Activity : onCreate()
```
엑티비티의 초기화  
엑티비티가 초기화된 이후에 한번만 호출된다.
onCreate() 실행되면 엑티비티가 생성되었다고 판단된다.  
```
- onCreate() 는 override 함수이기 때문에 super.onCreate() 를 호출해주어야한다.
-❓ super : 상위타입의 구현을 호출할떄 사용. 예를 들어 superclass 함수와 property 의 기능을 사용하고 싶을때 super keyword 를 사용하면된다.  

__Log class__

> Logcat 에 message 넣어줌  
1. Log.i() : information
2. Log.e() : error
3. Log.w() : warings 

## Activity : onStart()
```
onCreate() 메소드 호출이후에 호출된다.  
onStart() 시작한이후 activity 가 화면에 보인다.  
```
- onCreate() 는 activity 를 초기화하기위해서 한번만 호출된다면 onStart() 는 activity lifeCycle 안에서 여러번 호출될 수 있다.
- onStart() 는 onStop() 과 대응된다.

1️⃣  유저가 앱을 시작해서 다시 기기의 홈화면으로 이동한다면 엑티비티는 정지되고 화면에 출력되지 않는다.  
2️⃣  홈화면에서 다시 앱으로 이동하면 onStart() 는 다시 호출되지만 onCreate() 는 호출되지 않는다.

## Timber

> Timber : logging library  
```
android 의 기본 Log 클래스보다 여러 기능이 많다.
1. 클래스이름에 맞게 log 태그를 생성해준다.
2. 실제 출시 앱에서 log 가 보이지 않도록 해준다.
3. crash-reporting 라이브러리와 통합하도록해줌
```

1️⃣  __gradle 에 설정추가__
```
implementation 'com.jakewharton.timber:timber:4.7.1'

```
2️⃣  __Application class 생성, Timber 초기화__

```
[ Application class ]
앱 전반에 걸쳐 전역 애플리케이션 상태를 포함하는 클래스
운영체제가 앱과 상호작용하기위해서 사용하는 main object

➡️ Application 객체는 따로 생성할 필요없이 항상 생성된다.
```
- Timber 는 다른것들이 설정되기전에 사용해야하기 때문에 Application 의 하위클래스로 생성하여 필요한 기능을 구현하면된다.
- Application 은 전역이기 떄문에 에러가 발생할 확률이 높다. 진짜 필요한게 아니면 Application class 에 기능을 넣지말것

2-1. Application 클래스를 super 클래스로 하는 클래스 생성
2-2. onCreate 메소드 오버라이드
2-3. Timber library 초기화
```
override fun onCreate() {
    super.onCreate()

    Timber.plant(Timber.DebugTree())
}
// app에 Timber 라이브러리 초기화하여 엑티비티에서 사용할 수 있도록 설정
```
2-4. AndroidManifest.xml 에서 Application 을 상속받은 클래스 이름 <Application> 태그안에 추가
`<application
   android:name=".class_Name"`

3️⃣  Timber log 구문 추가
> log 클래스 기능을 사용하는 대신 Timber 의 기능을 사용하면 된다.  



## Activity : onResume

```
activity 에 초점을 맞춘다.
유저가 엑티비티와 상호작용할 수 있도록 엑티비티를 준비시킨다.
```

## Activity : onDestroy
```
activity 가 완전하게 종료되었음을 의미  
garbage-collected 가 될 수 있다.  
  ❓ Garbage collection : 더이상 사용하지 않는 object 를 비운다.
onDestroy() 가 호출되면 OS 는 해당 리소스들을 없앨 수 있다고 판단하여 메모리에서 비운다.
```

__코드가 엑티비티의 finish() 메소드를 호출하거나 유저가 앱을 강제종료할 경우 엑티비티는 완전하게 종료되어야한다__

> finish() : 엑티비티가 끝나거나 닫고싶을 경우 호출한다.
- [finish()](https://developer.android.com/reference/android/app/Activity.html#finish()) 

__Android System 이 앱이 너무 오랫동안 스크린에 띄워지지 않을 경우 배터리 보존을 위해 종료시킬 수도 있다.__


- onDestroy() 가 호출된다음에 다시 해당 엑티비티에 들어가게될 경우 onCreate() 부터 시작한다.

💯 __onCreate(), onDestroy() 메소드는 각 activity 인스턴스가 살아있을 동안 한번씩만 호출된다__

## Activity 를 벗어났다가 다시 들어갈때

> 앱을 벗어나서 다른 앱을 실행시키거나 할때 앱이 백그라운드에서도 돌아간다면 많은 자원을 낭비할것이다.  

- onStart() onStop() 메소드는 엑티비티를 벗어나거나 다시 들어갈때 호출된다.
- background 환경으로 들어갈때 앱을 정지시켜주거나 foreground 로 돌아갈때 다시 시작해주기위해서 이런 메소드들을 오버라이드해야한다. 

## activity 가리기

[foreground]
- 앱이 시작하면 onCreate() 메소드를 호출하고 onStart() 메소드를 호출하여 화면을 띄워준다.
- onResume() 메소드를 호출하면 app 은 유저가 사용할 수 있게된다.(get focus)
[background]
- onPause() 호출이후에 유저가 해당 부분을 사용할 수 없게된다(lose focus)
- onStop() 호출이후 화면에서 확인할 수 없다.

![visible and focuse](https://user-images.githubusercontent.com/33623130/93058535-7cfc3c80-f6aa-11ea-9918-17deae7ff3ed.png)

[ 위쪽 activity ]
> onPause()함수만 호출되었고 아직 onStop() 메소드를 호출하지 않았기 때문에  
> visible 하고 focus 만 잃은 상태이다.  
- focus 를 잃었기 때문에 user 는 activity 를 사용할 수 없다.

💯  앱이 백그라운드에서도 계속 실행되게 하고싶은 경우 
Why is this difference important? Consider the physics app. You might want the simulation to stop when the app is in the background and keep running when the app is partially obscured. In this case you would stop the simulation in onStop(). If you wanted the simulation to stop when the activity is partially obscured, you would put the code to stop the simulation in onPause().

Whatever code runs in onPause() blocks other things from displaying, so keep the code in onPause() lightweight. For example, if a phone call comes in, the code in onPause() may delay the incoming-call notification

??








