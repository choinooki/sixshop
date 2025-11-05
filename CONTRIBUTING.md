# 기여 가이드라인

sixshop 프로젝트에 기여해 주셔서 감사합니다!

## 시작하기 전에

- 이슈를 확인하여 중복된 작업이 없는지 확인해주세요
- 큰 변경사항은 먼저 이슈를 생성하여 논의해주세요

## 개발 환경 설정

1. 저장소를 포크합니다
2. 로컬에 클론합니다
```bash
git clone https://github.com/YOUR_USERNAME/sixshop.git
cd sixshop
```

3. 의존성을 설치합니다
```bash
npm install
```

4. 새로운 브랜치를 생성합니다
```bash
git checkout -b feature/your-feature-name
```

## 코딩 컨벤션

### 코드 스타일
- 들여쓰기: 스페이스 2칸
- 세미콜론 사용
- 변수명: camelCase
- 클래스명: PascalCase
- 상수: UPPER_SNAKE_CASE

### 커밋 메시지
커밋 메시지는 다음 형식을 따릅니다:

```
<type>: <subject>

<body>
```

**Type 종류:**
- `feat`: 새로운 기능 추가
- `fix`: 버그 수정
- `docs`: 문서 수정
- `style`: 코드 포맷팅, 세미콜론 누락 등
- `refactor`: 코드 리팩토링
- `test`: 테스트 코드
- `chore`: 빌드 업무 수정, 패키지 매니저 수정 등

**예시:**
```
feat: 사용자 로그인 기능 추가

JWT 기반의 사용자 인증 시스템을 구현했습니다.
- 로그인 API 엔드포인트 추가
- 토큰 검증 미들웨어 구현
```

## 테스트

변경사항을 제출하기 전에 테스트를 실행해주세요:

```bash
# 전체 테스트 실행
npm test

# 린트 검사
npm run lint

# 타입 체크 (TypeScript 사용 시)
npm run type-check
```

## Pull Request 제출

1. 변경사항을 커밋하고 푸시합니다
```bash
git add .
git commit -m "feat: your feature description"
git push origin feature/your-feature-name
```

2. GitHub에서 Pull Request를 생성합니다

3. PR 설명에 다음 내용을 포함해주세요:
   - 변경사항 요약
   - 관련 이슈 번호 (있는 경우)
   - 테스트 방법
   - 스크린샷 (UI 변경사항인 경우)

## 코드 리뷰

- 모든 PR은 최소 1명의 리뷰어 승인이 필요합니다
- 리뷰 피드백에 성실히 응답해주세요
- CI 테스트가 통과해야 머지가 가능합니다

## 질문이나 도움이 필요한 경우

- 이슈를 생성하여 질문해주세요
- 디스커션 게시판을 활용해주세요

## 행동 강령

- 서로 존중하고 배려하는 태도를 유지해주세요
- 건설적인 피드백을 제공해주세요
- 다양성을 존중해주세요

감사합니다! 🙏
