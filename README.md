# Daon AION2 Boss Gimmick Meter · 다온 아이온2 보스 기믹 미터기

**AION2 원정 · 초월 · 성역 패턴 도우미**  
**AION2 Expedition · Transcendence · Sanctuary pattern helper**

보스 패턴을 몰라도 화면과 음성으로 "지금 무엇을 해야 하는지" 알려 주는 초보자용 오버레이입니다.  
A beginner-friendly overlay that tells you what to do right now, on screen and by voice.

딜 순위가 아니라 보스 기믹을 보여 줍니다. 계속 업데이트 중입니다.  
It shows boss mechanics, not damage rankings. It is still being updated.

**현재 버전 / Current version: 1.2.0** (2027-01-01) · [업데이트 내역 / What's new](#updates)

**[⬇ EXE 1.2.0 내려받기 / Download EXE 1.2.0](https://github.com/wkaqkddl123-ops/Daon-AION2-Boss-Gimmick-Meter/releases/latest)**

[![demo](docs/demo.gif)](docs/demo.mp4)

▶ [소리가 있는 42초 영상 보기](docs/demo.mp4)  
▶ [Watch the 42-second video with sound](docs/demo.mp4)

원정 장면은 실제 플레이 녹화에 경고창을 합성한 것이고, 초월·성역 장면의 배경은 설명용 그림입니다.  
The expedition scenes are a real recording with the overlay composited on top; the transcendence and sanctuary backgrounds are illustrations.

> ⚠️ 패킷을 읽는 방식은 게임 운영정책에 어긋날 수 있고, 계정 제재 위험은 사용자 본인에게 있습니다.  
> ⚠️ Reading network packets may violate the game's terms of service. Any risk to your account is your own.
>
> 게임 메모리를 읽거나 게임 파일을 고치지 않습니다.  
> It does not read game memory or change game files.

## 필요한 프로그램 / Required programs

**EXE 하나만 받으면 됩니다.** 파이썬이나 다른 파일은 필요 없고, Npcap만 처음 한 번 설치하세요.  
**You only need the EXE.** No Python or other files; just install Npcap once.

| 프로그램 / Program | 필요 여부 / Needed | 다운로드 / Download |
|---|---|---|
| **Npcap** | **필수** — 보스 신호를 읽습니다<br>**Required** — reads boss signals | [npcap.com/#download](https://npcap.com/#download) |
| Windows 10 / 11 (64-bit) | 필수 / Required | — |
| AION2 PC | 필수 / Required | [aion2.plaync.com](https://aion2.plaync.com/) |
| Windows 한국어 언어 팩<br>Korean language pack | 선택 — 보스 대사로 알아보는 일부 경고<br>Optional — some alerts that read Korean boss dialogue | [Microsoft 안내 / guide](https://support.microsoft.com/en-us/windows/hardware/input-devices/language-packs-for-windows) |
| Windows 음성<br>Windows voices | 선택 — 외국어 음성 (없으면 영어 음성이나 알림음)<br>Optional — foreign voices (otherwise English or a chime) | [Microsoft 안내 / guide](https://support.microsoft.com/topic/4c83a8d8-7486-42f7-8e46-2b0fdf753130) |

Npcap을 설치할 때 **"Install Npcap in WinPcap API-compatible Mode"** 를 체크하세요.  
When installing Npcap, tick **"Install Npcap in WinPcap API-compatible Mode"**.

## 사용 방법 / How to use

1. Npcap을 설치합니다.  
   Install Npcap.
2. [Releases](https://github.com/wkaqkddl123-ops/Daon-AION2-Boss-Gimmick-Meter/releases/latest)에서 `Daon-AION2-Boss-Gimmick-Meter.exe`를 받아 새 폴더에 넣습니다 (설정과 기록이 옆에 저장됩니다).  
   Download `Daon-AION2-Boss-Gimmick-Meter.exe` from [Releases](https://github.com/wkaqkddl123-ops/Daon-AION2-Boss-Gimmick-Meter/releases/latest) into a new folder (settings and logs are saved next to it).
3. **던전에 들어가기 전에** 실행하고, 관리자 권한 창에서 "예"를 누릅니다.  
   Run it **before entering a dungeon** and choose "Yes" in the administrator prompt.
4. 게임을 **테두리 없는 창 모드**로 둡니다. 전용 전체화면에서는 보이지 않습니다.  
   Use **borderless window mode**. It is not visible in exclusive full screen.
5. 끌 때는 작업 표시줄 오른쪽 아래의 빨간 "다" 아이콘에서 종료하거나 Ctrl+Alt+Q를 누릅니다.  
   To quit, use the red "다" tray icon or press Ctrl+Alt+Q.

서명되지 않은 EXE라 Windows SmartScreen 경고가 나올 수 있습니다. "추가 정보 → 실행"을 누르면 켜집니다.  
The EXE is not signed, so Windows SmartScreen may warn you. Choose "More info → Run anyway" to start it.

## 적용 언어 / Languages

![languages](docs/languages.png)

| 언어 / Language | 경고 제목·음성 문구·화면<br>Alert titles, voice lines, UI | 자세한 설명<br>Detailed tips |
|---|---|---|
| 한국어 Korean | ✅ | ✅ |
| 미국식 영어 English (US) | ✅ | ✅ |
| 영국식 영어 English (UK) | ✅ | ✅ |
| 일본어 日本語 | ✅ | 🔄 |
| 대만어(번체) 繁體中文 | ✅ | 🔄 |
| 간체 중국어 简体中文 | ✅ | 🔄 |
| 스페인어 Español | ✅ | 🔄 |
| 포르투갈어 Português | ✅ | 🔄 |
| 프랑스어 Français | ✅ | 🔄 |
| 독일어 Deutsch | ✅ | 🔄 |
| 이탈리아어 Italiano | ✅ | 🔄 |

🔄 추가 업데이트 중: 아직 번역되지 않은 긴 설명과 일부 배치도 글은 영어로 나옵니다.  
🔄 In progress: long tips and some diagram notes that are not translated yet appear in English.

추가 예정: 태국어, 베트남어, 인도네시아어.  
Planned: Thai, Vietnamese, Indonesian.

번역은 원어민 검수를 받지 않았습니다. 틀린 곳은 Issues에 알려 주세요.  
Translations have not been checked by native speakers. Please report mistakes in Issues.

보스 이름은 외국어에서 모두 영어 이름으로 나옵니다.  
Boss names appear in English in every language other than Korean.

## 모든 기능 / All features

- 보스가 기술을 쓰는 순간 패턴 이름과 피하는 법을 화면에 띄웁니다.  
  Shows the pattern name and how to handle it the moment the boss casts.
- 패턴을 음성으로 읽어 줍니다. 한국어는 음성 파일이 들어 있고, 다른 언어는 Windows에 설치된 음성을 씁니다.  
  Reads patterns aloud. Korean voice files are included; other languages use the voices installed in Windows.
- 장판 그림으로 위험한 곳과 안전한 곳을 보여 줍니다.  
  Small pictures show dangerous and safe areas.
- 신호등·빙고 같은 자리 패턴은 배치도로 보여 줍니다.  
  Position patterns such as traffic lights and bingo come with a layout diagram.
- 미니맵 위에 내 자리 번호를 그립니다 (FHD·QHD·4K 자동 맞춤).  
  Draws position numbers on the minimap (fits FHD, QHD and 4K automatically).
- 다음에 올 패턴 순서(족보)와 남은 시간을 보여 줍니다.  
  Shows the upcoming pattern order and timers.
- HP 구간이 가까워지면 미리 알려 줍니다.  
  Warns in advance near HP thresholds.
- 나에게 걸린 표식(폭탄·낙뢰·사슬 등)을 따로 알려 줍니다.  
  Separate alerts for marks on you (bomb, lightning, chain and so on).
- 구슬·만두 순서와 내 차례를 세어 줍니다.  
  Counts orb and slime order and tells you when it is your turn.
- 보스 HP, 무력화 게이지, 핑, FPS, 오드 에너지, 오늘 키나를 보여 줍니다.  
  Shows boss HP, stagger gauge, ping, FPS, Od energy and today's kinah.
- 필드보스 시간표와 출현 5분 전 알림이 있습니다.  
  Field boss timetable with an alert 5 minutes before spawn.
- 던전과 보스를 자동으로 알아보고, 전투 기록을 내 PC에만 저장합니다.  
  Detects the dungeon and boss automatically, and saves fight logs on your PC only.
- 경고창, 상태 창, 배치도 등 창마다 크기와 글자 크기(50~200%), 투명도를 조절하고 글꼴을 고를 수 있습니다.  
  Set the size and text size (50–200%) and transparency of each panel (alerts, status, diagrams and more), and choose the font.
- 게임 해상도를 자동으로 맞추고, 창 모드에서는 HD부터 4K까지 직접 고를 수 있습니다.  
  Fits the game resolution automatically; for windowed mode you can pick one from HD to 4K.
- 창 위치를 옮길 수 있고, 녹화·방송에 보일지 고를 수 있습니다.  
  Panels can be moved, and you can choose whether recordings show them.
- 경고창 등 네 가지 창의 모양을 예시 그림을 보고 고릅니다.  
  Pick the look of four panels from example pictures.
- 다음 패턴 카운트다운, 입장 공략 카드, 전투 요약 카드가 있습니다.  
  Countdown to the next pattern, guide card on entry and summary card after the fight.
- 저장된 기록으로 게임 없이 연습하고, 예전 트라이와 비교합니다.  
  Practice with saved fights without the game, and compare with earlier tries.
- 패턴마다 알림을 켜고 끄고, 내 역할·숙련 모드·음성 크기와 빠르기를 정합니다.  
  Turn alerts on or off per pattern, and set your role, expert mode, voice volume and speed.
- 화면 설정을 이름으로 저장하고, 새 버전이 나오면 알려 줍니다.  
  Save layouts by name and get notified about new versions.
- 개발자 창에서 실시간 패킷을 봅니다.  
  See live packets in the developer window.
- 설정 창의 언어 탭에서 바로 언어를 바꿉니다.  
  Switch languages instantly in the Language tab of the settings window.

## 크기 · 투명도 · 글꼴 · 해상도 바꾸기 / Change size, transparency, font and resolution

![size settings](docs/size-settings.png)

버튼 창의 **설정 → 화면 · 크기** 탭에서 바꿉니다. 바꾸는 즉시 적용되고 저장됩니다.  
Open **Settings → Display · Size** from the button bar. Changes apply and save immediately.

**패널 이동**을 켜면 예시 창이 나타납니다. 창을 끌면 자리, 모서리의 노란 네모를 끌거나 휠을 굴리면 크기, Ctrl+휠은 글자 크기, Shift+휠은 투명도가 바뀝니다.  
Turn on **Move panels** to see sample panels. Drag a panel to move it, drag its yellow corner square or use the wheel to resize it, use Ctrl+wheel for text size, and Shift+wheel for transparency.

## 적용된 보스와 안 된 보스 / Boss coverage

**추가 업데이트 중 / Still being updated**

✅ 보스 기술을 읽어 자동으로 알림 · 🟡 HP·시간·대사·수동 기준 · ⬜ 아직 없음  
✅ automatic from boss skills · 🟡 by HP, time, dialogue or hotkey · ⬜ not yet

공략과 공개 자료로 만든 알림이 많고, 상당수는 아직 실제 전투에서 확인하지 못했습니다.  
Many alerts come from guides and public data, and a good part has not been confirmed in real fights yet.

### 성역 / Sanctuary

| 보스 / Boss | 상태 / Status |
|---|---|
| 루드라 1넴 · 라후 (1파티)<br>Ludra Boss 1 · Isolation Specialist Rahu (party 1) | ✅ 자동 7 / 전체 9 · 7 automatic of 9 |
| 루드라 2넴 · 케투 (2파티)<br>Ludra Boss 2 · Abyssal Wings Ketu (party 2) | ✅ 자동 15 / 전체 16 · 15 automatic of 16 |
| 루드라 3넴 · 루드라<br>Ludra Boss 3 · Ludra | ✅ 자동 19 / 전체 20 · 19 automatic of 20 |
| 침식 1넴 · 포식하는 뉴트라<br>Erosion Boss 1 · Devouring Klawfly | ✅ 자동 6 / 전체 7 · 6 automatic of 7 |
| 침식 2넴 · 검은 피 블라트<br>Erosion Boss 2 · Black Blood Blatt | ✅ 자동 1 / 전체 8 · 1 automatic of 8 |
| 침식 3넴 · 중합체 바고트<br>Erosion Boss 3 · Terminator Bargott | ✅ 자동 9 / 전체 9 · 9 automatic of 9 |
| 무스펠 1넴 · 이스카리엘<br>Muspel Boss 1 · Iscariel | ✅ 자동 9 / 전체 9 · 9 automatic of 9 |
| 무스펠 2넴 · 칼드릭스<br>Muspel Boss 2 · Kaldrix | ✅ 자동 13 / 전체 14 · 13 automatic of 14 |
| 비탄 1넴 · 귀환자 트리톤<br>Sorrow Boss 1 · Triton the Returned | ✅ 자동 10 / 전체 13 · 10 automatic of 13 |
| 비탄 2넴 · 델트라스<br>Sorrow Boss 2 · Deltras | ✅ 자동 11 / 전체 13 · 11 automatic of 13 |

### 원정 / Expedition

| 보스 / Boss | 상태 / Status |
|---|---|
| 원정 1넴 · 의지의 투르겐<br>Expedition Boss 1 · Willful Turgen | ✅ 자동 7 / 전체 7 · 7 automatic of 7 |
| 원정 2넴 · 금기의 마수 그리오사<br>Expedition Boss 2 · Forbidden Hexbeast Griosa | ✅ 자동 3 / 전체 3 · 3 automatic of 3 |
| 원정 3넴 · 위악의 바실루스<br>Expedition Boss 3 · Basilus the False | ✅ 자동 9 / 전체 9 · 9 automatic of 9 |
| 광신 우루구구 1넴 · 이단처형관 라우르<br>Fanatic Urugugu Boss 1 · Heretic Executioner Raur | ✅ 자동 10 / 전체 15 · 10 automatic of 15 |
| 광신 우루구구 2넴 · 피의 집행자 우라훔<br>Fanatic Urugugu Boss 2 · Blood Executor Urahum | ✅ 자동 1 / 전체 7 · 1 automatic of 7 |
| 광신 우루구구 3넴 · 부활한 아울도르<br>Fanatic Urugugu Boss 3 · Resurrected Auldor | ✅ 자동 15 / 전체 20 · 15 automatic of 20 |
| 데우스 1넴 · 감독관 그롬카스<br>Deus Boss 1 · Overseer Gromkas | ✅ 자동 9 / 전체 9 · 9 automatic of 9 |
| 데우스 2넴 · 연구소장 자일러스<br>Deus Boss 2 · Lab Director Zylus | ✅ 자동 6 / 전체 6 · 6 automatic of 6 |
| 데우스 3넴 · 오만의 아티엘<br>Deus Boss 3 · Prideful Atiel | ✅ 자동 14 / 전체 14 · 14 automatic of 14 |
| 공허의 아르카니스 1넴 · 잠식된 휘드렐<br>Arcanis of the Void Boss 1 · Corrupted Hwidrel | ✅ 자동 7 / 전체 7 · 7 automatic of 7 |
| 공허의 아르카니스 2넴 · 풀려난 아르모닉스<br>Arcanis of the Void Boss 2 · Unleashed Armonix | ✅ 자동 15 / 전체 15 · 15 automatic of 15 |

### 초월 / Transcendence

| 보스 / Boss | 상태 / Status |
|---|---|
| 초월 신전 1넴 · 노래하는 엘라이드<br>Transcendence Temple Boss 1 · Singing Ellyde | ✅ 자동 1 / 전체 3 · 1 automatic of 3 |
| 초월 신전 2넴 · 심해의 파이디온<br>Transcendence Temple Boss 2 · Deep Sea Pydeon | 🟡 4개 · HP·시간·대사·수동 기준 / 4 by HP, time, dialogue or hotkey |
| 초월 신전 3넴 · 가라앉은 에몬<br>Transcendence Temple Boss 3 · Submerged Emon | ✅ 자동 2 / 전체 8 · 2 automatic of 8 |
| 초월 · 노이란의 숨겨진 유산<br>Transcendence · Noiran's Hidden Legacy | ✅ 자동 9 / 전체 15 · 9 automatic of 15 |
| 초월 노이란 · 광기의 클로민스터<br>Transcendence Noiran · Mad Klominster | ✅ 자동 11 / 전체 14 · 11 automatic of 14 |
| 에라쿠스 1넴 · 기록하는 자 리피카<br>Erakus Boss 1 · Scribe Lipika | ✅ 자동 4 / 전체 4 · 4 automatic of 4 |
| 에라쿠스 2넴 · 탐식의 쿠르바스<br>Erakus Boss 2 · Gluttonous Khurbas | ✅ 자동 4 / 전체 4 · 4 automatic of 4 |
| 에라쿠스 3넴 · 폭군 울마르<br>Erakus Boss 3 · Tyrant Ulmar | ✅ 자동 8 / 전체 10 · 8 automatic of 10 |
| 서리바람 협곡 1넴 · 몰락한 왕 카이락<br>Frostwind Canyon Boss 1 · Fallen King Kairak | 🟡 5개 · HP·시간·대사·수동 기준 / 5 by HP, time, dialogue or hotkey |
| 서리바람 협곡 2넴 · 광풍의 투르칸<br>Frostwind Canyon Boss 2 · Turkan of the Gale | 🟡 6개 · HP·시간·대사·수동 기준 / 6 by HP, time, dialogue or hotkey |
| 서리바람 협곡 3넴 · 얼음눈의 키르카<br>Frostwind Canyon Boss 3 · Ice-Eyed Kirka | 🟡 9개 · HP·시간·대사·수동 기준 / 9 by HP, time, dialogue or hotkey |

### 시련 / Trial

| 보스 / Boss | 상태 / Status |
|---|---|
| 불의 신전 1넴 · 검은연기 무르트<br>Fire Temple Boss 1 · Black Smoke Murute | 🟡 3개 · HP·시간·대사·수동 기준 / 3 by HP, time, dialogue or hotkey |
| 불의 신전 2넴 · 붉은불꽃 이그누스<br>Fire Temple Boss 2 · Red Spark Ignus | ✅ 자동 1 / 전체 5 · 1 automatic of 5 |
| 불의 신전 3넴 · 크로메데의 욕망<br>Fire Temple Boss 3 · Kromede's Desire | 🟡 9개 · HP·시간·대사·수동 기준 / 9 by HP, time, dialogue or hotkey |

### 악몽 / Nightmare

| 보스 / Boss | 상태 / Status |
|---|---|
| 악몽 · 크로메데의 욕망<br>Nightmare · Kromede's Desire | ⬜ 아직 없음 / Not yet |
| 악몽 · 지켈의 사념체<br>Nightmare · Zikel's Apparition | ✅ 자동 2 / 전체 9 · 2 automatic of 9 |
| 악몽 · 카이시넬의 환영<br>Nightmare · Kaisinel's Illusion | 🟡 6개 · HP·시간·대사·수동 기준 / 6 by HP, time, dialogue or hotkey |
| 악몽 · 폭군 타신<br>Nightmare · Tyrant Tassin | ✅ 자동 7 / 전체 13 · 7 automatic of 13 |
| 악몽 · 각성한 아테론<br>Nightmare · Ascended Atheron | ✅ 자동 1 / 전체 7 · 1 automatic of 7 |
| 악몽 · 대필자 벨룸<br>Nightmare · Scribe Vellum | 🟡 7개 · HP·시간·대사·수동 기준 / 7 by HP, time, dialogue or hotkey |
| 악몽 · 잊힌 영광의 아르마엘<br>Nightmare · Forgotten Glory Armael | 🟡 7개 · HP·시간·대사·수동 기준 / 7 by HP, time, dialogue or hotkey |
| 악몽 · 수행관 후기논<br>Nightmare · Attendant Hugin | ⬜ 아직 없음 / Not yet |
| 악몽 · 심연의 클로리스<br>Nightmare · Abyssal Chloris | ⬜ 아직 없음 / Not yet |
| 악몽 · 망령 지젤<br>Nightmare · Wraith Giselle | ✅ 자동 6 / 전체 6 · 6 automatic of 6 |
| 악몽 · 문지기 피노피<br>Nightmare · Gatekeeper Pinopi | ✅ 자동 3 / 전체 3 · 3 automatic of 3 |

### 기타 / Others

| 보스 / Boss | 상태 / Status |
|---|---|
| 원정 · 번견 쿠하푸<br>Expedition · Watchdog Kwapo | ✅ 자동 2 / 전체 2 · 2 automatic of 2 |
| 원정 · 강령술사 두안카<br>Expedition · Necromancer Duanka | ✅ 자동 3 / 전체 3 · 3 automatic of 3 |
| 원정 · 포식자 사라스와티<br>Expedition · Predator Saraswati | ✅ 자동 4 / 전체 4 · 4 automatic of 4 |
| 원정 · 초월한 바카르마<br>Expedition · Transcendent Bakarma | ✅ 자동 4 / 전체 4 · 4 automatic of 4 |
| 공습부대장 티트라타<br>Air Raiders Captain Tetrata | ✅ 자동 6 / 전체 6 · 6 automatic of 6 |
| 마검의 집행자<br>Executor of the Magical Sword | ✅ 자동 4 / 전체 4 · 4 automatic of 4 |
| 초월 · 고통의 루탈리스<br>Transcendence · Ruthilis of Pain | ✅ 자동 2 / 전체 2 · 2 automatic of 2 |
| 초월 · 공허의 탈리스라<br>Transcendence · Talisra of the Void | ✅ 자동 4 / 전체 4 · 4 automatic of 4 |
| 원정 · 완성체 베르크<br>Expedition · Ultimate Berk | ✅ 자동 9 / 전체 9 · 9 automatic of 9 |
| 원정 · 티에<br>Expedition · Tiere | ✅ 자동 2 / 전체 2 · 2 automatic of 2 |
| 원정 · 바크론<br>Expedition · Vakron | ✅ 자동 9 / 전체 9 · 9 automatic of 9 |
| 원정 · 사나운 뿔 누아쿰<br>Expedition · Ferocious Horn Nuakum | ✅ 자동 1 / 전체 1 · 1 automatic of 1 |
| 초월 · 나즈문<br>Transcendence · Nazmun | ✅ 자동 1 / 전체 1 · 1 automatic of 1 |
| 초월 · 아티엘<br>Transcendence · Atiel | ✅ 자동 1 / 전체 1 · 1 automatic of 1 |

### 아직 목록에 없는 보스 / Not added yet

- 잠식된 푸에기온  
  (영문 이름 확인 중 / English name pending)
- 강화된 하르콘  
  Enhanced Harcon
- 방치된 가디오톤  
  Neglected Gadioton
- 로탄  
  Rotan
- 라크슈미  
  Lakshmi
- 타몬  
  Thamon
- 관리자 나지움  
  Manager Nasium
- 부패한 두르바티  
  Decaying Durvati
- 부화의 나야트만  
  Broodkeeper Nayatman
- 겔코스  
  Gelcos
- 거짓의 실리아토르  
  Siliator of Deceit
- 다차원의 벨티라스  
  Multiverse Veltiras
- 엄숙한 발칸  
  Solemn Valkan
- 고뇌하는 바카르마  
  Afflicted Bakarma
- 글래스베인  
  Glassvein
- 깨어난 알투라돈  
  Awakened Alturadon
- 팽창하는 자이르페  
  Expanding Xyrepe
- 현명한 바움누트  
  Wise Baumnute
- 로타르  
  Rotar
- 롭스티노  
  Robstino

## 단축키 / Hotkeys (Ctrl+Alt+…)

| 키 / Key | 기능 / Action |
|---|---|
| H | 오버레이 숨기기·보이기 / Hide or show |
| E | 창 위치·크기 바꾸기 / Move and resize panels |
| B · V | 다음·이전 보스 / Next or previous boss |
| R | 전투 초기화 / Reset the fight |
| 1 ~ 6 | 수동 기믹 알림 / Manual alerts |
| N · M | 순서 다음·되돌리기 / Order next or back |
| Numpad 0 ~ 8 | 내 번호 정하기 (0 = 해제) / Set my number (0 = clear) |
| L | 미니맵 영역 지정 / Set the minimap area |
| Q | 종료 / Quit |

## 확인된 것과 아닌 것 / What is and is not verified

한국 서버 클라이언트에서 만들고 사용했습니다. 대만·글로벌 서버에서는 아직 확인하지 못했습니다.  
Made and used on the Korean client. Not tested on Taiwan or global servers yet.

게임이 업데이트되면 알림이 잠시 맞지 않을 수 있습니다.  
Alerts may be off for a while after a game update.

<a id="updates"></a>

## 업데이트 내역 / What's new

### 1.2.0 (2027-01-01)

#### 1. 경고창, 가운데 큰 경고, 배치도, 패턴 순서의 모양을 예시 그림을 보고 고를 수 있습니다. 누르면 바로 바뀝니다.

Pick the look of the alert cards, center alert, diagram and pattern order from example pictures. One click applies it.

![Pick the look of the alert cards, center alert, diagram and pattern order from example pictures. One click applies it.](docs/updates/1.2.0/alert-styles.png)

![Pick the look of the alert cards, center alert, diagram and pattern order from example pictures. One click applies it.](docs/updates/1.2.0/style-picker.png)

#### 2. 다음에 올 패턴을 10초 전부터 세어 줍니다 (시전 간격이 일정한 17개 패턴).

Counts down to the next pattern from 10 seconds before (17 patterns with steady timing).

![Counts down to the next pattern from 10 seconds before (17 patterns with steady timing).](docs/updates/1.2.0/countdown.png)

#### 3. 던전에 들어가면 핵심 패턴 3개를, 전투가 끝나면 시간·나온 패턴·맞은 기술·지난 트라이와의 비교를 카드로 보여 줍니다.

Shows a card with 3 key patterns when you enter a dungeon, and a summary after the fight: time, patterns, hits taken and a comparison with your last try.

![Shows a card with 3 key patterns when you enter a dungeon, and a summary after the fight: time, patterns, hits taken and a comparison with your last try.](docs/updates/1.2.0/cards.png)

#### 4. 저장된 기록을 게임 없이 다시 틀어 보는 연습 모드, 트라이 기록 비교, 알림 정확도 검사가 생겼습니다.

New practice mode replays saved fights without the game, plus a try history and an alert accuracy check.

![New practice mode replays saved fights without the game, plus a try history and an alert accuracy check.](docs/updates/1.2.0/records-tab.png)

#### 5. 패턴마다 "음성 + 화면 / 화면만 / 끄기"를 고르고, 내 역할, 음성 크기와 빠르기를 정할 수 있습니다.

Choose "voice + screen / screen only / off" for each pattern, and set your role, voice volume and voice speed.

![Choose "voice + screen / screen only / off" for each pattern, and set your role, voice volume and voice speed.](docs/updates/1.2.0/alerts-tab.png)

#### 6. 숙련 모드를 켜면 설명 없이 제목만 나옵니다.

Expert mode shows titles only, without tips.

![Expert mode shows titles only, without tips.](docs/updates/1.2.0/expert.png)

#### 7. 창마다 투명도를 조절할 수 있습니다 (0~90%). 글자와 그림까지 함께 투명하게 할 수도 있습니다.

Transparency can be set for each panel (0–90%). Text and pictures can fade too if you like.

![Transparency can be set for each panel (0–90%). Text and pictures can fade too if you like.](docs/updates/1.2.0/transparency.png)

![Transparency can be set for each panel (0–90%). Text and pictures can fade too if you like.](docs/updates/1.2.0/fade-text.png)

#### 8. 창 자리·크기·모양을 이름으로 저장하고 불러올 수 있습니다.

Save and load your panel layout (position, size and style) under a name.

![Save and load your panel layout (position, size and style) under a name.](docs/updates/1.2.0/settings.png)

#### 9. 상태 창에 현재 시각이 나옵니다.

The status panel shows the current time.

![The status panel shows the current time.](docs/updates/1.2.0/clock.png)

#### 10. 개발자 창에서 실시간 패킷을 채팅처럼 볼 수 있습니다.

A developer window shows live packets like a chat log.

![A developer window shows live packets like a chat log.](docs/updates/1.2.0/developer.png)

#### 11. 새 버전이 나오면 알려 줍니다. 깃허브에서 버전 이름만 읽고, 설정에서 끌 수 있습니다.

Tells you when a new version is out. It only reads the version name from GitHub and can be turned off in settings.

![Tells you when a new version is out. It only reads the version name from GitHub and can be turned off in settings.](docs/updates/1.2.0/options.png)

#### 12. 타락한 데바의 성 바실루스: 엉뚱한 때 여러 번 뜨던 개인 장판 알림을 고쳐, 장판이 깔리기 직전에 한 번만 나옵니다.

Basilus the False (expedition): fixed the personal zone alert that appeared several times at the wrong moment. It now appears once, just before the zones land.

![Basilus the False (expedition): fixed the personal zone alert that appeared several times at the wrong moment. It now appears once, just before the zones land.](docs/updates/1.2.0/basilus-zones.png)

### 1.1.0 (2027-01-01)

#### 1. 모든 알림창의 크기와 글자 크기를 창마다 따로 조절할 수 있습니다 (50~200%).

Size and text size can be set separately for every alert panel (50–200%).

![Size and text size can be set separately for every alert panel (50–200%).](docs/updates/1.1.0/panel-size.png)

![Size and text size can be set separately for every alert panel (50–200%).](docs/updates/1.1.0/text-size.png)

#### 2. 글꼴을 고를 수 있습니다.

You can choose the font.

![You can choose the font.](docs/updates/1.1.0/font.png)

#### 3. 게임 해상도를 고를 수 있습니다 (자동, HD, HD+, FHD, QHD, 4K, 울트라와이드).

You can choose the game resolution (automatic, HD, HD+, FHD, QHD, 4K, ultrawide).

![You can choose the game resolution (automatic, HD, HD+, FHD, QHD, 4K, ultrawide).](docs/updates/1.1.0/resolution.png)

#### 4. 화면 가운데의 큰 색깔 경고도 자리를 옮길 수 있습니다.

The large color alert in the middle of the screen can now be moved too.

![The large color alert in the middle of the screen can now be moved too.](docs/updates/1.1.0/move-banner.png)

#### 5. 이동 모드에서 마우스로 바로 크기를 바꿀 수 있습니다.

Panels can be resized with the mouse in move mode.

![Panels can be resized with the mouse in move mode.](docs/updates/1.1.0/move-mode.png)

#### 6. 필드보스 창의 크기를 기억합니다.

The field boss window remembers its size.

### 1.0.0 (2027-01-01)

- 첫 공개: 보스 패턴 경고, 11개 언어, EXE  
  First release: boss pattern alerts, 11 languages, EXE

![11 languages](docs/languages.png)

## 라이선스 / License

무료로 쓸 수 있지만 오픈소스는 아닙니다. 보스 패턴·기믹 자료와 프로그램을 허락 없이 꺼내 쓰거나 다시 배포할 수 없습니다 ([LICENSE](LICENSE)).  
Free to use, but not open source. Please do not extract or redistribute the pattern data or the program without permission ([LICENSE](LICENSE)).

패킷 수집기는 GPL-3.0 오픈소스를 고쳐 쓴 별도 프로그램이며, 전체 소스는 Release의 `aion2-packet-source.zip`입니다. 사용한 오픈소스는 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)에 적었습니다.  
The packet reader is a separate program based on GPL-3.0 open source; its full source is `aion2-packet-source.zip` in the Release. Components are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

NCSOFT와 관계없는 개인 팬 프로젝트입니다.  
A personal fan project, not affiliated with NCSOFT.
