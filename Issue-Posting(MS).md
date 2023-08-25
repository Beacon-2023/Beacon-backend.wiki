# 민상(minsang-alt)

# 고민 1: 회원가입 아이디 유저 아이디 두개의 칼럼을 만들어야 되나요?

회원가입 할때 아이디 비밀번호 입력받을텐데 DB에 아이디랑 비밀번호 칼럼만 있으면 될텐데 id라는 칼럼도 만들어야 하나요?

pk로 그냥 아이디 쓰면 안되나요?

DB id로 UUID나 GenerateValue 같은거 안하고요

이런식으로 짜는게 정석인가요?

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4349ca76-e62f-483d-ac30-4c8fba5b3fe8/Untitled.png)

### 고민1에 대한 해답

Pk 는 비즈니스랑 관련이 없어야 장기적으로 유리합니다

근데 유저가 입력하는 유저아이디는 비즈니스랑 관련있는 값이에요 로그인 방식이 바뀐다거나 유저아이디를 이메일로 바꾸고 싶다거나할 때 pk 를 마이그레이션하는 것보다 일반 컬럼일 때가 훨씬 유연합니당

userid는 유니크키 걸어두심 됩니다

# 고민2 : UUID를 PK로 막 써도 되나요?

UUID는 128bit고 그냥 Integer쓰면 32bit잖아요 그러면 메모리 잡아먹는거 생각했을때 여기저기 Data Type을 UUID로 남발하면 안되겠죠?

### 고민2에 대한 해답

메모리 신경 써야할 정도로 하드한 환경이면 UUID 는 확실히 큰 타입이긴 합니다

근데 대부분은 그 크기보다는 UUID 가 아무런 의미를 갖지 못하는게 아까워서 다른걸 써요

Pk 는 생성될 때 정렬된 상태로 인덱스가 생성되는데 숫자타입이라면 생성 순서를 직관적으로 알 수 있지용

UUID 는 그저 문지열이라 정렬에 의미가 없는게 첫번째이고

어떤 직관적인 형태를 담기 불가능해서이 소통이 어려워요

예를 들면 snowflake 같은 경우는 아이디만 봐도 데이터센터와 생성 타임스탬프 같은걸 담을 수 있으ㅕㄴ서도 더 작은 공간을 씁니다

물론 uuid 보다는 생성이 어렵지만용

UUID 는 개별 서버가 독립적으로 생성 가능해서 분산환경에서도 별다른 고민 없이 쓸 수 있는게 장점이지만

그럴거면 **ULID** 라는 대안이 있습니다

요약하자면 UUID 는 사용이 쉽고 고민거리가 적지만 pk 로 쓰기엔 여러모로 좀 아쉽다…

그리고 uuid 정렬하지 않고 innodb 기반 엔진에서 pk를 사용하게 되면 실제 디스크 영역에 만들어지는 클러스터 인덱스에 영향을 좀 많이 미치는 걸로 알아요 (auto increment에 비해 키를 두는 영역을 더 많이 차지하니까  자연스래 레인지 스캔 등에서도 i/o 발생 비용이 더 커진다거나 순차 정렬을 지키려 하다보니 insert할 때마다 재정렬이 발생한다거나)
postgres는 덜그런 것 같던데 어떤 구조로 저장하는지 찾아본적이 없어서 몰겠네요

관련해서 percona에 관련 벤치마크 글이 좀 있었던 것 같은데 링크 모아뒀던걸 어디에 뒀는지 모르겠군여

https://vladmihalcea.com/uuid-database-primary-key/

https://www.percona.com/blog/uuids-are-popular-but-bad-for-performance-lets-discuss/

https://www.percona.com/blog/store-uuid-optimized-way/

# 고민3 : Entity에 setter을 지양하라하던데 그럼 어떻게 값을 집어넣죠?

### 고민3에 대한 해답

