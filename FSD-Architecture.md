![UniScope - FSD](https://github.com/user-attachments/assets/d3fc18e5-f1b8-47c3-b958-cc244505eacf)

**FSD(Feature-Sliced Design)** 를 기반으로 기능 단위로 책임을 분리하고,
레이어 간 **단방향 의존성**을 강제하여 확장성과 유지보수성을 극대화합니다.

#### 레이어 개요 (상→하 의존)

```
app      → 앱 진입점 및 전역 설정 (Provider, Router, Layout)
pages    → 페이지 조립 (도메인 UI 조합 + 라우팅 연결)
features → 사용자 인터랙션 / 비즈니스 로직 (폼, 플로우, 비교 등)
entities → 도메인 모델 / 훅 / 맵퍼 / API / UI (엔티티 중심)
shared   → 공통 유틸 / UI
```

> **의존성 규칙:** `shared → entities → features → pages → app` (역참조 금지!)