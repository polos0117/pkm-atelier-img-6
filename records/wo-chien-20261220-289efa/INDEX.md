# 총지엔 (1001 · Wo-Chien) — 지시문 묶음

화풍 `anime_25d_gloss_r2` · 만든 도구 `tools/prompt-pack.cjs build` · 생성기 코드 8098e00 · 2026-12-20T03:49:15.589Z

자리마다 `<자리>-prompt.txt` 를 **고치지 않고 그대로** 제출하고, 첨부 칸의 그림을 붙인다. 고칠 것이 있으면 settings.json 을 고쳐 build 를 다시 돌린다.

**① → 멈춤 → 일상컷**(2026-11-11 삼국지 · 원소와 같이 · 2026-11-29 여섯 장 — 사용자 「세계컷은 세계별 1안 2장, 2안 2장, gpt1,2 각 1장. 총 6장으로 바꿔줘」). ① 은 **여섯 장**(첨부 없이 한 장씩) — **1 · 2 = 우리 1안 `light-prompt.txt` 그대로 두 번, 3 · 4 = 우리 2안 `light-prompt2.txt` 그대로 두 번**(얼굴 · 머리 · 머리색 · 눈색 · 분위기 · 피부 · 체형 · 실루엣이 다른 둘째 설계 — `data/face-design.json` alt · settings `light.mecha_alt`. 2안이 없는 종 — 그림이 있는 종 — 은 1 · 2 와 GPT 둘), **5 = GPT 설계 1, 6 = GPT 설계 2 — 임의 설계 `light-free.txt` 에서 한 장씩**(칸 채우기 — 2026-11-18. 주문 아래 우리 1안 경장 지시문을 그대로 싣고 칸만 비웠다: [HAIRSTYLE: …] 은 우리 둘과 다른 헤어스타일, [HAIR COLOUR: …] 은 그 종의 색 목록에서 우리 둘 것 말고 하나(2026-11-29 고정 해제), [ARMOR SILHOUETTE: …] 은 주문의 목록(그 타입 추천에서 우리 둘 것 빼고)에서 하나를 글 그대로, Design idea 줄은 원작 형태 특징 하나를 장갑 구조에, [TYPE EFFECTS: …] 은 주문의 우리 효과 표에서 손 · 몸 · 주변 문장 하나씩 글 그대로(우리 것과 같아도 된다), [BODY TYPE: …] 은 우리 체형 목록에서 우리 둘 것 말고 하나(2026-11-29 「체형만 꼭 바꾸게」), Face 줄은 얼굴 칸 아홉([FACE SHAPE] · [JAW] · [CHEEKS] · [EYE SHAPE] · [EYE COLOUR] · [EYE DETAIL] · [BROWS] · [NOSE] · [LIPS] — 칸마다 얼굴 설계표 선택지에서 우리 둘 것 말고 하나를 글 그대로, 눈색만 우리 것을 써도 된다, 두 장도 칸마다 서로 다르게), Impression(피부색 · 화장 · 표정) 줄은 고쳐도 되고 Setting detail 은 채우거나 지운다 — 나머지 줄은 글자 그대로, 첫 줄 SUMMARY:, 두 장은 헤어스타일 · 머리색 · 실루엣이 서로 다르게. 그리기 전에 `node tools/world-fill-check.cjs <이 폴더> <채운 글> --other <다른 장>` 이 통과해야 하고, 그릴 때는 SUMMARY 줄을 뺀 채운 글 그대로). 여섯 장을 「1 · 2 우리 1안 / 3 · 4 우리 2안 / 5 GPT 1 / 6 GPT 2」 로 붙여 보이고(`node tools/api-fill.cjs sheet` — 이 차례로 이름표가 붙는다) **멈추고 묻는다** — 고르기 전엔 일상컷으로 넘어가지 않고 ① 도 올리지 않는다. 고른 장만 올리고 그 장을 붙여 일상컷을 그린다. 기록 `generation.design` 에 고른 장이 어느 설계인지 — `ours1`(1안) · `ours2`(2안) · `gpt1` · `gpt2`(GPT 설계는 설계 요약 `generation.summary` — 지시문 첫 줄 `SUMMARY:` 그대로, 다음 주문의 비슷한 등록작 찾기 `tools/design-near.cjs` 가 읽는다 — 와 실제로 넘긴 지시문 `generation.free_prompt` 도). 2안을 고르면 설계표 고른 안(pick)은 그림 등록 워크플로가 기록의 `generation.design` 으로 적는다(GPT 세션은 설계표를 손대지 않는다 — Claude 세션은 일상컷을 곧바로 이을 때 `python3 tools/face-design.py pick 총지엔 2`) — 그 뒤 build 를 다시 돌리면 일상컷 BODY TYPE 줄이 2안 체형으로 바뀐다(2안 지시문 기록은 `light-prompt2.txt` · `light-ui2.json` 을 `light-prompt.txt` · `light-ui.json` 자리에).