[[https://velog.io/@backfox/setter-쓰지-말라고만-하고-가버리면-어떡해요](https://velog.io/@backfox/setter-%EC%93%B0%EC%A7%80-%EB%A7%90%EB%9D%BC%EA%B3%A0%EB%A7%8C-%ED%95%98%EA%B3%A0-%EA%B0%80%EB%B2%84%EB%A6%AC%EB%A9%B4-%EC%96%B4%EB%96%A1%ED%95%B4%EC%9A%94)](https://velog.io/@backfox/setter-%EC%93%B0%EC%A7%80-%EB%A7%90%EB%9D%BC%EA%B3%A0%EB%A7%8C-%ED%95%98%EA%B3%A0-%EA%B0%80%EB%B2%84%EB%A6%AC%EB%A9%B4-%EC%96%B4%EB%96%A1%ED%95%B4%EC%9A%94)

# 고민4: 관습적인 추상화 장점과 단점

일반적으로 많은 사람들이 관습적으로 Service를 만들고 그거를 상속받아서 ~~ServiceImpl 이렇게 구현을 하는데 이런 관습적인 추상화를 하면 장점과 단점이 뭘까요?

### 고민4에 대한 해답

[[관습적인 추상화의 장점과 단점](https://www.notion.so/998a80ed95e141dba075b950337d5bb2?pvs=21)](https://www.notion.so/998a80ed95e141dba075b950337d5bb2?pvs=21)

# 고민5: Service단에서 Entity를 반환해도 되는것일까?

그 MVC패턴에서 Service 로직의 반환값이 entity여도 상관없죠? 다시 dto로 변환해서 반환해야하는 번거러움을 해야하는건가 궁금해서요

### 고민5에 대한 해답

https://tecoble.techcourse.co.kr/post/2021-04-25-dto-layer-scope/

https://hudi.blog/data-transfer-object/

사실 엔티티 자체를 트랜잭션 범위가 아닌 외부에서 다루면 그로부터 생기는 사이드 이펙트가 어디까지 번질지 몰라서 반환은 주의해야한다.

결론: 현 프로젝트에서는 id만 반환하기로 한다. 왜냐하면 통합테스트를 할때 id로 잘저장되있는지 비교하기 위해서이고 나중에 클라이언트단에 id만 전달해주면 되기 때문에 dto든 entity든 상관없이 id만 전달하기로 한다.

또한

 Service단에서 Dto -> Entity , Entity -> Dto로 변환할때 추후 코드에 대한 변경이 있을때 해당 .java파일만 수정해서 고치면되서 유지보수 하기가 되게 편하다

# 고민6: 해당 서버에서 추가적으로 스프링 스케줄링으로 몇 초마다 스크래핑한다면 성능면에서 안좋아질거같은데 다른 방법이 있을까?

재난 문자 스크래핑을 해야하는데 이 기능을 내 스프링부트 서버에 사용을 하면 스프링부트는 자바 플렛폼으로 처리량이 낮은데 그래도 될까요? 

### 고민6에 대한 해답

@Scheduled가 주기적으로 약 10초마다 실행해야할 메소드가 있는데 해당 어노테이션이 그걸 가능하게 한다. 그리고 각종 설정이 가능하며 기본설정은 스레드풀 1개이다.

스케줄링할 메서드 하나밖에 없어서 딱히 성능문제는 안생길거같긴하네요 게다가 10초에 한번씩 실행하는거라서 문제없을꺼 같다. 하지만 통합 테스트를 진행해봐야 알게 될 부분인것 같다.

# 고민7: **[[Spring Boot Security - Postman gives 401 Unauthorized](https://stackoverflow.com/questions/54758872/spring-boot-security-postman-gives-401-unauthorized)](https://stackoverflow.com/questions/54758872/spring-boot-security-postman-gives-401-unauthorized)**

처음에 api테스트 하려는데 security의 인증이 필요한거 때문에 골치가 아팠다. 

그래서 이런식으로 적고 테스트를 진행했다.

```java
@Bean
    protected SecurityFilterChain config(HttpSecurity http) throws Exception {
        http
                .csrf((csrf) -> csrf.disable())
                .authorizeHttpRequests(request -> request
                        .dispatcherTypeMatchers(DispatcherType.FORWARD).permitAll()
                        .anyRequest().permitAll()
                );

        return http.build();
    }
```

### 고민 7에 대한 해답

Redis session Clustering 할때 상당히 도움되는 코드 :

**비침투적인 테스트코드 작성 및 확장성을 고려하여 로그인 사용자 아이디 정보를 LoginService를 통해 가져오도록 하는 코드** 

https://github.com/f-lab-edu/daangn-market-used-trading/commit/803edc322b01439cfba30f907e52c473ffaf86e6

# 고민8: SpringBoot와 앱개발자와 협업을 하고 있는데 보안 인증관련 부분은 어떻게 해결을 해야 하나요?

**앱개발자와 협업을 할때 가장 고민되는 부분이 아이디와 비밀번호 회원을 서버인 DB에서 관리할건데 spring 프레임워크를 사용하여 REST API를 개발할때 Spring security session을 사용하면 코틀린으로 만든 앱에서도 인증 인가가 되는거야?**

### 고민 8에 대한 해답

GPT4에게 물어본 결과:

**네, 맞습니다. Spring 프레임워크를 사용하여 REST API를 개발할 때 Spring Security와 Spring Security Session을 사용하면, 코틀린으로 만든 앱에서도 인증과 인가를 처리할 수 있습니다.** 
**Spring Security는 인증(Authentication)과 인가(Authorization) 및 기타 보안 관련 기능을 제공하며, RESTful 애플리케이션에도 적용할 수 있습니다. Spring Security Session은 상태 유지를 위한 세션 관리를 담당합니다.** 
**코틀린이나 다른 개발 언어로 작성된 앱이 서버와 통신할 때 REST API를 사용하여 인증 요청을 보내면, Spring Security를 통해 사용자의 인증 정보를 검증하고 해당 사용자에 대한 역할과 권한을 부여할 수 있습니다.** 
**인증과 인가가 성공적으로 이루어진 후에는 코틀린으로 만든 앱이 해당 세션을 유지하며 필요한 API 엔드포인트에 접근할 수 있습니다. 이렇게 함으로써 서버와 코틀린으로 구현된 앱 간의 보안 및 인증/인가 처리를 안전하게 수행할 수 있습니다.**

**아 그러면 세션 쿠키도 앱에 존재하는거야?**

**네, 맞습니다. 세션 쿠키는 앱이 서버와 통신할 때 인증 정보를 유지하기 위해 사용됩니다. 앱에서 서버에 인증 요청을 보낼 때 서버는 세션 쿠키를 생성하고 이를 클라이언트 측에 전송합니다. 앱은 이 쿠키를 저장하고, 이후 서버와 통신할 때마다 쿠키를 포함켜 인증 정보를 전달합니다.** 
**이렇게 쿠키를 사용하면 클라이언트 측이 서버에 요청을 보낼 때마다 사용자 인증 정보를 재전송할 필요가 없으며,버는 해당 쿠키가 지키고 있는 고유한 세션 ID를 통해 사용자의 인증 상태와 권한을 관리할 수 있습니다.** 
**쿠키 웹에서만 사용되지 않고 앱에서도 사용됩니다. 코틀린으로 작성된 모바일 앱에서도 HTTP 쿠키를 사용하여 서버와의 인증 정보를 간편하게 유지할 수 있습니다. 한 가지 명심해야 할 점은 쿠키에 민감한 정보를 저장하지 않아야 하며, SSL/TLS(HTTPS) 등의 기술을 사용하여 쿠키를 포함한 통신을 안전하게 진행해야 합니다.**

# 고민9: 회원엔티티에 Serializable 구현해도 될까요?

왜 했나면 제가 Spring session jdbc 를 이용하는데요.
로그인 성공한 객체 엔티티를 세션에 저장할때 데이터베이스에 저장하니깐 직렬화를 무조건 시켜야되더라고요 다른 방식이 있을지 궁금합니다

저랑 비슷한 질문에 대해 김영한님이 답을 하셨는데 실무에서 하이버네이트 구현체에서는 직렬화를 잘 사용하지 않으므로 실무에서는 그냥 구현안하고 사용한다해서 그럼 해당 고민을 다른분들은 어떻게 하고있는지 궁금했어요

### 고민 9에 대한 해답

https://techblog.woowahan.com/2551/

대충 공부해보니 json형태로 저장하기도 하는데 세션같은 경우는 오래 저장할 부분은 아니라서 (어차피 만료시간이 짧기떄문에) 직렬화가 나쁜 선택은 아닌거같네요 예외처리만 잘한다면

오래 저장할거라면 문제가 되겠지만 말씀하신대로 짧다면 괜찮을거같기도 하네요. 모모님 말하신대로 저장용 객체를 분리하는게 어떨까요? 회원 엔티티에 있는 모든 걸 사용하지 않을테니..

아 생각해보니 session에 저장할 객체는 좀 다르게 커스텀 해도 되겠군요 다들 감사합니다

시리얼라이저블 클래스의 위치, 필드명, 필드 등등이 바뀌면... 끔찍

분리해놓으면 혹시나 회원 엔티티가 변경되었을 때도 영향이 전파되지 않아서 좋을거같아요. entity -> 세션 객체 변환 부분만 손보면

맞아요 그 변경사항 떄문에라도 무조건 나눠서 관리해야겠네요

# 고민10: interceptor를 굳이 써야 할까?

다른 프로젝트를 보면 컨트롤러의 어떤 api를 요청할때 인증 처리를 진행해야 합니다 그런데 이 해당 로직은 api마다 똑같은 로직을 진행하면 상당히 불편해서 따로 클래스를 빼서 그 클래스를 쓰면될거같은데 또 다른 방법이 있다고 합니다.
**HandlerInterceptor 인데 이렇게 해야하는 이유가 궁금합니다.**

### 고민 10에 대한 해답

일단 interceptor가 뭔지 알아야 한다.

interceter에 대해 간단히 공부하고 정리해본다.

[[interceptor란](https://www.notion.so/interceptor-00dfbe546f014c909c95f4107616fb87?pvs=21)](https://www.notion.so/interceptor-00dfbe546f014c909c95f4107616fb87?pvs=21)

핸들러를 지정했지만 동작하지 않는다. 빈등록을 하면 되는줄 알았는데 아니였다

https://hudi.blog/spring-handler-interceptor/

보니 webconfig를 통해 만든 interceptor를 등록하는 과정도 필요하다 

# 고민11: 대피소에 대한 csv파일을 구해야하는데 아무것도 없습니다. 민방위말고 다른 재난 csv파일이 필요합니다

### 고민11에 대한 해답

[https://www.safekorea.go.kr/idsiSFK/neo/main/main.htm](https://www.safekorea.go.kr/idsiSFK/neo/main/main.html)l 

이 사이트에 

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/182b73a5-bf55-4870-9b0a-4135ae8a13c3/Untitled.png)

여러개가 존재한다. 

그중 필요한건 **이재민임시주거시설, 지진옥외대피소**

안타깝게도 전체를 가져오는건 불가능해보인다

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/10829b7e-9538-4bb8-ad84-38a6f708f581/Untitled.png)

최소 시도선택과 시군구 선택 후 검색을 눌러야지 가져오는 걸로 보인다.(api요청할때 그렇게 하도록 한듯)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ee0dcebb-9f19-4ddc-9c6a-ea7b46c9e8fc/Untitled.png)

요청헤더를 보면

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/82019ff3-c7ee-403c-81df-d4effe60bd7a/Untitled.png)

다음 url을 get요청하면 문제 없이 가져오는 것을 postman으로 확인을 하였다. (다행히 요청헤더에 추가적인 설정은 필요없어 보인다)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/cf1f5b1e-27c8-4434-b2e3-6dd670bac262/Untitled.png)

그렇다면 이 api를 하나하나 얻기위해 시도선택후 시군구 선택 하고 api를 갖고오고 그 api를 요청해서 내가 수기로 직접 csv를 작성해야 하나 생각을 해봄

아무리봐도 불가능할거같아 크롤링이 웹사이트내에 웹사이트를 들어가 긁어올 수 있다는 개념을 본 기억이 있어 gpt4(뤼튼이용)한테 url을 전달하면 크롤링 역할을 수행할 수 있겠냐고 물어봤지만 불가능하다는 대답이 날라옴

일단 내가 생각한 첫번째 대안

### 크롤링

어차피 크롤링 코드를 짤 필요가 없는게 데이터만 싹다 긁어오는게 목적이라 계속 운용할 필요가 없기 때문에 이미 크롤링 봇으로 나와 있는걸 찾아봄

그중 scrapestorm 이라는게 무료로 가능하다 해서 해봤다

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2e147fa6-76bb-4e25-8219-aad0229deca1/Untitled.png)

그런데 잘 안된다. 지역구분 시도선택이 안눌러짐)

