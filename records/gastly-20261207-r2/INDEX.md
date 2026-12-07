# 고오스 (0092 · Gastly) — 지시문 묶음

화풍 `anime_25d_gloss_r2` · 만든 도구 `tools/prompt-pack.cjs build` · 생성기 코드 5191583 · 2026-12-07T12:17:47.810Z

자리마다 `<자리>-prompt.txt` 를 **고치지 않고 그대로** 제출하고, 첨부 칸의 그림을 붙인다. 고칠 것이 있으면 settings.json 을 고쳐 build 를 다시 돌린다.

**① → 멈춤 → 일상컷**(2026-11-11 삼국지 · 원소와 같이 · 2026-11-29 여섯 장 — 사용자 「세계컷은 세계별 1안 2장, 2안 2장, gpt1,2 각 1장. 총 6장으로 바꿔줘」). ① 은 **여섯 장**(첨부 없이 한 장씩) — **1 · 2 = 우리 1안 `light-prompt.txt` 그대로 두 번, 3 · 4 = 우리 2안 `light-prompt2.txt` 그대로 두 번**(얼굴 · 머리 · 머리색 · 눈색 · 분위기 · 피부 · 체형 · 실루엣이 다른 둘째 설계 — `data/face-design.json` alt · settings `light.mecha_alt`. 2안이 없는 종 — 그림이 있는 종 — 은 1 · 2 와 GPT 둘), **5 = GPT 설계 1, 6 = GPT 설계 2 — 임의 설계 `light-free.txt` 에서 한 장씩**(칸 채우기 — 2026-11-18. 주문 아래 우리 1안 경장 지시문을 그대로 싣고 칸만 비웠다: [HAIRSTYLE: …] 은 우리 둘과 다른 헤어스타일, [HAIR COLOUR: …] 은 그 종의 색 목록에서 우리 둘 것 말고 하나(2026-11-29 고정 해제), [ARMOR SILHOUETTE: …] 은 주문의 목록(그 타입 추천에서 우리 둘 것 빼고)에서 하나를 글 그대로, Design idea 줄은 원작 형태 특징 하나를 장갑 구조에, [TYPE EFFECTS: …] 은 주문의 우리 효과 표에서 손 · 몸 · 주변 문장 하나씩 글 그대로(우리 것과 같아도 된다), [BODY TYPE: …] 은 우리 체형 목록에서 우리 둘 것 말고 하나(2026-11-29 「체형만 꼭 바꾸게」), Face 줄은 얼굴 칸 아홉([FACE SHAPE] · [JAW] · [CHEEKS] · [EYE SHAPE] · [EYE COLOUR] · [EYE DETAIL] · [BROWS] · [NOSE] · [LIPS] — 칸마다 얼굴 설계표 선택지에서 우리 둘 것 말고 하나를 글 그대로, 눈색만 우리 것을 써도 된다, 두 장도 칸마다 서로 다르게), Impression(피부색 · 화장 · 표정) 줄은 고쳐도 되고 Setting detail 은 채우거나 지운다 — 나머지 줄은 글자 그대로, 첫 줄 SUMMARY:, 두 장은 헤어스타일 · 머리색 · 실루엣이 서로 다르게. 그리기 전에 `node tools/world-fill-check.cjs <이 폴더> <채운 글> --other <다른 장>` 이 통과해야 하고, 그릴 때는 SUMMARY 줄을 뺀 채운 글 그대로). 여섯 장을 「1 · 2 우리 1안 / 3 · 4 우리 2안 / 5 GPT 1 / 6 GPT 2」 로 붙여 보이고(`node tools/api-fill.cjs sheet` — 이 차례로 이름표가 붙는다) **멈추고 묻는다** — 고르기 전엔 일상컷으로 넘어가지 않고 ① 도 올리지 않는다. 고른 장만 올리고 그 장을 붙여 일상컷을 그린다. 기록 `generation.design` 에 고른 장이 어느 설계인지 — `ours1`(1안) · `ours2`(2안) · `gpt1` · `gpt2`(GPT 설계는 설계 요약 `generation.summary` — 지시문 첫 줄 `SUMMARY:` 그대로, 다음 주문의 비슷한 등록작 찾기 `tools/design-near.cjs` 가 읽는다 — 와 실제로 넘긴 지시문 `generation.free_prompt` 도). 2안을 고르면 설계표 고른 안(pick)은 그림 등록 워크플로가 기록의 `generation.design` 으로 적는다(GPT 세션은 설계표를 손대지 않는다 — Claude 세션은 일상컷을 곧바로 이을 때 `python3 tools/face-design.py pick 고오스 2`) — 그 뒤 build 를 다시 돌리면 일상컷 BODY TYPE 줄이 2안 체형으로 바뀐다(2안 지시문 기록은 `light-prompt2.txt` · `light-ui2.json` 을 `light-prompt.txt` · `light-ui.json` 자리에).

