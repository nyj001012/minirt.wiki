# minirt wiki
## 일정
- 2023-06-27 (화)
- 2023-07-03 (월)
- 2023-07-06 (목)

## 구현 내용
- 물체, 빛, 카메라 회전 적용 (실시간 적용 X, 광원/구 회전 제외)
- 빛: spot brightness, hard shadows, ambiance lighting
- ESC를 누르면 창 닫히고 프로그램 종료
- X버튼 누르면 창 닫히고 프로그램 종료
- 이미지는 minilibX 사용

### 기본 내용
- 요소의 각 타입은 한 개 또는 여러 개의 개행으로 구분됨
- 한 요소의 각 정보는 한 개 또는 여러 개의 공백으로 구분됨
- 요소의 타입은 파일 내 어떤 순서로든 배열될 수 있음
- 대문자로 선언된 요소는 장면에서 한 번만 선언될 수 있음 (만약 여러 번 선언되면, 에러로 처리)
- 각 요소의 첫 번째 정보는 타입을 의미. 다음에 나오는 정보들은 정해진 순서
- 만약 파일 내 잘못된 설정이 있다면, 프로그램은 exit을 하고 "Error\n"를 출력하며 선택에 따라 에러 메시지를 보여줘야 함

### Ambient Lightning
- Ambient lightning: `A 0.2 255,255,255`
- identifier: A
- ambient lighting ratio: 0.0 <= ratio <= 1.0
- R,G,B colors: 0-255

### 카메라
- Camera: `C -50.0,0,20     0,0,1   70`
- idenfier: C
- 뷰 포인트의 x,y,z 좌표
- 3차원 정규화된 방향 벡터. 어디를 보고 있는지를 가리킴. 각 축에 대해 -1 <= vector <= 1
- FOV: 360도 기준 지평선의 각도. 0 <= degree <= 180

### 빛
- Light: `L -40.0,50.0,0.0  0.6      10,0,255`
- identifier: L
- 광원의 좌표
- 빛의 밝기: 0.0 <= ratio <= 1.0

### 구
- 지름 조절 가능
- Sphere: `sp 0.0,0.0,20.6   12.6   10,0,255`
- identifier: sp
- 구의 중심의 좌표
- 구의 지름
- R,G,B 색상값

### 평면
- Plane: `pl 0.0,0.0,-10.0 0.0,1.0,0.0 0,0,225`
- identifier: pl
- 평면 내 점의 위치: 방향 벡터 정규화 시 이용
- 정규화된 3차원 방향 벡터. 범위는 x, y, z축 각각 [-1,1]
- R,G,B 색상값

### 원기둥
- 너비, 높이 크기 조절 가능
- Cylinder: `cy  50.0,0.0,20.6.   0.0,0.0,1.0 14.2 21.42.  10,0,255`
- identifier: cy
- 원기둥의 중심 좌표
- 원기둥 축의 정규화된 3차원 벡터 (자전축과 비슷). 범위는 x, y, z축 각각 [-1,1]
- 원기둥의 지름
- 원기둥의 높이
- R,G,B 색상값

## 구조체
> https://github.com/GaepoMorningEagles/mini_raytracing_in_c

## 파트 배분
- 파싱: jihyeole
- 구현: yena

## 주간 목표
### 1주차
- yena: 프로젝트 초기 세팅(구조체, 유틸 파일 등등), 평면
- jihyeole: 파싱 전체

## Commit Convention
> '태그: 제목'의 형식으로 작성한다.

| Tag | Description |
|:---:|:------------|
| Feat | 새로운 기능을 추가
| Fix | 버그 수정 |
| Design | CSS 등 사용자 UI 디자인 변경 |
| !BREAKING CHANGE | 커다란 API 변경의 경우 |
| !HOTFIX | 급하게 치명적인 버그를 고쳐야하는 경우 |
| Style | 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우 |
| Refactor | 프로덕션 코드 리팩토링 |
| Comment | 필요한 주석 추가 및 변경 |
| Docs | 문서 수정 |
| Test | 테스트 코드, 리펙토링 테스트 코드 추가, Production Code(실제로 사용하는 코드) 변경 없음 |
| Chore | 빌드 업무 수정, 패키지 매니저 수정, 패키지 관리자 구성 등 업데이트, Production Code 변경 없음 |
| Rename | 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우 |
| Remove | 파일을 삭제하는 작업만 수행한 경우 |