억지로 이거 이용해서 겨우겨우 하는 것보다 내가 수기로 작성하는게 더 빠를지도 모르겠다는 트레이드 오프를 고려함

일단 api를 가져오는게 목적이고 그 api를 통해 데이터를 불러오는게 필요하다 

gpt한테 물어봤다

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/60636241-9de3-42d0-91d2-6720af735a7e/Untitled.png)

돌아오는 답변은

```java
import requests
import json

urls = {
    "강남구": "https://www.safekorea.go.kr/idsiSFK/neo/ext/json/acmdfcltyList/acmdfcltyList_11680.json",
    "강동구": "https://www.safekorea.go.kr/idsiSFK/neo/ext/json/acmdfcltyList/acmdfcltyList_11740.json",
    "강북구": "https://www.safekorea.go.kr/idsiSFK/neo/ext/json/acmdfcltyList/acmdfcltyList_11305.json",
    "강서구": "https://www.safekorea.go.kr/idsiSFK/neo/ext/json/acmdfcltyList/acmdfcltyList_11500.json",
}

shelters = {}

for district, url in urls.items():
    response = requests.get(url)
    
    if response.status_code == 200:
        data = json.loads(response.text)
        shelters[district] = data
    else:
        print(f"{district} 데이터를 가져오는 데 실패했습니다.")
        shelters[district] = []

print(shelters)
```

