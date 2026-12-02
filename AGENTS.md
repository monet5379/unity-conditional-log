# Conditional Log — Agent Guide

```text
profile: personal
```

공개 패키지·실험용이다. Cursor는 **이 repo + unity-studio-kit** 멀티 루트로 연다.

| Kit | 경로 |
|-----|------|
| 공통 | `unity-studio-kit/docs/common/` · `.cursor/rules/common/` |
| 글쓰기 | `unity-studio-kit/docs/common/WritingGuide.md` |
| 프로필 | `unity-studio-kit/docs/personal/` · `.cursor/rules/personal/` |

## 프로젝트 개요

- **목적:** 에디터 전용 조건부 개발 로그 (`GameLog`) — 플레이어 빌드에서 Conditional 제거
- **Git 루트:** 이 저장소 최상단
- **Unity:** `./` (에셋은 repo 루트 `Assets/`)

## 레이아웃

```text
unity-conditional-log/
├── AGENTS.md
├── README.md
├── docs/images · docs/diagrams/              ← README 그림과 Mermaid 원본
├── Packages/com.monet5379.conditional-log/  ← UPM 패키지 (Runtime · Editor · Tests · Samples~)
└── Assets/Demo/                             ← 놀이터. 비설치 (카탈로그는 Samples~/GameLogTagsCatalog와 동기화)
```

## 에이전트가 지킬 것

- Kit **common** + **personal**.
- **문서는 README와 AGENTS.md만** 둔다 (패키지 README · CHANGELOG 포함). Architecture·Overview 문서는 만들지 않는다 (Kit personal 대비 override). 용어집·ADR은 사용자가 요청할 때만.
- 외부 사이트 링크와 회사·타이틀 이름을 문서에 쓰지 않는다.
- `.meta` 생성·수정·삭제 금지.
- 커밋은 사용자 **명시 요청** 시에만. Kit CommitMessages — `type(scope): 한글 제목` + **본문(why) 필수**
- Demo를 출시 스키마·필수 설치 경로로 취급하지 않음. **이 repo**에서는 Demo `[LogTagCatalog]`만 쓰고 UPM 샘플 Import는 하지 않는다 (루트 README NOTE).
- 계약·동작이 바뀌면 README «불변조건» · «동작»을 먼저 고친다.

## 이 repo만의 메모

- 네임스페이스: `ConditionalLog` · Demo `ConditionalLog.Demo`
- 의존: Unity 기본만 (Input System 없음)
- `GameLog.*`: 포맷·색 등 **변환**은 `GameLog.*(` 인자 **안**에만 둔다. `var`에 변환 결과를 담아 넘기지 않는다. [README — 불변조건](README.md#불변조건)

## 변경 시 볼 경로

| 변경 | 경로 |
| --- | --- |
| 로그 레벨 추가 | `GameLog.LogLevel` · `Write` · `LevelColor` · `LogEditorPrefs.LevelKey` · Settings 레벨 목록 |
| 태그 카탈로그 | `LogEditorBootstrap.CollectCatalogTags` · `LogTagFilter.SetKnownTags` · Settings 태그 탭 · `Samples~/GameLogTagsCatalog` ↔ `Assets/Demo/GameLogTags` 동기화 |
| 새 public API | `[Conditional("UNITY_EDITOR")]` 유지 · `Write` 경유 |
| UI 문자열 | `ConditionalLogStrings` 키 · `ConditionalLogLocale.T` (`level.*`만 영어) |
| persist 키 | `LogEditorPrefs.Prefix`(`ConditionalLog.*`) 하위만 |
| Edit Mode 테스트 | `Tests/Editor/LogTagAndFilterTests` · `ConditionalLog.Editor.Tests.asmdef` |

- `LogTag` 동등·필터는 `Name`만 본다. `IsNone`(빈 이름)은 수집·UI에서 제외한다.

### 커밋 (이 repo)

| 항목 | 값 |
|------|-----|
| 언어 | 한글 |
| scope (정본) | `package`, `demo`, `docs` |
