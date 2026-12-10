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