파이썬 코드를 알려줬고 실행해보니 가져오는 듯 하여 csv파일로 변환을 하는 코드로 작성해달라 함

```java
import requests
import json
import csv

urls = {
    "강남구": "https://www.safekorea.go.kr/idsiSFK/neo/ext/json/acmdfcltyList/acmdfcltyList_11680.json",
    "강동구": "https://www.safekorea.go.kr/idsiSFK/neo/ext/json/acmdfcltyList/acmdfcltyList_11740.json",
    "강북구": "https://www.safekorea.go.kr/idsiSFK/neo/ext/json/acmdfcltyList/acmdfcltyList_11305.json",
    "강서구": "https://www.safekorea.go.kr/idsiSFK/neo/ext/json/acmdfcltyList/acmdfcltyList_11500.json",
}

shelters = {}  # Save each districts' JSON data
csv_data = []  # Save data to be written to CSV

# Fetch the data
for district, url in urls.items():
    response = requests.get(url)
    
    if response.status_code == 200:
        data = json.loads(response.text)
        shelters[district] = data
        csv_data.extend(data)
    else:
        print(f"{district} 데이터를 가져오는 데 실패했습니다.")
        shelters[district] = []

# Write to CSV
with open("shelters.csv", "w", newline="", encoding="utf-8") as csvfile:
    fieldnames = csv_data[0].keys()  # Assumes all JSON objects have same keys
    writer = csv.DictWriter(csvfile, fieldnames=fieldnames)
    
    writer.writeheader()
    for row in csv_data:
        writer.writerow(row)

print("CSV 파일 저장 완료!")
```