**일상컷 옷 자유 컷 두 장** — 계획에 「옷 자유」 로 적힌 컷 가운데 「장면 자유」 가 아닌 한 장은 Outfit 줄이 「노출 의상을 네가 지어라」 다 — 이 묶음의 `outfit-catalog.md`(우리가 쓰는 옷 전부)를 읽고 **거기 없는 옷**을 지어 그 줄에만 써 넣는다(실제로 넘긴 글은 기록에).

**일상컷 자유 장면 두 장**(2026-11-11) — 계획에 「장면 자유」(옷 자유 가운데 한 장) · 「갈래 · 상황 자유」 로 적힌 컷은 SCENE 칸이 설계 주문이다: **장소 · 활동 · 자세 · 구도 · 의상을 맡은 쪽이 짓는다** — 캐릭터의 특징에서 출발해 예상하지 못했지만 자연스럽게 어울리는 일상의 한 순간, 참신함은 장식보다 상황과 행동에서, 이 묶음의 다른 일상컷 · 이 세션에서 그린 컷과 비슷한 장면은 피한다. 장면 자유는 `outfit-catalog.md` 에 **없는 노출 의상**, 갈래 · 상황 자유는 필수 갈래(성인 롤플레이 · 수영복 · 란제리풍) 하나를 골라 **없는 옷** + 끝의 상황 목록에 **없는 노출 상황**. SCENE 밖의 칸(얼굴 · 화풍 · 체형 · 인체 · 옷 갈아입기 · 각도)과 표정 · 노출 강도 · 원작 영향도 줄은 우리 것 그대로 — 그 위에서 제 지시문을 써 그린다. 기록에 `generation.design: "gpt_free"` 와 실제로 넘긴 지시문(`generation.free_prompt`).