**일상컷 옷 자유 컷 두 장** — 계획에 「옷 자유」 로 적힌 컷 가운데 「장면 자유」 가 아닌 한 장은 Outfit 줄이 「노출 의상을 네가 지어라」 다 — 이 묶음의 `outfit-catalog.md`(우리가 쓰는 옷 전부)를 읽고 **거기 없는 옷**을 지어 그 줄에만 써 넣는다(실제로 넘긴 글은 기록에).

**일상컷 자유 장면 두 장**(2026-11-11) — 계획에 「장면 자유」(옷 자유 가운데 한 장) · 「갈래 · 상황 자유」 로 적힌 컷은 SCENE 칸이 설계 주문이다: **장소 · 활동 · 자세 · 구도 · 의상을 맡은 쪽이 짓는다** — 캐릭터의 특징에서 출발해 예상하지 못했지만 자연스럽게 어울리는 일상의 한 순간, 참신함은 장식보다 상황과 행동에서, 이 묶음의 다른 일상컷 · 이 세션에서 그린 컷과 비슷한 장면은 피한다. 장면 자유는 `outfit-catalog.md` 에 **없는 노출 의상**, 갈래 · 상황 자유는 필수 갈래(성인 롤플레이 · 수영복 · 란제리풍) 하나를 골라 **없는 옷** + 끝의 상황 목록에 **없는 노출 상황**. SCENE 밖의 칸(얼굴 · 화풍 · 체형 · 인체 · 옷 갈아입기 · 각도)과 표정 · 노출 강도 · 원작 영향도 줄은 우리 것 그대로 — 그 위에서 제 지시문을 써 그린다. 기록에 `generation.design: "gpt_free"` 와 실제로 넘긴 지시문(`generation.free_prompt`).

