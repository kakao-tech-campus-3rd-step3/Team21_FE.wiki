## UniScope FSD Guideline (Team Rule)

### 1. `index.ts` 규칙

* 각 레이어/도메인 루트에 **반드시 `index.ts`를 생성**합니다.
* **외부 모듈은 `index.ts`만 import**해야 합니다. (내부 경로 직접 접근 금지)
* 외부 노출 대상을 최소화하여 캡슐화를 유지합니다. (내부 파일은 export 하지 않음)

### 2. 네이밍 컨벤션

* **디렉토리:** `kebab-case` (예: `professor-review-form`)
* **React 컴포넌트 파일:** `PascalCase.tsx`
* **기능 슬라이스:** 동사+명사 (예: `univ-compare`, `search-control`)

### 3. `pages` / `widgets` 규칙

* `pages/`와 `widgets/` 폴더 하위에는 `ui/`와 `index.ts`만 배치합니다.
* 비즈니스 로직(`model`, `api`, 상태, 매핑)은 해당 책임을 가진 레이어에 배치합니다.

### 4. 상태 관리 규칙

* **전역 상태:** `app/providers/`의 `React Context`를 통해 제공합니다.
* **도메인/피처 상태:** 해당 레이어 내부에 Co-locate합니다.

### 5. 텍스트 / 상수 분리 규칙

* 사용자에게 노출되는 텍스트: 각 도메인의 `text.ts`에 중앙화합니다.
* UI 컴포넌트 내 텍스트 하드코딩을 금지합니다.
* 재사용되는 상수/enum은 `shared/lib` 또는 `shared/types`에 배치합니다.

### 6. `type` / `model` 규칙

* 로컬 전용 타입 / Props: 해당 기능 폴더 내에 Co-locate합니다.
* API request/response/domain/view-model을 명확히 분리합니다.
    * (예: `*.request.ts`, `*.response.ts`, `*.domain.ts`)
* `map.ts` (또는 `*.map.ts`) 파일은 DTO ↔ Domain 간의 매핑 로직만 담당합니다.

### 7. 커밋 / PR 규칙

* **Conventional Commits** (AngularJS Commit Convention)을 사용합니다.
    * `feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`
* **작은 PR을 유지**합니다. (가급적 400라인 이하, 하나의 의도만 포함)
* PR 템플릿을 준수합니다. (`.github/PULL_REQUEST_TEMPLATE.md`)

### 8. 일정 관리 규칙

* `github issue` 대신 팀의 자체 **Notion ISSUE TRACKER**를 사용합니다.
* [Notion 이슈 트래커 링크](https://maize-buzzard-1ac.notion.site/268078a84c0d8021aa2ddaa7c3edda83?v=268078a84c0d8104b400000c6d6ba676)

### 9. 디자인 시스템 규칙

* **shadcn** 기반의 커스텀 디자인 시스템을 사용합니다.
* `shared/ui`에는 **원자(atomic) 단위의 컴포넌트만** 배치합니다.
* 도메인 의미가 포함된 컴포넌트는 **`entities`** 또는 **`features`** 레이어에 배치합니다.
* **YAGNI (You Ain't Gonna Need It)** 원칙을 따릅니다.
    > 즉, _“지금 당장 필요하지 않은 추상화나 컴포넌트 분리는 하지 않는다.”_
    >
    > 불필요한 추상화는 복잡도만 증가시키며,
    > 실제 재사용 시점이 올 때 명확한 요구사항에 맞춰 분리하는 것을 원칙으로 합니다.