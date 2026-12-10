# praticeSecurity4 스프링부트 인증·인가 (53~75강)

- 수업: https://www.slog.gg/p/14181
- 참고 코드: [jhs512/p-14181-2](https://github.com/jhs512/p-14181-2)
- 시작점: [praticeSecurity3](https://github.com/smj0617/praticeSecurity3)의 `014` 커밋 상태 (35~52강 결과)

## 실행 방법

```powershell
./gradlew bootRun
```

- Swagger UI: http://localhost:8080/swagger-ui/index.html
- H2 콘솔: http://localhost:8080/h2-console (JDBC URL `jdbc:h2:./db_dev`, 사용자 `sa`, 비밀번호 없음)

## 진행 방식

강의 하나를 "커밋 하나 = 개념 하나"로 나눠 구현합니다. 커밋 메시지는 `002: …`처럼 번호를 이어서 매기고, 제목 끝에 강의 번호를 적습니다.
코드가 없는 강의는 커밋하지 않고 짧은 메모만 남깁니다.
커밋마다 무엇을 했는지와 결과 화면을 남깁니다. API가 바뀌면 Swagger UI 응답 화면, 동작이 그대로이면 커밋 변경점을 캡처합니다(`docs/images/`).

## 커밋 002: 샘플 회원 5명의 `apiKey`를 `username`과 같게 (53강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/entity/Member.java` | `apiKey`를 바꾸는 `modifyApiKey(String)` 추가 |
| `src/main/java/com/back/global/initData/BaseInitData.java` | `work1()`에서 샘플 회원 5명을 만든 직후 `apiKey`를 `username`으로 바꿈. `system` 줄의 `// 이것의 용도는 추후에 설명` 주석 삭제 |

### 왜 샘플 회원만 `apiKey`를 쉽게 하나

지금 `apiKey`는 회원가입 때 `UUID.randomUUID()`로 만든 긴 랜덤 문자열입니다. Postman 같은 도구로 `user1`인 척 요청하려면 매번 로그인해서 `apiKey`를 복사해 `Authorization: Bearer …`에 붙여야 했습니다. 게다가 DB를 지우고 다시 띄우면 값이 또 바뀝니다.

개발용 샘플 회원 5명(`system`, `admin`, `user1~3`)만 `apiKey`를 `username`과 같게 해 두면 로그인 없이 `Authorization: Bearer user1`만 적으면 됩니다. **개발 편의**를 위한 변경입니다.

- 회원가입 API(`join`)로 새로 가입하는 회원은 여전히 UUID `apiKey`를 받습니다. 바뀌는 것은 `BaseInitData`가 만드는 샘플 회원뿐입니다.
- 실제 서비스라면 남이 쉽게 짐작할 수 있는 키라 위험합니다. 지금은 연습용 개발 DB라서 괜찮습니다.

### 코드 상세 설명

> 줄 번호는 002 커밋 시점의 파일 기준입니다.

**`Member.java`**

```java
33      public void modifyApiKey(String apiKey) {
34          this.apiKey = apiKey;
35      }
```

- **[33]** `Member`에는 `@Setter`가 없어서 필드를 밖에서 바꿀 수 없습니다. 그래서 "`apiKey`를 바꾼다"는 이름이 붙은 메서드를 따로 만듭니다. `setApiKey`보다 무엇을 하는지 드러나고, 바꿀 수 있는 필드를 이것 하나로 제한합니다.
- **[34]** 받은 값으로 필드를 덮어씁니다. 이 메서드는 DB에 직접 쓰지 않습니다. 아래 `work1()`의 트랜잭션이 끝날 때 JPA가 바뀐 것을 알아채고 `UPDATE`를 보냅니다(변경 감지).

**`BaseInitData.java`**

전 (001):

```java
37          memberService.join("system", "1234", "시스템"); // 이것의 용도는 추후에 설명
38          memberService.join("admin", "1234", "관리자");
39          memberService.join("user1", "1234", "유저1");
40          memberService.join("user2", "1234", "유저2");
41          memberService.join("user3", "1234", "유저3");
```

후 (002):

```java
33      @Transactional
34      public void work1() {
35          if (memberService.count() > 0) return;
36
37          Member memberSystem = memberService.join("system", "1234", "시스템");
38          memberSystem.modifyApiKey(memberSystem.getUsername());
39
40          Member memberAdmin = memberService.join("admin", "1234", "관리자");
41          memberAdmin.modifyApiKey(memberAdmin.getUsername());
42
43          Member memberUser1 = memberService.join("user1", "1234", "유저1");
44          memberUser1.modifyApiKey(memberUser1.getUsername());
45
46          Member memberUser2 = memberService.join("user2", "1234", "유저2");
47          memberUser2.modifyApiKey(memberUser2.getUsername());
48
49          Member memberUser3 = memberService.join("user3", "1234", "유저3");
50          memberUser3.modifyApiKey(memberUser3.getUsername());
51      }
```

- **[33]** `work1()` 전체가 트랜잭션 하나입니다(바뀌지 않음). 그래서 [38] 등에서 엔티티 필드만 바꿔도 DB에 반영됩니다.
- **[35]** 회원이 이미 있으면 아무것도 하지 않습니다(바뀌지 않음). 그래서 **이미 만들어진 `db_dev`에는 적용되지 않습니다.** 확인하려면 `db_dev.mv.db`를 지우고 다시 띄워야 합니다.
- **[37]** 전에는 `join(...)`의 결과를 버렸는데, 이제 돌려받은 `Member`를 변수에 담습니다. `join`은 저장된 회원을 돌려줍니다. 이때 `apiKey`는 아직 UUID입니다. `system` 줄에 있던 "용도는 추후에 설명" 주석은 참고 코드처럼 지웠습니다.
- **[38]** 그 회원의 `apiKey`를 자기 `username`(`"system"`)으로 바꿉니다. `"system"`을 직접 적지 않고 `getUsername()`을 쓰므로 [37]의 아이디만 고치면 키도 따라갑니다.
- **[40~50]** `admin`, `user1`, `user2`, `user3`도 같은 두 줄을 반복합니다.

**직접 확인** (`db_dev.mv.db`를 지우고 `bootRun`, `show-sql` 로그)

```
insert member ... (api_key = fc65ab2b-fe7…, username = system)   ← join: UUID로 저장
update member set api_key = system ... where id = 1               ← modifyApiKey 반영
insert member ... (api_key = bacdb765-1dc…, username = admin)
update member set api_key = admin ... where id = 2
...
insert member ... (api_key = ca751afe-2c8…, username = user3)
update member set api_key = user3 ... where id = 5                ← 트랜잭션 끝(commit)에서
```

- 회원마다 `INSERT`(UUID) 뒤에 `UPDATE`(`username`)가 따라옵니다. `modifyApiKey`는 SQL을 직접 부르지 않았는데 `UPDATE`가 나갔으므로 **변경 감지**가 일했다는 것을 볼 수 있습니다.
- 앞 4명의 `UPDATE`는 트랜잭션 끝이 아니라 **다음 회원의 `join`이 `findByUsername`으로 `SELECT`하기 직전**에 나갑니다. JPA는 조회하기 전에 쌓아 둔 변경을 먼저 DB에 보냅니다(자동 flush). 마지막 `user3`만 커밋 때 나갑니다.
- `UPDATE`가 한 번 더 나가서 샘플 회원의 `modifyDate`가 `createDate`보다 조금 늦습니다(아래 로그인 화면의 `…43.274475` → `…43.276726`).

**테스트 결과**: `./gradlew test` 전체 통과 (24개). 테스트는 `member.getApiKey()`로 키를 꺼내 쓰므로 값이 UUID든 `username`이든 상관없이 통과합니다.

**결과 화면**: Swagger UI에서 확인했습니다.

| 요청 | 전 (001) | 후 (002) |
|---|---|---|
| `user1`로 `POST /api/v1/members/login` | 200, `apiKey`: `80b348a2-0c5b-…` (UUID) | 200, `apiKey`: `user1` |
| 로그인 없이 `Authorization: Bearer user1`로 `GET /api/v1/members/me` | 401, `401-3`, `API 키가 유효하지 않습니다.` | 200, `200-1`, `유저1님의 정보입니다.` |

`/me`는 Swagger에 `Authorization` 입력 칸이 없어서, 스크린샷 스크립트가 요청 헤더에 `Bearer user1`을 붙였습니다(그래서 화면의 Curl에는 헤더가 안 보입니다).

로그인 전:

![002 로그인 전](docs/images/002-login-before.png)

로그인 후:

![002 로그인 후](docs/images/002-login.png)

`Bearer user1`로 내 정보 전:

![002 내 정보 전](docs/images/002-me-before.png)

`Bearer user1`로 내 정보 후:

![002 내 정보 후](docs/images/002-me.png)

## 커밋 003: `apiKey`를 `username`과 같게 하는 작업은 운영(`prod`)이 아닐 때만 (54강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/app/AppConfig.java` | 새 파일. 지금 프로필이 `dev`/`test`/`prod`인지 `static` 메서드로 알려 줌 |
| `src/main/java/com/back/global/initData/BaseInitData.java` | `modifyApiKey(...)` 다섯 줄 앞에 `if (AppConfig.isNotProd())`를 붙임, `AppConfig` import 추가 |

### 왜 운영에서는 빼나

002에서 샘플 회원의 `apiKey`를 아이디와 같게 했습니다. 개발할 때는 편하지만, 운영 서버에서도 그렇게 되면 누구나 `Authorization: Bearer admin`만 적어서 관리자 행세를 할 수 있습니다. 그래서 **운영(`prod`)이 아닐 때만** 키를 바꾸고, 운영에서는 UUID 그대로 둡니다.

### 참고 코드와 다르게 한 점

참고 코드는 54강을 두 커밋(생성자 주입 → 세터 주입)으로 나눴습니다. 뒤 커밋은 주입 방식만 3줄 바꾸는 작은 변경이라 하나로 합치고, 최종 모양(세터 주입)으로 적었습니다. 생성자 주입 방식은 아래에서 비교합니다.

참고 코드(`jhs512/p-14181-2`)에서 두 군데를 바로잡았습니다.

- `isTest()`가 `!environment.matchesProfiles("test")`라서 반대 값을 돌려줍니다. `!`를 뺐습니다.
- `BaseInitData`에 조건 없는 `modifyApiKey(...)` 줄이 남아 있습니다. 그대로 두면 `prod`에서도 키가 바뀌어서 `if`를 붙인 의미가 없습니다. 원래 줄을 `if` 붙은 줄로 **바꿨습니다.**

### `static` 필드에 빈을 주입하는 방법

`AppConfig.isDev()`처럼 객체 없이 어디서든 부를 수 있게 하려면 메서드가 `static`이어야 하고, 그 안에서 쓰는 `environment`도 `static` 필드여야 합니다. 그런데 스프링은 `static` 필드에 직접 주입하지 않습니다(`@Autowired private static Environment environment;`는 무시됩니다). 그래서 **스프링이 `AppConfig` 빈을 만들 때 부르는 메서드**를 통해 `static` 필드에 넣습니다.

| 방법 | 코드 | 특징 |
|---|---|---|
| 세터 주입 (이번 커밋) | `@Autowired public void setEnvironment(Environment environment) { AppConfig.environment = environment; }` | 빈을 만든 뒤 `@Autowired` 메서드를 부름. 메서드에 `static`을 붙이면 안 됨 |
| 생성자 주입 | `public AppConfig(Environment environment) { AppConfig.environment = environment; }` | 빈을 만들 때 생성자로 받음. 생성자가 하나면 `@Autowired` 생략 가능 |

- 둘 다 롬복(`@RequiredArgsConstructor`)으로는 안 됩니다. 롬복은 `final` **인스턴스** 필드를 채우는 생성자를 만들 뿐, `static` 필드는 건드리지 않습니다. 그래서 직접 작성합니다.
- 어느 쪽이든 `AppConfig` 빈이 만들어지기 전에 `AppConfig.isDev()`를 부르면 `environment`가 `null`이라 `NullPointerException`이 납니다. 지금은 `BaseInitData`의 `ApplicationRunner`(모든 빈이 만들어진 뒤 실행)에서 부르므로 안전합니다.

**`static` 메서드로 만든 이유**

- **편의성**: 쓰는 쪽에서 `Environment`를 주입받을 필요 없이 `AppConfig.isNotProd()`만 부르면 됩니다.
- **가독성**: `if (AppConfig.isNotProd())`가 `if (!environment.matchesProfiles("prod"))`보다 읽기 쉽습니다.

### 코드 상세 설명

> 줄 번호는 003 커밋 시점의 파일 기준입니다.

**`AppConfig.java`** (새 파일)

```java
 7  @Configuration
 8  public class AppConfig {
 9      private static Environment environment;
10
11      @Autowired
12      public void setEnvironment(Environment environment) {
13          AppConfig.environment = environment;
14      }
15
16      public static boolean isDev() {
17          return environment.matchesProfiles("dev");
18      }
19
20      public static boolean isTest() {
21          return environment.matchesProfiles("test");
22      }
23
24      public static boolean isProd() {
25          return environment.matchesProfiles("prod");
26      }
27
28      public static boolean isNotProd() {
29          return !isProd();
30      }
31  }
```

- **[1~5]** 패키지 `com.back.global.app`, `@Autowired`, `@Configuration`, `Environment` import입니다.
- **[7]** `@Configuration`: 스프링이 이 클래스를 빈으로 만듭니다. 빈으로 만들어져야 [11~14]가 불립니다.
- **[9]** `static` 필드라서 객체 하나에 속하지 않고 **클래스에 하나만** 있습니다. `Environment`는 스프링의 환경 정보(활성 프로필, 설정값)를 가진 객체입니다.
- **[11]** `@Autowired`를 메서드에 붙이면, 스프링이 빈을 만든 뒤 이 메서드를 부르면서 매개변수에 맞는 빈(`Environment`)을 넣어 줍니다(세터 주입).
- **[12]** 메서드 자체는 `static`이 아닙니다. 스프링은 `static` 메서드에 주입하지 않기 때문입니다.
- **[13]** 받은 값을 `this.environment`가 아니라 `AppConfig.environment`(클래스의 `static` 필드)에 넣습니다.
- **[16~18]** `matchesProfiles("dev")`: 지금 활성 프로필에 `dev`가 있으면 `true`입니다. `application.yaml`의 `spring.profiles.active: dev` 때문에 `bootRun`은 `dev`입니다.
- **[20~22]** 테스트 클래스에는 `@ActiveProfiles("test")`가 붙어 있어서 테스트 중에는 `true`입니다.
- **[24~26]** `--spring.profiles.active=prod`로 띄우면 `true`입니다.
- **[28~30]** `isProd()`의 반대입니다. `dev`와 `test`, 프로필이 없는 경우 모두 `true`입니다. `if (!AppConfig.isProd())`보다 읽기 쉬워서 따로 만듭니다.

**`BaseInitData.java`**

전 (002):

```java
37          Member memberSystem = memberService.join("system", "1234", "시스템");
38          memberSystem.modifyApiKey(memberSystem.getUsername());
...
49          Member memberUser3 = memberService.join("user3", "1234", "유저3");
50          memberUser3.modifyApiKey(memberUser3.getUsername());
```

후 (003):

```java
 7  import com.back.global.app.AppConfig;
...
38          Member memberSystem = memberService.join("system", "1234", "시스템");
39          if (AppConfig.isNotProd()) memberSystem.modifyApiKey(memberSystem.getUsername());
40
41          Member memberAdmin = memberService.join("admin", "1234", "관리자");
42          if (AppConfig.isNotProd()) memberAdmin.modifyApiKey(memberAdmin.getUsername());
43
44          Member memberUser1 = memberService.join("user1", "1234", "유저1");
45          if (AppConfig.isNotProd()) memberUser1.modifyApiKey(memberUser1.getUsername());
46
47          Member memberUser2 = memberService.join("user2", "1234", "유저2");
48          if (AppConfig.isNotProd()) memberUser2.modifyApiKey(memberUser2.getUsername());
49
50          Member memberUser3 = memberService.join("user3", "1234", "유저3");
51          if (AppConfig.isNotProd()) memberUser3.modifyApiKey(memberUser3.getUsername());
```

- **[7]** `AppConfig` import입니다. 한 줄이 생겨 아래 줄 번호가 1씩 밀렸습니다.
- **[39]** 002의 [38] 줄 앞에 `if (AppConfig.isNotProd())`가 붙었습니다. `prod`가 아닐 때만 `system`의 키를 아이디로 바꾸고, `prod`이면 `join`이 만든 UUID가 그대로 남습니다. `AppConfig` 객체를 주입받지 않고 클래스 이름으로 바로 부릅니다.
- **[42], [45], [48], [51]** `admin`, `user1`, `user2`, `user3`도 같은 조건을 붙였습니다.
- `join` 줄([38], [41], [44], [47], [50])은 바뀌지 않았습니다. `prod`에서도 샘플 회원은 만들어집니다.

**테스트 결과**: `./gradlew test` 전체 통과 (24개). 테스트는 `test` 프로필이라 `isNotProd()`가 `true`이고, 키가 아이디와 같아집니다.

앱을 띄워서도 확인했습니다.

- `dev`(`db_dev.mv.db`를 지우고 `bootRun`): 로그에 `UPDATE member` 5번, `Bearer user1`로 `GET /api/v1/members/me` → 200. 002와 같습니다.
- `prod`(`./gradlew bootRun --args='--spring.profiles.active=prod'`): 로그에 `UPDATE member` 0번. `application-prod.yaml`이 없어서 DB는 스프링 부트가 만든 메모리 H2(`jdbc:h2:mem:…`)라서 매번 새로 시작합니다.
- 참고: 앱을 띄우자마자 요청하면 `dev`에서도 `401-3`이 날 수 있습니다. 톰캣은 `Started` 로그 전에 요청을 받기 시작하지만, 샘플 회원을 만드는 `ApplicationRunner`는 그 뒤에 돌기 때문입니다.

**결과 화면**: `prod` 프로필로 띄워 Swagger UI에서 확인했습니다.

| 요청 (`prod`) | 전 (002) | 후 (003) |
|---|---|---|
| `user1`로 `POST /api/v1/members/login` | 200, `apiKey`: `user1` | 200, `apiKey`: `ac5c9a71-e721-…` (UUID) |
| 로그인 없이 `Authorization: Bearer user1`로 `GET /api/v1/members/me` | 200, `200-1`, `유저1님의 정보입니다.` | 401, `401-3`, `API 키가 유효하지 않습니다.` |

`/me`는 스크린샷 스크립트가 요청 헤더에 `Bearer user1`을 붙였습니다(화면의 Curl에는 안 보입니다).

`prod` 로그인 전:

![003 prod 로그인 전](docs/images/003-prod-login-before.png)

`prod` 로그인 후:

![003 prod 로그인 후](docs/images/003-prod-login.png)

`prod`에서 `Bearer user1`로 내 정보 전:

![003 prod 내 정보 전](docs/images/003-prod-me-before.png)

`prod`에서 `Bearer user1`로 내 정보 후:

![003 prod 내 정보 후](docs/images/003-prod-me.png)

## 커밋 004: 로그아웃 API(`DELETE /api/v1/members/logout`)와 테스트, `Rq.deleteCookie` (55강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | 쿠키를 지우라고 브라우저에 알리는 `deleteCookie(name)` 추가 |
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | `logout()` 추가, `DeleteMapping` import 추가 |
| `src/test/java/com/back/domain/member/member/controller/ApiV1MemberControllerTest.java` | `로그아웃` 테스트(`t5`) 추가, `MockMvcRequestBuilders`의 `get`·`post` import를 `*`로 합침 |

참고 코드는 55강을 테스트 커밋과 구현 커밋으로 나눴는데, 하나로 합쳤습니다.

### 왜 로그아웃을 백엔드가 해야 하나

로그인하면 `apiKey` 쿠키가 생기고(48강), 이 쿠키는 `HttpOnly`입니다(49강). `HttpOnly` 쿠키는 **자바스크립트가 읽지도 지우지도 못합니다.** 그래서 프론트엔드가 `document.cookie`로 로그아웃을 처리할 수 없고, **백엔드에 요청해서 백엔드가 지워 줘야** 합니다.

그런데 서버는 브라우저의 쿠키를 직접 지울 방법이 없습니다. 대신 응답에 **"이 쿠키는 이미 만료됐다"는 `Set-Cookie`** 를 실어 보내고, 그것을 받은 브라우저가 스스로 쿠키를 지웁니다.

- 같은 쿠키로 인정받으려면 **이름과 `Path`가 만들 때와 같아야** 합니다. 그래서 `setCookie`처럼 `Path=/`로 보냅니다. `Path`가 다르면 다른 쿠키로 취급돼서 원래 쿠키가 남습니다.
- 서버에 저장된 것은 지우지 않습니다. `apiKey`는 그대로이므로, 키를 알고 있으면 `Authorization` 헤더로는 여전히 인증됩니다. 이 로그아웃은 **이 브라우저에서 쿠키를 지우는 것**입니다.
- 지우는 요청이라 `DELETE` 메서드를 씁니다(로그인 상태를 지움).

### 코드 상세 설명

> 줄 번호는 004 커밋 시점의 파일 기준입니다.

**`Rq.java`**

```java
62      public void setCookie(String name, String value) {
...
68      }
69
70      public void deleteCookie(String name) {
71          Cookie cookie = new Cookie(name, "");
72          cookie.setPath("/");
73          cookie.setHttpOnly(true);
74          cookie.setMaxAge(0);
75
76          resp.addCookie(cookie);
77      }
```

- **[70]** 지울 쿠키의 이름만 받습니다. `setCookie`와 짝이 되는 메서드입니다.
- **[71]** 값은 빈 문자열입니다. 어차피 지워질 쿠키라 값은 의미가 없지만, 혹시 남더라도 키가 담겨 있지 않게 합니다.
- **[72]** `Path=/`: 로그인 때 만든 쿠키와 같은 경로여야 같은 쿠키로 인식되어 지워집니다.
- **[73]** `HttpOnly`도 만들 때와 같게 둡니다.
- **[74]** `setMaxAge(0)`: "수명 0초", 즉 지금 바로 만료라는 뜻입니다. 이 속성이 실제로 쿠키를 지우게 하는 핵심입니다. (설정하지 않으면 기본값 `-1`로, 브라우저를 닫을 때까지 사는 세션 쿠키입니다.)
- **[76]** 응답에 `Set-Cookie` 헤더로 실어 보냅니다.

**`ApiV1MemberController.java`**

```java
 15  import org.springframework.web.bind.annotation.DeleteMapping;
...
100      @DeleteMapping("/logout")
101      public RsData<Void> logout() {
102          rq.deleteCookie("apiKey");
103
104          return new RsData<>(
105                  "200-1",
106                  "로그아웃 되었습니다."
107          );
108      }
```

- **[15]** `@DeleteMapping` import입니다. 한 줄이 생겨 아래 줄 번호가 1씩 밀렸습니다.
- **[100]** `DELETE /api/v1/members/logout` 요청을 받습니다(클래스의 `@RequestMapping("/api/v1/members")` + `/logout`).
- **[101]** 돌려줄 데이터가 없으므로 `RsData<Void>`입니다. 응답의 `data`는 `null`입니다.
- **[102]** `apiKey` 쿠키를 지우라는 응답 헤더를 붙입니다. `rq.getActor()`를 부르지 않으므로 **로그인하지 않은 상태에서 불러도 200**입니다. 지울 쿠키가 없으면 브라우저는 그냥 아무것도 하지 않습니다.
- **[104~107]** 데이터 없는 `RsData(resultCode, msg)` 생성자로 `200-1`, `로그아웃 되었습니다.`를 돌려줍니다.
- DB를 건드리지 않으므로 `@Transactional`은 붙이지 않았습니다.

**`ApiV1MemberControllerTest.java`**

전:

```java
19  import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
20  import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
```

후:

```java
 19  import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
...
162      @Test
163      @DisplayName("로그아웃")
164      void t5() throws Exception {
165          ResultActions resultActions = mvc
166                  .perform(
167                          delete("/api/v1/members/logout")
168                  )
169                  .andDo(print());
170
171          resultActions
172                  .andExpect(handler().handlerType(ApiV1MemberController.class))
173                  .andExpect(handler().methodName("logout"))
174                  .andExpect(status().isOk())
175                  .andExpect(jsonPath("$.resultCode").value("200-1"))
176                  .andExpect(jsonPath("$.msg").value("로그아웃 되었습니다."))
177                  .andExpect(result -> {
178                      Cookie apiKeyCookie = result.getResponse().getCookie("apiKey");
179                      assertThat(apiKeyCookie.getValue()).isEmpty();
180                      assertThat(apiKeyCookie.getMaxAge()).isEqualTo(0);
181                      assertThat(apiKeyCookie.getPath()).isEqualTo("/");
182                      assertThat(apiKeyCookie.isHttpOnly()).isTrue();
183                  });
184      }
```

- **[19]** `get`, `post`에 이어 `delete`도 필요해져서 `MockMvcRequestBuilders.*`로 한 번에 가져옵니다. 두 줄이 한 줄이 되어 아래 줄 번호가 1씩 당겨졌습니다.
- **[164]** 회원 테스트의 다섯 번째라 `t5`입니다. (참고 코드는 `t6`)
- **[167]** 로그인하지 않고 `DELETE` 요청만 보냅니다. 로그아웃은 인증 없이도 되어야 하기 때문입니다.
- **[172~173]** `ApiV1MemberController.logout`이 요청을 처리했는지 봅니다.
- **[174~176]** 200, `200-1`, `로그아웃 되었습니다.`
- **[178]** 응답에 담긴 `apiKey` 쿠키(= `Set-Cookie`)를 꺼냅니다.
- **[179]** 값이 빈 문자열입니다.
- **[180]** `maxAge`가 0, 즉 바로 만료입니다.
- **[181~182]** `Path=/`, `HttpOnly`가 로그인 쿠키와 같습니다. 이 둘이 같아야 브라우저가 원래 쿠키를 지웁니다.

**테스트 결과**: `./gradlew test` 전체 통과 (25개). 컨트롤러를 고치기 전에 테스트만 먼저 돌려 보면 `로그아웃`이 [172]에서 `Handler type expected: … but was: ResourceHttpRequestHandler`로 실패했습니다. `/api/v1/members/logout`을 처리할 메서드가 없어서 정적 파일 처리기로 넘어갔기 때문입니다.

**직접 확인** (`bootRun` 후, 브라우저 하나에서 Swagger로 차례대로 실행하고 각 단계 뒤 브라우저 쿠키를 출력)

```
login  200  [('apiKey', 'user1', HttpOnly)]
me     200  [('apiKey', 'user1', HttpOnly)]
logout 200  []                                  ← 쿠키가 지워짐
me     401  []                                  ← 401-1 로그인 후 이용해주세요.
```

로그아웃 응답의 실제 헤더는 다음과 같습니다.

```
Set-Cookie: apiKey=; Expires=Thu, 01 Jan 1970 00:00:10 GMT; Path=/; HttpOnly
```

- `setMaxAge(0)`을 했는데 헤더에는 `Max-Age=0` 대신 **과거 날짜의 `Expires`**(1970년)가 나갔습니다. 우리 톰캣 버전은 이렇게 씁니다. 강의 화면의 `Max-Age=0`과 표현은 다르지만 "이미 만료된 쿠키"라는 뜻은 같아서 브라우저가 지웁니다.

**결과 화면**: Swagger UI에서 `user1`로 로그인 → 내 정보(200) → 로그아웃 → 내 정보 순으로 실행했습니다. 브라우저는 보안상 `Set-Cookie` 응답 헤더를 자바스크립트(Swagger)에 보여 주지 않아서, 화면에는 본문만 나옵니다. 이전에는 없던 API라 전 화면은 없습니다.

로그아웃:

![004 로그아웃](docs/images/004-logout.png)

로그아웃 뒤 내 정보 (쿠키가 없어서 `401-1`):

![004 로그아웃 뒤 내 정보](docs/images/004-me-after-logout.png)

## 커밋 005: Swagger에 `Authorize` 버튼 추가, `@SecurityScheme`·`@SecurityRequirement` (56~57강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/springDoc/SpringDocConfig.java` | `@SecurityScheme(name = "bearerAuth", …)`와 import 2줄 추가 |
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | 클래스에 `@SecurityRequirement(name = "bearerAuth")`와 import 추가 |
| `src/main/java/com/back/domain/post/post/controller/ApiV1PostController.java` | 같음 |
| `src/main/java/com/back/domain/post/postComment/controller/ApiV1PostCommentController.java` | 같음 |

참고 코드는 57강을 두 커밋(`@SecurityScheme` 추가 → 각 컨트롤러에 `@SecurityRequirement`)으로 나눴습니다. 앞 커밋만으로는 버튼만 생기고 요청에 헤더가 붙지 않아서, 하나로 합쳤습니다.

### 56강 메모: 쿠키라서 Swagger에서 로그인·로그아웃이 된다 (코드 커밋 없음)

Swagger UI도 브라우저에서 도는 웹 페이지입니다. 그래서 Swagger에서 `POST /api/v1/members/login`을 실행하면 브라우저에 `apiKey` 쿠키가 생기고, 이후 Swagger가 보내는 요청에도 브라우저가 쿠키를 자동으로 붙입니다. 글 작성 같은 인증이 필요한 API도 Swagger에서 그냥 실행됩니다. `DELETE /api/v1/members/logout`을 실행하면 쿠키가 지워져서 다시 401이 됩니다. 이 흐름은 커밋 004의 "직접 확인"에서 이미 확인했습니다.

### 왜 `@SecurityScheme`이 또 필요한가

쿠키 방식은 "Swagger에서 로그인 API를 먼저 실행"해야 합니다. 그리고 `Authorization` 헤더로 인증하는 경우(Postman, 앱 등)는 Swagger에서 시험할 수 없었습니다. Swagger 화면에 헤더를 넣을 칸이 없었기 때문입니다. 그래서 커밋 002~004의 스크린샷은 스크립트가 헤더를 몰래 붙였습니다.

- `@SecurityScheme`: OpenAPI 문서에 "이 API 서버는 `Authorization: Bearer …` 방식으로 인증한다"는 **인증 방식을 등록**합니다. Swagger UI가 이것을 보고 오른쪽 위에 **`Authorize` 버튼**을 만듭니다.
- `@SecurityRequirement`: "이 API는 그 인증 방식을 쓴다"고 **API마다 연결**합니다. 연결된 API에는 자물쇠 아이콘이 붙고, `Authorize`에 넣은 값이 그 API 요청의 `Authorization` 헤더로 실립니다.
- 둘 다 **문서(Swagger)에만 영향**을 줍니다. 실제 인증은 여전히 `Rq.getActor()`가 하고, 서버 동작은 바뀌지 않습니다.

### 코드 상세 설명

> 줄 번호는 005 커밋 시점의 파일 기준입니다.

**`SpringDocConfig.java`**

```java
 4  import io.swagger.v3.oas.annotations.enums.SecuritySchemeType;
 5  import io.swagger.v3.oas.annotations.info.Info;
 6  import io.swagger.v3.oas.annotations.security.SecurityScheme;
...
19  @SecurityScheme(
20          name = "bearerAuth",
21          type = SecuritySchemeType.HTTP,
22          bearerFormat = "JWT",
23          scheme = "bearer"
24  )
25  public class SpringDocConfig {
```

- **[4], [6]** `SecuritySchemeType`(인증 방식 종류)와 `@SecurityScheme` import입니다. `Info` import 앞뒤로 들어가 아래 줄 번호가 2 밀렸습니다.
- **[19]** 문서에 인증 방식 하나를 등록합니다. 설정 클래스(`@Configuration`)에 붙여 두면 springdoc이 읽습니다.
- **[20]** `name = "bearerAuth"`: 이 인증 방식의 **이름**입니다. 컨트롤러의 `@SecurityRequirement(name = "bearerAuth")`가 이 이름으로 찾아옵니다. 두 곳의 철자가 같아야 합니다.
- **[21]** `SecuritySchemeType.HTTP`: HTTP 표준 `Authorization` 헤더를 쓰는 방식입니다. (다른 종류로 `APIKEY`(임의 헤더·쿼리·쿠키), `OAUTH2` 등이 있습니다.)
- **[22]** `bearerFormat = "JWT"`: 토큰 형식에 대한 **설명용 표시**일 뿐, 검사는 하지 않습니다. 지금 우리 토큰은 `apiKey`라서 JWT가 아니지만 3부(JWT)를 내다보고 참고 코드 그대로 두었습니다.
- **[23]** `scheme = "bearer"`: `Authorization` 헤더 값 앞에 `Bearer `를 붙이라는 뜻입니다. 그래서 `Authorize` 창에는 `user1`만 넣으면 요청에 `Authorization: Bearer user1`이 나갑니다.

**컨트롤러 세 개** (회원 예시, 글·댓글도 같은 두 줄)

```java
 9  import io.swagger.v3.oas.annotations.security.SecurityRequirement;
...
26  @Tag(name = "ApiV1MemberController", description = "API 회원 컨트롤러")
27  @SecurityRequirement(name = "bearerAuth")
28  public class ApiV1MemberController {
```

- **[9]** `@SecurityRequirement` import입니다. (글 컨트롤러는 [10], 댓글 컨트롤러는 [11])
- **[27]** 클래스에 붙였으므로 **이 컨트롤러의 모든 API**가 `bearerAuth`를 씁니다. (글 [27], 댓글 [26])
  - 그래서 로그인·회원가입·로그아웃에도 자물쇠가 붙습니다. 인증이 필요 없는 API에 헤더가 같이 가도 서버는 무시하므로 문제는 없습니다. 메서드에만 따로 붙이는 방법도 있지만 강의처럼 클래스 단위로 붙였습니다.
- 줄이 하나씩 늘어 각 파일의 아래 줄 번호가 2씩 밀렸습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (25개). 문서용 어노테이션이라 테스트 결과는 그대로입니다.

**직접 확인** (`/v3/api-docs/apiV1` JSON)

| | 전 (004) | 후 (005) |
|---|---|---|
| `components.securitySchemes` | 없음 | `{"bearerAuth": {"type": "http", "scheme": "bearer", "bearerFormat": "JWT"}}` |
| `GET /api/v1/members/me`의 `security` | 없음 | `[{"bearerAuth": []}]` |

**결과 화면**: Swagger UI 첫 화면에서 `Authorize` 버튼과 자물쇠 아이콘이 새로 생겼습니다.

전:

![005 전](docs/images/005-top-before.png)

후:

![005 후](docs/images/005-top.png)

`Authorize`를 눌러 `user1`을 넣습니다(`Bearer `는 Swagger가 붙임).

![005 Authorize](docs/images/005-authorize.png)

그다음 `GET /api/v1/members/me`를 실행하면 200입니다. 이번에는 스크립트가 아니라 **Swagger가 직접** 헤더를 붙여서, Curl에 `-H 'Authorization: Bearer user1'`이 보입니다.

![005 내 정보](docs/images/005-me.png)

## 커밋 006: `setCookie`가 빈 값이면 쿠키 삭제, `deleteCookie`는 `setCookie` 재사용 (58~59강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | `setCookie`가 `null`·빈 값을 받으면 `Max-Age=0`(삭제)으로 보냄. `deleteCookie`의 중복 6줄을 `setCookie(name, null)` 한 줄로 바꿈 |

**동작은 그대로인 리팩토링**입니다.

### 58강 메모: 글쓰기에서 인증이 처리되는 흐름 (코드 커밋 없음)

`POST /api/v1/posts`가 들어오면 `ApiV1PostController.write()`가 `rq.getActor()`를 부릅니다. `Rq`는 `Authorization` 헤더 → 없으면 `apiKey` 쿠키 순서로 키를 찾고(51~52강), 키가 없으면 `401-1`, 형식이 틀리면 `401-2`, 맞는 회원이 없으면 `401-3`을 던집니다. 회원을 찾으면 그 회원이 글쓴이가 됩니다. Swagger에서는 로그인 쿠키(56강)나 `Authorize`에 넣은 값(57강) 중 하나로 이 흐름을 통과합니다.

### 왜 이렇게 바꾸나

004의 `deleteCookie`는 `setCookie`와 거의 같은 코드(이름·`Path`·`HttpOnly`·`addCookie`)를 한 번 더 쓰고 `setMaxAge(0)`만 더했습니다. 두 메서드가 따로 있으면 나중에 `setCookie`에 옵션(예: `Secure`, `SameSite`)을 추가할 때 `deleteCookie`를 깜빡하기 쉽습니다. **삭제 쿠키는 만들 때와 속성이 같아야 원래 쿠키를 지울 수 있으므로**(004) 두 곳이 어긋나면 로그아웃이 안 됩니다.

그래서 쿠키 만드는 코드를 `setCookie` 하나로 모으고, "값이 비었으면 삭제"라는 규칙을 그 안에 넣습니다. `deleteCookie`는 그 규칙을 이용해 `setCookie(name, null)`만 부릅니다.

**쿠키의 만료 기간** (59강)

| 종류 | 설정 | 언제 사라지나 | 예 |
|---|---|---|---|
| 세션 쿠키 | `Max-Age`·`Expires` 없음 (`setMaxAge`를 안 부름, 기본값 `-1`) | 브라우저 창을 모두 닫을 때 | 지금의 `apiKey` 로그인 쿠키 |
| 영구 쿠키 | `Max-Age`(초)나 `Expires`(날짜) 지정 | 지정한 시간이 지날 때. 브라우저를 껐다 켜도 남음 | 자동 로그인, 장바구니 |
| (삭제) | `Max-Age=0` 또는 지난 날짜 | 받는 즉시 | 로그아웃 |

### 코드 상세 설명

> 줄 번호는 006 커밋 시점의 파일 기준입니다.

전 (005):

```java
62      public void setCookie(String name, String value) {
63          Cookie cookie = new Cookie(name, value);
64          cookie.setPath("/");
65          cookie.setHttpOnly(true);
66
67          resp.addCookie(cookie);
68      }
69
70      public void deleteCookie(String name) {
71          Cookie cookie = new Cookie(name, "");
72          cookie.setPath("/");
73          cookie.setHttpOnly(true);
74          cookie.setMaxAge(0);
75
76          resp.addCookie(cookie);
77      }
```

후 (006):

```java
62      public void setCookie(String name, String value) {
63          if (value == null) value = "";
64
65          Cookie cookie = new Cookie(name, value);
66          cookie.setPath("/");
67          cookie.setHttpOnly(true);
68
69          // 값이 없다면 해당 쿠키변수를 삭제하라는 뜻
70          if (value.isBlank()) {
71              cookie.setMaxAge(0);
72          }
73
74          resp.addCookie(cookie);
75      }
76
77      public void deleteCookie(String name) {
78          setCookie(name, null);
79      }
```

**`setCookie`**

- **[63]** **새 줄.** `null`이 들어오면 빈 문자열로 바꿉니다. 아래 [70]에서 `value.isBlank()`를 부를 때 `NullPointerException`이 나지 않게 하고, 쿠키 값으로 `null`이 들어가지 않게 합니다.
- **[65~67]** 쿠키를 만들고 `Path=/`, `HttpOnly`를 설정합니다(전의 [63~65]와 같음).
- **[69]** 참고 코드의 주석을 그대로 두었습니다. "빈 값 = 삭제"는 코드만 봐서는 바로 알기 어려운 규칙이기 때문입니다.
- **[70~72]** **새 줄.** 값이 비었거나 공백뿐이면 `setMaxAge(0)`으로 삭제 쿠키로 만듭니다. 값이 있으면 아무것도 하지 않으므로 전처럼 세션 쿠키입니다.
- **[74]** 응답에 싣습니다(전의 [67]).

**`deleteCookie`**

- **[71~76] 삭제 → [78] 한 줄**: 쿠키를 직접 만들던 6줄이 사라지고 `setCookie(name, null)`이 됩니다. [63]에서 `""`가 되고, [70]에서 삭제 쿠키가 되므로 결과는 전과 같습니다. 값 `""`, `Path=/`, `HttpOnly`, `Max-Age=0`.
- `deleteCookie`라는 이름은 남겨 둡니다. 부르는 쪽(`logout()`)에서 `rq.setCookie("apiKey", null)`보다 `rq.deleteCookie("apiKey")`가 뜻이 잘 드러나기 때문입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (25개). 로그인 쿠키(`t2`의 `Path=/`, `HttpOnly`)와 로그아웃 쿠키(`t5`의 빈 값, `maxAge` 0, `Path=/`, `HttpOnly`) 검사가 그대로 통과하므로 동작이 바뀌지 않았음을 확인했습니다.

앱을 띄워 실제 응답 헤더도 비교했습니다. 004와 같습니다.

```
login  200  Set-Cookie: apiKey=user1; Path=/; HttpOnly
logout 200  Set-Cookie: apiKey=; Expires=Thu, 01 Jan 1970 00:00:10 GMT; Path=/; HttpOnly
```

**결과 화면**: 동작이 그대로이므로 **커밋 변경점**을 캡처했습니다.

![006 변경점](docs/images/006-diff.png)

## 커밋 007: jjwt 추가, `AuthTokenService`와 JWT 생성 테스트 (60~65강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `build.gradle.kts` | JWT 라이브러리 jjwt 0.13.0(`jjwt-api`, `jjwt-impl`, `jjwt-jackson`) 추가 |
| `src/main/java/com/back/domain/member/member/service/AuthTokenService.java` | 새 파일. 아직 비어 있는 서비스(앞으로 토큰 발급·해석을 맡음) |
| `src/test/java/com/back/domain/member/member/service/AuthTokenServiceTest.java` | 새 파일. 서비스 빈 존재 테스트(`t1`), jjwt로 JWT를 만드는 테스트(`t2`) |

참고 코드는 64강(라이브러리 + 빈 서비스)과 65강(JWT 생성 테스트)을 따로 커밋했는데, 64강만으로는 내용이 적어서 하나로 합쳤습니다.

### 60~63강 메모: 왜 JWT 액세스 토큰인가 (코드 커밋 없음)

**지금 구조의 문제 (61~62강)**: `getActor()`는 요청마다 `SELECT * FROM member WHERE api_key = ?`를 실행합니다. `apiKey`는 그냥 랜덤 문자열이라, 진짜인지 알려면 **DB에 물어볼 수밖에** 없습니다. 나쁜 방법은 아니지만 요청이 많으면 DB 부담이 커집니다.

**위조지폐 비유 (63강)**

| 방법 | 어떻게 확인하나 | 우리 코드 |
|---|---|---|
| 1 (느림) | 일련번호를 한국은행 DB에서 조회 | `apiKey` |
| 2 (빠름) | 전문가가 지폐 자체(홀로그램 등)를 보고 판단 | JWT 액세스 토큰 |

**JWT가 필요한 이유를 단계별로**

1. `{id: 1}`만 보내면 → 이름·권한 등을 알려면 결국 `SELECT`가 필요합니다.
2. `{id: 1, username: "admin", name: "홍", roles: ["ADMIN"]}`처럼 다 담아 보내면 → `SELECT`는 필요 없지만, **누가 조작했는지 알 방법이 없습니다.**
3. 내용(JSON)에 **시크릿 키로 만든 서명**을 붙이면(JWT) → 서버는 시크릿 키만으로 조작 여부를 바로 확인합니다. 대신 시크릿 키가 새지 않게 관리해야 합니다.

편지(JSON)에 찍은 밀랍 인장(서명)과 같습니다. 인장은 누구나 볼 수 있지만, 인장 도장(시크릿 키)이 없으면 똑같이 찍을 수 없습니다.

**액세스 토큰과 리프레시 토큰 (60강)**: 지금의 `apiKey`는 앞으로 **리프레시 토큰** 역할을 하고, JWT로 만든 **액세스 토큰**을 새로 도입합니다.

| 구분 | 액세스 토큰 (JWT) | 리프레시 토큰 (`apiKey`) |
|---|---|---|
| 수명 | 짧음 (15분~1시간) | 김 (원하는 만큼) |
| 폐기 | 불가능 (서버가 기억하지 않으므로) | 가능 (DB에서 바꾸거나 지우면 됨) |
| 확인 방법 | 서명 검증, DB 조회 없음 | DB 조회 |
| 용도 | API 요청 인증 | 새 액세스 토큰 발급 (이것으로도 인증 가능) |

### JWT 생성에 필요한 것 (64~65강)

- **서명키**(`SecretKey`): 서명을 만들고 검증하는 비밀 값. 서버만 압니다.
- **서명 알고리즘**: HS256/HS384/HS512 등. jjwt는 키 길이를 보고 알맞은 것을 고릅니다.
- **클레임**(claims): 토큰에 담을 데이터. 예) `{name="Paul", age=23}`
- **생성 시각**(`iat`, issued at), **만료 시각**(`exp`, expiration)

**JWT는 암호화가 아니라 인코딩입니다.** 내용은 Base64URL로 바꿨을 뿐이라 **누구나 읽을 수 있습니다.** 서명은 "조작되지 않았다"만 보장합니다. 그래서 비밀번호 같은 민감한 정보는 JWT에 넣으면 안 됩니다.

### 코드 상세 설명

> 줄 번호는 007 커밋 시점의 파일 기준입니다.

**`build.gradle.kts`**

```kotlin
31  	implementation("io.jsonwebtoken:jjwt-api:0.13.0")
32  	runtimeOnly("io.jsonwebtoken:jjwt-impl:0.13.0")
33  	runtimeOnly("io.jsonwebtoken:jjwt-jackson:0.13.0")
```

- **[31]** `jjwt-api`: 우리 코드가 직접 부르는 클래스(`Jwts`, `Keys` 등)입니다. 컴파일할 때 필요하므로 `implementation`입니다.
- **[32]** `jjwt-impl`: 실제 동작 구현입니다. 우리 코드가 직접 부르지 않고 실행할 때만 필요해서 `runtimeOnly`입니다. 이렇게 나누면 실수로 내부 구현 클래스를 쓰는 일을 막습니다.
- **[33]** `jjwt-jackson`: 클레임(Map)을 JSON으로 바꾸는 데 Jackson을 씁니다. 역시 실행 때만 필요합니다.

**`AuthTokenService.java`**

```java
5  @Service
6  public class AuthTokenService {
7  }
```

- **[5~6]** 앞으로 JWT를 만들고 해석하는 일을 맡을 서비스의 자리만 만들어 둡니다. 지금은 빈 클래스입니다. 강의 설계로는 `MemberService`만 이 서비스를 쓰고, 이 서비스는 jjwt를 직접 쓰지 않고 다음 강의에서 만들 `Ut.jwt` 유틸을 거칩니다.

**`AuthTokenServiceTest.java`**

```java
19  @SpringBootTest
20  @ActiveProfiles("test")
21  @Transactional
22  public class AuthTokenServiceTest {
23      @Autowired
24      private AuthTokenService authTokenService;
25
26      @Test
27      @DisplayName("authTokenService 서비스가 존재한다.")
28      void t1() {
29          assertThat(authTokenService).isNotNull();
30      }
31
32      @Test
33      @DisplayName("jjwt 최신 방식으로 JWT 생성, {name=\"Paul\", age=23}")
34      void t2() {
35          // 토큰 만료기간: 1년
36          long expireMillis = 1000L * 60 * 60 * 24 * 365;
37
38          byte[] keyBytes = "abcdefghijklmnopqrstuvwxyz1234567890abcdefghijklmnopqrstuvwxyz1234567890".getBytes(StandardCharsets.UTF_8);
39          SecretKey secretKey = Keys.hmacShaKeyFor(keyBytes);
40
41          // 발행 시간과 만료 시간 설정
42          Date issuedAt = new Date();
43          Date expiration = new Date(issuedAt.getTime() + expireMillis);
44
45          String jwt = Jwts.builder()
46                  .claims(Map.of("name", "Paul", "age", 23)) // 내용
47                  .issuedAt(issuedAt) // 생성날짜
48                  .expiration(expiration) // 만료날짜
49                  .signWith(secretKey) // 키 서명
50                  .compact();
51
52          assertThat(jwt).isNotBlank();
53
54          System.out.println("jwt = " + jwt);
55      }
56  }
```

- **[3~4]** `Jwts`(토큰 만들기·읽기의 시작점), `Keys`(키 만들기) import입니다. **[12~15]** `SecretKey`, `StandardCharsets`, `Date`, `Map` import입니다.
- **[19~21]** 컨트롤러 테스트와 같은 설정입니다. 스프링을 띄우고 `test` 프로필을 쓰며, 테스트가 끝나면 롤백합니다.
- **[23~24]** 스프링이 `AuthTokenService` 빈을 주입합니다.
- **[29]** `t1`: `@Service`가 붙어 빈으로 등록되었는지 확인합니다.
- **[36]** 만료 기간을 밀리초로 계산합니다. 1000ms × 60초 × 60분 × 24시간 × 365일 = 1년. `1000L`로 `long`을 써야 곱셈이 `int` 범위를 넘지 않습니다.
- **[38]** 시크릿 키 문자열을 바이트 배열로 바꿉니다. 72바이트(576비트)입니다. 연습용이라 코드에 그대로 썼지만, 실제로는 설정 파일 등으로 빼고 코드에 노출하지 않아야 합니다.
- **[39]** `Keys.hmacShaKeyFor`: 바이트로 HMAC-SHA 서명 키를 만듭니다. 키가 256비트보다 짧으면 예외를 던집니다. 512비트 이상이라 **HS512**가 선택됩니다.
- **[42~43]** 지금 시각을 생성 시각으로, 1년 뒤를 만료 시각으로 둡니다.
- **[45]** `Jwts.builder()`: JWT를 조립하기 시작합니다.
- **[46]** 클레임(내용)으로 `name`, `age`를 넣습니다.
- **[47~48]** 표준 클레임 `iat`, `exp`를 넣습니다. 초 단위 숫자로 기록됩니다.
- **[49]** `signWith(secretKey)`: 헤더와 내용에 대해 키로 서명합니다.
- **[50]** `compact()`: `헤더.내용.서명` 세 부분을 `.`으로 이은 문자열로 만듭니다.
- **[52]** 빈 문자열이 아닌지만 확인합니다. 검증(해석)은 다음 강의에서 합니다.
- **[54]** 만든 토큰을 출력해서 눈으로 확인합니다.

**테스트 결과**: `./gradlew test` 전체 통과 (27개, `AuthTokenServiceTest` 2개 추가).

**직접 확인**: `t2`가 출력한 토큰입니다.

```
eyJhbGciOiJIUzUxMiJ9.eyJhZ2UiOjIzLCJuYW1lIjoiUGF1bCIsImlhdCI6MTc5Njg4NDk5NiwiZXhwIjoxODI4NDIwOTk2fQ.VIsOwaE5JFr3eFTYTcnMSnuXR1jOiyeoQhROGsVd90AcpDVrFs8HDGjLCEq9OPm4-5RkfyhcR6GSwOwS0LDBmg
```

강의는 jwt.is 같은 온라인 디코더를 쓰지만, 여기서는 파이썬 표준 라이브러리로 직접 풀어 봤습니다.

| 부분 | Base64URL로 풀면 |
|---|---|
| 헤더 | `{"alg":"HS512"}` |
| 내용 | `{"age":23,"name":"Paul","iat":1796884996,"exp":1828420996}` (`iat` 2026-12-10 15:43:16, `exp` 2027-12-10 15:43:16) |
| 서명 | `헤더.내용`을 시크릿 키로 HMAC-SHA512 한 값 |

- 시크릿 키 **없이도** 헤더와 내용을 그대로 읽을 수 있습니다(암호화가 아니라 인코딩).
- 같은 키로 서명을 다시 계산하면 일치합니다 → `valid True`.
- 내용의 `age`를 `99`로 바꾸고 원래 서명을 붙이면 → `False` (조작 탐지).
- 다른 키로 계산하면 → `False` (키가 없으면 서명을 만들 수 없음).

**결과 화면**: API는 바뀌지 않았으므로 **커밋 변경점**을 캡처했습니다.

![007 변경점](docs/images/007-diff.png)

## 커밋 008: `Ut.jwt.toString`으로 JWT 생성 (66강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/standard/util/Ut.java` | 새 파일. `Ut.jwt.toString(secret, expireSeconds, body)` 한 줄로 JWT를 만드는 유틸 |
| `src/test/java/com/back/domain/member/member/service/AuthTokenServiceTest.java` | 키와 만료 기간을 필드(`secret`, `expireSeconds`)로 뺌, `Ut.jwt.toString` 테스트 `t3` 추가 |

### 왜 유틸로 빼나

007의 `t2`처럼 JWT를 만들려면 키 만들기, 날짜 계산, 빌더 호출까지 열 줄 넘게 써야 합니다. 토큰을 만드는 곳마다 이걸 반복하지 않도록 **"시크릿, 만료 초, 내용"만 주면 토큰을 돌려주는** 함수 하나로 감쌉니다.

강의 설계(65강)대로 역할을 나눕니다.

```
MemberService → AuthTokenService → Ut.jwt → jjwt 라이브러리
```

- jjwt를 직접 아는 곳은 `Ut.jwt` 하나뿐입니다. 라이브러리 사용법이 바뀌어도 여기만 고치면 됩니다.
- `Ut`는 스프링 빈이 아닌 **순수 자바 유틸**이라 `standard` 패키지에 둡니다. 우리 서비스(`domain`)나 스프링 설정(`global`)과 상관없이 어느 프로젝트에서도 쓸 수 있는 코드라는 뜻입니다.

### 코드 상세 설명

> 줄 번호는 008 커밋 시점의 파일 기준입니다.

**`Ut.java`** (새 파일)

```java
12  public class Ut {
13      public static class jwt {
14          public static String toString(String secret, int expireSeconds, Map<String, Object> body) {
15              ClaimsBuilder claimsBuilder = Jwts.claims();
16
17              for (Map.Entry<String, Object> entry : body.entrySet()) {
18                  claimsBuilder.add(entry.getKey(), entry.getValue());
19              }
20
21              Claims claims = claimsBuilder.build();
22
23              Date issuedAt = new Date();
24              Date expiration = new Date(issuedAt.getTime() + 1000L * expireSeconds);
25
26              Key secretKey = Keys.hmacShaKeyFor(secret.getBytes());
27
28              String jwt = Jwts.builder()
29                      .claims(claims)
30                      .issuedAt(issuedAt)
31                      .expiration(expiration)
32                      .signWith(secretKey)
33                      .compact();
34
35              return jwt;
36          }
37      }
38  }
```

- **[1]** 패키지 `com.back.standard.util`입니다. **[3~10]** jjwt의 `Claims`, `ClaimsBuilder`, `Jwts`, `Keys`와 `Key`, `Date`, `Map` import입니다.
- **[12]** `Ut`: 여러 유틸을 모아 둘 바깥 클래스입니다.
- **[13]** `public static class jwt`: JWT 관련 함수를 묶는 **정적 중첩 클래스**입니다. 그래서 `Ut.jwt.toString(...)`처럼 `분류.기능`으로 읽힙니다. 이름이 소문자인 것은 자바 관례와 다르지만, 클래스라기보다 **이름공간**처럼 쓰려는 의도입니다.
- **[14]** 모두 `static`이라 객체 없이 부릅니다. 매개변수는 시크릿 키, 만료까지 **초**, 담을 내용(`Map`)입니다. 메서드 이름 `toString`은 `Object.toString()`과 매개변수가 달라 오버라이드가 아닌 **별개의 메서드**입니다. "내용을 JWT 문자열로 만든다"는 뜻입니다.
- **[15]** `Jwts.claims()`: 클레임을 하나씩 쌓는 빌더를 만듭니다.
- **[17~19]** `body`의 키·값을 하나씩 클레임에 넣습니다.
- **[21]** 쌓은 클레임으로 `Claims` 객체를 완성합니다.
- **[23~24]** 생성 시각은 지금, 만료 시각은 지금 + `expireSeconds`초입니다. `1000L`로 `long` 곱셈을 해서 큰 값도 넘치지 않게 합니다.
- **[26]** 시크릿 문자열로 서명 키를 만듭니다. `getBytes()`에 문자셋을 안 주면 기본 문자셋을 쓰는데, 자바 18부터 기본이 UTF-8이라 `t2`의 `getBytes(StandardCharsets.UTF_8)`와 결과가 같습니다.
- **[28~33]** 007의 `t2`와 같은 빌더 호출입니다. 다만 `claims`에 `Map` 대신 [21]의 `Claims`를 넘깁니다.
- **[35]** `헤더.내용.서명` 문자열을 돌려줍니다.

**`AuthTokenServiceTest.java`**

```java
 3  import com.back.standard.util.Ut;
...
26      private final int expireSeconds = 60 * 60 * 24 * 365;
27      private final String secret = "abcdefghijklmnopqrstuvwxyz1234567890abcdefghijklmnopqrstuvwxyz1234567890";
...
39          long expireMillis = 1000L * expireSeconds;
40
41          byte[] keyBytes = secret.getBytes(StandardCharsets.UTF_8);
...
60      @Test
61      @DisplayName("Ut.jwt.toString 를 통해서 JWT 생성, {name=\"Paul\", age=23}")
62      void t3() {
63          String jwt = Ut.jwt.toString(
64                  secret,
65                  expireSeconds,
66                  Map.of("name", "Paul", "age", 23)
67          );
68
69          assertThat(jwt).isNotBlank();
70
71          System.out.println("jwt = " + jwt);
72      }
```

- **[3]** `Ut` import입니다. 한 줄이 생겨 아래 줄 번호가 1씩 밀렸습니다.
- **[26]** 만료 기간 1년을 **초 단위** 필드로 뺐습니다. `Ut.jwt.toString`이 초를 받기 때문입니다.
- **[27]** 시크릿 키 문자열도 필드로 뺐습니다. `t2`와 `t3`가 같은 키를 씁니다.
- **[39]** 전: `1000L * 60 * 60 * 24 * 365` → 후: `1000L * expireSeconds`. 값은 같습니다.
- **[41]** 전: 키 문자열을 직접 적음 → 후: `secret.getBytes(StandardCharsets.UTF_8)`. 값은 같습니다.
- **[62~67]** `t3`: `t2`와 같은 내용(`name`, `age`), 같은 키, 같은 기간으로 이번에는 `Ut.jwt.toString` **한 번의 호출**로 만듭니다.
- **[69~71]** 비어 있지 않은지 확인하고 출력합니다.

**테스트 결과**: `./gradlew test` 전체 통과 (28개, `t3` 추가).

**직접 확인**: `t2`(직접 만들기)와 `t3`(`Ut.jwt`)가 출력한 토큰이 **완전히 같았습니다.**

```
t2 jwt = eyJhbGciOiJIUzUxMiJ9.eyJhZ2UiOjIzLCJuYW1lIjoiUGF1bCIsImlhdCI6MTc5Njg4NzAwNywiZXhwIjoxODI4NDIzMDA3fQ.NHKvVEzScQqQjKX5RChr…
t3 jwt = eyJhbGciOiJIUzUxMiJ9.eyJhZ2UiOjIzLCJuYW1lIjoiUGF1bCIsImlhdCI6MTc5Njg4NzAwNywiZXhwIjoxODI4NDIzMDA3fQ.NHKvVEzScQqQjKX5RChr…
```

- 두 테스트가 **같은 초**(`iat` 1796887007)에 돌았고, 내용·키·만료 기간이 같습니다. HMAC 서명은 입력이 같으면 결과도 같으므로(랜덤 요소 없음) 토큰 전체가 같습니다. `Ut.jwt.toString`이 007의 직접 만들기와 **같은 일**을 한다는 증거입니다.
- 반대로 1초라도 늦게 만들면 `iat`·`exp`가 달라져 토큰도 달라집니다.

**결과 화면**: API는 바뀌지 않았으므로 **커밋 변경점**을 캡처했습니다.

![008 변경점](docs/images/008-diff.png)

## 커밋 009: `AuthTokenService.genAccessToken`, 회원 `id`·`username`을 담은 JWT 발급 (67~68강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/service/AuthTokenService.java` | `genAccessToken(Member)` 추가: 회원의 `id`, `username`을 담은 JWT를 1년 만료로 만듦 |
| `src/test/java/com/back/domain/member/member/service/AuthTokenServiceTest.java` | `MemberService` 주입, `genAccessToken` 테스트 `t4` 추가 |

### 67강 메모: 액세스 토큰 안에는 회원 정보가 들어 있어야 한다 (코드 커밋 없음)

로그인 후 글을 쓰는 흐름을 `apiKey` 방식과 액세스 토큰 방식으로 비교하면 다음과 같습니다.

| 단계 | `apiKey` 방식 | 액세스 토큰(JWT) 방식 |
|---|---|---|
| 로그인 | 회원 조회 → `apiKey` 돌려줌 | 회원 조회 → JWT를 만들어 돌려줌 |
| 글 작성 요청 | `Authorization`/쿠키로 `apiKey` 전달 | `Authorization`/쿠키로 JWT 전달 |
| 요청자 확인 | `SELECT … WHERE api_key = ?` | 서버가 JWT 서명을 검증하고 안의 `id`, `username`을 꺼냄 (**DB 조회 없음**) |
| 글 작성의 SQL | 2번 (`SELECT`, `INSERT`) | 1번 (`INSERT`) |

토큰만 보고 "누구인지" 알아야 하므로, **토큰 안에 회원을 알아볼 정보(`id`, `username`)를 넣어야** 합니다. 비밀번호 같은 민감한 정보는 넣지 않습니다(JWT 내용은 누구나 읽을 수 있음, 007 참고).

### 코드 상세 설명

> 줄 번호는 009 커밋 시점의 파일 기준입니다.

**`AuthTokenService.java`**

전 (008):

```java
1  package com.back.domain.member.member.service;
2
3  import org.springframework.stereotype.Service;
4
5  @Service
6  public class AuthTokenService {
7  }
```

후 (009):

```java
 3  import com.back.domain.member.member.entity.Member;
 4  import com.back.standard.util.Ut;
 5  import org.springframework.stereotype.Service;
 6
 7  import java.util.Map;
 8
 9  @Service
10  public class AuthTokenService {
11      public String genAccessToken(Member member) {
12          long id = member.getId();
13          String username = member.getUsername();
14
15          return Ut.jwt.toString(
16                  "abcdefghijklmnopqrstuvwxyz1234567890abcdefghijklmnopqrstuvwxyz1234567890",
17                  60 * 60 * 24 * 365,
18                  Map.of("id", id, "username", username)
19          );
20      }
21  }
```

- **[3~4], [7]** `Member`, `Ut`, `Map` import가 추가되었습니다. 그래서 클래스 선언이 [6] → [10]으로 밀렸습니다.
- **[11]** `genAccessToken`: 회원 한 명을 받아 그 회원의 **액세스 토큰**을 만들어 돌려줍니다. `gen`은 generate(생성)의 줄임입니다.
- **[12]** 회원 번호를 꺼냅니다. `BaseEntity`의 `id`는 `int`인데 `long` 변수에 담았으므로 자동으로 넓혀집니다(widening). 그래서 JWT에는 숫자 `3`으로 들어갑니다.
- **[13]** 아이디(`username`)를 꺼냅니다.
- **[15]** 008에서 만든 `Ut.jwt.toString`으로 토큰을 만듭니다. `AuthTokenService`는 jjwt를 직접 쓰지 않습니다(65강 설계).
- **[16]** 시크릿 키를 아직 코드에 그대로 적었습니다. 테스트의 `secret`과 같은 값입니다. 나중에 설정 파일로 옮겨야 할 부분입니다.
- **[17]** 만료 1년(초 단위)입니다. 액세스 토큰은 보통 짧게(15분~1시간) 하지만, 지금은 연습 단계라 강의대로 1년입니다.
- **[18]** 토큰 내용으로 `id`와 `username`만 넣습니다. 이 두 값이면 DB 없이도 요청자를 알 수 있습니다.

**`AuthTokenServiceTest.java`**

```java
 3  import com.back.domain.member.member.entity.Member;
...
25      @Autowired
26      private MemberService memberService;
27
28      @Autowired
29      private AuthTokenService authTokenService;
30
31      private final int expireSeconds = 60 * 60 * 24 * 365;
...
79      @Test
80      @DisplayName("authTokenService.genAccessToken(member);")
81      void t4() {
82          Member memberUser1 = memberService.findByUsername("user1").get();
83
84          String accessToken = authTokenService.genAccessToken(memberUser1);
85
86          assertThat(accessToken).isNotBlank();
87
88          System.out.println("accessToken = " + accessToken);
89      }
```

- **[3]** `Member` import입니다. 한 줄이 생겨 아래 줄 번호가 1씩 밀렸습니다.
- **[25~27]** 샘플 회원을 꺼내기 위해 `MemberService`를 주입합니다. 아래에 빈 줄이 하나 있습니다.
- **[30]** `authTokenService` 필드와 `expireSeconds` 필드 사이에 빈 줄이 하나 생겼습니다(모양만 바뀜).
- **[82]** `BaseInitData`가 만든 `user1`을 DB에서 꺼냅니다.
- **[84]** 그 회원의 액세스 토큰을 만듭니다.
- **[86]** 비어 있지 않은지 확인합니다.
- **[88]** 토큰을 출력해 내용을 눈으로 확인합니다.

**테스트 결과**: `./gradlew test` 전체 통과 (29개, `t4` 추가).

**직접 확인**: `t4`가 출력한 토큰의 가운데 부분(내용)을 Base64URL로 풀면 다음과 같습니다.

```
{"username":"user1","id":3,"iat":1796887854,"exp":1828423854}
```

`user1`의 번호(3)와 아이디가 들어 있습니다. 이 토큰만 있으면 서버는 DB를 보지 않고 "3번 회원 `user1`의 요청"임을 알 수 있습니다(검증은 다음 강의).

**결과 화면**: API는 바뀌지 않았으므로 **커밋 변경점**을 캡처했습니다.

![009 변경점](docs/images/009-diff.png)

## 커밋 010: JWT 검증과 payload 추출 테스트, `Ut.jwt.isValid` (69~70강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/standard/util/Ut.java` | `Ut.jwt.isValid(secret, jwtStr)` 추가: 서명·만료·형식이 모두 맞으면 `true`, 아니면 `false`. `SecretKey` import 추가 |
| `src/test/java/com/back/domain/member/member/service/AuthTokenServiceTest.java` | `t2`: 만든 토큰을 jjwt로 직접 검증하고 내용(payload)을 꺼내 비교. `t3`: 출력 대신 `Ut.jwt.isValid`가 `true`인지 확인 |

참고 코드는 69강(테스트에서 직접 검증)과 70강(`isValid` 유틸)을 나눴는데, 69강은 테스트만 바뀌고 둘 다 "JWT 검증" 개념이라 하나로 합쳤습니다.

### 검증이란

토큰을 받은 서버는 두 가지를 해야 합니다.

1. **믿을 수 있는 토큰인가**: `헤더.내용`으로 서명을 다시 계산해 붙어 온 서명과 같은지(위조 여부), `exp`가 지나지 않았는지(만료 여부), 형식이 JWT인지 확인합니다.
2. **누구인가**: 믿을 수 있으면 내용(payload)에서 `id`, `username`을 꺼냅니다.

jjwt의 `Jwts.parser().verifyWith(키).build().parseSignedClaims(토큰)`이 1번을 한꺼번에 하고, 하나라도 어긋나면 **예외**를 던집니다. 통과하면 `.getPayload()`로 2번의 내용을 얻습니다.

### 코드 상세 설명

> 줄 번호는 010 커밋 시점의 파일 기준입니다.

**`Ut.java`**

```java
 8  import javax.crypto.SecretKey;
...
39          public static boolean isValid(String secret, String jwtStr) {
40              SecretKey secretKey = Keys.hmacShaKeyFor(secret.getBytes());
41
42              try {
43                  Jwts.parser()
44                          .verifyWith(secretKey)
45                          .build()
46                          .parseSignedClaims(jwtStr);
47              } catch (Exception e) {
48                  return false;
49              }
50
51              return true;
52          }
```

- **[8]** `SecretKey` import입니다. 한 줄이 생겨 아래 줄 번호가 1씩 밀렸습니다. `verifyWith`는 `Key`가 아니라 `SecretKey`를 받기 때문에 필요합니다(`toString`의 `Key`는 그대로).
- **[39]** 시크릿 키와 검사할 토큰 문자열을 받아 `true`/`false`를 돌려줍니다.
- **[40]** `toString`([27])과 **같은 방법**으로 키를 만듭니다. 만들 때와 같은 키여야 서명이 맞습니다.
- **[43]** `Jwts.parser()`: 토큰을 읽는 파서 빌더를 시작합니다.
- **[44]** `verifyWith(secretKey)`: 이 키로 서명을 검증하라고 설정합니다.
- **[45]** 파서를 완성합니다.
- **[46]** `parseSignedClaims`: 토큰을 쪼개고, 서명을 다시 계산해 비교하고, `exp`를 지금 시각과 비교합니다. 결과는 쓰지 않고 **예외가 나는지만** 봅니다.
- **[47~48]** 어떤 이유로든(위조 `SignatureException`, 만료 `ExpiredJwtException`, 형식 오류 `MalformedJwtException` 등) 예외가 나면 `false`입니다. 이유를 구분하지 않고 "못 믿는 토큰"으로 묶습니다.
- **[51]** 예외 없이 지나가면 `true`입니다.

**`AuthTokenServiceTest.java`**

```java
 5  import io.jsonwebtoken.Claims;
...
18  import java.util.LinkedHashMap;
...
43      @DisplayName("jjwt 최신 방식으로 JWT 생성, {name=\"Paul\", age=23}, 그리고 payload 추출")
...
55          Map<String, Object> payload = Map.of(
56                  "name", "Paul",
57                  "age", 23
58          );
59
60          String jwt = Jwts.builder()
61                  .claims(payload) // 내용
...
69          // 키가 유효한지 테스트
70          Claims claims = Jwts.parser()
71                  .verifyWith(secretKey)
72                  .build()
73                  .parseSignedClaims(jwt)
74                  .getPayload();
75
76          Map<String, Object> parsedPayload = new LinkedHashMap<>(claims);
77
78          assertThat(parsedPayload)
79                  .containsAllEntriesOf(payload);
80      }
...
83      @DisplayName("Ut.jwt.toString 를 통해서 JWT 생성, {name=\"Paul\", age=23}, 그리고 jwt 유효성 체크")
...
93          assertThat(
94                  Ut.jwt.isValid(secret, jwt)
95          )
96                  .isTrue();
```

- **[5]** `Claims`(해석된 내용) import, **[18]** `LinkedHashMap` import입니다. 각각 한 줄씩 생겨 아래 줄 번호가 밀렸습니다.

`t2` (jjwt로 직접 검증)

- **[43]** 이름 끝에 "그리고 payload 추출"을 붙였습니다.
- **[55~58]** 전에는 `.claims(Map.of(...))` 안에 바로 썼던 내용을 `payload` 변수로 뺐습니다. 나중에 꺼낸 내용과 **비교**하려고 기억해 둡니다.
- **[61]** 전: `.claims(Map.of("name", "Paul", "age", 23))` → 후: `.claims(payload)`. 같은 값입니다.
- **[69~74]** 전에는 `System.out.println("jwt = " + jwt);`로 출력만 했습니다. 이제는 같은 키로 검증하고 내용을 꺼냅니다. 위조나 만료라면 [73]에서 예외가 나서 테스트가 실패합니다.
- **[76]** `Claims`는 `Map`이지만 jjwt 전용 객체라, 보통 `Map`인 `LinkedHashMap`으로 복사합니다(넣은 순서 유지).
- **[78~79]** 꺼낸 내용에 처음 넣은 `name`, `age`가 **모두 그대로** 들어 있는지 확인합니다. 꺼낸 내용에는 `iat`, `exp`도 있으므로 "같다(`isEqualTo`)"가 아니라 "모두 포함한다(`containsAllEntriesOf`)"로 비교합니다.

`t3` (`Ut.jwt.isValid`로 검증)

- **[83]** 이름 끝에 "그리고 jwt 유효성 체크"를 붙였습니다.
- **[93~96]** 전에는 `System.out.println("jwt = " + jwt);`였습니다. 이제 `Ut.jwt.toString`으로 만든 토큰을 같은 `secret`으로 `Ut.jwt.isValid` 하면 `true`여야 합니다. 만들기와 검증이 짝이 맞는지 확인합니다.

**테스트 결과**: `./gradlew test` 전체 통과 (29개, 개수는 그대로이고 `t2`, `t3`가 검증까지 하도록 바뀜).

**직접 확인**: 참고 코드의 테스트는 "유효한 토큰 → `true`"만 봅니다. 나머지 경우가 정말 `false`인지 임시 테스트로 확인하고 커밋 전에 지웠습니다.

| 넣은 토큰 | `Ut.jwt.isValid` |
|---|---|
| 정상 토큰 | `true` |
| 내용을 `{"username":"user1","id":1}`로 바꾸고 원래 서명을 붙인 토큰 (위조) | `false` |
| 정상 토큰을 다른 키로 검사 | `false` |
| 만료 시간이 -1초인 토큰 (이미 만료) | `false` |
| `"abc"` (JWT 형식 아님) | `false` |

**결과 화면**: API는 바뀌지 않았으므로 **커밋 변경점**을 캡처했습니다.

![010 변경점](docs/images/010-diff.png)

## 커밋 011: 토큰에서 내용 꺼내기, `Ut.jwt.payload`·`AuthTokenService.payload` (71~72강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/standard/util/Ut.java` | `Ut.jwt.payload(secret, jwtStr)` 추가: 검증을 통과하면 내용을 `Map`으로, 아니면 `null`. `LinkedHashMap` import 추가 |
| `src/main/java/com/back/domain/member/member/service/AuthTokenService.java` | 시크릿·만료 기간을 필드로 뺌, `payload(accessToken)` 추가: 액세스 토큰에서 `id`, `username`만 꺼냄 |
| `src/test/java/com/back/domain/member/member/service/AuthTokenServiceTest.java` | `t3`: `Ut.jwt.payload`로 꺼낸 내용 비교. `t4`: `authTokenService.payload`로 꺼낸 `id`, `username`이 회원과 같은지 비교 |

참고 코드는 71강(`Ut.jwt.payload`)과 72강(`AuthTokenService.payload`)을 나눴는데, 둘 다 "토큰에서 내용 꺼내기"를 층만 달리 만드는 일이라 하나로 합쳤습니다.

### 두 층으로 나누는 이유

```
AuthTokenService.payload(accessToken)   ← 우리 서비스의 규칙: 액세스 토큰에는 id, username이 있다
        ↓
Ut.jwt.payload(secret, jwtStr)          ← 일반 도구: 어떤 JWT든 검증하고 내용 전체를 Map으로
        ↓
jjwt
```

- `Ut.jwt.payload`는 시크릿을 받아 **아무 JWT나** 해석하는 일반 도구입니다. 무엇이 들어 있는지는 모릅니다.
- `AuthTokenService.payload`는 **우리 액세스 토큰**만 다룹니다. 시크릿을 스스로 알고, 필요한 `id`, `username`만 골라 타입을 맞춰 돌려줍니다. 앞으로 `Rq` 같은 곳은 이 메서드만 부르면 됩니다.

### 코드 상세 설명

> 줄 번호는 011 커밋 시점의 파일 기준입니다.

**`Ut.java`**

```java
11  import java.util.LinkedHashMap;
...
55          public static Map<String, Object> payload(String secret, String jwtStr) {
56              SecretKey secretKey = Keys.hmacShaKeyFor(secret.getBytes());
57
58              try {
59                  return new LinkedHashMap<>(
60                          Jwts.parser()
61                                  .verifyWith(secretKey)
62                                  .build()
63                                  .parseSignedClaims(jwtStr)
64                                  .getPayload()
65                  );
66              } catch (Exception e) {
67                  return null;
68              }
69          }
```

- **[11]** `LinkedHashMap` import입니다. 한 줄이 생겨 아래 줄 번호가 1씩 밀렸습니다.
- **[55]** 시크릿과 토큰을 받아 내용을 `Map<String, Object>`로 돌려줍니다. 값의 타입이 제각각(숫자, 문자열 등)이라 `Object`입니다.
- **[56]** `toString`·`isValid`와 같은 방법으로 키를 만듭니다.
- **[60~63]** `isValid`([43~46])와 같은 검증입니다. 위조·만료·형식 오류면 예외가 납니다.
- **[64]** 통과하면 `getPayload()`로 내용(`Claims`)을 꺼냅니다.
- **[59]** jjwt 전용 `Claims` 대신 보통의 `LinkedHashMap`으로 복사해 돌려줍니다. 부르는 쪽이 jjwt를 몰라도 되게 하려는 것입니다(010의 테스트 `t2` [76]과 같은 방법).
- **[66~67]** 검증에 실패하면 `null`입니다. "내용을 믿을 수 없음"을 `null`로 알립니다.

**`AuthTokenService.java`**

전 (010):

```java
10  public class AuthTokenService {
11      public String genAccessToken(Member member) {
...
15          return Ut.jwt.toString(
16                  "abcdefghijklmnopqrstuvwxyz1234567890abcdefghijklmnopqrstuvwxyz1234567890",
17                  60 * 60 * 24 * 365,
18                  Map.of("id", id, "username", username)
19          );
```

후 (011):

```java
10  public class AuthTokenService {
11      private final int expireSeconds = 60 * 60 * 24 * 365;
12      private final String secret = "abcdefghijklmnopqrstuvwxyz1234567890abcdefghijklmnopqrstuvwxyz1234567890";
13
14      public String genAccessToken(Member member) {
...
18          return Ut.jwt.toString(
19                  secret,
20                  expireSeconds,
21                  Map.of("id", id, "username", username)
22          );
23      }
24
25      public Map<String, Object> payload(String accessToken) {
26          Map<String, Object> parsedPayload = Ut.jwt.payload(secret, accessToken);
27
28          if (parsedPayload == null) return null;
29
30          int id = (int) parsedPayload.get("id");
31          String username = (String) parsedPayload.get("username");
32
33          return Map.of("id", id, "username", username);
34      }
```

- **[11~12]** 만료 기간과 시크릿을 필드로 뺐습니다. 만들기(`genAccessToken`)와 꺼내기(`payload`)가 **같은 시크릿**을 써야 하므로 한 곳에 둡니다. 그래서 `genAccessToken`이 [11] → [14]로 밀렸습니다.
- **[19~20]** 전: 문자열과 숫자를 직접 적음([16~17]) → 후: 필드 `secret`, `expireSeconds`. 값은 같습니다.
- **[25]** 액세스 토큰을 받아 `id`, `username`이 든 `Map`을 돌려줍니다.
- **[26]** `Ut.jwt.payload`로 검증하고 내용 전체를 꺼냅니다.
- **[28]** 검증에 실패했으면(`null`) 그대로 `null`을 돌려줍니다. 아래 [30]에서 `null.get(...)`으로 터지지 않게 막습니다.
- **[30]** `id`를 `int`로 꺼냅니다. JSON에는 `int`/`long` 구분이 없어서, Jackson은 읽을 때 **들어가는 가장 작은 타입**(`Integer`)을 고릅니다. 만들 때 `long`으로 넣었어도 꺼내면 `Integer`라서 `(int)` 캐스팅이 됩니다. `BaseEntity.id`도 `int`라 맞습니다.
- **[31]** `username`은 문자열로 꺼냅니다.
- **[33]** `iat`, `exp` 같은 JWT 관리용 값은 버리고 우리가 쓰는 두 값만 돌려줍니다.

**`AuthTokenServiceTest.java`**

```java
 83      @DisplayName("Ut.jwt.toString 를 통해서 JWT 생성, {name=\"Paul\", age=23}, 그리고 jwt 유효성 체크, 그리고 payload 추출")
 84      void t3() {
 85          Map<String, Object> payload = Map.of("name", "Paul", "age", 23);
 86
 87          String jwt = Ut.jwt.toString(
 88                  secret,
 89                  expireSeconds,
 90                  payload
 91          );
...
100          Map<String, Object> parsedPayload = Ut.jwt.payload(secret, jwt);
101
102          assertThat(parsedPayload).containsAllEntriesOf(payload);
103      }
...
106      @DisplayName("authTokenService.genAccessToken(member); authTokenService.payload(accessToken);")
...
116          Map<String, Object> parsedPayload = authTokenService.payload(accessToken);
117
118          assertThat(parsedPayload)
119                  .containsAllEntriesOf(
120                          Map.of(
121                                  "id", memberUser1.getId(),
122                                  "username", memberUser1.getUsername()
123                          )
124                  );
```

`t3`

- **[83]** 이름 끝에 "그리고 payload 추출"을 붙였습니다.
- **[85]** 넣을 내용을 `payload` 변수로 뺐습니다. 나중에 비교하는 데 씁니다. 한 줄과 빈 줄이 생겨 아래가 2줄 밀렸습니다.
- **[90]** 전: `Map.of("name", "Paul", "age", 23)` → 후: `payload`. 같은 값입니다.
- **[100~102]** `Ut.jwt.payload`로 꺼낸 내용에 `name`, `age`가 그대로 있는지 확인합니다. `iat`, `exp`도 있으므로 `containsAllEntriesOf`로 비교합니다.

`t4`

- **[106]** 이름에 `authTokenService.payload(accessToken);`을 붙였습니다.
- **[116]** `user1`의 액세스 토큰에서 내용을 꺼냅니다.
- **[118~124]** 꺼낸 `id`, `username`이 실제 회원의 값(3, `user1`)과 같은지 확인합니다. **만들기 → 꺼내기** 한 바퀴가 맞는지 보는 테스트입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (29개, `t3`, `t4`가 꺼내기까지 하도록 바뀜).

**직접 확인** (임시 테스트로 확인하고 커밋 전에 지웠습니다)

| 확인 | 결과 |
|---|---|
| `id`를 `3L`(`Long`)로 넣고 `Ut.jwt.payload`로 꺼냄 | `{username=user1, id=3, iat=…, exp=…}`, `id`의 타입은 `Integer` |
| 다른 키로 `Ut.jwt.payload` | `null` |
| `"abc"`로 `Ut.jwt.payload` | `null` |

**결과 화면**: API는 바뀌지 않았으므로 **커밋 변경점**을 캡처했습니다.

![011 변경점](docs/images/011-diff.png)

## 커밋 012: JWT 시크릿 키와 액세스 토큰 만료 기간을 설정 파일에서 관리 (73강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/resources/application.yaml` | `custom.jwt.secretKey`(108글자), `custom.accessToken.expirationSeconds`(`#{60*20}` = 20분) 추가 |
| `src/main/java/com/back/domain/member/member/service/AuthTokenService.java` | 코드에 직접 적었던 시크릿·만료 기간을 `@Value`로 설정 파일에서 받음 |
| `src/test/java/com/back/domain/member/member/service/AuthTokenServiceTest.java` | 테스트도 같은 설정값을 `@Value`로 받음 |

### 왜 설정 파일로 빼나

- **한 곳에서 관리**: 시크릿 키가 `AuthTokenService`와 테스트에 똑같이 두 번 적혀 있었습니다. 하나만 바꾸면 테스트가 다른 키로 토큰을 검사하게 됩니다. 설정 파일 한 곳에 두고 둘 다 거기서 읽습니다.
- **코드를 고치지 않고 바꾸기**: 만료 기간, 키는 환경(개발/운영)마다 다를 수 있습니다. 설정 파일 값은 프로필별 파일(`application-prod.yaml`)이나 환경 변수로 덮어쓸 수 있습니다.
- **만료 기간을 액세스 토큰답게**: 1년 → **20분**으로 줄였습니다. 액세스 토큰은 폐기할 수 없으니 짧게 둡니다(60강).
- 다만 지금은 시크릿이 `application.yaml`에 그대로 있어서 git에 올라갑니다. 연습용이라 괜찮지만, 실제 서비스라면 운영 키는 저장소 밖(환경 변수, 비밀 저장소)에 두어야 합니다.

### 코드 상세 설명

> 줄 번호는 012 커밋 시점의 파일 기준입니다.

**`application.yaml`**

```yaml
27      org.springframework.transaction.interceptor: TRACE
28  custom:
29    jwt:
30      secretKey: abcdefghijklmnopqrstuvwxyz0123456789abcdefghijklmnopqrstuvwxyz0123456789abcdefghijklmnopqrstuvwxyz0123456789
31    accessToken:
32      expirationSeconds: "#{60*20}"
```

- **[27]** 바뀌지 않았지만, 파일 끝에 줄바꿈이 없던 것을 추가해서 diff에 바뀐 줄로 나옵니다.
- **[28]** `custom`: 스프링이 정한 설정이 아니라 **우리가 만든 설정**을 모아 두는 최상위 이름입니다. 스프링 설정(`spring.…`)과 섞이지 않게 합니다.
- **[29~30]** `custom.jwt.secretKey`: JWT 서명 키입니다. 108글자(864비트)라 HS512에 충분합니다. 이전 코드의 키(72글자)와 **다른 값**입니다.
- **[31~32]** `custom.accessToken.expirationSeconds`: 액세스 토큰 만료 기간(초)입니다. `#{60*20}`은 SpEL(스프링 표현식)이라 `@Value`로 읽을 때 계산되어 `1200`이 됩니다. `60*20`처럼 적으면 "20분"이라는 뜻이 잘 보입니다. `#`이 YAML에서 주석 기호라서 따옴표로 감쌌습니다.

**`AuthTokenService.java`**

전 (011):

```java
10  public class AuthTokenService {
11      private final int expireSeconds = 60 * 60 * 24 * 365;
12      private final String secret = "abcdefghijklmnopqrstuvwxyz1234567890abcdefghijklmnopqrstuvwxyz1234567890";
```

후 (012):

```java
 5  import org.springframework.beans.factory.annotation.Value;
...
11  public class AuthTokenService {
12      @Value("${custom.accessToken.expirationSeconds}")
13      private int expireSeconds;
14
15      @Value("${custom.jwt.secretKey}")
16      private String secret;
```

- **[5]** `@Value` import입니다. 한 줄이 생겨 아래 줄 번호가 1씩 밀렸습니다.
- **[12~13]** `@Value("${…}")`: 스프링이 빈을 만들 때 설정 파일의 그 값을 필드에 넣어 줍니다. 문자열 `"#{60*20}"`이 SpEL로 계산되고 `int`로 바뀌어 `1200`이 됩니다.
- **[15~16]** 시크릿 키도 같은 방법으로 받습니다.
- `final`을 뺐습니다. `final` 필드는 객체가 만들어질 때 값이 정해져야 하는데, `@Value` 필드 주입은 객체를 만든 **뒤에** 값을 넣기 때문입니다.
- 아래 `genAccessToken`, `payload`는 이 필드를 그대로 쓰므로 바뀌지 않았습니다.

**`AuthTokenServiceTest.java`**

전 (011):

```java
34      private final int expireSeconds = 60 * 60 * 24 * 365;
35      private final String secret = "abcdefghijklmnopqrstuvwxyz1234567890abcdefghijklmnopqrstuvwxyz1234567890";
```

후 (012):

```java
11  import org.springframework.beans.factory.annotation.Value;
...
34      @Value("${custom.accessToken.expirationSeconds}")
35      private int expireSeconds;
36
37      @Value("${custom.jwt.secretKey}")
38      private String secret;
```

- **[11]** `@Value` import입니다.
- **[34~38]** 테스트도 `@SpringBootTest`라 스프링이 값을 넣어 줍니다. 이제 `t2`, `t3`는 `AuthTokenService`와 **같은 키, 같은 기간**으로 토큰을 만들고 검사합니다.

**테스트 결과**: `./gradlew test` 전체 통과 (29개).

**직접 확인** (임시 테스트로 확인하고 커밋 전에 지웠습니다)

| 확인 | 결과 |
|---|---|
| `user1` 액세스 토큰의 `exp - iat` | `1200`초 (= 20분, `#{60*20}`이 계산됨) |
| 새 토큰을 **예전 코드의 키**로 `Ut.jwt.isValid` | `false` (설정 파일의 새 키로 서명되었음) |
| 꺼낸 `exp`의 타입 | `Long` (011의 `id`는 `Integer`였음. 숫자 타입은 꺼내는 쪽이 정하므로 `Number`로 받는 것이 안전) |

**결과 화면**: API는 바뀌지 않았으므로 **커밋 변경점**을 캡처했습니다.

![012 변경점](docs/images/012-diff.png)

## 커밋 013: 로그인 시 액세스 토큰도 발급(응답 + 쿠키), 로그아웃 시 삭제 (74강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | 로그인 응답에 `accessToken` 필드 추가, `accessToken` 쿠키 설정. 로그아웃에서 `accessToken` 쿠키도 삭제 |
| `src/main/java/com/back/domain/member/member/service/MemberService.java` | `AuthTokenService`를 주입받고 `genAccessToken(member)` 추가 |
| `src/main/java/com/back/domain/member/member/service/AuthTokenService.java` | `genAccessToken`, `payload`의 `public` 제거 (같은 패키지에서만 사용) |
| `src/test/java/com/back/domain/member/member/controller/ApiV1MemberControllerTest.java` | 로그인(`t2`): 응답의 `accessToken`과 `accessToken` 쿠키 확인. 로그아웃(`t5`): `accessToken` 삭제 쿠키 확인 |

참고 코드는 74강을 테스트 커밋과 구현 커밋으로 나눴는데, 하나로 합쳤습니다. 참고 코드 테스트에서 `accessToken` 쿠키 블록이 `apiKeyCookie.isHttpOnly()`를 검사하는 실수가 있어서 `accessTokenCookie.isHttpOnly()`로 바로잡았습니다.

### 무엇이 달라지나

로그인하면 이제 **두 가지 토큰**을 받습니다.

| 토큰 | 수명 | 서버 확인 방법 | 앞으로의 역할 |
|---|---|---|---|
| `apiKey` | 회원이 있는 동안 | DB 조회 | 리프레시 토큰 (액세스 토큰이 만료되면 새로 받는 데 씀) |
| `accessToken` (JWT) | 20분 (012) | 서명 검증, DB 조회 없음 | 평소 요청 인증 |

둘 다 응답 본문과 `HttpOnly` 쿠키로 줍니다. 본문은 Postman·앱처럼 쿠키를 안 쓰는 클라이언트용, 쿠키는 브라우저용입니다. **아직 인증(`Rq.getActor()`)은 `apiKey`로만 합니다.** 액세스 토큰으로 인증하는 것은 다음 단계입니다.

### `AuthTokenService`는 `MemberService`만 쓰게

65강 설계대로 컨트롤러는 `AuthTokenService`를 직접 모르고 `MemberService.genAccessToken`을 부릅니다. 이를 강제하려고 `AuthTokenService`의 두 메서드에서 `public`을 빼서 **같은 패키지**(`…member.service`)에서만 부를 수 있게 했습니다. 다른 패키지(컨트롤러)에서 부르면 컴파일 오류가 납니다. 테스트(`AuthTokenServiceTest`)도 같은 패키지라 계속 부를 수 있습니다.

### 코드 상세 설명

> 줄 번호는 013 커밋 시점의 파일 기준입니다.

**`ApiV1MemberController.java`**

전 (012):

```java
73      public record MemberLoginResBody(
74              MemberDto item,
75              String apiKey
76      ) {
...
90          rq.setCookie("apiKey", member.getApiKey());
91
92          return new RsData<>(
...
96                          new MemberDto(member),
97                          member.getApiKey()
98                  )
...
104          rq.deleteCookie("apiKey");
```

후 (013):

```java
 73      public record MemberLoginResBody(
 74              MemberDto item,
 75              String apiKey,
 76              String accessToken
 77      ) {
...
 91          String accessToken = memberService.genAccessToken(member);
 92
 93          rq.setCookie("apiKey", member.getApiKey());
 94          rq.setCookie("accessToken", accessToken);
 95
 96          return new RsData<>(
 97                  "200-1",
 98                  "%s님 환영합니다.".formatted(member.getName()),
 99                  new MemberLoginResBody(
100                          new MemberDto(member),
101                          member.getApiKey(),
102                          accessToken
103                  )
104          );
...
109          rq.deleteCookie("apiKey");
110          rq.deleteCookie("accessToken");
```

- **[75~76]** 로그인 응답 레코드에 `accessToken` 필드를 추가했습니다. `apiKey` 뒤에 쉼표가 붙었습니다. 응답 JSON의 `data`에 `"accessToken": "…"`이 생깁니다.
- **[91]** 아이디·비밀번호 확인을 통과한 뒤 이 회원의 액세스 토큰을 만듭니다. 컨트롤러는 `AuthTokenService`가 아니라 `MemberService`에 부탁합니다.
- **[93]** `apiKey` 쿠키(바뀌지 않음).
- **[94]** `accessToken` 쿠키도 같은 `setCookie`로 만듭니다. 그래서 `Path=/`, `HttpOnly`가 똑같이 붙습니다(006에서 쿠키 만들기를 한 곳에 모은 덕분).
- **[101~102]** 응답 본문에 `apiKey` 다음으로 `accessToken`을 넣습니다.
- **[110]** 로그아웃에서 `accessToken` 쿠키도 지웁니다. 하나라도 남으면 브라우저가 계속 그 토큰을 보내게 됩니다.
- 위에서 줄이 늘어 아래 줄 번호가 밀렸습니다(레코드 +1, 로그인 +3, 로그아웃 +1).

**`MemberService.java`**

```java
13  public class MemberService {
14      private final AuthTokenService authTokenService;
15      private final MemberRepository memberRepository;
...
40      public String genAccessToken(Member member) {
41          return authTokenService.genAccessToken(member);
42      }
```

- **[14]** `AuthTokenService`를 주입받습니다. `@RequiredArgsConstructor`가 `final` 필드를 생성자 매개변수로 만들어 줍니다.
- **[40~42]** 액세스 토큰 만들기를 `AuthTokenService`에 넘깁니다. 바깥(컨트롤러)에서 보면 "회원 서비스가 토큰을 만들어 준다"는 하나의 창구입니다.

**`AuthTokenService.java`**

```java
18      String genAccessToken(Member member) {
...
29      Map<String, Object> payload(String accessToken) {
```

- **[18], [29]** 전에는 `public`이었습니다. 접근 제한자를 빼면 **패키지 전용**(package-private)이 되어 `com.back.domain.member.member.service` 안에서만 부를 수 있습니다.

**`ApiV1MemberControllerTest.java`**

```java
 96                  .andExpect(jsonPath("$.data.accessToken").isNotEmpty())
...
104                              Cookie accessTokenCookie = result.getResponse().getCookie("accessToken");
105                              assertThat(accessTokenCookie.getValue()).isNotBlank();
106                              assertThat(accessTokenCookie.getPath()).isEqualTo("/");
107                              assertThat(accessTokenCookie.isHttpOnly()).isTrue();
...
190                      Cookie accessTokenCookie = result.getResponse().getCookie("accessToken");
191                      assertThat(accessTokenCookie.getValue()).isEmpty();
192                      assertThat(accessTokenCookie.getMaxAge()).isEqualTo(0);
193                      assertThat(accessTokenCookie.getPath()).isEqualTo("/");
194                      assertThat(accessTokenCookie.isHttpOnly()).isTrue();
```

- **[96]** 로그인(`t2`): 응답 `data.accessToken`이 비어 있지 않은지 봅니다. 값은 실행 시각에 따라 달라지므로 정확한 값은 비교하지 않습니다.
- **[103~107]** 로그인: `accessToken` 쿠키가 있고, 값이 있고, `Path=/`, `HttpOnly`인지 봅니다. 앞에 빈 줄 하나가 있습니다.
- **[189~194]** 로그아웃(`t5`): `accessToken` 삭제 쿠키(빈 값, `maxAge` 0, `Path=/`, `HttpOnly`)가 오는지 봅니다. `apiKey` 검사와 같은 모양입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (29개). 구현 전에 테스트만 먼저 돌려 보면 `로그인`은 [96]에서 `No value at JSON path "$.data.accessToken"`, `로그아웃`은 [191]에서 `accessTokenCookie`가 `null`이라 `NullPointerException`으로 실패했습니다.

**직접 확인** (실제 응답 헤더)

| | 전 (012) | 후 (013) |
|---|---|---|
| 로그인 | `Set-Cookie: apiKey=user1; Path=/; HttpOnly` | 위 + `Set-Cookie: accessToken=eyJhbGciOiJIUzUxMiJ9.…; Path=/; HttpOnly` |
| 로그아웃 | `apiKey=; Expires=…1970…; Path=/; HttpOnly` | 위 + `accessToken=; Expires=…1970…; Path=/; HttpOnly` |

**결과 화면**: Swagger UI에서 `user1`로 `POST /api/v1/members/login` 실행.

| 전 (012) | 후 (013) |
|---|---|
| `data`: `item`, `apiKey` | `data`: `item`, `apiKey`, **`accessToken`** |

전:

![013 전](docs/images/013-login-before.png)

후:

![013 후](docs/images/013-login.png)

## 커밋 014: `getActor`가 `accessToken`을 먼저 쓰고, 안 되면 `apiKey`로 (75강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | 헤더(`Bearer {apiKey} {accessToken}`)나 쿠키에서 `accessToken`도 읽음. `accessToken`이 유효하면 그 안의 `id`로 회원을 찾고, 아니면 전처럼 `apiKey`로 찾음 |
| `src/main/java/com/back/domain/member/member/service/MemberService.java` | `payload(accessToken)`(→ `AuthTokenService`), `findById(id)` 추가, `Map` import |

### 인증 규칙

- **`apiKey`는 필수, `accessToken`은 선택**입니다. `apiKey`가 없으면 `accessToken`이 있어도 `401-1`입니다.
- 둘 다 있으면 **`accessToken`을 먼저** 봅니다. 유효하면(서명·만료 통과) 토큰 안의 `id`로 회원을 찾습니다.
- `accessToken`이 없거나, 위조·만료로 유효하지 않으면 **`apiKey`로** 찾습니다. 그래서 20분이 지나 액세스 토큰이 만료되어도 `apiKey`로 계속 인증됩니다(나중에 이때 새 액세스 토큰을 다시 발급하게 됩니다).
- 헤더로 보낼 때는 `Authorization: Bearer {apiKey} {accessToken}`처럼 **공백으로 두 값을 이어** 보냅니다. 쿠키는 커밋 013부터 로그인 때 둘 다 설정됩니다.

### 75강 메모: 왜 `AuthTokenService`를 `MemberService` 뒤에 숨기나

- 다른 클래스(`Rq`, 컨트롤러)가 `AuthTokenService`의 존재를 몰라도 되게 해서 **전체 복잡도를 낮추려는** 강사의 설계입니다. 이미 모두가 아는 `MemberService` 하나만 쓰면 됩니다.
- 그렇다고 토큰 코드를 `MemberService`로 다 옮기면 `MemberService`가 너무 커지고 한 클래스가 여러 책임을 지게 됩니다(단일 책임 원칙 위반). 그래서 클래스는 나누고, `AuthTokenService`의 메서드는 패키지 전용으로 두고(013), `MemberService`가 한 줄로 넘겨줍니다.
- 꼭 이렇게 해야 하는 것은 아닙니다.

### 코드 상세 설명

> 줄 번호는 014 커밋 시점의 파일 기준입니다.

**`Rq.java`**

전 (013):

```java
22      public Member getActor() {
23          String apiKey;
...
31              apiKey = headerAuthorization.substring("Bearer ".length()).trim();
32          } else {
33              apiKey = getCookieValue("apiKey", "");
34          }
...
39          Member member = memberService
40                  .findByApiKey(apiKey)
41                  .orElseThrow(() -> new ServiceException("401-3", "API 키가 유효하지 않습니다."));
```

후 (014):

```java
13  import java.util.Map;
...
23      public Member getActor() {
24          String apiKey;
25          String accessToken;
...
33              String[] headerAuthorizationBits = headerAuthorization.split(" ", 3);
34
35              apiKey = headerAuthorizationBits[1];
36              accessToken = headerAuthorizationBits.length == 3 ? headerAuthorizationBits[2] : "";
37          } else {
38              apiKey = getCookieValue("apiKey", "");
39              accessToken = getCookieValue("accessToken", "");
40          }
41
42          if (apiKey.isBlank())
43              throw new ServiceException("401-1", "로그인 후 이용해주세요.");
44
45          Member member = null;
46
47          if (!accessToken.isBlank()) {
48              Map<String, Object> payload = memberService.payload(accessToken);
49
50              if (payload != null) {
51                  int id = (int) payload.get("id");
52                  member = memberService.findById(id) // 임시코드, 추후 DB 조회 없이 회원객체 생성할 예정
53                          .orElse(null);
54              }
55          }
56
57          if (member == null) {
58              member = memberService
59                      .findByApiKey(apiKey)
60                      .orElseThrow(() -> new ServiceException("401-3", "API 키가 유효하지 않습니다."));
61          }
62
63          return member;
```

- **[13]** `Map` import입니다. 한 줄이 생겨 아래 줄 번호가 1씩 밀렸습니다.
- **[25]** `accessToken` 변수를 추가합니다. 아래 `if`/`else` 두 갈래에서 반드시 값이 정해집니다.
- **[33]** 전([31])에는 `Bearer ` 뒤 전부를 `apiKey`로 썼습니다. 이제 공백 기준으로 **최대 3조각**으로 나눕니다. `"Bearer user1 eyJ…"` → `["Bearer", "user1", "eyJ…"]`. 3으로 제한해서 세 번째 조각 뒤에 공백이 더 있어도 더 쪼개지 않습니다.
- **[35]** 두 번째 조각이 `apiKey`입니다. `[28~31]`의 `startsWith("Bearer ")` 검사를 통과했으므로 조각은 최소 2개라 `[1]`이 항상 있습니다. 전의 `.trim()`은 없어졌습니다.
- **[36]** 조각이 3개면 세 번째가 `accessToken`, 아니면(`Bearer user1`처럼 `apiKey`만) 빈 문자열입니다. 그래서 전처럼 `apiKey`만 보내도 됩니다.
- **[39]** 헤더가 없으면 쿠키에서 `accessToken`도 읽습니다(013에서 로그인 때 설정됨).
- **[42~43]** 바뀌지 않았습니다. 여기가 "`apiKey`는 필수"입니다. `accessToken`만 있어도 여기서 `401-1`입니다.
- **[45]** 아직 회원을 못 찾았다는 뜻으로 `null`에서 시작합니다.
- **[47]** `accessToken`이 있을 때만 시도합니다.
- **[48]** `MemberService.payload` → `AuthTokenService.payload` → `Ut.jwt.payload`로 검증하고 `id`, `username`을 꺼냅니다. 위조·만료면 `null`입니다.
- **[50~53]** 유효하면 토큰의 `id`로 회원을 찾습니다. 주석대로 **임시 코드**입니다. 지금은 `findById`로 DB를 조회하므로 아직 DB 조회가 줄지 않습니다. 나중에 토큰의 `id`, `username`만으로 회원 객체를 만들어 DB 조회를 없앨 예정입니다. 회원이 지워졌으면 `orElse(null)`로 `null`입니다.
- **[57~61]** 토큰으로 못 찾았으면(토큰 없음, 무효, 회원 없음) 전처럼 `apiKey`로 찾고, 그래도 없으면 `401-3`입니다.

**`MemberService.java`**

```java
 9  import java.util.Map;
...
45      public Map<String, Object> payload(String accessToken) {
46          return authTokenService.payload(accessToken);
47      }
48
49      public Optional<Member> findById(int id) {
50          return memberRepository.findById(id);
51      }
```

- **[9]** `Map` import입니다.
- **[45~47]** `Rq`는 `AuthTokenService`를 모르므로(그리고 패키지가 달라 부를 수도 없으므로) `MemberService`가 대신 넘겨 줍니다. `genAccessToken`([41~43])과 같은 모양입니다.
- **[49~51]** 회원 번호로 찾기입니다. `MemberRepository`는 `JpaRepository`라 `findById`를 이미 가지고 있습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (29개). 기존 테스트는 모두 `Bearer {apiKey}`나 `apiKey` 쿠키만 보내서 `[36]`·`[39]`에서 `accessToken`이 빈 값이 되고, 전과 똑같이 `apiKey`로 인증됩니다.

**직접 확인** (`bootRun` 후 `GET /api/v1/members/me`, 로그에서 회원 조회 조건 확인)

| 보낸 값 | 전 (013) | 후 (014) | 후: 회원 조회 SQL |
|---|---|---|---|
| `Bearer user1` | 200 유저1 | 200 유저1 | `where api_key=?` |
| `Bearer user1 {user1 토큰}` | **401-3** (전에는 `user1 eyJ…` 전체를 `apiKey`로 봄) | **200 유저1** | `where id=?` |
| `Bearer user1 {망가진 토큰}` | 401-3 | 200 유저1 | `where api_key=?` (토큰 무효 → `apiKey`) |
| `Bearer wrong {user1 토큰}` | - | 200 유저1 | `where id=?` (토큰이 유효하면 `apiKey`는 확인 안 함) |
| `Bearer user1 {user2 토큰}` | - | 200 **유저2** | `where id=?` (토큰 쪽 회원이 우선) |
| 쿠키 `apiKey=user1; accessToken={user1 토큰}` | - | 200 유저1 | `where id=?` |
| 쿠키 `accessToken={user1 토큰}`만 | - | 401-1 | 없음 (`apiKey` 필수) |

- 아래 두 줄에서 보듯, 토큰이 유효하면 `apiKey`는 **비어 있지만 않으면** 아무 값이어도 됩니다. 신원은 토큰이 정합니다.

**결과 화면**: Swagger `Authorize`에 `user1 {로그인으로 받은 accessToken}`을 넣고 `GET /api/v1/members/me` 실행. Curl에 `Authorization: Bearer user1 eyJ…`가 보입니다.

전 (013): `user1 eyJ…` 전체를 `apiKey`로 봐서 `401-3`

![014 전](docs/images/014-me-before.png)

후 (014): `apiKey`와 `accessToken`으로 나눠 읽고, 토큰으로 인증되어 200

![014 후](docs/images/014-me.png)