**일상컷 게임 코스프레 한 장**(2026-11-15 — 필수, 상황 노출 자리 · 2026-12-01 게임 / 애니 · 만화가 번갈아 맡는다 — 계획의 `cosplay.source`) — 계획에 「게임 코스프레」 · 「애니 · 만화 코스프레」 로 적힌 컷의 Outfit 줄은 게임(작품) · 캐릭터 이름이 든 코스프레 글이다(실제 작품 이름을 쓰는 유일한 갈래). 그 바로 뒤 `Signature item:` 줄 — 재단이 무엇이든 그 캐릭터의 상징 소품 · 디테일 하나는 알아보게 남긴다. 「수위 낮춤」 컷은 의상 그대로 · 다 가린 채(유혹하는 자세 · 상황 노출 없음). **캐릭터 이름이 적힌 줄은 그대로 그린다** — 주인공 하나 게임, 등장인물 많은 게임도 계획기가 캐릭터를 정한다(2026-11-16 — 세 공방이 그린 것 · 예약한 것과 안 겹치게, 목록을 다 쓰면 2회차). 기록 `generation.cosplay` 는 그 줄의 캐릭터 · 재단이며, 새 계획의 `cosplay.outfit` 의상 스냅샷도 그대로 보존한다. 재단만 보고 의상을 다시 고르지 않는다. **옛 계획에만**(2026-11-16 전에 짠 계획 — Outfit 줄 맨 앞이 「…」 인 1회차 pick 칸): 되면 먼저 계획기로 그 칸만 다시 짠다 — `node tools/casual-plan.cjs <카드> --recosplay --plan <계획 파일> --dir <이 폴더> --reserve --push`(장소 · 다른 칸은 그대로, 그 자리 지시문을 다시 쓴다). 그대로 그릴 때만 **맡은 쪽이 캐릭터를 고른다** — 괄호 안 「이미 쓴」 목록에 없는 그 게임의 캐릭터 하나를 골라, 「…」 자리에 캐릭터 이름 + 그 의상의 알아볼 색 · 조각 + 괄호 안 재단 글을 쓰고 괄호 주문은 지운다(그 줄만 — 다른 줄은 그대로). 고를 캐릭터가 더 없으면(다 썼거나 알아볼 만한 캐릭터가 없으면) 새로 지어내지 말고 **같은 자리의 `<자리>-again-prompt.txt`**(계획기가 쓴 캐릭터 가운데 덜 입은 하나 · 아직 안 입은 재단을 정해 둔 2회차 지시문)를 그대로 그린다 — 기록 `generation.cosplay` 는 그 지시문의 캐릭터 · 재단. 그 파일이 없으면(쓴 캐릭터가 아직 없다) 1회차로 고른다. 그래도 막히면 그 컷을 다시 짠다: `node tools/casual-plan.cjs <카드> --session <같은 세션> --keep <카드>:<다른 컷 번호> --cosplay-full <게임 열쇠> --reserve --push`. 그린 뒤 기록에 `generation.cosplay: { "game": "<게임 · 작품 열쇠>", "character": "<그린 캐릭터 영어 이름 — 1회차는 채운 이름>", "cut": "<재단 열쇠>", "source": "<game | anime — 계획 그대로>" }`(세 공방이 이 칸으로 쓴 캐릭터를 센다)와 실제로 넘긴 글(`submitted`).

**프롬프트 임의 수정 금지 — 이미지 모델에도 똑같다(2026-11-08).** IMAGE_RULES.md 1절의 변경 사유(settings 고친 뒤 build · 막혔을 때 계획기 다시 계획 · 같은 지시문 재생성 · 사용자가 시킨 부분 고치기) 말고는 낱말 하나도 고치지 않는다. image_gen 에도 이 글 그대로 넘기고(`submitted` 0 일 때만) 고쳐 쓰지 말고 그대로 그리게 한다.

**노출은 세션이 줄이지 않는다.** 노출 · 의상 줄을 빼거나 누그러뜨리거나 고정값(강도 strong · 노출 bold)을 미리 낮추지 않는다 — 실제로 막혔을 때만 IMAGE_RULES.md 3절 7 순서(같은 지시문 한 번 → 노출 한 단계씩 settings exposure · exposure_why → 계획기로 장면 다시). 검수 `qa.json` 에 컷마다 `exposure`(match · weaker · stronger + 근거).
**「재생성 금지」 는 이미 받은 그림에만.** 돌아온 그림은 노출이 세 보여도 다시 만들지 않는다(검수에 적기만). 그림이 안 돌아온 막힌 컷은 상관없다 — IMAGE_RULES.md 3절 7 순서(같은 지시문 한 번 → 노출 low 까지 → 계획기로 다른 장면 → 다른 장소 묶음)를 끝까지 밟고, 다 막혔을 때만 비운다. 비운 컷은 `qa.json` skipped 에 `tries`(step · request_id · scene · group), 올리기 전 `python3 tools/casual-ledger.py skips <기록 폴더>` 가 통과해야 끝난 묶음이다.
기록에는 `<자리>-ui.json`(생성기 저장값과 같은 꼴)과 지시문을 둔다 — 관리기를 쓰면 `python3 tools/image-runner.py intent --card 92 --slot <자리> --prompt <이 폴더>/<자리>-prompt.txt --ui <이 폴더>/<자리>-ui.json`.

