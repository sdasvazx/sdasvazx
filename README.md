# 박현

**웹 개발자** · Java · Spring Boot · React · MySQL

사내 업무와 게임 클랜 운영에 필요한 웹 서비스를 개발합니다. 캘린더 일정, 개인 소지품, 클랜 출석처럼 여러 사람이 함께 쓰는 데이터에서 **누가 무엇을 조회하고 수정할 수 있는지**를 설계하는 데 관심이 있습니다.

## 프로젝트 한눈에 보기

| 프로젝트 | 담당 기능 | 주요 작업 |
| --- | --- | --- |
| [LeanDash](https://github.com/kdtLEANDASH/2026leandash) | 사내 캘린더 백엔드 | [통합 조회](https://github.com/kdtLEANDASH/2026leandash/commit/8b066c1746a8ed8fa426a2afe2dbbc38df488c1c) · [일정 편집 권한](https://github.com/kdtLEANDASH/2026leandash/commit/e3358f895c954375b46067ba6ad7cd2f9b545c39) |
| [RoomFit](#roomfit) | 내 짐 관리와 관리자 기능 | 세트 등록 · 사진 연결 · 감사 기록 |
| [Clan Manager · Lucky](https://github.com/sdasvazx/clanmanager-lucky) | 멤버 정보 관리와 자료 내보내기 | [24시간 수정 권한](https://github.com/sdasvazx/clanmanager-lucky/commit/64410a5751e358796e7d86398c15657b171fa8c6) · [엑셀 내보내기](https://github.com/sdasvazx/clanmanager-lucky/commit/be8c0e1ce20b8bfb155b2d4a14cf7ac19a15f71c) |
| [Clan Manager · Ghost](https://github.com/sdasvazx/clanmanager-ghost) | 클랜별 출석과 보상 분배 | [출석 및 재분배](https://github.com/sdasvazx/clanmanager-ghost/commit/bc8113dd45b8eb4b32188877de48ef5498192b3d) · [페널티 표시](https://github.com/sdasvazx/clanmanager-ghost/commit/c832eb4c5fdf563966de6949e482c7e80f7cf9d8) |

## 팀 프로젝트

### LeanDash

**사내 업무 플랫폼 · 백엔드**

직원이 회사 일정과 공휴일을 한 화면에서 확인할 수 있도록 통합 캘린더 조회 API를 구현하고 공공 API에서 공휴일 정보를 불러왔습니다. 회사 일정을 등록하거나 수정할 때는 사용자 권한을 확인하도록 했습니다.

휴가 신청이 승인되거나 반려되면 신청자가 서비스 안에서 결과를 받아볼 수 있도록 알림을 구현했습니다.

[공휴일 연동](https://github.com/kdtLEANDASH/2026leandash/commit/755083ce7e5d93b7e9c7327594f7379814f5fb3b) · [휴가 승인·반려 알림](https://github.com/kdtLEANDASH/2026leandash/commit/daae96333098d20ad6eecf1f957fc2fa58b72425)

### RoomFit

**내 짐 관리 · 프론트엔드 및 백엔드**

물건을 하나씩 입력하는 수고를 줄이기 위해 기존 항목을 복제하거나 여러 물건을 세트로 등록할 수 있게 했습니다. 물건별로 사진을 연결하고, 목록에서 필터와 정렬을 사용해 원하는 항목을 찾을 수 있도록 했습니다.

관리자 기능에서는 메뉴 구성과 관리 작업을 감사 기록으로 남기는 부분을 담당했습니다.

## Clan Manager

게임 클랜의 캐릭터와 공지, 활동별 출석을 관리하는 웹 서비스입니다.

### Lucky · 멤버 정보 관리

멤버가 마이페이지에서 자신의 스킬 달성 내역을 직접 저장하도록 구현했습니다. 수정 가능한 시간을 24시간으로 제한하고, 스킬 화면에서 현재 수정 가능 여부를 안내했습니다.

운영자는 전투 관리 화면에서 멤버 목록을 엑셀로 내려받을 수 있습니다.

[마이페이지 저장](https://github.com/sdasvazx/clanmanager-lucky/commit/47ca7ac2e6681ae33958550e4cf205a1f070b2df) · [수정 권한 안내](https://github.com/sdasvazx/clanmanager-lucky/commit/da2122713c46d6b7d9ccaedcdc5d3c7c881c7cdb) · [전투 관리 화면 변경](https://github.com/sdasvazx/clanmanager-lucky/commit/4a0cddbeb1ffd889c07ac6bda079b577bdef0b33)

### Ghost · 클랜별 출석과 보상 분배

출석을 반영할 클랜을 지정할 수 있도록 하고, 페널티도 적용 대상 클랜에 맞춰 표시하도록 수정했습니다. 보상 분배에서 제외된 몫은 다시 분배할 수 있도록 했습니다.

관리자가 멤버의 공격력 정보 수정 허용 시점을 정할 수 있도록 하고, 전투력 목록에는 클랜별 필터를 추가했습니다.

[공격력 갱신 권한](https://github.com/sdasvazx/clanmanager-ghost/commit/f7f1c8c2419f13faca712961f86632e4ef34f0e7) · [클랜 필터와 재고 다중 신청](https://github.com/sdasvazx/clanmanager-ghost/commit/b59582db2c69bf35c501b8e833fb12f47666b877)

