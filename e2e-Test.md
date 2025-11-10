
![Playwright](https://github.com/user-attachments/assets/581b7ffe-b138-4149-b586-206c0fd03e1e)

**Playwright**를 활용하여 실제 사용자 플로우를 검증하는 E2E 테스트를 구축했습니다.<br>
핵심 비즈니스 로직의 안정성과 브라우저 호환성을 보장합니다.

- **API 연동 테스트** — 실제 API 호출과 응답을 검증하여 백엔드 통합 확인
- **크로스 브라우저 테스트** — GitHub Actions matrix 전략으로 Chromium, Firefox, WebKit에서 병렬 실행
- **리팩토링 친화적** — Semantic Selector(`getByRole`, `getByText`) 사용으로 HTML 구조 변경 테스트
- **자동화된 CI/CD** — PR 생성 시 자동으로 E2E 테스트 실행 및 실패 시 관련 스크린샷 업로드

자세한 내용은 [E2E 테스트 가이드](https://github.com/kakao-tech-campus-3rd-step3/Team21_FE/blob/develop/e2e/README.md)를 참고.