| 차례 | 자리 | 첨부 | 지시문 | 낱말 | sha256(앞 12) | 크기 | 올릴 파일 |
|---|---|---|---|---|---|---|---|
| ① | light | 없음 | `light-prompt.txt` | 921 | `16dfa77527e7` | 2:3 1024×1536 | `고오스_light_anime_25d_gloss_r2_f.webp` |
| ① 2안 | light | 없음 | `light-prompt2.txt` | 941 | `8f93b3282e44` | 2:3 1024×1536 | `고오스_light_anime_25d_gloss_r2_f.webp`(고르면) |
| ② | casual1 | ① 고오스_light_anime_25d_gloss_r2_f.webp | `casual1-prompt.txt` | 1316 | `3013b78be508` | 2:3 1024×1536 | `고오스_anime_25d_gloss_r2_f_casual1.webp` |
| ③ | casual2 | ① 고오스_light_anime_25d_gloss_r2_f.webp | `casual2-prompt.txt` | 1298 | `d82b1c29fe87` | 2:3 1024×1536 | `고오스_anime_25d_gloss_r2_f_casual2.webp` |
| ④ | casual3 | ① 고오스_light_anime_25d_gloss_r2_f.webp | `casual3-prompt.txt` | 1297 | `b2c4b6fb5d70` | 3:2 1536×1024 | `고오스_anime_25d_gloss_r2_f_casual3.webp` |
| ⑤ | casual4 | ① 고오스_light_anime_25d_gloss_r2_f.webp | `casual4-prompt.txt` | 1266 | `ed901b3e8d62` | 1:1 1024×1024 | `고오스_anime_25d_gloss_r2_f_casual4.webp` |
| ⑥ | casual5 | ① 고오스_light_anime_25d_gloss_r2_f.webp | `casual5-prompt.txt` | 1337 | `99265dde6346` | 2:3 1024×1536 | `고오스_anime_25d_gloss_r2_f_casual5.webp` |
| ⑦ | casual6 | ① 고오스_light_anime_25d_gloss_r2_f.webp | `casual6-prompt.txt` | 1344 | `a855a87e5447` | 3:2 1536×1024 | `고오스_anime_25d_gloss_r2_f_casual6.webp` |
| ⑧ | casual7 | ① 고오스_light_anime_25d_gloss_r2_f.webp | `casual7-prompt.txt` | 1247 | `e9bd65d22e0d` | 1:1 1024×1024 | `고오스_anime_25d_gloss_r2_f_casual7.webp` |
| ⑨ | casual8 | ① 고오스_light_anime_25d_gloss_r2_f.webp | `casual8-prompt.txt` | 1397 | `76f5bae24f37` | 2:3 1024×1536 | `고오스_anime_25d_gloss_r2_f_casual8.webp` |
| ⑩ | casual9 | ① 고오스_light_anime_25d_gloss_r2_f.webp | `casual9-prompt.txt` | 1384 | `d2ae48c2ce19` | 2:3 1024×1536 | `고오스_anime_25d_gloss_r2_f_casual9.webp` |
| ⑪ | casual10 | ① 고오스_light_anime_25d_gloss_r2_f.webp | `casual10-prompt.txt` | 1224 | `1fbeee4a4d0e` | 2:3 1024×1536 | `고오스_anime_25d_gloss_r2_f_casual10.webp` |
| ⑫ | casual11 | ① 고오스_light_anime_25d_gloss_r2_f.webp | `casual11-prompt.txt` | 1214 | `c3c1525ebcbc` | 2:3 1024×1536 | `고오스_anime_25d_gloss_r2_f_casual11.webp` |
| ◆ | casual90 | ① 고오스_light_anime_25d_gloss_r2_f.webp | `casual90-prompt.txt` | 1234 | `4e6258f55cdc` | 2:3 1024×1536 | `고오스_anime_25d_gloss_r2_f_casual90.webp` |

