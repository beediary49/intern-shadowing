# Intern Shadowing v53 — Part 1 문장 싱크 수정

Part 1 19:56~20:46에 묶여 있던 문장을 원본 SRT 기준으로 두 구간으로 나눴습니다.

- 19:56.44~20:21.04: So here I am, applying to be one of your interns.
- 20:21.04~20:46.56: Because the more I think about this idea, the more tremendous I think it is.

기존 v52 기능, Google 동기화, 메모, 로컬 영상 저장 기능을 유지합니다.

GitHub에는 ZIP이 아닌 **압축 해제한 파일들**을 저장소 루트에 올리세요.


## v54 — Part 1 싱크 보정
- 00:22:38.72~00:22:53.80: `Eager to learn.` → `But I'll get there. Eager to learn.`
- 원본 SRT와 사용자 화면 자막을 기준으로 누락된 앞부분 복원.
- 재생 시간 및 문장 시작점 변경 없음. 기존 기록 키 유지.


## v55 (2026-12-04) — Part 1 28:25~29:13 문장 분리
- 28:25.84~28:45.64: I will personally see the dresses before they are FedExed.
- 28:45.64~29:13.36: And I promise you they will be at your front door by 9:00 a.m. Friday, okay?
- 원본 SRT의 전환 시점 기준. 영상 프레임 직접 대조는 아님.
- 기존 첫 문장 시작 시간 유지해 관련 학습 기록 키를 보존합니다.


## v56 — Part 1 29:45~30:18 문장 분리
- 29:45.44 ~ 30:02.64: Oh, thank you so much for your patience.
- 30:02.64 ~ 30:18.12: And I am gonna refund you back all your money. It's the...
- 원본 SRT에 기재된 반복 전환 시간 기준, 실제 영상 프레임 재검증은 수행하지 않음.
- 첫 문장 시작 시간 유지하여 기존 학습 기록 연결 유지.


## v57 — Part 1 30:18~31:08 싱크 교정
- 30:18.20~30:38.36: Hey, you check this one off your list, okay?
- 30:38.44~31:08.40: This is done. And, Rachel, have a great wedding.
- 원본 Part 1 SRT에서 30:38.44에 This is done 시작을 확인하여 다음 학습 구간으로 이동했습니다.
- 학습 시작 시각(키)과 영상 저장, 학습 기록은 유지됩니다.


## v58 — Part 1 31:44~32:03 싱크 수정
- 기존: `You learn so much.`
- 수정: `I mean, it's so good. You learn so much.`
- 재생 구간 31:44.28~32:03.84 유지. SRT와 사용자 캡처에 나타난 누락 문구 복원.
- 기존 시작 시점 유지로 문장별 학습 기록 키 변경 없음.


## v59 — Part 1 32:03 싱크 수정
- `What am I doing?` → `Okay, what's up? What am I doing?`
- 원본 SRT 해당 문장: 32:03.92~32:06.20. 기존 학습 구간 0.92초를 2.28초로 수정.
- 다음 Cameron 문장 시작을 32:06.20으로 변경; `originalStart`를 사용하여 기존 메모·즐겨찾기·학습 완료 키 유지.
- SRT의 32:04.92~32:06.20은 다음 자막과 겹치므로 영상 실제 재생에서는 대사 경계 검증 권장.


## v60 — 구간 반복 기본 ON
- 앱을 열면 구간 반복이 자동으로 ON으로 시작합니다.
- 사용 중 버튼을 누르면 OFF로 전환할 수 있습니다. 앱을 새로 시작하면 ON으로 돌아옵니다.
- 기존 학습 기록, IndexedDB 영상 보관함 및 Google 동기화에 영향이 없습니다.


## v61 — Part 1 35:49~41:07 화면 자막 6건 보정

- 2149.56~2161.48초: Hey, Ben. How's it goin'?
- 2161.56~2163.04초: It's going good, real good. Thank you.
- 2163.12~2189.48초: Excellent. Take a seat around the corner, and someone from talent acquisition will come get you.
- 2355.12~2374.04초: I love that five. Can we make it more graphic?
- 2392.24~2415.20초: That is a great red. It is going to fly outta here.
- 2451.76~2467.76초: Mia? Tell me that thing again.

