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