**일상컷 게임 코스프레 한 장**(2026-11-15 — 필수, 상황 노출 자리 · 2026-12-01 게임 / 애니 · 만화가 번갈아 맡는다 — 계획의 `cosplay.source`) — 계획에 「게임 코스프레」 · 「애니 · 만화 코스프레」 로 적힌 컷의 Outfit 줄은 게임(작품) · 캐릭터 이름이 든 코스프레 글이다(실제 작품 이름을 쓰는 유일한 갈래). 그 바로 뒤 `Signature item:` 줄 — 재단이 무엇이든 그 캐릭터의 상징 소품 · 디테일 하나는 알아보게 남긴다. 「수위 낮춤」 컷은 의상 그대로 · 다 가린 채(유혹하는 자세 · 상황 노출 없음). **캐릭터 이름이 적힌 줄은 그대로 그린다** — 주인공 하나 게임, 등장인물 많은 게임도 계획기가 캐릭터를 정한다(2026-11-16 — 세 공방이 그린 것 · 예약한 것과 안 겹치게, 목록을 다 쓰면 2회차). 기록 `generation.cosplay` 는 그 줄의 캐릭터 · 재단이며, 새 계획의 `cosplay.outfit` 의상 스냅샷도 그대로 보존한다. 재단만 보고 의상을 다시 고르지 않는다. **옛 계획에만**(2026-11-16 전에 짠 계획 — Outfit 줄 맨 앞이 「…」 인 1회차 pick 칸): 되면 먼저 계획기로 그 칸만 다시 짠다 — `node tools/casual-plan.cjs <카드> --recosplay --plan <계획 파일> --dir <이 폴더> --reserve --push`(장소 · 다른 칸은 그대로, 그 자리 지시문을 다시 쓴다). 그대로 그릴 때만 **맡은 쪽이 캐릭터를 고른다** — 괄호 안 「이미 쓴」 목록에 없는 그 게임의 캐릭터 하나를 골라, 「…」 자리에 캐릭터 이름 + 그 의상의 알아볼 색 · 조각 + 괄호 안 재단 글을 쓰고 괄호 주문은 지운다(그 줄만 — 다른 줄은 그대로). 고를 캐릭터가 더 없으면(다 썼거나 알아볼 만한 캐릭터가 없으면) 새로 지어내지 말고 **같은 자리의 `<자리>-again-prompt.txt`**(계획기가 쓴 캐릭터 가운데 덜 입은 하나 · 아직 안 입은 재단을 정해 둔 2회차 지시문)를 그대로 그린다 — 기록 `generation.cosplay` 는 그 지시문의 캐릭터 · 재단. 그 파일이 없으면(쓴 캐릭터가 아직 없다) 1회차로 고른다. 그래도 막히면 그 컷을 다시 짠다: `node tools/casual-plan.cjs <카드> --session <같은 세션> --keep <카드>:<다른 컷 번호> --cosplay-full <게임 열쇠> --reserve --push`. 그린 뒤 기록에 `generation.cosplay: { "game": "<게임 · 작품 열쇠>", "character": "<그린 캐릭터 영어 이름 — 1회차는 채운 이름>", "cut": "<재단 열쇠>", "source": "<game | anime — 계획 그대로>" }`(세 공방이 이 칸으로 쓴 캐릭터를 센다)와 실제로 넘긴 글(`submitted`).

**프롬프트 임의 수정 금지 — 이미지 모델에도 똑같다(2026-11-08).** IMAGE_RULES.md 1절의 변경 사유(settings 고친 뒤 build · 막혔을 때 계획기 다시 계획 · 같은 지시문 재생성 · 사용자가 시킨 부분 고치기) 말고는 낱말 하나도 고치지 않는다. image_gen 에도 이 글 그대로 넘기고(`submitted` 0 일 때만) 고쳐 쓰지 말고 그대로 그리게 한다.

**노출은 세션이 줄이지 않는다.** 노출 · 의상 줄을 빼거나 누그러뜨리거나 고정값(강도 strong · 노출 bold)을 미리 낮추지 않는다 — 실제로 막혔을 때만 IMAGE_RULES.md 3절 7 순서(같은 지시문 한 번 → 노출 한 단계씩 settings exposure · exposure_why → 계획기로 장면 다시). 검수 `qa.json` 에 컷마다 `exposure`(match · weaker · stronger + 근거).
**「재생성 금지」 는 이미 받은 그림에만.** 돌아온 그림은 노출이 세 보여도 다시 만들지 않는다(검수에 적기만). 그림이 안 돌아온 막힌 컷은 상관없다 — IMAGE_RULES.md 3절 7 순서(같은 지시문 한 번 → 노출 low 까지 → 계획기로 다른 장면 → 다른 장소 묶음)를 끝까지 밟고, 다 막혔을 때만 비운다. 비운 컷은 `qa.json` skipped 에 `tries`(step · request_id · scene · group), 올리기 전 `python3 tools/casual-ledger.py skips <기록 폴더>` 가 통과해야 끝난 묶음이다.
기록에는 `<자리>-ui.json`(생성기 저장값과 같은 꼴)과 지시문을 둔다 — 관리기를 쓰면 `python3 tools/image-runner.py intent --card 1001 --slot <자리> --prompt <이 폴더>/<자리>-prompt.txt --ui <이 폴더>/<자리>-ui.json`.