다행히 잘 작성해줬고 실행해보니 필요한 부분을 가져온다

이제 이 파이썬 코드를 잘 활용하면 될거 같은데 url을 보니 

**`https://www.safekorea.go.kr/idsiSFK/neo/ext/json/acmdfcltyList/acmdfcltyList_`**

은 똑같고 뒤에 숫자만 다른걸 보았다

웬지 지역코드 느낌이 나서 인터넷에 쳐보니

**`11680` 지역코드 검색**

https://jamdol.tistory.com/91

해당 사이트에서 나온 코드와 똑같고 시군구 코드였다는 걸 알게되었다 

이제 

gpt한테 학습을 시키면 알아서 코드를 작성해주지 않을까 하고 이런식으로 알려줘봤다

**"[https://www.safekorea.go.kr/idsiSFK/neo/ext/json/acmdfcltyList/acmdfcltyList_{시군구](https://www.safekorea.go.kr/idsiSFK/neo/ext/json/acmdfcltyList/acmdfcltyList_%7B%EC%8B%9C%EA%B5%B0%EA%B5%AC) 코드}.json"**

하지만 역시나 이해를 잘못해 다시 물어보기 시작했다 해당 링크는 내가 학습시켰던 방식이다

https://wrtn.ai/share/0JZhwdlRFv

결과적으로 파이썬에 코드를 돌려보니

정상적으로 csv 파일을 완성할 수 있게 되었다

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/bedb9379-da70-4c96-a878-04a81dcf746c/Untitled.png)

다음은 지진옥외대피소도 해야했는데 또 이런식으로 학습하려니 골치가 아팠다

url 패턴을 보니

https://www.safekorea.go.kr/idsiSFK/neo/ext/json/outhouseList/outhouseList_11680.json

이런식이고 

**`acmdfcltyList` 에서** `outhouseList` 으로 바뀜을 알수가 있었다

그래서 메모장에서 모두 단어바꾸기로 `outhouseList` 로 대체하고 파이썬 코드를 돌려보니 csv파일을 쉽게 얻을 수 있었다

다행히 url패턴이 규칙대로 만들어져서 나도 편하게 쓸 수 있었다. 