## ② casual1 — 고른 장면(버전2)

| 칸 | 고른 것 | 지시문 문장 |
|---|---|---|
| 시대 | 포켓몬 세계 안 | inside the Pokémon world, as if she simply lives there |
| 장소 | 포켓몬 동반 호텔 | the reception counter of a Pokémon-friendly hotel |
| 역할 | — |  |
| 의상 | 모험가 · 프린지 조끼 | a ranch look — a fringed suede vest over a cropped tank top, low-rise flared jeans and ankle boots |
| 몸 자세 · 구도 | 서기 · face_close · 정면 | standing |
| 손 · 소품 동작 | v_sign · out |  |

옷 종류 tank + trousers + vest · 옷 색 투톤 대비 — 블랙 · 카멜 (black and warm camel) · 드러내기 plunging neckline, mini length · 장면 칸 첫머리 light

## ③ casual2 — 고른 장면(버전2)

| 칸 | 고른 것 | 지시문 문장 |
|---|---|---|
| 시대 | 지금 현실 | present-day real world |
| 장소 | 코스프레 행사 | a convention photo zone under ring lights |
| 역할 | — |  |
| 의상 | 게임 코스프레 · 셔링 홀터 미니 | a daring adult cosplay of Tomoe Yukishiro from Rurouni Kenshin, reinterpreted as a ruched halter mini dress with a fully open back and an asymmetric short hem; retain the source costume's recognisable colours, motifs and one signature accessory, while keeping the selected garment's exact silhouette |
| 몸 자세 · 구도 | 작업대에 몸 숙이기 · environmental · 뒤 3/4 | standing at a work surface, upper body leaning slightly forward over it, hips back and weight on both feet |
| 손 · 소품 동작 | AUTO · AUTO |  |

옷 종류 dress · 옷 색 — · 애니 · 만화 코스프레 바람의 검심 · Tomoe Yukishiro(유키시로 토모에)(계획기가 정함) · 등 파인 홀터 미니 / 셔링 홀터 미니 · 1회차 · 드러내기 sweetheart neckline, halter neck · 장면 칸 첫머리 action

## ④ casual3 — 고른 장면(버전2)

| 칸 | 고른 것 | 지시문 문장 |
|---|---|---|
| 시대 | 지금 현실 | present-day real world |
| 장소 | 겨울 산장 테라스 | a snowy mountain-lodge terrace with a wooden railing and benches above a winter valley |
| 역할 | — |  |
| 의상 | 수영복 · 옆 리본 컷아웃 원피스 | a one-piece swimsuit with a cut-out waist laced across by a single ribbon at each side |
| 몸 자세 · 구도 | 옆으로 눕기 · three_quarter · 정면 | lying on her left side |
| 손 · 소품 동작 | floor_front · head_rest |  |

옷 종류 swimsuit · 옷 색 네온 · 형광 — 애시드 옐로 (acid neon yellow) · 드러내기 deep V neckline, side cutouts · 장면 칸 첫머리 place

## ⑤ casual4 — 고른 장면(버전2)

| 칸 | 고른 것 | 지시문 문장 |
|---|---|---|
| 시대 | 포켓몬 세계 안 | inside the Pokémon world, as if she simply lives there |
| 장소 | 그늘진 잔디밭 | a shaded lawn with a picnic blanket under a broad tree |
| 역할 | — |  |
| 의상 | 홈웨어 · 오프숄더 잠옷 셔츠 | a loose off-shoulder sleep shirt |
| 몸 자세 · 구도 | 서기 · waist_up · 3/4 정면 | standing |
| 손 · 소품 동작 | arms_crossed · arms_crossed |  |