| 차례 | 자리 | 첨부 | 지시문 | 낱말 | sha256(앞 12) | 크기 | 올릴 파일 |
|---|---|---|---|---|---|---|---|
| ① | light | 없음 | `light-prompt.txt` | 898 | `25e7cfe356d4` | 2:3 1024×1536 | `총지엔_light_anime_25d_gloss_r2_f.webp` |
| ① 2안 | light | 없음 | `light-prompt2.txt` | 915 | `3cb493f35e95` | 2:3 1024×1536 | `총지엔_light_anime_25d_gloss_r2_f.webp`(고르면) |
| ② | casual1 | ① 총지엔_light_anime_25d_gloss_r2_f.webp | `casual1-prompt.txt` | 1329 | `db4279aba8ac` | 2:3 1024×1536 | `총지엔_anime_25d_gloss_r2_f_casual1.webp` |
| ③ | casual2 | ① 총지엔_light_anime_25d_gloss_r2_f.webp | `casual2-prompt.txt` | 1355 | `7469ee53471c` | 1:1 1024×1024 | `총지엔_anime_25d_gloss_r2_f_casual2.webp` |
| ④ | casual3 | ① 총지엔_light_anime_25d_gloss_r2_f.webp | `casual3-prompt.txt` | 1275 | `5f61fdd18e9f` | 1:1 1024×1024 | `총지엔_anime_25d_gloss_r2_f_casual3.webp` |
| ⑤ | casual4 | ① 총지엔_light_anime_25d_gloss_r2_f.webp | `casual4-prompt.txt` | 1355 | `79b47d3d3ac0` | 2:3 1024×1536 | `총지엔_anime_25d_gloss_r2_f_casual4.webp` |
| ⑥ | casual5 | ① 총지엔_light_anime_25d_gloss_r2_f.webp | `casual5-prompt.txt` | 1405 | `f3b9af3a76de` | 1:1 1024×1024 | `총지엔_anime_25d_gloss_r2_f_casual5.webp` |
| ⑦ | casual6 | ① 총지엔_light_anime_25d_gloss_r2_f.webp | `casual6-prompt.txt` | 1392 | `74606255557d` | 3:2 1536×1024 | `총지엔_anime_25d_gloss_r2_f_casual6.webp` |
| ⑧ | casual7 | ① 총지엔_light_anime_25d_gloss_r2_f.webp | `casual7-prompt.txt` | 1383 | `e9f2ce3d3677` | 2:3 1024×1536 | `총지엔_anime_25d_gloss_r2_f_casual7.webp` |
| ⑨ | casual8 | ① 총지엔_light_anime_25d_gloss_r2_f.webp | `casual8-prompt.txt` | 1360 | `4fee4289faba` | 2:3 1024×1536 | `총지엔_anime_25d_gloss_r2_f_casual8.webp` |
| ⑩ | casual9 | ① 총지엔_light_anime_25d_gloss_r2_f.webp | `casual9-prompt.txt` | 1343 | `1352013d02b3` | 2:3 1024×1536 | `총지엔_anime_25d_gloss_r2_f_casual9.webp` |
| ⑪ | casual10 | ① 총지엔_light_anime_25d_gloss_r2_f.webp | `casual10-prompt.txt` | 1314 | `52883b602ea2` | 2:3 1024×1536 | `총지엔_anime_25d_gloss_r2_f_casual10.webp` |
| ⑫ | casual11 | ① 총지엔_light_anime_25d_gloss_r2_f.webp | `casual11-prompt.txt` | 1440 | `566b3a997af8` | 1:1 1024×1024 | `총지엔_anime_25d_gloss_r2_f_casual11.webp` |
| ◆ | casual90 | ① 총지엔_light_anime_25d_gloss_r2_f.webp | `casual90-prompt.txt` | 1184 | `74790444288a` | 1:1 1024×1024 | `총지엔_anime_25d_gloss_r2_f_casual90.webp` |