# 고민12: fcm 토큰 테이블을 따로 만들어도 될까요?
회원이랑 비회원 토큰 정보를 저장해야하는데 erd로는 이런식이 될거 같습니다

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d7ecb01f-57f6-4f2b-87af-05c076e74826/Untitled.png)

identifier은 비회원 회원 식별하기 위함입니다

### 고민 12에 대한 해답

메세지큐로 디커플링해서 서버에서는 produce만해요

따로 워커 둬서 메세지만 계속 컨슘합니다 재시도 정책이라던가 고려할게 많아서 서버에 두는거 적절하지 않은 거 같아서 분리했습니다

메세지 큐가 뭔지 몰랐는데 더 안정성있고 효율적인거 같다 하지만 나는 이미 팀원끼리 정해놓았고 바꾸기에는 또 고민을 해야하기에 며칠안에 다시 갈아치우는건 불가능 하다

https://wans1027.tistory.com/18

# 고민13 : dto를 어떻게 작성해야 하나?

@RequestBody를 통해 dto를 받는데 해당 dto에는 생성자나 getter나 setter를 어떻게 작성해야할지 감이 잘 안잡힌다 

### 고민13에 대한 해답

@RequestBody부터 확실하게 알아야 dto를 작성할 수 있을거 같다

https://jwdeveloper.tistory.com/306

어렵다.. 나중에 다시 작성해야겠다.

https://kim-jong-hyun.tistory.com/60

# 고민14 : toEntity를 dto 내부에 적을까 mapper를 따로 만들어 쓸까?

### 고민 14에 대한 해답

