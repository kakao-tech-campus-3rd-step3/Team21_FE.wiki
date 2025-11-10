![UniScope - FE-Architecture](https://github.com/user-attachments/assets/ddb81045-54f8-4498-a723-901e9ad48246)

코드는 **로컬 훅(Husky) → CI (GitHub Actions) → PR → Vercel 배포** 단계로 안정적으로 전달됩니다.<br>
모든 github 저장소에는 1차 CI가 적용된 코드가 저장됩니다.

- **GitHub Actions 기반 완전 자동화 배포 파이프라인**  
  브랜치 푸시 또는 PR 생성 시 자동으로 테스트, 빌드, 린트 검사가 수행됩니다.

- **Vercel 정적 사이트 배포**  
  Vercel Edge Network를 통해 빠르고 안정적인 배포 환경을 제공합니다.

- **PR 단위 품질 관리**
  - **Husky + lint-staged** — 커밋 단계에서 ESLint / Prettier / TypeCheck 사전 검증
  - **팀원 간 상호 코드 리뷰** — 코드 품질 향상 및 일관성 유지
  - **테스트 자동 실행** — 배포 전 단계에서 품질 보장