옷 종류 shirt · 옷 색 네온 · 형광 — 일렉트릭 블루 (vivid electric blue) · 상황 밑단을 묶어 올림 · 드러내기 plunging neckline, open back · 장면 칸 첫머리 detail

## ⑥ casual5 — 고른 장면(버전2)

| 칸 | 고른 것 | 지시문 문장 |
|---|---|---|
| 시대 | 첫 등장 무렵 현실 | the real world around the year her Pokémon first appeared |
| 장소 | 녹음실 | a foley recording booth with microphones and boxes of noisy props |
| 역할 | — |  |
| 의상 | 전통 의상 · 한복 · 정장 | a formal Korean hanbok — short jeogori with goreum bow and white dongjeong collar over a full high-wrapped chima; not hanfu |
| 몸 자세 · 구도 | 벽에 기대 서기 · chest_up · 3/4 정면 | standing, leaning back against a wall |
| 손 · 소품 동작 | arms_crossed · arms_crossed |  |

옷 종류 traditional · 옷 색 — · 갈래 · 상황 자유(자유 장면) · 드러내기 deep V neckline, high thigh slit · 장면 칸 첫머리 light

## ⑦ casual6 — 고른 장면(버전2)

| 칸 | 고른 것 | 지시문 문장 |
|---|---|---|
| 시대 | 무대·환상 | a stylised stage, editorial or fantasy setting not bound to a real year |
| 장소 | 대리석 목욕궁 | a Roman marble bath hall — columns, mosaic floors and a wide steaming pool lit from high windows |
| 역할 | — |  |
| 의상 | 란제리풍 · 하네스 보디수트 | a lined bodysuit overlaid with a geometric harness of narrow straps |
| 몸 자세 · 구도 | 엎드리기 · full_body · 정면 | lying on her front |
| 손 · 소품 동작 | AUTO · AUTO |  |

옷 종류 bodysuit · 옷 색 톤온톤 — 핑크 톤온톤 (layered pinks — blush, rose and deep berry) · 드러내기 sweetheart neckline, one-shoulder cut · 장면 칸 첫머리 place

## ⑧ casual7 — 고른 장면(버전2)

| 칸 | 고른 것 | 지시문 문장 |
|---|---|---|
| 시대 | 지금 현실 | present-day real world |
| 장소 | 볕 드는 베란다 | a sunny enclosed veranda with drying racks overhead, floor cushions and a sliding glass door |
| 역할 | — |  |
| 의상 | 역할극·직업 의상 · 연구실 역할극 · 조형 보디스 | a laboratory-themed costume cut as a sculptural structured bodice with a flared peplum and a short skirt — crisp white lab-coat lapels and a clipped badge without text |
| 몸 자세 · 구도 | 위로 손 뻗기 · three_quarter · 옆모습 | standing close to a high shelf or line, reaching up to it |
| 손 · 소품 동작 | reach_high · natural |  |

옷 종류 coat + skirt · 옷 색 아이보리 · 크림 (ivory and warm cream — 구체 색은 조립부가 정한다) · 드러내기 plunging neckline, cutout waist · 장면 칸 첫머리 detail

## ⑨ casual8 — 고른 장면(버전2)

| 칸 | 고른 것 | 지시문 문장 |
|---|---|---|
| 시대 | 첫 등장 무렵 현실 | the real world around the year her Pokémon first appeared |
| 장소 | 밤 택시 | the back seat of a taxi at night, city lights streaking past |
| 역할 | — |  |
| 의상 | 웨딩 · 신부 준비 새틴 가운 | a white satin bridal-prep robe with lace trim, tied at the waist over a fitted slip |
| 몸 자세 · 구도 | 의자에 앉기 · full_body · 뒤 3/4 | seated on a chair |
| 손 · 소품 동작 | natural · natural |  |