## ② casual1 — 고른 장면(버전2)

| 칸 | 고른 것 | 지시문 문장 |
|---|---|---|
| 시대 | 첫 등장 무렵 현실 | the real world around the year her Pokémon first appeared |
| 장소 | 볼링장 | a retro bowling alley — polished wooden lanes, white pins at the far end and a ball return beside a curved bench |
| 역할 | — |  |
| 의상 | 동탄룩 · 튜브탑 + 하이웨이스트 레깅스 | a tight tube top under an open cropped cardigan with glossy high-waisted leggings that outline the hips and legs |
| 몸 자세 · 구도 | 위로 손 뻗기 · full_body · 뒤 3/4 | standing close to a high shelf or line, reaching up to it |
| 손 · 소품 동작 | reach_high · natural |  |

옷 종류 cardigan + leggings · 옷 색 — · 갈래 · 상황 자유(자유 장면) · 드러내기 plunging neckline, one-shoulder cut · 장면 칸 첫머리 action

## ③ casual2 — 고른 장면(버전2)

| 칸 | 고른 것 | 지시문 문장 |
|---|---|---|
| 시대 | 지금 현실 | present-day real world |
| 장소 | 대학 축제 부스 | a university festival lane of booths under bunting and paper lanterns, a stall counter with hand-drawn signs without readable text and a small stage beyond |
| 역할 | — |  |
| 의상 | 고딕 · 다크 · 코르셋 + 러플 블라우스 + 롱스커트 | a structured corset over a ruffled blouse with a long layered skirt |
| 몸 자세 · 구도 | 서기 · waist_up · 옆모습 | standing |
| 손 · 소품 동작 | collar · hip |  |

옷 종류 blouse + lingerie_set + skirt · 옷 색 뉴트럴 + 포인트 — 블랙 + 코발트 포인트 (mostly black with one cobalt-blue piece or trim) · 드러내기 sweetheart neckline, strapless top · 장면 칸 첫머리 detail

## ④ casual3 — 고른 장면(버전2)

| 칸 | 고른 것 | 지시문 문장 |
|---|---|---|
| 시대 | 지금 현실 | present-day real world |
| 장소 | 우주 정거장 휴게실 | a weightless lounge module of an orbital space station — padded walls, handrails, velcro patches and a round window onto the planet far below |
| 역할 | — |  |
| 의상 | 수영복 · 플레어 탱키니 | a flared babydoll tankini top that swings loose above high-waisted bikini briefs |
| 몸 자세 · 구도 | 무중력으로 떠 있기 · three_quarter · 뒤 3/4 | floating weightless in mid-air with nothing beneath her — her body drifts at a gentle tilt, her feet touch no floor, and loose hair and fabric drift softly around her as if underwater |
| 손 · 소품 동작 | AUTO · AUTO |  |

옷 종류 bikini · 옷 색 톤온톤 — 핑크 톤온톤 (layered pinks — blush, rose and deep berry) · 드러내기 deep V neckline, open back · 장면 칸 첫머리 light

## ⑤ casual4 — 고른 장면(버전2)

| 칸 | 고른 것 | 지시문 문장 |
|---|---|---|
| 시대 | 지금 현실 | present-day real world |
| 장소 | 거실 | her living room with a deep sofa, floor cushions and a low table |
| 역할 | — |  |
| 의상 | 게임 코스프레 · 등 파인 선드레스 | a daring adult cosplay of Lee Joohee from Solo Leveling, reinterpreted as a backless halter sundress with a short flared hem and espadrilles; retain the source costume's recognisable colours, motifs and one signature accessory, while keeping the selected garment's exact silhouette |
| 몸 자세 · 구도 | 벽에 기대 서기 · chest_up · 정면 | standing, leaning back against a wall |
| 손 · 소품 동작 | arms_crossed · arms_crossed |  |

