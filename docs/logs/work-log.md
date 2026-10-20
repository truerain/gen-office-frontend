# 작업 로그

이 문서는 리포지토리 수준의 소스 및 문서 변경 이력을 기록합니다.

## 2026-10-20

### GenGridCrud 엑셀 출력 빈 헤더

- 컬럼 header가 빈 문자열일 때 엑셀 출력이 out of bounds로 실패하던 문제를 수정했다. 표시 헤더는 빈 칸으로 두고 내부 컬럼 키만 id를 쓴다.
- 관련: `packages/gen-grid-crud/src/features/excel/exportExcel.ts`

## 2026-10-02

### GenGrid ModalEditor 편집 중에도 셀 클립보드 허용

- `data-gen-grid-clipboard="cell"` 옵트인으로 ModalEditor 트리거 포커스에서도 Ctrl+C/V가 그리드 클립보드로 가게 했다. 그리드 `readonly`면 paste는 계속 차단한다.
- 관련 파일: `packages/gen-grid/src/features/editing/ModalEditor.tsx`, `GenGridBase.tsx`, `useClipboardActions.ts`

### GenGrid updateCell Partial merge (클립보드 코드명 동기화)

- Paste/ModalEditor Partial 커밋이 `assigneeId`에 object로만 쌓이던 문제를 `updateCell`에서 행 merge로 고쳐, 코드와 코드명이 같이 반영되게 했다.
- 관련 파일: `packages/gen-grid/src/features/editing/useGridEditing.ts`

### GenGrid 클립보드 Lookup Paste + Copy

- 컬럼 `parseClipboardValue`로 lookup 코드를 해석하고, 매칭 실패/모호하면 셀을 skip한다. `activeCell`만 있어도 Copy 가능하다.
- DataGridPage Assignee는 `exportValue`(직원 ID)와 정확 ID 1건 `parseClipboardValue`로 Ctrl+C/V round-trip을 데모한다.
- 관련 파일: `packages/gen-grid/src/features/range-selection/useClipboardActions.ts`, `tanstack-table.ts`, `utils.ts`, `apps/demo/.../DataGridPage.tsx`, `packages/gen-grid/docs/implementation-log.md`

## 2026-09-30

### FileAttachmentPanel 확장자·용량 제한

- 첨부 선택/드롭 시 MS Office·이미지·압축 확장자만 허용하고, 파일당 30MB를 초과하면 거부한다.
- `accept` 힌트와 거부 시 알림을 추가했다.
- 관련: `apps/demo/src/shared/ui/file/FileAttachmentPanel.tsx`

### ActionBar style: 'message' 추가

- GenGridCrud customActions에 비버튼 사유 문구(`style: 'message'`)를 추가했다. 왼쪽 message는 남은 바 폭을 채우고 ellipsis 한다.
- Custom Action Controls demo에 잠금 토글로 버튼 ↔ message 전환을 넣었다.
- 관련: `packages/gen-grid-crud`, `apps/demo/.../CrudActionControlsDemoPage.tsx`, `docs/app_guide/crud.md`, `docs/gen-grid/layout-contract.md`

## 2026-09-21

### SimpleDialog initialWidth 우선 적용