MapStruct 를 쓰면 된다!
[[https://medium.com/naver-cloud-platform/기술-컨텐츠-문자-알림-발송-서비스-sens의-mapstruct-적용기-8fd2bc2bc33b](https://medium.com/naver-cloud-platform/%EA%B8%B0%EC%88%A0-%EC%BB%A8%ED%85%90%EC%B8%A0-%EB%AC%B8%EC%9E%90-%EC%95%8C%EB%A6%BC-%EB%B0%9C%EC%86%A1-%EC%84%9C%EB%B9%84%EC%8A%A4-sens%EC%9D%98-mapstruct-%EC%A0%81%EC%9A%A9%EA%B8%B0-8fd2bc2bc33b)](https://medium.com/naver-cloud-platform/%EA%B8%B0%EC%88%A0-%EC%BB%A8%ED%85%90%EC%B8%A0-%EB%AC%B8%EC%9E%90-%EC%95%8C%EB%A6%BC-%EB%B0%9C%EC%86%A1-%EC%84%9C%EB%B9%84%EC%8A%A4-sens%EC%9D%98-mapstruct-%EC%A0%81%EC%9A%A9%EA%B8%B0-8fd2bc2bc33b)

장점

- 컴파일 시점에 코드를 생성하여 런타임에서 안정성을 보장
- 다른 매핑 라이브러리보다 속도가 빠르다
- 반복되는 객체 매핑에서 발생할 수 있는 오류를 줄일 수 있으며, 구현 코드를 자동으로 만들어주기 때문에 사용이 쉽다
- 다만, Lombok 라이브러리에 먼저 dependency (의존성) 추가가 되어있어야 합니다. MapStruct는 Lombok의 getter, setter, builder를 이용하여 생성되므로 Lombok 보다 먼저 의존성이 선언된 경우 실행할 수 없습니다.

하지만 시간이 없어 못함

그냥 mapper 클래스 만들어서 컴포넌트에 등록하고 썼다.

# 고민15 : 로직이 너무 어렵다

지금 고민인게 한 컨트롤러에서는 workmanager를 통해 계속 위치와 fcm토큰을 받아오고 그 위치에 대한 지역코드를 출력하고 있고
다른 쪽에서는 스크래핑한 새로운 재난 문자가 도착하여 서비스에 해당 재난 문자를 전달하면 이것에 대한 지역코드를 가져와서 위에 workmanager를 통해 계속 위치와 fcm토큰을 받아오고 그 위치에 대한 지역코드를 출력하고 있는 곳에서 지역코드를 가져와 비교해서 같으면 거기 토큰에다 메세지를 보내주는 방식을 하려고 하는데 이게 너무 어려워 한쪽에서는 여러기기에서 api를 통해 위치를 보내고있고 한쪽은 가끔씩 그 위치들을 이용해서 보내줘야 하는데 이걸 로직을 어떻게 짜야 할지 모르겠어

### 고민15에 대한 해답

이러한 로직을 구현하기 위해서는 아래와 같은 구조를 생각해볼 수 있습니다.

1. WorkManager를 사용하여 클라이언트(안드로이드)가 수시로 위치 정보와 FCM 토큰을 서버에 전송하도록 합니다.
2. 서버에서는 받은 위치 정보와 FCM 토큰을 데이터베이스에 저장합니다. 위치 정보에 해당하는 지역 코드도 함께 저장해 둡니다.
3. 스크랩핑을 통해 재난 문자가 도착하면, 해당 재난 문자의 지역 코드를 가져옵니다.
4. 저장된 클라이언트들의 위치 정보를 기반으로, 재난 문자의 지역 코드와 동일한 지역 코드를 가진 클라이언트들의 토큰을 조회합니다.
5. 조회된 FCM 토큰들을 사용하여, 해당 지역 코드와 동일한 지역에 있는 클라이언트들에게만 메시지를 전송합니다.

위 로직을 구현하기 위한 간단한 가이드를 드리겠습니다.

1. 클라이언트 위치 정보 및 FCM 토큰을 받아올 수 있는 API 엔드포인트를 구현합니다.

```java
@PostMapping("/api/location-token")
public ResponseEntity<?> receiveLocationAndToken(@RequestBody LocationTokenDto dto) {
    // 위치 정보와 토큰을 저장하고, 지역 코드를 가져오는 서비스를 호출
    locationTokenService.saveLocationAndToken(dto);
    return ResponseEntity.status(HttpStatus.CREATED).build();
}

```

1. `LocationTokenService`에 위치 정보와 FCM 토큰을 저장하고 지역 코드를 가져오는 로직을 구현합니다. 만약 위치 정보와 FCM 토큰을 통합하여 관리하는 클래스가 있다면, 이 클래스를 이용해 데이터를 저장하고 지역 코드를 업데이트할 수 있습니다.
2. 스크래핑을 통해 재난 문자를 가져올 때, 해당 재난문자의 지역 코드를 얻어옵니다.
3. 지역 코드와 동일한 지역에 있는 클라이언트의 위치 정보를 조회하는 메소드를 `LocationTokenService`에 추가한 후, 해당 메소드를 호출하여 FCM 토큰들을 가져옵니다.
4. 조회된 토큰들을 사용하여 FCM 서비스를 통해 메시지를 전송합니다.

이 방식을 사용하면, 위치 정보와 FCM 토큰을 계속 업데이트하는 동시에 스크래핑된 재난 문자가 도착할 때 해당 문자를 지정된 지역의 클라이언트에게만 전송할 수 있습니다. 이러한 구조를 참고하여 필요한 로직을 구현하시면 됩니다.

하지만 

서버에서는 받은 위치 정보와 FCM 토큰을 데이터베이스에 저장하는거에 대한 두가지 이슈가 있어
첫번째로는 해당 위치 정보와 FCM 토큰이 15분마다 저장될텐데 똑같은 위치와 똑같은 FCM토큰의 중복이 자주 일어날거야
두번째로는 15분마다 해당 api요청을 할텐데 여러 폰에서 해당 api요청을 하는 만큼 데이터베이스에 자주 저장하면 i/o 성능 문제가 생길거 같애 어떻게 생각해

두 가지 이슈에 대한 해결 방안을 제시하겠습니다.

첫 번째 이슈: 중복된 위치 정보와 FCM 토큰 저장 방지

- 데이터베이스 테이블에서 똑같은 위치 정보와 FCM 토큰이 저장되는 것을 피하기 위해, 주기적으로 전송되는 데이터가 기존에 저장된 데이터와 동일한지 확인할 수 있습니다.
- 이를 위해 클라이언트의 고유 ID (안드로이드의 경우, Android ID 등)로 데이터베이스 항목을 검색하고, 위치 정보 및 FCM 토큰이 변경되었는지 확인하는 로직을 구현할 수 있습니다.
- 최근 위치 정보와 다를 경우에만 새 위치 정보와 FCM 토큰 등을 갱신합니다.

두 번째 이슈: 데이터베이스 I/O 성능 문제

- 데이터베이스 I/O에 대한 부담을 줄이기 위해 캐싱 기법을 사용할 수 있습니다. 인메모리 캐시를 사용하여 자주 사용되는 지역 정보를 캐시에 저장하고, 클라이언트로부터 위치 정보를 받을 때 이 캐시를 조회할 수 있습니다. 따라서 데이터베이스 I/O 작업이 줄어들고 성능이 향상됩니다. 자주 변경되지 않는 정적 데이터 및 반복되는 동일한 지역 정보 처리에 특히 효과적이며, 이러한 경우에만 캐싱을 고려할 수 있습니다.

추가 전략: 위치 데이터 및 FCM 토큰 전송 주기 조절

- 현재 15분 간격으로 위치 정보와 FCM 토큰이 서버에 전송되고 있습니다. 전송 주기를 더 길게 조절한다면 데이터베이스 I/O 부담과 중복 데이터 저장 문제가 완화될 수 있습니다. 하지만 이는 애플리케이션의 실시간성을 줄일 수 있으므로, 정책 및 용도에 따라 적절한 전송 주기를 선택해야 합니다.

위의 해결책들을 사용하여 중복된 데이터와 데이터베이스 I/O 부담 문제를 완화하면, 서버 성능을 개선할 수 있습니다. 이러한 전략들을 참고하여 프로젝트에 적용해보시기 바랍니다.

### 결론

해당 해결방법이

1. 서버에서는 받은 위치 정보와 FCM 토큰을 데이터베이스에 저장한다. 위치 정보에 해당하는 지역 코드도 함께 저장해 두고 스크랩핑을 통해 재난 문자가 도착하면, 해당 재난 문자의 지역 코드를 가져와서
2. 데이터베이스에서 해당 위치를 가진 토큰들을 조회하는 방식

이러면 또 문제가 15분마다 해당 api요청을 할텐데 여러 폰에서 해당 api요청을 하는 만큼 데이터베이스에 자주 조화하면 i/o 성능 문제가 생길거 같네요

마지막 해결책은 인메모리 캐시인데 redis 사용하기에는 쫌 그래서 그냥 map으로 결정했습니다; 하지만 해쉬맵 자체를 쓰는건 너무 단점이 많지만(동기화문제, 메모리문제, 분산처리문제) 일단은 이 서비스가 바로 몇 백명이 다운 받을 그런건 아니기 때문에 나중에 마이그레이션 하는걸로 하겠습니다

# 고민 16 : ConcurrentHashMap을 사용할텐데 spring 프레임웤에서 멀티스레드환경을 만들어줘야 하나?

### 고민 16 에 대한 해답

https://fbtmdwhd33.tistory.com/256

대다수의 웹 애플리케이션 서버 톰켓에서는 사용자들의 thread를 멀티스레드로 관리한다 

따라서 싱글톤 객체로 생성한 애들은 thread-safe하지만 map과 같은 경우 그렇지 않다

따라서 동기화 문제를 막기 위해 ConcurrentHashMap을 사용한다 

# 고민 17: ConcurrentHashMap객체를 다른 서비스에서 꺼내어 쓸려면 CacheManager라는 클래스 만들고 해당 ConcurrentHashMap을 넣고 해당 클래스를 빈등록해서 스프링컨테이너에 의해 관리하는게 맞나요?

인메모리 캐시 redis 안쓰고 그냥 일단은 ConcurrentHashMap쓰다가 마이그레이션 할 계획인데
질문하고 싶은것은
ConcurrentHashMap객체를 다른 서비스에서 꺼내어 쓸려면 CacheManager라는 클래스 만들고 해당 ConcurrentHashMap을 넣고 해당 클래스를 빈등록해서 스프링컨테이너에 의해 관리하는게 맞나요?

### 고민 17에 대한 해답

spring-boot-starter-cache 의존성 넣고 @EnableCaching 걸고 쓰는데 캐시 먜니저를 직접 구현하거나 하진 않고 있습니다

하지만 캐시는 
캐시는 값을 저장해두고 불러오기 때문에 반복적으로 동일한 결과를 반환하는 경우에 용이하다. 만약 매번 다른 결과를 돌려줘야 하는 상황에 캐시를 적용한다면 오히려 성능이 떨어지게 된다. 오히려 캐시에 저장하거나 캐시를 확인하는 작업 때문에 부하가 생기기 때문이다. 그러므로 캐시는 동일한 결과를 반환하는 반복적인 작업과 시간이 오래 걸려서 서버(애플리케이션)에 부담이 되는 경우에 적용하면 좋다.

그런데 나는 잦은 수정과 요청이 필요하다

ConcurrentHashMap 그냥 쓰자..