- 문장 시작/종료 시간은 유지하여 기존 구간 반복 및 학습 기록 키를 보존합니다.
- 캡처 화면 자막과 Part 1 SRT를 비교해 빠진 부분을 복원했습니다. 실영상 재생 테스트는 별도 필요합니다.


## v62 — Part 1 43:08~44:08 세 문장 분리
- 43:08.24–43:26.44: This is the first time we are hiring senior interns.
- 43:26.44–43:50.08: So some of our intern questions may not exactly fit your profile.
- 43:50.08–44:08.12: But we're gonna go for it anyway, okay?
- 최초 문장 시작시간 유지(기존 기록 키 유지), 원본 SRT 전환 시간에 맞춰 분리.
- 기존 영상 보관함/구간 반복 기본 ON/Google 기록 보존.


## v63 시작 시 영상·스크립트 동기화
- 앱 시작 시 마지막 영상 재생 시점의 문장을 자동 선택하고 문장 목록 중앙에 표시합니다.
- 영상 위치 복원이 끝난 뒤 실제 재생 시간에 맞춰 다시 정렬합니다.
- 영상 위치는 기존 방식대로 복원하며 정렬 작업은 스크립트만 스크롤합니다.
- 기존 영상 보관함, 학습 기록, 반복 기본 ON 모두 유지합니다.


## v64 — 한국어→영어 영작 테스트
- 문장 우측 ○/✓ 버튼으로 영어 영작 테스트창을 엽니다. 버튼만 눌러서는 완료 상태가 바뀌지 않습니다.
- 한국어 뜻을 보고 영어를 작성한 뒤 **정답 확인**으로 원문과 비교합니다.
- **학습 완료 저장 / 완료 취소**는 테스트창에서 직접 실행하며 기존 Firebase 동기화와 연결됩니다.
- 한국어 번역은 원본 자료에 없으므로 외부 서비스(MyMemory, 인터넷 필요)에서 가져오며, 처음 한 번 받은 번역은 이 기기에 저장해 오프라인에서 재사용합니다. 번역이 잘못됐다면 직접 수정 가능합니다.
- 번역 자동 불러오기 시 영어 문장만 외부 서비스에 전송됩니다. 시험 답안은 전송하지 않습니다.
- 영작 답안과 한국어 번역은 현재 기기의 로컬 저장소에 보관되며 Google 계정 간 동기화되지 않습니다.
- 기존 MP4, 스크립트 시간, 메모, 즐겨찾기, 기존 완료 기록, 반복 ON 기본값은 유지합니다.


## v65 — Part 1 자막 누락 복원 (44~49분)
- 44:09~44:28: `Okay, good. Where'd you go to school?`
- 45:10~45:29: `Probably not. He graduated in 2009.`
- 48:38~48:40: `Oh, no, no. Yeah, I get it.`
- 원본 SRT 및 사용자 캡처 기준. 시작/종료 시간 변경 없음.
- 메모·학습 완료·즐겨찾기 키, v64 영작 테스트 및 구간 반복 기본 ON 유지.


## v66 — Part 1 48~51분 싱크/메모장 수정
- 49:09~50:00 긴 문장 2개로 분리(49:42.64 기준).
- 50:31 “Wait. Did not realize you were 70.” 복원.
- 메모창 제목은 변경된 영어 원문을 표시하고, 50:31 구간의 전체 한국어 뜻을 별도 안내합니다.
- “뜻을 메모에 추가”를 눌러 기존 메모를 보존하면서 전체 번역을 덧붙일 수 있습니다. 기존 사용자 메모를 자동으로 덮어쓰지 않습니다.
- 학습기록 키는 기존 49:09, 50:31 시작점 유지.


## v67 — Part 1 53분~63분 싱크 수정
- 53:41 `Really?` 복원
- 54:02 `We did?` 복원
- 54:26 및 54:30 `No, no, no.` 복원
- 56:39~57:30 긴 문장을 57:04.72 기준 두 문장으로 분리
- 58:59 `This could be...` 복원
- 1:01:55 `Minimum?` 복원
- 1:03:17 환영 인사 `ATF` 표기 수정
- 기존 학습 완료/메모/즐겨찾기 기록을 연결할 수 있도록 기존 문장의 시작시간 유지.
- 원본 SRT 및 사용자가 보낸 영상 자막 화면 기준 수정. MP4 영상 실제 반복 재생 검증은 별도로 필요.