- size preset보다 initialWidth/initialHeight가 우선되도록 SimpleDialog와 CustomModalInput을 수정했다.
- 관련 파일: packages/ui/src/core/Dialog/SimpleDialog.tsx, packages/ui/src/composed/CustomModalInput/*

### DataGridPage isRowSelectable 샘플

- DataGrid 데모에서 Status가 Open/In Progress인 행만 체크박스 선택 가능하도록 isRowSelectable 예를 추가했다.
- 관련 파일: apps/demo/src/pages/demo/datagrid/DataGridPage.tsx

### GenGrid isRowSelectable

- 행 조건 기반 체크박스 선택 API(isRowSelectable)를 GenGrid에 추가했다. Crud는 gridProps로 노출된다.
- 관련 파일: packages/gen-grid/src/GenGrid.types.ts, packages/gen-grid/src/core/table/useGenGridTable.ts

## 2026-09-16

### CustomModalInput size/modal 크기 우선순위

- size 미지정 시 modalWidth/modalHeight가 적용되도록 CustomModalInput·SimpleDialog를 조정했다.
- 관련 파일: packages/ui/src/composed/CustomModalInput/*, packages/ui/src/core/Dialog/SimpleDialog.tsx

### AssigneeCustomDialogBody Name/Department 필터

- GenGrid 위에 Name, Department Input 필터를 추가했다. multi 선택 시 필터로 숨긴 선택도 유지한다.
- 관련 파일: AssigneeCustomDialogBody.tsx, AssigneeCustomDialogBody.module.css

### CustomModalInput GenGrid multi 예제

- AssigneeCustomDialogBody에 single/multi mode를 두고, SimpleFilterBarDemo에 customAssigneeIds 필드를 추가했다.
- 관련 파일: AssigneeCustomDialogBody.tsx, SimpleFilterBarDemoPage.tsx

### AssigneeCustomDialogBody 파일 분리

- SimpleFilterBarDemo의 AssigneeCustomDialogBody를 전용 컴포넌트/CSS 파일로 분리했다.
- 관련 파일: AssigneeCustomDialogBody.tsx, AssigneeCustomDialogBody.module.css, SimpleFilterBarDemoPage.tsx

### CustomModalInput GenGrid 더블클릭 확정

- CustomModalInput confirm API와 데모 GenGrid onRowDoubleClick을 연결했다.
- 관련 파일: packages/ui/src/composed/CustomModalInput/*, apps/demo/.../SimpleFilterBarDemoPage.tsx

### SimpleFilterBarDemo CustomModalInput GenGrid 선택

- AssigneeCustomDialogBody 선택 영역을 부서 그룹 리스트에서 GenGrid 단일 선택으로 바꿨다.
- 관련 파일: apps/demo/src/pages/demo/simple-filter-bar/SimpleFilterBarDemoPage.tsx, SimpleFilterBarDemoPage.module.css

### CustomModalInput modalWidth

- CustomModalInput에 modalWidth를 추가하고 SimpleDialog initialWidth/maxWidth에 연결했다.
- 관련 파일: packages/ui/src/composed/CustomModalInput/*, packages/ui/src/core/Dialog/SimpleDialog.tsx

### CustomModalInput Dialog 본문 높이 보정

- SimpleDialog auto-height 접힘과 CustomModalInput 기본 modalHeight(360)를 반영했다.
- 관련 파일: packages/ui/src/core/Dialog/SimpleDialog.tsx, packages/ui/src/composed/CustomModalInput/*

### CustomModalInput (ui) + SimpleFilterBar 데모

- `@gen-office/ui`에 CustomModalInput 셸을 추가하고, SimpleFilterBarDemo에 App Dialog 본문 연동 예제를 넣었다.
- 관련 파일: packages/ui/src/composed/CustomModalInput/*, packages/ui/src/index.ts, apps/demo/src/pages/demo/simple-filter-bar/SimpleFilterBarDemoPage.tsx

### GenGrid ModalEditor 인라인 width 100%

- ModalEditor 루트에 width:100%를 줘 editorWrap flex 안에서 셀 너비에 맞게 늘어나게 했다.
- 관련 파일: ModalEditor.tsx, inlineEditorChrome.module.css

### GenGrid EditableTextareaCell chrome inset

- EditableTextareaCell chrome 높이를 EditableFieldCell과 동일한 --gen-grid-inline-field-height로 맞춰 상하 여백을 맞췄다.
- 관련 파일: EditableTextareaCell.module.css, EditableTextareaCell.tsx

### GenGrid EditableTextareaCell chrome/content 분리

- 외곽 chrome은 rowHeight에 고정하고, content만 lineClamp하도록 DOM·CSS를 분리했다.
- 관련 파일: EditableTextareaCell.tsx, EditableTextareaCell.module.css

### GenGrid textarea 셀 absolute fill

- textarea 셀 콘텐츠를 absolute inset로 채워 lineClamp가 row intrinsic height를 키우지 않게 했다.
- 관련 파일: GenGridBody.module.css, EditableTextareaCell.module.css

### GenGrid EditableTextareaCell 분리

- multiline/expand Dialog를 EditableFieldCell에서 분리하고, 셀(rowHeight)에 맞춰 clamp해 행 높이가 콘텐츠에 따라 늘지 않게 했다.
- 관련 파일: EditableTextareaCell.tsx, EditableFieldCell.tsx, DataGridPage.tsx

### GenGrid EditableFieldCell disabled+multiline 높이

- disabled의 단줄 min-height가 multiline lineClamp를 깨고 둘째 줄이 보이던 문제를 분리 보정했다.
- 관련 파일: EditableFieldCell.module.css

### GenGrid EditableFieldCell expand Dialog Close 위치

- compact Dialog 헤더 대비 Close(X)가 아래로 보이던 문제를 .dialogContent > button top/right 보정으로 맞췄다.
- 관련 파일: EditableFieldCell.module.css

## 2026-09-15

### GenGrid EditableFieldCell multiline 세로 가운데

- lineClamp로 높이가 줄어든 multiline 필드가 위로 붙던 문제를 .rootMultiline align-items: center로 맞췄다.
- 관련 파일: EditableFieldCell.module.css


### GenGrid EditableFieldCell lineClamp 높이 보정

- multiline이 td 높이(100%)까지 늘어나 lineClamp=1에서도 둘째 줄이 보이던 문제를 max-height를 줄 수×line-height로 제한해 수정했다.
- 관련 파일: EditableFieldCell.module.css


### GenGrid EditableFieldCell expand 버튼 hover 표시

- 행마다 버튼이 반복되어 보기 거슬리던 문제를 hover/focus-within일 때만 버튼과 padding-right를 보이게 했다.
- 관련 파일: EditableFieldCell.module.css


### GenGrid EditableFieldCell expand 버튼 overlay

- 확장 버튼을 root 위 absolute overlay로 옮겨 필드 전체 너비를 쓰고, 텍스트는 padding-right로 겹침을 피했다.
- 관련 파일: packages/gen-grid/src/features/display/EditableFieldCell.module.css


### GenGrid overlay Enter가 셀 편집을 깨던 문제 재수정

- dist에 stopPropagation이 반영되지 않아 증상이 남았고, overlay closest 가드와 textarea stopPropagation을 추가한 뒤 gen-grid를 다시 빌드했다.
- 관련 파일: EditableFieldCell.tsx, useCellEditing.ts


### GenGrid EditableFieldCell Dialog Enter 전파 차단

- Dialog 포털의 Enter가 셀까지 버블되어 startEditing으로 Dialog가 닫히던 문제를 keydown stopPropagation으로 막았다.
- 관련 파일: packages/gen-grid/src/features/display/EditableFieldCell.tsx


### GenGrid EditableFieldCell textarea 전체 조회/편집 Dialog

- 잘린 multiline 셀을 expand 버튼 + Dialog로 전체 조회하고, writable일 때 편집·commit 가능하도록 했다.
- 관련 파일: `packages/gen-grid/src/features/display/EditableFieldCell.tsx`, `apps/demo/src/pages/demo/datagrid/DataGridPage.tsx`

### GenGrid EditableFieldCell multiline 추가

- textarea 컬럼에서 EditableFieldCell이 위로 붙던 문제를 `multiline` prop으로 해결했다.
- 관련 파일: `packages/gen-grid/src/features/display/EditableFieldCell.tsx`, `GenGridBody.module.css`

### GenGrid EditableFieldCell 높이를 rowHeight에 연동

- 고정 22px 대신 `--gen-grid-row-height` 기반 `--gen-grid-inline-field-height`로 EditableFieldCell과 인라인 에디터 높이를 맞췄다.
- 관련 파일: `packages/gen-grid/src/components/base/GenGridLayout.module.css`, `EditableFieldCell.module.css`, `GenGridCell.tsx`

### GenGrid EditableFieldCell Active 셀 배경 가림 수정

- EditableFieldCell 고정 흰 배경이 Active 셀 하이라이트를 가리던 문제를 transparent로 고쳤다.
- 관련 파일: `packages/gen-grid/src/features/display/EditableFieldCell.module.css`

## 2026-09-14

### GenGrid 인라인 편집 input 높이 overflow 수정

- 편집 모드 input이 셀 높이를 넘치던 문제를 22px compact chrome으로 맞췄다.
- 관련 파일: `packages/gen-grid/src/components/layout/GenGridCell.tsx`, `ModalEditor.tsx`, `GenGridBody.module.css`

### GenGrid EditableFieldCell opt-in 표시 래퍼 추가

- 편집 가능 셀에만 내부 border를 그리는 `EditableFieldCell`을 `@gen-office/gen-grid`에 추가하고 DataGrid Demo에 사용 예를 넣었다.
- 관련 파일: `packages/gen-grid/src/features/display/EditableFieldCell.tsx`, `packages/gen-grid/src/index.ts`, `apps/demo/src/pages/demo/datagrid/DataGridPage.tsx`, `packages/gen-grid/docs/implementation-log.md`

### ModalEditor Partial 커밋 시 columnId 속성 표시

- ModalEditor가 object 매핑값을 컬럼 속성으로 표시하고, 확정 시 Partial 전체를 commit하도록 바꿨다. DataGrid Demo는 assigneeId/assigneeName Partial 예시를 반영했다.
- 관련 파일: `packages/gen-grid/src/features/editing/ModalEditor.tsx`, `apps/demo/src/pages/demo/datagrid/DataGridPage.tsx`, `packages/gen-grid/docs/implementation-log.md`

### 편집 셀 editorWrap 왼쪽 border 가림 수정

- 편집 래퍼에 셀과 같은 가로 패딩을 적용해 ModalInput 왼쪽 border가 이전 셀에 가려지지 않게 했다.
- 관련 파일: `packages/gen-grid/src/components/layout/GenGridBody.module.css`, `packages/gen-grid/docs/implementation-log.md`

### DataGrid Demo mock 메뉴 등록

- UI Demo 하위에 `DataGridPage`(ModalEditor 샘플)를 mock 메뉴로 등록했다.
- 관련 파일: `apps/demo/src/mocks/data/menu.ts`

### ModalEditor 현재 셀 값 표시 fallback

- items 미매칭 시에도 편집 입력칸에 현재 셀 값이 보이도록 `ModalEditor` fallback과 `getDisplayLabel`을 추가했고, `readOnly` 기본값을 `true`로 맞췄다.
- 관련 파일: `packages/gen-grid/src/features/editing/ModalEditor.tsx`, `apps/demo/src/pages/demo/datagrid/DataGridPage.tsx`, `packages/gen-grid/docs/implementation-log.md`

### GenGrid 단줄 편집 셀 세로 정렬 middle 기본화

- 편집 모드 contenteditable 텍스트가 상단으로 보이던 문제를 단줄 에디터 기준 middle 정렬로 맞췄다. textarea는 top 유지.
- 관련 파일: `packages/gen-grid/src/components/layout/GenGridCell.tsx`, `GenGridBody.module.css`, `packages/gen-grid/docs/implementation-log.md`

## 2026-08-31

### 사업계획 입력 데모 Footer 내 PlanMonthStack 테두리 제거

- Footer(`tfoot td`) 합계 영역에서는 `.planValue`, `.actualValue`의 테두리(`border: none`)와 배경(`background: transparent`)을 초기화하여 일반 텍스트 형태로 깔끔하게 표시되도록 CSS 규칙을 추가했다.
- 관련 파일: `apps/demo/src/pages/demo/plan-vs-actual/PlanVsActualDemoPage.module.css`

### 사업계획 입력 데모 PlanMonthStack actualAmount 편집 가능 월 테두리 스타일 적용

- 실적/계획 동시 편집이 가능한 월(10~12월, `canEditActual`)의 경우 `PlanMonthStack`의 `actualAmount`에도 `PlanMonthEditor`의 input과 동일한 테두리(.actualValue)를 적용하도록 개선했다.
- 관련 파일: `apps/demo/src/pages/demo/plan-vs-actual/PlanMonthStack.tsx`, `PlanVsActualDemoPage.tsx`, `PlanVsActualDemoPage.module.css`

### 사업계획 입력 데모 PlanMonthStack planAmount 테두리 스타일 적용

- `PlanMonthStack`의 `planAmount`에 `PlanMonthEditor`의 input과 동일한 높이(22px), 패딩, 라운드(2px) 및 border를 갖는 `.planValue` 스타일을 적용해 평상시에도 편집 가능 영역임을 표시하고 에디터 전환 시 레이아웃 일관성을 맞췄다.
- 관련 파일: `apps/demo/src/pages/demo/plan-vs-actual/PlanMonthStack.tsx`, `PlanVsActualDemoPage.module.css`

## 2026-08-28

### GenGridCrud ActionBar renderTotalRows 커스텀 렌더러 추가

- ActionBar의 TotalRows 영역을 커스텀 표현할 수 있도록 `CrudActionBarOptions.renderTotalRows` 함수형 API를 추가했다.
- `{ count, totalRowCount, state }` 컨텍스트를 받아 행 필터/집계 결과나 커스텀 ReactNode를 표시할 수 있다.
- 관련 파일: `packages/gen-grid-crud/src/GenGridCrud.types.ts`, `packages/gen-grid-crud/src/components/CrudActionBar.tsx`, `packages/gen-grid-crud/src/GenGridCrud.tsx`, `packages/gen-grid-crud/src/index.ts`, `packages/gen-grid-crud/docs/implementation-log.md`

## 2026-08-26

### Radix Dialog Missing Description 경고 수정

- `AlertDialog`/`ModalInput`에 `DialogDescription`(또는 `aria-describedby` opt-out)을 적용하고, 공지 뷰어 Dialog와 Storybook `WithoutDescription`도 동일하게 맞췄다.
- 관련 파일: `packages/ui/src/composed/AlertDialog/AlertDialog.tsx`, `ModalInput.tsx`, `Dialog.stories.tsx`, `apps/demo/src/layouts/LeftPanelLayout.tsx`, `TitleBarLayout.tsx`

## 2026-08-25

### GenGridCrudHandle clearSelection

- 외부에서 checkbox 선택을 비우도록 `clearSelection`을 `GenGridCrudHandle`에 추가했다.
- 관련 파일: `packages/gen-grid-crud/src/GenGridCrudHandle.ts`, `GenGridCrud.tsx`, `docs/app_guide/crud.md`, `packages/gen-grid-crud/docs/implementation-log.md`

### GenGridCrudHandle updateRow / updateRows

- 외부에서 기존 행을 pending update로 반영하도록 `updateRow` / `updateRows`를 `GenGridCrudHandle`에 추가했다.
- 관련 파일: `packages/gen-grid-crud/src/GenGridCrudHandle.ts`, `GenGridCrud.tsx`, `index.ts`, `docs/app_guide/crud.md`, `packages/gen-grid-crud/docs/implementation-log.md`

### GenGridCrud Handle API (외부 선택 행 추가)

- 외부 버튼/팝업에서 고른 행을 pending create로 넣도록 `GenGridCrudHandle`(`addRow`/`addRows`/`deleteRowIds`/`reset`)을 추가했다.
- 관련 파일: `packages/gen-grid-crud/src/GenGridCrudHandle.ts`, `GenGridCrud.tsx`, `index.ts`, `docs/app_guide/crud.md`, `packages/gen-grid-crud/docs/implementation-log.md`

## 2026-08-20

### PlanScope Demo CrudRowId 타입 오류 수정

- GenGridCrud 선택 ID(`string | number`)와 모델 API(`string[]`) 불일치, `removeMembers`의 잘못된 `getMembers` 호출을 고쳤다. ID 인자는 `RowIdLike`로 받고 내부에서 문자열로 정규화한다.
- 관련 파일: `apps/demo/src/pages/demo/plan-scope/planScopeModel.ts`, `AssignPooledDialog.tsx`

## 2026-08-19

### textarea 셀이 개행을 한 줄로 붙이던 문제

- 편집 값은 `innerText`로 개행을 남기고, 표시 셀은 `pre-wrap`으로 여러 줄을 보여 준다. 행 높이를 넘는 줄은 잘린다.
- 관련 파일: `packages/gen-grid/src/components/layout/GenGridCell.tsx`, `GenGridBody.module.css`

### textarea 에디터가 행 높이를 채우고 행을 늘리지 않음

- GenGrid/GenDataGrid textarea 편집이 시작부터 행 높이를 채운다. Enter로 행이 커지지 않고 에디터 안에서 스크롤한다.
- 관련 파일: `packages/gen-grid/src/components/layout/GenGridCell.tsx`, `GenGridBody.module.css`, `packages/gen-datagrid/src/index.css`

### 사업계획 데모 사유 컬럼 멀티라인 편집

- 사유를 `editType: 'textarea'` 편집 컬럼으로 바꾸고, 행 모델·저장에 `reason`을 넣었다. 표시는 `pre-wrap`으로 줄바꿈을 유지한다.
- 관련 파일: `apps/demo/src/pages/demo/plan-vs-actual/PlanVsActualDemoPage.tsx`, `planVsActualModel.ts`, `PlanVsActualDemoPage.module.css`

### GenGridCrud refetch pending 유지 계약 문서화

- refetch 시 수정이 남는 것은 overlay 계약이다. 폐기는 `api.reset()`, 조회 단위 전환만 `key` remount로 둔다고 기록했다. 새 reset API는 추가하지 않았다.
- 관련 파일: `packages/gen-grid-crud/src/GenGridCrud.types.ts`, `packages/gen-grid-crud/docs/implementation-log.md`, `docs/logs/decisions.md`

## 2026-08-18

### 헤더 sortCount가 sorting 없을 때 깨지던 문제

- tree/rowSpanning/서버 Sort처럼 헤더 정렬이 꺼지면 `state.sorting`이 `undefined`다. `sorting?.length`가 없으면 0으로 읽게 했다.
- 관련 파일: `packages/gen-grid/src/components/layout/GenGridHeader.tsx`

### GenGrid 헤더 다중 정렬 Ctrl과 순번 표시

- 헤더 다중 정렬 키를 Shift에서 Ctrl(macOS Cmd)로 바꿨다. 정렬이 2개 이상이면 아이콘 옆에 순번을 표시한다.
- 관련 파일: `packages/gen-grid/src/core/table/useGenGridTable.ts`, `GenGridHeader.tsx`, `GenGridHeader.module.css`, `docs/gen-grid/styles.md`

## 2026-08-17

### SplitLayout 퍼센트 초기 너비 측정 수정

- 숨은 탭처럼 컨테이너 width가 0일 때 `"42%"`를 px로 바꾸면 0으로 고정되던 문제를 고쳤다. 측정 전에는 CSS 퍼센트를 유지하고, 보일 때 한 번만 px로 잠근다.
- 관련 파일: `packages/ui/src/composed/SplitLayout/SplitLayout.tsx`, `packages/ui/docs/implementation-log.md`

## 2026-08-14

### PlanScope Demo Pooled 팝업 높이 확대

- `Pooled에 넣기` 팝업을 xl·560px, `멤버 추가` 팝업을 960×720px로 키웠다. 멤버 추가 그리드는 팝업 높이에 맞춰 100%를 쓰도록 했다.
- 관련 파일: `AssignPooledDialog.tsx`, `AddMembersDialog.tsx`, `PlanScopeDemoPage.module.css`

### PlanScope Demo Select 필터 런타임 오류 수정

- Radix Select는 `Select.Item`에 빈 문자열 value를 허용하지 않는다. 필터 "전체" 옵션을 `ALL_FILTER = 'ALL'` 센티널로 바꿨다.
- 관련 파일: `apps/demo/src/pages/demo/plan-scope/planScopeModel.ts`, `ActualPickerGrid.tsx`

### 사업계획 PlanScope Demo 추가

- Actual(계정×CC×부서)을 Pooled로 묶어 PlanScope를 확정하는 형제 데모 페이지를 추가했다. 탭 1은 Non-Member Actual 선택 후 신규/호환 Pooled 배정, 탭 2는 Pooled 마스터/디테일에서 Member 추가·제외·해제를 처리한다.
- 기존 사업계획 입력 Demo는 수정하지 않았다.
- 관련 파일: `apps/demo/src/pages/demo/plan-scope/**`, `apps/demo/src/mocks/data/menu.ts`, `apps/demo/src/app/menu/menuData.ts`, `apps/demo/src/app/config/componentRegistry.dynamic.ts`

## 2026-08-13

### 사업계획 데모 columnOrderKey 타입 오류 제거

- `ColumnDef` 유니온에서 `accessorKey`를 바로 읽지 않고, `id` 또는 `'accessorKey' in column`으로 컬럼 식별자를 가져오게 했다.
- 관련 파일: `apps/demo/src/pages/demo/plan-vs-actual/PlanVsActualDemoPage.tsx`

### sticky footer 고정 컬럼이 가로 스크롤에 가려지던 문제

- footer 고정 컬럼 z-index가 일반 sticky footer 칸보다 낮아 좌우 스크롤 시 덮였다. 헤더 고정 컬럼과 같은 층으로 올렸다.
- 관련 파일: `packages/gen-grid/src/components/layout/cellStyles.ts`, `GenGridFooter.tsx`, `GenGridPinning.module.css`

### 사업계획 데모 하단 합계 footer 추가

- 계정코드에 합계 라벨을 두고, 합계·월 컬럼 footer에서 실적/계획 합과 비율을 표시한다.
- 기존 `enableFooterRow`를 사용하고 스크롤 시에도 보이도록 sticky footer를 켰다.
- 관련 파일: `apps/demo/src/pages/demo/plan-vs-actual/PlanVsActualDemoPage.tsx`, `planVsActualModel.ts`, `PlanVsActualDemoPage.module.css`

## 2026-08-12

### 사업계획 셀 계획·비율 하단 정렬

- 계획 금액과 비율을 셀 하단 기준으로 맞췄다.
- 관련 파일: `apps/demo/src/pages/demo/plan-vs-actual/PlanVsActualDemoPage.module.css`

### 사업계획 10~12월 실적·계획 동시 편집

- 10월 이후 칸은 커스텀 에디터에서 실적과 계획을 함께 수정한다. 1~9월은 계획만 수정한다.
- Tab은 칸 안에서 실적→계획으로 이동하고, 저장 시 실적 월 값도 반영한다.
- 관련 파일: `apps/demo/src/pages/demo/plan-vs-actual/PlanMonthStack.tsx`, `PlanVsActualDemoPage.tsx`, `planVsActualModel.ts`

### 사업계획 셀 비율 칸 너비 조정

- 월/합계 셀에서 비율 칸이 너비의 약 30%를 차지하도록 바꿨다.
- 관련 파일: `apps/demo/src/pages/demo/plan-vs-actual/PlanVsActualDemoPage.module.css`

### 사업계획 데모 합계 컬럼 순서 반영

- 컬럼 배열 순서를 바꿔도 gen-grid가 최초 columnOrder를 유지해 합계가 뒤에 남아 있던 문제를, 컬럼 id 순서 key로 그리드를 다시 타게 해서 맞췄다.
- 관련 파일: `apps/demo/src/pages/demo/plan-vs-actual/PlanVsActualDemoPage.tsx`

### 사업계획 셀 타입 오류와 비율 색

- 월 컬럼 `meta.align` 추론을 맞춰 타입 오류를 고쳤다.
- 비율이 100%를 넘으면 파랑, 이하이면 붉은색으로 표시한다.
- 관련 파일: `apps/demo/src/pages/demo/plan-vs-actual/PlanVsActualDemoPage.tsx`, `PlanMonthStack.tsx`, `PlanVsActualDemoPage.module.css`

### 사업계획 셀 금액 정렬과 계획 에디터 테두리

- 실적 금액을 계획 금액과 같은 열에 맞추고, 비율은 오른쪽 고정 칸에 두었다.
- 계획 편집 input에 선택 테두리와 배경을 넣었다.
- 관련 파일: `apps/demo/src/pages/demo/plan-vs-actual/PlanMonthStack.tsx`, `PlanVsActualDemoPage.module.css`

### 사업계획 데모를 1행 2줄 셀로 전환

- 실적/계획 2 `<tr>` 전개를 제거하고 계정 1행으로 바꿨다. 월/합계 칸은 위 실적, 아래 계획+비율이며 계획만 커스텀 에디터로 수정한다.
- 체크박스·행상태를 계정 단위로 쓸 수 있게 했고, 엑셀은 계획 금액만 기본 출력한다.
- 관련 파일: `apps/demo/src/pages/demo/plan-vs-actual/**`, `docs/logs/decisions.md`

### rowspan ActiveRowHighlight 확장 보류 기록

- rowspan 셀 active 시 covered 행까지 같이 highlight할지 여부는 기본 채택하지 않고 이후 재검토로 남겼다.
- 관련 파일: `docs/logs/decisions.md`, `docs/gen-grid/row-spanning.md`, `packages/gen-grid/docs/implementation-log.md`

### 사업계획 실적/계획 2행 입력 데모 추가

- 월 컬럼 + 실적/계획 2행 레이아웃의 사업계획 입력 demo 페이지를 추가했다. API는 계정 1행(wide)을 유지하고 화면에서만 2행으로 펼친다.
- 실적 행은 읽기 전용, 계획 월 금액만 편집 가능하며 비율은 계획합계/실적합계로 계산한다. 실적 행 표시 토글과 실적 x 105% 일괄 채우기를 넣었다.
- 관련 파일: `apps/demo/src/pages/demo/plan-vs-actual/**`, `apps/demo/src/app/config/componentRegistry.dynamic.ts`, `apps/demo/src/mocks/data/menu.ts`, `apps/demo/src/app/menu/menuData.ts`, `docs/logs/work-log.md`

## 2026-08-06

### MDI History 연동 설계 문서화

- demo용 MDI ↔ Browser History 연동 설계안을 문서화했다.
- 관련 파일: `docs/mdi-history-bridge.md`, `docs/logs/decisions.md`, `docs/logs/work-log.md`

### 결재함 제목 링크 상세 이동

- 목록 제목 컬럼을 `<a>`로 렌더하고 클릭 시 행 더블클릭과 동일하게 상세 화면으로 전환한다.
- 관련 파일: `apps/demo/src/pages/approval/inbox/ApprovalInboxColumns.tsx`, `ApprovalInboxPage.tsx`, `ApprovalInboxPage.module.css`, `docs/logs/work-log.md`

### @gen-office/debug MVP 추가

- `packages/debug`에 상태·리렌더 디버그 훅을 추가하고 demo Primitives 페이지에 사용 예를 넣었다.
- 논의만 하고 미구현인 디버깅 후보는 `docs/debug/debug-tooling-backlog.md`로 정리했다.
- 관련 파일: `packages/debug/**`, `apps/demo/src/pages/demo/primitives/PrimitivesPage.tsx`, `docs/debug/debug-tooling-backlog.md`, `AGENTS.md`, `README.md`, `docs/01.BUILD_GUIDE.md`

## 2026-08-05

### grid-cell-bg-focus 라이트 테마 가시성 조정

- active row highlight가 보이지 않던 원인을 라이트 토큰 값 문제로 보고 `--grid-cell-bg-focus`를 brand 18% mix로 조정했다.
- 관련 파일: `packages/theme/src/styles/tokens/components/grid.css`, `packages/theme/docs/implementation-log.md`, `docs/logs/work-log.md`

## 2026-08-04

### 결재 본문 HTML 메뉴 링크

- 결재 상세 본문을 HTML로 렌더하고 `a[data-menu-id]` 클릭 위임으로 `openMenuPage`를 호출하도록 구현했다.
- mock body를 HTML 샘플로 교체하고 script/on* 제거용 sanitize 유틸을 추가했다.
- 관련 파일: `apps/demo/src/pages/approval/inbox/ApprovalInboxDetailPanel.tsx`, `sanitizeApprovalHtml.ts`, `ApprovalInboxPage.module.css`, `apps/demo/src/mocks/data/approvalInbox.ts`, `docs/logs/work-log.md`

### GenGrid onRowDoubleClick 추가

- gen-datagrid와 동일하게 `onRowDoubleClick` public prop을 gen-grid에 추가했다. 더블클릭 시 앱 콜백과 기존 셀 편집 시작이 공존한다.
- 관련 파일: `packages/gen-grid/src/**`, `packages/gen-grid/docs/implementation-log.md`, `docs/logs/work-log.md`

### 결재함 목록/상세 전환 transition 추가

- 우측 pane에서 목록과 상세를 겹쳐 두고 opacity + translateX(약 200ms)로 전환하도록 변경했다.
- `prefers-reduced-motion`이면 transition을 끈다.
- 관련 파일: `apps/demo/src/pages/approval/inbox/ApprovalInboxPage.tsx`, `ApprovalInboxPage.module.css`


### 결재함 더블클릭 상세 전환 수정

- 원인: `gen-datagrid` dist에 `onRowDoubleClick` 미반영 + 행 단위 이벤트 미연결.
- 행(`DataGridBodyRow`) 더블클릭으로 상세 진입하도록 보강하고 packages dist를 재빌드했다.
- `GenDataGridCrud`에서 `onRowDoubleClick`을 gridStateProps 이후에 명시 전달하도록 수정했다.
- 관련 파일: `packages/gen-datagrid/src/renderers/div-grid/DataGridBodyRow.tsx`, `packages/gen-datagrid-crud/src/GenDataGridCrud.tsx`, `apps/demo/src/pages/approval/inbox/ApprovalInboxPage.tsx`


### 결재함 UI TreeView + list/detail 재구성

- FilterBar/탭을 제거하고 좌측 `TreeView`(품의/결재함 상태 leaf) + 우측 목록/상세 전환으로 재구성했다.
- 행 더블클릭 상세 진입을 위해 `GenDataGrid.onRowDoubleClick`을 추가하고 ApprovalInbox에 연결했다.
- mock 문서에 `box: request|inbox`를 추가해 품의/결재함 목록을 분리했다.
- 관련 파일: `packages/gen-datagrid/**`, `apps/demo/src/pages/approval/inbox/**`, `apps/demo/src/mocks/data/approvalInbox.ts`, `apps/demo/src/mocks/handlers/approval.handlers.ts`, `docs/logs/work-log.md`

### 결재함(250100) 화면 Mock 연결

- `ApprovalInboxPage`를 추가하고 메뉴 `250100`의 `execComponent`를 `CoActualsPage`에서 `ApprovalInboxPage`로 교체했다.
- SplitLayout 기반 대기/완료/반려 함 + 상세 패널 + 승인/반려 Mock API를 연결했다.
- 관련 파일: `apps/demo/src/pages/approval/inbox/**`, `apps/demo/src/mocks/data/approvalInbox.ts`, `apps/demo/src/mocks/handlers/approval.handlers.ts`, `apps/demo/src/mocks/data/menu.ts`, `apps/demo/src/app/config/componentRegistry.dynamic.ts`, `docs/logs/work-log.md`


### GenGrid resetScrollOnDataVersion 추가

- `gen-grid`에 `resetScrollOnDataVersion` public prop을 추가해 `dataVersion` 변경 시 viewport 스크롤을 첫 row로 초기화할 수 있게 했다.
- Pagination Demo `gridProps`에 `resetScrollOnDataVersion: true`를 연결했다.
- 관련 파일: `packages/gen-grid/src/GenGrid.types.ts`, `packages/gen-grid/src/components/base/GenGridBase.tsx`, `apps/demo/src/pages/demo/pagination/PaginationDemoPage.tsx`, `packages/gen-grid/docs/implementation-log.md`, `packages/gen-datagrid/docs/reference/api-comparison-with-gen-grid.md`, `docs/logs/work-log.md`

## 2026-08-03

### ActualsPage 조회 후 스크롤 초기화 방식 전환

- `ActualsPage` 조회 리셋을 `key` 재마운트 패턴 대신 `dataVersion + resetScrollOnDataVersion` 옵션 기반으로 전환했다.
- `GenDataGrid`에 `resetScrollOnDataVersion` public prop을 추가해 재조회 시 첫 row 스크롤 초기화를 명시적으로 제어할 수 있게 했다.
- 관련 파일: `packages/gen-datagrid/src/GenDataGrid.types.ts`, `packages/gen-datagrid/src/renderers/div-grid/DataGridRoot.tsx`, `apps/demo/src/pages/co/actuals/ActualsPage.tsx`, `packages/gen-datagrid/docs/reference/api-structure.md`, `packages/gen-datagrid/docs/reference/api-comparison-with-gen-grid.md`, `packages/gen-datagrid/docs/log/implementation-log.md`, `docs/logs/work-log.md`

### Pagination Demo page jump 노출 기준 조정

- Pagination Demo에서 page jump 입력이 기본 데이터셋에서도 보이도록 `hideWhenPageCountBelow` 값을 `1`로 낮췄다.
- 관련 파일: `apps/demo/src/pages/demo/pagination/PaginationDemoPage.tsx`, `docs/logs/work-log.md`

### Pagination Demo에 페이지 직접 이동(Input+버튼) 옵션 적용

- `gen-grid`에 추가한 `pageJumpOptions`를 Pagination Demo의 `gridProps`에 연결했다.
- 페이지 수가 충분할 때만 입력 UI가 보이도록 `hideWhenPageCountBelow`를 함께 설정했다.
- 관련 파일: `apps/demo/src/pages/demo/pagination/PaginationDemoPage.tsx`, `docs/logs/work-log.md`

## 2026-07-28

### Server-Side Sort defaultSorting / Reset / 토글 기준 반영

- default sort baseline, 다이얼로그 Reset, ActionBar Sort primary 기준을 문서·CRUD에 반영했다.
- 관련 파일: `docs/gen-grid/server-side-sort-architecture.md`, `packages/gen-grid-crud/**`, `apps/demo/.../PaginationDemoPage.tsx`

### formatServerSortQuery를 field:asc,field:desc 로 변경

- 정렬 query가 SQL처럼 보이지 않도록 `field:dir` 스펙으로 통일했다.
- 관련 파일: `packages/gen-grid-crud/src/features/server-sort/serverSortColumns.ts`, `docs/gen-grid/server-side-sort-*.md`

### Server-Side Sort Spring Boot 샘플 문서 추가

- `formatServerSortQuery` 결과를 화이트리스트 검증 후 `Pageable`/`Sort`로 쓰는 Spring Boot 예제를 문서화했다.
- 관련 파일: `docs/gen-grid/server-side-sort-spring-boot-sample.md`

### Server-Side Sort DnD UX CRUD 승격

- demo Sort DnD UX를 `gen-grid-crud` built-in으로 승격하고 demo 전용 다이얼로그를 제거했다.
- 관련 파일: `packages/gen-grid-crud/src/components/CrudServerSortDialog.*`, `apps/demo/.../PaginationDemoPage.tsx`, `docs/gen-grid/server-side-sort-architecture.md`

### Server-Side Sort 우선순위 DnD (demo 실험)

- Pagination Demo `ServerSortPriorityDialog`는 **단일 컬럼 목록**에서 방향(없음/오름/내림) 선택 + 선택 행 DnD로 우선순위를 바꾼다.
- CRUD built-in Sort 대신 `customActions`로 열어, 패키지 승격 여부를 demo에서 판단한다.
- 관련 파일: `apps/demo/src/pages/demo/pagination/ServerSortPriorityDialog.tsx`, `PaginationDemoPage.tsx`

### Server-Side Sort 다이얼로그 UX 변경

- Sort 다이얼로그를 전체 컬럼 나열 + 없음/오름/내림 선택 방식으로 바꿨다.
- 관련 파일: `packages/gen-grid-crud/src/components/CrudServerSortDialog.tsx`, `docs/gen-grid/server-side-sort-architecture.md`

### Server-Side Sort 다이얼로그 높이 보정

- `CrudServerSortDialog`에 `initialHeight={360}`을 지정해 SimpleDialog body 접힘(콘텐츠 미표시)을 수정했다.
- 관련 파일: `packages/gen-grid-crud/src/components/CrudServerSortDialog.tsx`, `CrudServerSortDialog.module.css`

### Server-Side Sort Phase 0·2 구현

- gen-grid에 `enableSorting`을 공개하고, gen-grid-crud에 ActionBar Sort 다이얼로그·`onSortingChange` 계약을 추가했다.
- Pagination Demo에서 서버 정렬(전체 집합 정렬 후 페이지 슬라이스) 시나리오를 검증용으로 연동했다.
- 관련 파일: `packages/gen-grid/**`, `packages/gen-grid-crud/**`, `apps/demo/src/pages/demo/pagination/PaginationDemoPage.tsx`, `docs/gen-grid/server-side-sort-architecture.md`

### Server-Side Sort 아키텍처·계획 문서 추가

- 서버 페이징용 Sort 팝오버 시나리오의 아키텍처와 Phase 0~2 구현 계획을 문서화했다.
- 관련 파일: `docs/gen-grid/server-side-sort-architecture.md`, `docs/logs/decisions.md`

## 2026-07-27

### GenCalendar 패키지 1차 구현 (P0–P8)

- `@gen-office/gen-calendar`를 추가하고 월간/주간 뷰, 선택, 드래그 이동/리사이즈, 기본 반복 전개, demo/Storybook 연동을 구현했다.
- 관련 파일: `packages/gen-calendar/**`, `apps/demo/src/pages/demo/calendar/**`, `AGENTS.md`, `docs/logs/decisions.md`

## 2026-07-24

### MultiMonthPicker 2년 헤더 1줄 정리

- MultiMonthPicker 2년 보기에서 헤더를 1줄로 줄였습니다 (범위 문구 제거, 연도만 Prev/Next 사이 배치).
- 관련 파일: `packages/ui/src/composed/DatePicker/MultiMonthPicker.tsx`, `packages/ui/src/composed/DatePicker/DatePicker.module.css`, `packages/ui/docs/implementation-log.md`

## 2026-07-24

### MultiMonthPicker 추가

- `@gen-office/ui`에 비연속 다중 월 선택 `MultiMonthPicker`를 추가했습니다 (`visibleYears` 1|2, Clear/Confirm).
- 관련 파일: `packages/ui/src/composed/DatePicker/MultiMonthPicker.tsx`, `packages/ui/src/composed/DatePicker/MultiMonthPicker.types.ts`, `packages/ui/docs/implementation-log.md`, `apps/demo/src/pages/demo/datepicker/DatePickerDemoPage.tsx`

## 2026-07-24

### DatePicker Storybook 스토리 추가

- `@gen-office/ui` DatePicker 계열 컴포넌트 Storybook 스토리를 추가했습니다.
- 관련 파일: `packages/ui/src/composed/DatePicker/DatePicker.stories.tsx`, `packages/ui/docs/implementation-log.md`

## 2026-07-24

### TreeView Refresh 버튼 옵션 추가

- `@gen-office/ui` TreeView 헤더에 선택적 Refresh 버튼을 추가했습니다 (`showRefresh`, `onRefresh`).
- 관련 파일: `packages/ui/src/composed/TreeView/TreeView.types.ts`, `packages/ui/src/composed/TreeView/TreeView.tsx`, `packages/ui/src/composed/TreeView/TreeView.stories.tsx`, `packages/ui/docs/implementation-log.md`

## 2026-07-07

### GenDataGrid mask edit type 및 demo 연계 계획 문서화

- `GenDataGrid` built-in `editType: 'mask'` 구현 계획을 패키지 문서 아래에 추가했습니다.
- `dateTime`, `combo`, `lookup`, `multiSelect` 등 후속 editType 확장 후보를 패키지 로드맵 문서로 정리했습니다.
- demo app에서 mask editor를 확인하기 위한 화면 구성, 메뉴 연결, 검증 시나리오를 root demo 문서로 분리했습니다.
- 관련 파일: `packages/gen-datagrid/docs/plan/edit-type-extension-roadmap.md`, `packages/gen-datagrid/docs/plan/masked-edit-type-plan.md`, `packages/gen-datagrid/docs/README.md`, `packages/gen-datagrid/docs/plan/remaining-work-plan.md`, `packages/gen-datagrid/docs/log/implementation-log.md`, `docs/demo/gen-datagrid-mask-edit-demo-plan.md`, `docs/logs/work-log.md`

## 2026-07-01

### CustomerInfoPage GenDataGridCrud 반복 렌더 보정

- CustomerInfoPage에서 `GenDataGridCrud`를 제거하면 다른 메뉴 로딩이 정상화되는 증상을 기준으로 CRUD state identity와 demo inline prop 경로를 보정했습니다.
- `GenDataGridCrud`가 `data`/`columns` 배열을 입력 참조 변경 시에만 복사하도록 변경하고, `DataGridCrudUiState`가 `createRow`/`onExport` 함수 identity 변화에 의존하지 않도록 수정했습니다.
- CustomerInfoPage/CustomerTable의 빈 rows, refetch/commit, createRow, gridProps, actionBar, onStateChange 콜백을 안정화했습니다.
- 원인과 해결, 재발 방지 기준을 `packages/gen-datagrid-crud/docs/customer-info-loading-loop.md`에 문서화하고 임시 진단 로그를 제거했습니다.
- 관련 파일: `packages/gen-datagrid-crud/src/GenDataGridCrud.tsx`, `packages/gen-datagrid-crud/src/crud/useDataGridCrudController.tsx`, `packages/gen-datagrid-crud/test/thinShell.test.tsx`, `packages/gen-datagrid-crud/docs/implementation-log.md`, `packages/gen-datagrid-crud/docs/customer-info-loading-loop.md`, `apps/demo/src/pages/customer/customer-info/CustomerInfoPage.tsx`, `apps/demo/src/pages/customer/customer-info/CustomerTable.tsx`

### GenDataGridCrud onStateChange ?? ?? ??

- `GenDataGridCrud`? `onStateChange`? callback identity ????? ?? ???? ??? ???? ???? ?? callback? ref? ???? ??????.
- CustomerInfoPage?? inline `onStateChange`?? ?? state? ???? ??? ?? ??? ??? ?? lazy page ??? ?? ? ?? ??? ??????.
- ?? ??: `packages/gen-datagrid-crud/src/crud/useDataGridCrudController.tsx`, `packages/gen-datagrid-crud/test/thinShell.test.tsx`, `packages/gen-datagrid-crud/docs/implementation-log.md`


### GenDataGrid 하단 frame border 보정

- 수평 scrollbar가 없을 때 DataGrid 하단 외곽선이 비어 보이지 않도록 root에 `border-bottom`을 추가했습니다.
- root frame border CSS 계약 테스트에 하단 border 검증을 추가했습니다.
- 관련 파일: `packages/gen-datagrid/src/index.css`, `packages/gen-datagrid/test/baseline.mjs`, `packages/gen-datagrid/docs/log/implementation-log.md`

### GenDataGrid 외곽 좌우 border 기본화

- DataGrid root가 좌우 frame border를 직접 그리도록 변경하고, row 마지막 cell의 `border-right`는 제거했습니다.
- cell separator와 외곽 border 역할을 분리해 왼쪽은 없고 오른쪽만 보이는 dashboard grid 표시 문제를 보정했습니다.
- 관련 파일: `packages/gen-datagrid/src/index.css`, `packages/gen-datagrid/test/baseline.mjs`, `packages/gen-datagrid/docs/log/implementation-log.md`

### GenDataGrid fill 모드 수평 스크롤 보정

- `columnFitMode: 'fill'`에서 마지막 header resize handle이 column track 바깥으로 3px 튀어나와 수평 scrollbar를 만들 수 있는 문제를 보정했습니다.
- resize handle을 column 내부에 배치하고, CSS 계약 테스트를 추가했습니다.
- 관련 파일: `packages/gen-datagrid/src/index.css`, `packages/gen-datagrid/test/baseline.mjs`, `packages/gen-datagrid/docs/log/implementation-log.md`

### GenDataGrid columnFitMode fill 추가

- `GenDataGrid`의 `columnFitMode`에 `fill` 옵션을 추가해 viewport 폭에 맞춰 column 폭을 확대/축소하도록 변경했습니다.
- `fill` 축소는 column `minSize`를 하한으로 사용하며, DashboardDemoPage 상단 GenDataGridCrud grid에 `columnFitMode: 'fill'`을 적용했습니다.
- 관련 파일: `packages/gen-datagrid/src/GenDataGrid.types.ts`, `packages/gen-datagrid/src/renderers/div-grid/gridTemplate.ts`, `packages/gen-datagrid/src/renderers/div-grid/DataGridRoot.tsx`, `packages/gen-datagrid/test/interaction.test.tsx`, `packages/gen-datagrid/docs/reference/api-structure.md`, `packages/gen-datagrid/docs/reference/api-comparison-with-gen-grid.md`, `packages/gen-datagrid/docs/architecture/gate-8-6-merge-span-validation-architecture.md`, `packages/gen-datagrid/docs/log/implementation-log.md`, `apps/demo/src/pages/demo/dashboard/DashboardDemoPage.tsx`

### GenDataGridCrud gridProps feature flag 전달 허용

- `GenDataGridCrud`가 내부에서 고정하던 DataGrid feature flag를 `gridProps`로 전달할 수 있게 변경했습니다.
- `enableRowSelection`, `enableRowStatus`, `enableDirtyState` 등을 dashboard 같은 읽기 전용 CRUD 화면에서 끌 수 있도록 했고, DashboardDemoPage 상단 grid에 적용했습니다.
- CRUD가 소유해야 하는 data, columns, getRowId, controlled state callback은 계속 내부에서 관리합니다.
- 관련 파일: `packages/gen-datagrid-crud/src/GenDataGridCrud.types.ts`, `packages/gen-datagrid-crud/src/GenDataGridCrud.tsx`, `packages/gen-datagrid-crud/src/crud/useDataGridCrudController.tsx`, `packages/gen-datagrid-crud/test/thinShell.test.tsx`, `apps/demo/src/pages/demo/dashboard/DashboardDemoPage.tsx`, `packages/gen-datagrid-crud/docs/implementation-log.md`

### DashboardDemoPage GenDataGridCrud 전환

- demo dashboard 화면의 상단 3개 CRUD grid를 `GenGridCrud`에서 `GenDataGridCrud`로 전환했습니다.
- 컬럼 타입을 `GenDataGridColumnDef`로 바꾸고, `fitColumns`는 `columnFitMode: 'grow'`, `enableActiveRowHighlight`는 `enableCurrentRowHighlight`로 치환했습니다.
- `GenDataGridCrud`에서 아직 지원하지 않는 `getCellStyle`, `rowSpanning`, `rowSpanningMode` 설정은 제거하고 column meta `visualRowMerge`로 가능한 병합 표시만 반영했습니다.
- 관련 파일: `apps/demo/src/pages/demo/dashboard/DashboardDemoPage.tsx`, `docs/logs/work-log.md`

### GenDataGrid 편집 진단 로그 제거

- CustomerInfoPage에서 편집 셀 클릭 전환이 정상 동작함을 확인해 임시 `debugEditing` prop과 console debug 출력 경로를 제거했습니다.
- 실제 편집 전환 보정 로직은 유지하고, demo customer table의 `gridProps.debugEditing` 설정도 제거했습니다.
- 관련 파일: `packages/gen-datagrid/src/GenDataGrid.types.ts`, `packages/gen-datagrid/src/renderers/div-grid/DataGridCell.tsx`, `packages/gen-datagrid/src/renderers/div-grid/DataGridBodyRow.tsx`, `packages/gen-datagrid/src/renderers/div-grid/DataGridBody.tsx`, `packages/gen-datagrid/src/renderers/div-grid/DataGridVirtualBody.tsx`, `packages/gen-datagrid/src/renderers/div-grid/DataGridRoot.tsx`, `apps/demo/src/pages/customer/customer-info/CustomerTable.tsx`, `packages/gen-datagrid/docs/log/implementation-log.md`, `packages/gen-datagrid/docs/reference/api-structure.md`

### GenDataGrid 편집 전환 mousedown focus 경합 보정

- CustomerInfoPage 진단 로그에서 `virtualContinueClickEditStart`까지 도달하는 것을 확인했고, 이후 기존 editor blur가 새 편집 상태와 경합할 수 있는 경로를 보정했습니다.
- 편집 중 다른 cell을 클릭하는 경우 target cell의 즉시 focus를 생략해 blur commit/cancel이 새 editor 시작을 덮지 않도록 했습니다.
- 관련 파일: `packages/gen-datagrid/src/renderers/div-grid/DataGridCell.tsx`, `packages/gen-datagrid/src/renderers/div-grid/DataGridBodyRow.tsx`, `packages/gen-datagrid/docs/log/implementation-log.md`

### GenDataGrid 편집 진단 로그 추가

- `GenDataGrid`에 `debugEditing` prop을 추가해 편집 cell 클릭 전환이 어느 단계에서 막히는지 브라우저 콘솔에서 확인할 수 있도록 했습니다.
- CustomerInfoPage 확인을 위해 demo customer table의 `gridProps.debugEditing`을 임시 활성화했습니다.
- 관련 파일: `packages/gen-datagrid/src/GenDataGrid.types.ts`, `packages/gen-datagrid/src/features/editing/debugEditing.ts`, `packages/gen-datagrid/src/renderers/div-grid/DataGridCell.tsx`, `packages/gen-datagrid/src/renderers/div-grid/DataGridBodyRow.tsx`, `packages/gen-datagrid/src/renderers/div-grid/DataGridBody.tsx`, `packages/gen-datagrid/src/renderers/div-grid/DataGridVirtualBody.tsx`, `packages/gen-datagrid/src/renderers/div-grid/DataGridRoot.tsx`, `apps/demo/src/pages/customer/customer-info/CustomerTable.tsx`, `packages/gen-datagrid/docs/log/implementation-log.md`, `packages/gen-datagrid/docs/reference/api-structure.md`

### GenDataGrid 편집 셀 클릭 전환 보정

- 편집 상태에서 다른 editable cell을 클릭해 바로 편집으로 이어갈 때 기존 셀 focus 복원 로직이 새 editor focus와 경합하지 않도록 패키지 내부 클릭 전환 경로를 보정했습니다.
- 일반 editor blur/cancel의 focus 복원 동작은 유지하고, 다른 셀 활성화로 편집을 종료하는 경로만 focus 복원 없는 deactivate 콜백을 사용하도록 분리했습니다.
- 관련 파일: `packages/gen-datagrid/src/renderers/div-grid/DataGridRoot.tsx`, `packages/gen-datagrid/src/renderers/div-grid/DataGridBody.tsx`, `packages/gen-datagrid/src/renderers/div-grid/DataGridVirtualBody.tsx`, `packages/gen-datagrid/docs/log/implementation-log.md`

### GenDataGridCrud 클릭 편집 이어지기 기본값 적용

- `GenDataGridCrud`의 CRUD 기본 UX로 `editPolicy.continueTriggers.click`을 기본 활성화해 편집 상태에서 다른 editable cell 클릭 시 즉시 편집으로 이어지도록 변경했습니다.
- 사용자가 `gridProps.editPolicy.continueTriggers.click: false`를 전달하면 기본값을 opt-out할 수 있도록 유지했습니다.
- 관련 파일: `packages/gen-datagrid-crud/src/GenDataGridCrud.tsx`, `packages/gen-datagrid-crud/test/thinShell.test.tsx`, `packages/gen-datagrid-crud/docs/implementation-log.md`, `packages/gen-datagrid/src/index.ts`, `packages/gen-datagrid/docs/log/implementation-log.md`, `packages/gen-datagrid/docs/reference/api-structure.md`, `packages/gen-datagrid/docs/reference/api-comparison-with-gen-grid.md`

### GenDataGridCrud 편집 선택 기본값 적용

- `GenDataGridCrud`가 업무 CRUD 기본 UX로 `editSelectOnFocus`를 기본 활성화하도록 변경했습니다.
- 소비자가 `gridProps.editSelectOnFocus: false`를 넘기면 기존처럼 opt-out할 수 있도록 유지했습니다.
- 관련 파일: `packages/gen-datagrid-crud/src/GenDataGridCrud.tsx`, `packages/gen-datagrid-crud/test/thinShell.test.tsx`, `apps/demo/src/pages/customer/customer-info/CustomerInfoColumns.tsx`, `packages/gen-datagrid-crud/docs/implementation-log.md`

### GenDataGrid 컬럼 타입 정리

- `GenDataGridColumnMeta`와 `GenDataGridColumnDef` public 타입을 추가하고 `GenDataGridCrud`도 해당 컬럼 타입을 사용하도록 정리했습니다.
- demo의 GenDataGrid 사용 화면인 고객 정보, Actuals 컬럼 정의를 GenDataGrid 전용 타입과 meta로 전환했습니다.
- 관련 파일: `packages/gen-datagrid/src/GenDataGrid.types.ts`, `packages/gen-datagrid/src/core/table/tanstack-table.ts`, `packages/gen-datagrid/src/index.ts`, `packages/gen-datagrid-crud/src/GenDataGridCrud.types.ts`, `apps/demo/src/pages/customer/customer-info/CustomerInfoColumns.tsx`, `apps/demo/src/pages/co/actuals/ActualsColumns.tsx`

### CustomerInfoPage GenDataGridCrud 전환

- 고객 정보 화면의 CRUD 그리드 래퍼를 `GenGridCrud`에서 `GenDataGridCrud`로 전환했습니다.
- `changeSet` 기반 저장 콜백과 내장 선택 삭제 액션을 사용하도록 타입과 컬럼 구성을 정리했습니다.
- 관련 파일: `apps/demo/src/pages/customer/customer-info/CustomerInfoPage.tsx`, `apps/demo/src/pages/customer/customer-info/CustomerTable.tsx`, `apps/demo/src/pages/customer/customer-info/CustomerInfoColumns.tsx`, `docs/logs/work-log.md`

## 2026-06-30

### ActualsPage GenDataGridCrud gridProps 정리

- `GenDataGridCrud`가 소유하는 row selection 옵션을 `ActualsPage`의 `gridProps`에서 제거해 demo build 타입 오류를 정리했다.
- 시스템 컬럼 중앙 정렬 보강 검증 과정에서 발견된 app integration 설정 불일치를 보정했다.
- 관련 파일: `apps/demo/src/pages/co/actuals/ActualsPage.tsx`, `docs/logs/work-log.md`

## 2026-06-25

### 제안 평가 응답 규칙 추가

- 사용자 제안이나 질의에 대해 장점 중심으로 반응하지 않고 목적, 전제, 리스크, 대안, 유지보수 비용을 함께 검토하도록 `AGENTS.md`에 응답 평가 규칙을 추가했습니다.
- "가능함"과 "권장됨"을 구분하고, 정보가 부족한 경우 필요한 가정과 확인 사항을 먼저 밝히도록 명시했습니다.
- 관련 파일: `AGENTS.md`, `docs/logs/work-log.md`

## 2026-06-22

### AGENTS 한글 문서 편집 규칙 추가

- 한글 문서 수정 시 Windows PowerShell Get-Content/Set-Content 대신 UTF-8 Node.js 스크립트를 우선 사용하도록 규칙을 추가했습니다.
- 긴 한글 본문을 powershell.exe -Command로 전달하지 않고 Node helper script 또는 apply_patch를 사용하도록 명시했습니다.
- 관련 파일: AGENTS.md

## 2026-06-19

### Showcase decisions.md → apps/showcase/docs/logs/

- Showcase 전용 결정 로그를 `apps/showcase/docs/logs/decisions.md`로 분리했습니다.
- repo 전역 `docs/logs/decisions.md`는 monorepo 전역 결정만 유지하고, 분리 결정 항목을 추가했습니다.
- plan·AGENTS·doc-work-log 참조 경로를 갱신했습니다.

변경 영역:

- 문서 관리 체계
- Showcase 결정 로그

관련 파일:

- `apps/showcase/docs/logs/decisions.md`
- `docs/logs/decisions.md`
- `apps/showcase/docs/plan/06-gaps-and-roadmap.md`
- `apps/showcase/docs/plan/07-mvp-decisions.md`
- `apps/showcase/docs/plan/README.md`
- `AGENTS.md`
- `docs/logs/doc-work-log.md`

### Showcase MVP 의사결정 문서화

- Vercel 공개·단일 도메인·apps/showcase 빌드, URL–MDI 전 화면, Login 제거 결정을 `07-mvp-decisions.md`, `decisions.md`에 반영했습니다.

변경 영역:

- Showcase MVP 의사결정

관련 파일:

- `apps/showcase/docs/plan/07-mvp-decisions.md`
- `apps/showcase/docs/plan/06-gaps-and-roadmap.md`
- `apps/showcase/docs/plan/README.md`
- `apps/showcase/docs/logs/decisions.md`
- `docs/logs/doc-work-log.md`

### docs/logs/doc-work-log.md 추가

- 문서 전용 작업 이력을 `docs/logs/doc-work-log.md`에 분리·기록했습니다.
- Showcase plan 문서 신규 작성 및 01-positioning 설득 포인트 보강 내역을 반영했습니다.

변경 영역:

- 문서 관리 체계

관련 파일:

- `docs/logs/doc-work-log.md`
- `docs/logs/work-log.md`

### Showcase 01-positioning 설득 포인트 보강

- 레거시(Nexacro 등) 익숙함, 생산성, AI 하네스(바이브 코딩), React 대중성, 미래지향성 5축 설득 포인트를 반영했습니다.

변경 영역:

- Showcase 기획 문서

관련 파일:

- `apps/showcase/docs/plan/01-positioning-and-audience.md`
- `apps/showcase/docs/plan/README.md`
- `docs/logs/doc-work-log.md`

### apps/showcase 기획 문서 추가

- SI 원청 PM용 GenOffice Showcase(Nexacro 대체 설득 데모) 기획 문서를 `apps/showcase/docs/plan/`에 작성했습니다.
- 포지셔닝, PM 데모 시나리오 A~D, IA, Nexacro 비교, demo 연동 스펙, Gap·로드맵을 분리해 정리했습니다.

변경 영역:

- Showcase 앱 기획 (앱 스캐폴딩은 미착수)

관련 파일:

- `apps/showcase/docs/plan/README.md`
- `apps/showcase/docs/plan/01-positioning-and-audience.md`
- `apps/showcase/docs/plan/02-demo-scenarios.md`
- `apps/showcase/docs/plan/03-information-architecture.md`
- `apps/showcase/docs/plan/04-nexacro-comparison.md`
- `apps/showcase/docs/plan/05-demo-integration.md`
- `apps/showcase/docs/plan/06-gaps-and-roadmap.md`
- `docs/logs/doc-work-log.md`

## 2026-06-15

### 로그 역순 정렬 규칙 추가

- 새 로그 항목을 파일 앞쪽에 추가하도록 `AGENTS.md` 규칙을 보강했습니다.
- 로그 파일은 최신 항목이 위로 오도록 역순으로 관리합니다.
- 같은 날짜 섹션 안에서도 최신 작업을 위에 추가합니다.

변경 영역:

- 문서 관리 체계
- AI 코딩 규칙

관련 파일:

- `AGENTS.md`
- `docs/logs/work-log.md`

### 작업 로그 관리 시작

- 리포지토리 수준의 작업 로그 관리를 시작했습니다.
- 패키지별 구현 로그 파일을 추가했습니다.
- 앞으로 파일을 변경하는 작업은 반드시 문서 로그를 남기도록 `AGENTS.md` 규칙을 업데이트했습니다.

변경 영역:

- 문서 관리 체계
- AI 코딩 작업 흐름

관련 파일:

- `AGENTS.md`
- `docs/logs/work-log.md`
- `docs/logs/decisions.md`
- `packages/*/docs/implementation-log.md`

### 빌드 가이드 역할 정리

- `docs/01.BUILD_GUIDE.md`를 빌드, 실행, 트러블슈팅 전용 문서로 다시 작성했습니다.
- 오래된 패키지명과 깨진 한글 내용을 현재 워크스페이스 구조 기준으로 정리했습니다.
- `AGENTS.md`의 검증 섹션에서 빌드 가이드를 참조하도록 연결했습니다.

변경 영역:

- 문서 구조
- 빌드 및 실행 가이드
- AI 에이전트 검증 규칙

관련 파일:

- `docs/01.BUILD_GUIDE.md`
- `AGENTS.md`
- `docs/logs/work-log.md`
- `docs/logs/decisions.md`

### 로그 한국어 작성 규칙 추가

- 작업 로그와 결정 로그를 한국어로 작성하도록 `AGENTS.md` 규칙을 추가했습니다.
- 기존 로그 시작 항목을 한국어로 정리했습니다.

변경 영역:

- 문서 관리 체계
- AI 코딩 규칙

관련 파일:

- `AGENTS.md`
- `docs/logs/work-log.md`
- `docs/logs/decisions.md`
- `packages/*/docs/implementation-log.md`

### 충돌 해결 후 에이전트 규칙 보강

- 다른 작업에서 정리된 `gen-datagrid` 문서 구조를 인정하고, `AGENTS.md`의 `GenDataGrid` 문서 경로를 현재 구조에 맞췄습니다.
- 중복된 `GenDataGrid` 문서 규칙을 정리했습니다.
- 깨진 한국어 로그 내용을 읽을 수 있는 한국어로 다시 정리했습니다.

변경 영역:

- AI 에이전트 규칙
- 문서 로그
- GenDataGrid 문서 경로

관련 파일:

- `AGENTS.md`
- `docs/logs/work-log.md`
- `docs/logs/decisions.md`
- `packages/gen-datagrid/docs/log/implementation-log.md`