옷 종류 robe + slip · 옷 색 — · 장면 자유(자유 장면) · 드러내기 sweetheart neckline, backless · 장면 칸 첫머리 action

## ⑩ casual9 — 고른 장면(버전2)

| 칸 | 고른 것 | 지시문 문장 |
|---|---|---|
| 시대 | 포켓몬 세계 안 | inside the Pokémon world, as if she simply lives there |
| 장소 | 포켓몬 세계 공방 | a craftsman's workshop of a Pokémon-world town, a heavy workbench, hanging tools and an open door |
| 역할 | — |  |
| 의상 | 운동복 · 랩 톱 + 댄스 레깅스 | a cropped wrap top over high-waisted dance leggings with leg warmers |
| 몸 자세 · 구도 | 한쪽 무릎 꿇기 · chest_up · 정면 | kneeling on one knee, the other foot planted flat in front of her |
| 손 · 소품 동작 | AUTO · AUTO |  |

옷 종류 leggings · 옷 색 컬러 블록 — 탠저린 · 틸 · 화이트 (tangerine, teal and white) · 드러내기 deep V neckline, cropped hem · 장면 칸 첫머리 place

## ⑪ casual10 — 고른 장면(버전2)

| 칸 | 고른 것 | 지시문 문장 |
|---|---|---|
| 시대 | 지금 현실 | present-day real world |
| 장소 | 호텔 방 | a hotel suite with a city view and an open suitcase |
| 역할 | — |  |
| 의상 | 포켓몬 코스튬 · 크롭 투피스형 | a daring adult costume version of {costume}, cut as a cropped top and a micro skirt that bare the midriff |
| 몸 자세 · 구도 | 바닥에 앉기 · full_body · 정면 | sitting on the ground |
| 손 · 소품 동작 | floor_brace · lap |  |

옷 종류 crop_top + skirt · 옷 색 — · 드러내기 plunging neckline, bare midriff · 장면 칸 첫머리 detail

## ⑫ casual11 — 고른 장면(버전2)

| 칸 | 고른 것 | 지시문 문장 |
|---|---|---|
| 시대 | 지금 현실 | present-day real world |
| 장소 | 우주 엘리베이터 꼭대기 객차 | the glass-walled passenger car of a space elevator near the top of its tether, weightless at the edge of orbit — curved panoramic windows, padded handrails, the planet's curve and the thin tether line falling away below |
| 역할 | — |  |
| 의상 | 목욕 차림 · 목욕 유카타 | a light cotton bath yukata with a soft sash |
| 몸 자세 · 구도 | 무중력 공중제비로 몸 말기 · environmental · 3/4 정면 | curled mid-somersault in weightlessness, knees drawn to her chest, slowly turning in the air |
| 손 · 소품 동작 | natural · natural |  |

옷 종류 traditional · 옷 색 — · 옷 자유 · 드러내기 deep V neckline, off-shoulder neckline · 장면 칸 첫머리 action

## ◆ casual90 — 캐릭터만의 컷(유령의 집 분장 견습 · 노출 bold)

일상 열한 장(열 장으로 짠 묶음은 열 장)에 더하는 한 장 — 채울 칸이 없다. 막히면 같은 지시문으로 두 번 더(모두 세 번), 그래도 막히면 계획기 `--own --own-level` 로 한 단계 내려 다시 짓는다(IMAGE_RULES 3절 「캐릭터만의 컷」).

| 칸 | 표의 글 |
|---|---|
| 장소 | a haunted-house attraction — dim corridors with cobwebs, hanging white cloths, a cracked mirror frame and flickering candles |
| 장면 | she is a trainee actress glancing back with a small lantern beside her face, nervously rehearsing a scare |
| 의상 | a haunted house actress look fitted to her body — a tattered short white dress with torn trim, bare shoulders and legs, a plain gray smudge on her cheek |
| 도구 | a small paper lantern (sig_raise) |
| 자세 추천 | lookback_raise |