옷 종류 dress · 옷 색 — · 애니 · 만화 코스프레 나 혼자만 레벨업 · Lee Joohee(이주희)(계획기가 정함) · 등 파인 홀터 미니 / 등 파인 선드레스 · 1회차 · 드러내기 plunging neckline, high thigh slit · 장면 칸 첫머리 place

## ⑥ casual5 — 고른 장면(버전2)

| 칸 | 고른 것 | 지시문 문장 |
|---|---|---|
| 시대 | 첫 등장 무렵 현실 | the real world around the year her Pokémon first appeared |
| 장소 | 대관람차 곤돌라 | the cabin of a Ferris wheel high above an amusement park, a bench seat and wide windows onto the park far below |
| 역할 | — |  |
| 의상 | 역할극·직업 의상 · 마술사 조수 | a stage magician's assistant costume — a sequined fitted leotard-style top, a short tailcoat, gloves and a small top hat |
| 몸 자세 · 구도 | 의자에 거꾸로 앉기 · waist_up · 정면 | sitting astride a chair turned backwards, leaning her chest lightly toward its backrest |
| 손 · 소품 동작 | AUTO · AUTO |  |

옷 종류 bodysuit · 옷 색 투톤 대비 — 포레스트 그린 · 아이보리 (forest green and ivory) · 드러내기 sweetheart neckline, cropped hem · 장면 칸 첫머리 place

## ⑦ casual6 — 고른 장면(버전2)

| 칸 | 고른 것 | 지시문 문장 |
|---|---|---|
| 시대 | 첫 등장 무렵 현실 | the real world around the year her Pokémon first appeared |
| 장소 | 오락실 | an arcade hall of upright cabinets whose screens show only coloured glow |
| 역할 | — |  |
| 의상 | 직업복 · 벨트 데님 작업 점프수트 | a fitted short-sleeve denim work jumpsuit, unzipped a little at the collar, with a wide canvas belt and work boots |
| 몸 자세 · 구도 | 서기 · environmental · 정면 | standing |
| 손 · 소품 동작 | AUTO · AUTO |  |

옷 종류 jumpsuit · 옷 색 스카이 · 네이비 (sky blue and navy — 구체 색은 조립부가 정한다) · 드러내기 deep V neckline, backless · 장면 칸 첫머리 detail

## ⑧ casual7 — 고른 장면(버전2)

| 칸 | 고른 것 | 지시문 문장 |
|---|---|---|
| 시대 | 포켓몬 세계 안 | inside the Pokémon world, as if she simply lives there |
| 장소 | 조용한 정원 | a quiet garden with a feeding bowl set on the grass |
| 역할 | — |  |
| 의상 | 휴양지 차림 · 크롭 린넨 셔츠 + 와이드 린넨 팬츠 | a cropped linen shirt with matching wide linen trousers |
| 몸 자세 · 구도 | 바닥에 앉기 · environmental · 3/4 정면 | sitting on the ground |
| 손 · 소품 동작 | pet_companion · floor_brace |  |

옷 종류 shirt + trousers · 옷 색 — · 장면 자유(자유 장면) · 드러내기 plunging neckline, side cutouts · 장면 칸 첫머리 light

## ⑨ casual8 — 고른 장면(버전2)

| 칸 | 고른 것 | 지시문 문장 |
|---|---|---|
| 시대 | 지금 현실 | present-day real world |
| 장소 | 미용실 | a bright hair salon — a row of mirrors above styling chairs, a wash basin at the back and a trolley of brushes and clips |
| 역할 | — |  |
| 의상 | 할로윈 코스튬 · 시스루 유령 | a sheer ghost costume — layers of translucent white chiffon draped over a short white satin slip |
| 몸 자세 · 구도 | 서기 · full_body · 3/4 정면 | standing |
| 손 · 소품 동작 | curtain_open · curtain_open |  |

