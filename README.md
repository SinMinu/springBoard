# springBoard

Spring Boot + JWT + JPA 로 만든 게시판 백엔드입니다.

- 도메인: 회원(`Member`), 게시글(`Post`), 댓글(`Comment`) + 공통 `BaseTimeEntity`
- 로그인: JSON 요청을 받는 `JsonUsernamePasswordAuthenticationFilter`, 성공 시 JWT 발급
- 인증: `JwtAuthenticationProcessingFilter` + `JwtService`(생성·검증·재발급)
- 테스트: JUnit 5 — 로그인, JWT 필터, 리포지토리, 비밀번호 인코더 등 7개
- DB: H2

## 실행

JWT 서명 키는 환경변수로 넣습니다. (없으면 로컬 개발용 기본값 사용)

```bash
export JWT_SECRET="a-long-random-string"
./gradlew bootRun
```

DB 접속 정보도 `DB_URL` / `DB_USERNAME` / `DB_PASSWORD` 환경변수로 바꿀 수 있습니다.
