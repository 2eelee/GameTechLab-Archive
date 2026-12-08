# GameTechLab-Archive

KRAFTON JUNGLE Game Tech Lab 4기에서 유현서가 맡은 작업을 정리한 저장소입니다.

2026년 8월 31일부터 매주 다른 팀과 C++·Direct3D 11 게임 엔진을 개발했습니다. 팀 코드는 이 저장소에 옮기지 않고, 각 팀 저장소의 커밋으로 연결했습니다.

## 대표 작업

### 충돌 검사와 이벤트 · 9주차

충돌체를 BVH에 등록해 겹칠 가능성이 있는 대상만 먼저 찾고, 실제 모양이 겹치는지는 그 대상에만 검사합니다. 두 충돌체의 응답 설정에 따라 무시, 겹침, 막힘으로 나눕니다. 새로 막히는 위치로는 이동하지 않습니다.

이전 프레임의 겹침 목록과 비교해 시작·종료 이벤트를 보냅니다. 이벤트를 처리하다가 액터를 삭제하더라도 처리가 끝난 뒤에 지워지도록 했습니다.

- **팀원 작업:** 박스와 캡슐의 교차 판정 수식, 구 스윕, Lua 연동. BVH 자료구조는 이전 주차의 팀 코드를 사용했습니다.
- **커밋:** 후보 검색 [`9a7d214`](https://github.com/minggong222/week9team6/commit/9a7d214e938fe8307da0f78edfb039d24be99a3e) · 응답과 겹침 이벤트 [`4dbb299`](https://github.com/minggong222/week9team6/commit/4dbb299f5bb1e60e8133a6116ed09be3389c31d4) · 정밀 판정 연결 [`97de144`](https://github.com/minggong222/week9team6/commit/97de144f4a1f2109bcd06fe0dde5c936f5068a28) · 삭제 보호 [`ead2b47`](https://github.com/minggong222/week9team6/commit/ead2b47afeebafd89968edf9655191099a4eeaf6) · 이동 취소 [`6ecedbb`](https://github.com/minggong222/week9team6/commit/6ecedbbcd6022835ff674f84e84d17b342f54920)

### FBX 메시 임포트와 캐시 · 10주차

FBX SDK로 정점, 재질, 본과 가중치를 읽어 엔진의 스태틱 메시와 스켈레탈 메시로 변환합니다. 변환한 결과는 바이너리 파일로 저장해 다음 실행부터 FBX 해석을 건너뜁니다.

캐시는 형식 버전과 원본 파일의 크기, 수정 시각이 모두 같을 때만 사용합니다. 저장하다가 실패해도 기존 캐시가 깨지지 않도록 임시 파일에 먼저 쓴 뒤 교체합니다.

- **팀원 작업:** 스켈레탈 메시의 데이터 구조 설계, CPU 스키닝, 스켈레탈 메시 뷰어.
- **확인하지 않은 것:** 캐시를 사용했을 때의 로딩 시간은 측정하지 않았습니다.
- **커밋:** 데이터 추출 [`d2e2010`](https://github.com/grukall/Week10/commit/d2e201091679544399833982ec3c6d3421231d19) · 스켈레탈 메시 변환 [`296ce07`](https://github.com/grukall/Week10/commit/296ce07031c08f9c9f57fdb713aefa860b2c9afe) · 스태틱 메시 [`42c2f10`](https://github.com/grukall/Week10/commit/42c2f106724cf8fc68eb58a9588abe79c9addf8d) · 캐시 [`07839e3`](https://github.com/grukall/Week10/commit/07839e3a85879613bb97d6bd0ebacf196aba1cff) · 메시 종류별 분리 [`5854548`](https://github.com/grukall/Week10/commit/5854548f318e26420860bcfe97c528e1d7da27d2)

### 루트 모션 · 11주차

이전 프레임과 현재 프레임의 루트 본을 비교해, 움직이고 회전한 만큼 액터에 적용합니다. 같은 움직임이 두 번 적용되지 않도록 포즈의 루트 본은 첫 프레임에 고정합니다.

애니메이션이 반복되는 프레임에서는 끝까지 남은 이동량과 처음부터 현재까지의 이동량을 나누어 더합니다. 두 위치를 그대로 빼면 캐릭터가 뒤로 튀기 때문입니다.

- **팀원 작업:** 애니메이션 재생 기반. 루트 본과 액터의 회전 중심이 달라 위치가 어긋나는 문제도 이후 팀원이 수정했고, 루트 모션을 애니메이션 그래프에 연결했습니다.
- **커밋:** 이동량 추출 [`2d2ee6d`](https://github.com/808Jade/week11_team2/commit/2d2ee6dcad87c78e1ce90ca808227147067cecc7) · 루트 고정 [`16ea7c3`](https://github.com/808Jade/week11_team2/commit/16ea7c3d7e7a719de6d839270bbdd9388561f6f5) · 이동 적용 [`5c6ce0c`](https://github.com/808Jade/week11_team2/commit/5c6ce0c441f45052de44ce6678ecdfdce5e15dd2) · 회전 적용 [`f8ef221`](https://github.com/808Jade/week11_team2/commit/f8ef221a8787d136df028e46102b719aee69010e)

### 지형 클릭 이동 · 14주차

지형을 클릭하면 캐릭터가 그곳까지 걸어갑니다. 클릭 광선이 지나는 하이트맵 칸만 가까운 순서로 검사해 지점을 찾고, 내비메시 경로의 꺾이는 점을 차례로 따라갑니다.

1초 동안 5cm도 움직이지 못하면 막힌 것으로 보고 현재 위치에서 경로를 한 번 다시 찾습니다. 그래도 막히면 이동을 멈춥니다.

- **팀원 작업:** 내비메시 생성과 저장, 지형 렌더링과 충돌, 캐릭터 이동. 내비메시를 만들 때 쓰는 지형·메시 정보 수집은 직접 작성했습니다.
- **커밋:** 지형 광선 검사 [`5a6c06c`](https://github.com/ppika-chu/week14_team7/commit/5a6c06c752bbf1a19837eeb39334b2a7bdbc2e2c) · 경로 이동 [`7a09916`](https://github.com/ppika-chu/week14_team7/commit/7a09916d10f5b9ffa8895ccbba60a04d8ca7a1a1) · 막힘 판정 [`de8b49d`](https://github.com/ppika-chu/week14_team7/commit/de8b49dd54159e7147423cec8baa297ab1dce504) · 경로 재탐색 [`179b41b`](https://github.com/ppika-chu/week14_team7/commit/179b41bb656a1b4f18512e6abb61473a854306df) · 내비메시용 정보 수집 [`ecea7d3`](https://github.com/ppika-chu/week14_team7/commit/ecea7d3d28b6fe0c7d1a174a93f04643d20704d4)

## 주차별 작업

| 주차 | 주제 | 맡은 작업 | 주요 커밋 |
| --- | --- | --- | --- |
| [1](https://github.com/tiresomenist/GameTechLabWeek1) | 팀 게임 | 텍스처 매핑, 피격 효과, 게임 HUD | [`149bcf9`](https://github.com/tiresomenist/GameTechLabWeek1/commit/149bcf9ba1e4aea1446bb206c7d6d757ce837675) [`22399f5`](https://github.com/tiresomenist/GameTechLabWeek1/commit/22399f5f1a33d000c292cf16db01624981189151) [`87d41dc`](https://github.com/tiresomenist/GameTechLabWeek1/commit/87d41dcc11a8e242662aacf56a8eb8bcacf4c4e2) [`14bd2bb`](https://github.com/tiresomenist/GameTechLabWeek1/commit/14bd2bba966ecb4bf00d2cccec5d305b020d8daf) |
| [2](https://github.com/2eelee/TechlabWeek2) | 3D 월드와 에디터 | 기즈모 조작, 마우스 피킹 개선, 메모리 통계 | [`768a817`](https://github.com/2eelee/TechlabWeek2/commit/768a817502055211f9d8b3c162fb6bc10aa84db4) [`89d8c3f`](https://github.com/2eelee/TechlabWeek2/commit/89d8c3fb18bc9be47e2fe1fbf277836ab59b7706) [`c69b5d5`](https://github.com/2eelee/TechlabWeek2/commit/c69b5d5aefc34e5feb2e34f4a23003363d616517) [`830182c`](https://github.com/2eelee/TechlabWeek2/commit/830182ca198391e163e89a7b846edaf5a3939652) |
| [3](https://github.com/HyoJeongYang0213/week3) | 텍스처와 씬 관리 | 폰트 텍스트 렌더링, UUID 라벨, 에디터 설정 저장 | [`920cca2`](https://github.com/HyoJeongYang0213/week3/commit/920cca2a39f80d48009cd537d65631db9e181155) [`0e3154b`](https://github.com/HyoJeongYang0213/week3/commit/0e3154b192cda5b8236c230af18fb70b4e044f92) [`ee552bf`](https://github.com/HyoJeongYang0213/week3/commit/ee552bf35622ac0b3bdd53c9c5f73a50c6d655d7) |
| 4 | OBJ와 스태틱 메시 | 섹션별 렌더링과 재질 적용, UV 스크롤, 재질 편집 | 팀 저장소 비공개 |
| [5](https://github.com/Kimyoungkyun-jg/week5_team2) | 렌더링 최적화 | 상수 버퍼 갱신 최적화, CPU·GPU 시간 측정, 통계 패널 | [`4853092`](https://github.com/Kimyoungkyun-jg/week5_team2/commit/485309237f98a7df711d601695bcab3412158a42) [`1065a76`](https://github.com/Kimyoungkyun-jg/week5_team2/commit/1065a769c6cf55b2097101087be3ee6992c66674) [`7f2c9e0`](https://github.com/Kimyoungkyun-jg/week5_team2/commit/7f2c9e0467a0e1b732294d04ded92cb5c1ddb509) [`ca5226f`](https://github.com/Kimyoungkyun-jg/week5_team2/commit/ca5226ffa030bd54603937d19242176eb1a59b42) |
| [6](https://github.com/hhj-ini/Newtori) | 에디터와 PIE | 월드·액터 복제, 컴포넌트 추가와 계층 편집 | [`ce59b4c`](https://github.com/hhj-ini/Newtori/commit/ce59b4cfc52925219bdfe9a396a102533dc4c18a) [`c177e55`](https://github.com/hhj-ini/Newtori/commit/c177e55f5d22f9ed1aba1bf76621b81eb9099542) [`592fb2d`](https://github.com/hhj-ini/Newtori/commit/592fb2d3a5131d6b131d2ac058904d8332973500) [`1226d67`](https://github.com/hhj-ini/Newtori/commit/1226d6774a991eea2044d99441da5a9ae5ea8fc8) |
| [7](https://github.com/ksang9609/Techlab4_Week07_Team3) | 조명 | 탄젠트 생성 연결, 노멀 매핑 | [`88a1635`](https://github.com/ksang9609/Techlab4_Week07_Team3/commit/88a16358ed1e8d6f82e76313fef1982b07698fc6) [`24fa2d0`](https://github.com/ksang9609/Techlab4_Week07_Team3/commit/24fa2d0ab07c8a967042586e9401a72b75ebe217) [`47fecdb`](https://github.com/ksang9609/Techlab4_Week07_Team3/commit/47fecdbf58f5854c5c8d4938819274222f97130f) |
| [8](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6) | 그림자 | 그림자를 만드는 물체의 BVH 컬링, 불필요한 그림자 패스 생략 | [`63364cb`](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6/commit/63364cbce36236b974fc425af040e8fd02e0554d) [`6d37e22`](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6/commit/6d37e223df33073395c0942299583e1f8896cc34) [`645d014`](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6/commit/645d014b931a11df5edf7b5175f27758fc11ac91) [`3c6c124`](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6/commit/3c6c124a9c99e53a6686ed38296af63ca24cf958) |
| [9](https://github.com/minggong222/week9team6) | 충돌과 Lua, 카메라 | 충돌 검사와 이벤트, 페이드·비네팅·감마 보정 | [`4dbb299`](https://github.com/minggong222/week9team6/commit/4dbb299f5bb1e60e8133a6116ed09be3389c31d4) [`d4a1c8b`](https://github.com/minggong222/week9team6/commit/d4a1c8b62d706df5de77d887fb721ffc81f1a2f5) [`d7b3818`](https://github.com/minggong222/week9team6/commit/d7b3818046c7d03ac2e13e3a16ac42821a5ab3a4) [`1d3c076`](https://github.com/minggong222/week9team6/commit/1d3c07621281a2deb7b3d125bf7e043b90e5962f) |
| [10](https://github.com/grukall/Week10) | 스켈레탈 메시 | FBX 메시 임포트, 바이너리 캐시 | [`296ce07`](https://github.com/grukall/Week10/commit/296ce07031c08f9c9f57fdb713aefa860b2c9afe) [`07839e3`](https://github.com/grukall/Week10/commit/07839e3a85879613bb97d6bd0ebacf196aba1cff) |
| [11](https://github.com/808Jade/week11_team2) | 애니메이션 | 루트 모션, 본 가중치 히트맵, 스키닝 시간 측정 | [`5c6ce0c`](https://github.com/808Jade/week11_team2/commit/5c6ce0c441f45052de44ce6678ecdfdce5e15dd2) [`6e8d6d6`](https://github.com/808Jade/week11_team2/commit/6e8d6d654d4ab85e789e00c10bef6392089be769) [`ef96444`](https://github.com/808Jade/week11_team2/commit/ef964447e1f0a42d5591be2c3abdc789c796d27a) |
| [12](https://github.com/rurain7763/WEEK12TEAM6) | 파티클 | 거리별 LOD, SAT 박스 스윕, 파티클 충돌과 Lua 이벤트 | [`9e60888`](https://github.com/rurain7763/WEEK12TEAM6/commit/9e60888b4c1777272b72e3cadd037f5f05076e16) [`29e306c`](https://github.com/rurain7763/WEEK12TEAM6/commit/29e306cabd3170bd20701a3090acffd039eaa017) [`250198c`](https://github.com/rurain7763/WEEK12TEAM6/commit/250198c6269775d2dc62cfeca2f692d92a437c39) [`d67ca09`](https://github.com/rurain7763/WEEK12TEAM6/commit/d67ca090f902608f1e3de5ec815eb1ac55e90075) |
| [13](https://github.com/bigeaglesman/Week13_Team3) | 물리 | Physics Asset 에디터의 충돌체·관절 편집, 부분 래그돌 설정 | [`9b0d953`](https://github.com/bigeaglesman/Week13_Team3/commit/9b0d953e35cd9a22e211df12803d4bbae8bd0e09) [`8353dab`](https://github.com/bigeaglesman/Week13_Team3/commit/8353dab84550e8bbedb1db352202c2d460fa61a0) [`f9a4e41`](https://github.com/bigeaglesman/Week13_Team3/commit/f9a4e411fad6f897c20f9e5da61dbe1053b17621) [`ae84275`](https://github.com/bigeaglesman/Week13_Team3/commit/ae84275b5d5d27684646aaf78ccf99574c0d5115) |
| [14](https://github.com/ppika-chu/week14_team7) | 지형과 길 찾기 | 스플랫 맵 블렌딩, 지형 클릭 이동 | [`d41c181`](https://github.com/ppika-chu/week14_team7/commit/d41c18114ec6ed5f64e3ff2c1413b1dc63f219ce) [`5a6c06c`](https://github.com/ppika-chu/week14_team7/commit/5a6c06c752bbf1a19837eeb39334b2a7bdbc2e2c) [`7a09916`](https://github.com/ppika-chu/week14_team7/commit/7a09916d10f5b9ffa8895ccbba60a04d8ca7a1a1) |
| [15](https://github.com/ppika-chu/week15_team4) | 게임 제작 | 부대 선택과 명령, 전장 HUD와 미니맵, 카메라, 지형 광선 검사 개선 | [`83ab9af`](https://github.com/ppika-chu/week15_team4/commit/83ab9afd2293109c73c39377f0eb5f6ea9ad6eb1) [`060dbd1`](https://github.com/ppika-chu/week15_team4/commit/060dbd1d59b1054e8d5730a679d1a9a7e14fe15a) [`e136890`](https://github.com/ppika-chu/week15_team4/commit/e136890486c159ed4f0a1edf6aa22517cc51faae) [`aee09f6`](https://github.com/ppika-chu/week15_team4/commit/aee09f690f553df85a68b40495671b8662eba4e5) |

갱신 2026-12-08