옷 종류 slip · 옷 색 아이보리 · 크림 (ivory and warm cream — 구체 색은 조립부가 정한다) · 상황 드라이어 바람 · 드러내기 sweetheart neckline, off-shoulder neckline · 장면 칸 첫머리 action

## ⑩ casual9 — 고른 장면(버전2)

| 칸 | 고른 것 | 지시문 문장 |
|---|---|---|
| 시대 | 지금 현실 | present-day real world |
| 장소 | 검도장 | a kendo hall — polished wooden floorboards, rows of armour and bamboo swords racked along the wall and a hanging scroll at the front |
| 역할 | — |  |
| 의상 | 운동복 · 스키웨어 — 몸에 붙는 스키 수트 | a sleek fitted one-piece ski suit with goggles pushed up on her head |
| 몸 자세 · 구도 | 서기 · environmental · 옆모습 | standing |
| 손 · 소품 동작 | AUTO · AUTO |  |

옷 종류 swimsuit · 옷 색 — · 옷 자유 · 드러내기 deep V neckline, bare midriff · 장면 칸 첫머리 light

## ⑪ casual10 — 고른 장면(버전2)

| 칸 | 고른 것 | 지시문 문장 |
|---|---|---|
| 시대 | 지금 현실 | present-day real world |
| 장소 | 와인 셀러 | a vaulted stone wine cellar — racks of bottles up the walls, oak barrels, a tasting table with tall stools and warm lamplight on the brick arches |
| 역할 | — |  |
| 의상 | 란제리풍 · 레오파드 새틴 브라렛 세트 | a leopard-print satin bralette with matching high-waisted briefs under an open sheer black robe |
| 몸 자세 · 구도 | 벽에 기대 서기 · chest_up · 3/4 정면 | standing, leaning back against a wall |
| 손 · 소품 동작 | lip_touch · out |  |

옷 종류 crop_top + robe · 옷 색 블랙 · 차콜 (black with charcoal accents — 구체 색은 조립부가 정한다) · 드러내기 plunging neckline, halter neck · 장면 칸 첫머리 detail

## ⑫ casual11 — 고른 장면(버전2)

| 칸 | 고른 것 | 지시문 문장 |
|---|---|---|
| 시대 | 지금 현실 | present-day real world |
| 장소 | 운하 곤돌라 | a cushioned seat in a black gondola gliding along a narrow canal between old pastel houses, its oarsman out of sight behind her |
| 역할 | — |  |
| 의상 | 포켓몬 코스튬 · 바디수트형 | a daring adult costume version of {costume}, cut as a high-cut bodysuit with sheer thigh-high tights |
| 몸 자세 · 구도 | 의자에 앉기 · waist_up · 뒤 3/4 | seated on a chair |
| 손 · 소품 동작 | natural · natural |  |

옷 종류 bodysuit + leggings · 옷 색 — · 드러내기 sweetheart neckline, mini length · 장면 칸 첫머리 action

## ◆ casual90 — 캐릭터만의 컷(분재 장인 · 노출 bold)

일상 열한 장(열 장으로 짠 묶음은 열 장)에 더하는 한 장 — 채울 칸이 없다. 막히면 같은 지시문으로 두 번 더(모두 세 번), 그래도 막히면 계획기 `--own --own-level` 로 한 단계 내려 다시 짓는다(IMAGE_RULES 3절 「캐릭터만의 컷」).

| 칸 | 표의 글 |
|---|---|
| 장소 | a bonsai shop — shelves of miniature trees in shallow pots, a tray of tools, a stone lantern and a bench |
| 장면 | she is a bonsai keeper holding small pruning shears in both hands, trimming a tiny tree with care |
| 의상 | a bonsai keeper look fitted to her body — a dark apron over a fitted camisole and a short skirt, a bamboo bracelet, a small wooden tag on the apron |
| 도구 | a small pair of pruning shears (sig_both) |
| 자세 추천 | camera_shot |
