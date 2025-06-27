### 시연 영상

> 🎬 **데모 영상**: [YouTube 링크 예정]

주요 기능별 시연 영상을 제작하여 사용자 관점에서의 시스템 활용도를 보여드립니다.

### API 테스트

#### 📚 Swagger API 문서

> 🔗 **실시간 API 테스트**: [Swagger UI](http://vpc2-backend-alb-1656085190.ap-northeast-2.elb.amazonaws.com/swagger-ui.html)

#### 도메인별 API 테스트 결과

**📋 채용 관리 API**
![채용 API 테스트 스크린샷 예정]

**👥 조직 관리 API**
![조직 API 테스트 스크린샷 예정]

**✅ 승인 관리 API**
![승인 API 테스트 스크린샷 예정]

### 단위/통합 테스트

#### 🧪 테스트 전략

- **단위 테스트**: JUnit 5 + Mockito
- **통합 테스트**: @SpringBootTest + TestContainers
- **E2E 테스트**: Selenium WebDriver

#### 📊 테스트 커버리지

```bash
# 목표 커버리지
- Line Coverage: 80% 이상
- Branch Coverage: 70% 이상
- Method Coverage: 90% 이상
```

#### 🔧 테스트 환경

```yaml
# application-test.yml
spring:
  datasource:
    url: jdbc:h2:mem:testdb
  jpa:
    hibernate:
      ddl-auto: create-drop
```