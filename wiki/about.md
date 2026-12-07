# 버섯 도감 v0.1 — 픽셀 아트 게임 기획용

일반 위키가 아니라 **게임 오브젝트로서 매력 있는 버섯**을 고르고, 게임 규칙으로 옮길 수 있는 구조로 정리한 리서치 문서다.

> ⚠️ 이 도감의 식용/독성 정보는 모두 **참고용, 섭취 판단 금지.** 조리법이나 섭취 방법은 다루지 않는다.

## 선정 기준 (4축)

| 축 | 질문 | 게임에서의 의미 |
|---|---|---|
| **실루엣** | 16x16 도트로 그려도 다른 버섯과 구분되는가 | 플레이어가 아이콘만 보고 종을 맞힐 수 있어야 한다 |
| **생태 특이성** | 공생, 기생, 발광, 분해, 자가융해 등 특별한 성질이 있는가 | 종마다 고유한 스폰 조건과 메커니즘을 만든다 |
| **인간과의 이야기** | 재배, 채집 경제, 문화적 상징이 있는가 | 퀘스트, 경제, 도감 텍스트의 재료가 된다 |
| **친숙도** | 플레이어가 이미 아는 버섯(진입점)인가, 낯선 버섯(발견의 재미)인가 | 아는 종으로 시작해 낯선 종으로 확장하는 곡선을 만든다 |

## 템플릿

모든 종 파일은 [`TEMPLATE.md`](TEMPLATE.md)의 10개 섹션을 같은 순서로 채운다.

1. **이름:** 국문명 / 학명 / 영문명. 학명이 바뀌었거나 여러 종을 묶는 이름이면 맨 위에 메모를 단다
2. **실루엣과 색:** 16x16에서 살릴 형태, 팔레트 제안, 성장 단계
3. **서식지와 기질:** 기주 나무, 흙, 곤충
4. **계절**
5. **생태 역할:** 부생, 균근, 기생
6. **특이 속성:** 게임 메커니즘 후보
7. **인간과의 관계:** 재배, 경제, 문화
8. **4축 평가** *(기획 의견)*
9. **게임 아이디어 한 줄** *(기획 의견)*
10. **출처:** 본문 사실마다 `[n]` 각주로 연결한다

### 작성 규칙
- **출처:** 사실 문장에는 `[n]` 각주를 다는 것을 원칙으로 했다. 출처를 찾지 못했거나 출처끼리 엇갈리는 내용은 **(확인 필요)** 로 표시했다
- **기획 의견:** 4축 평가, 게임 아이디어, 팔레트 HEX, 스프라이트 구성은 리서치 사실이 아닌 기획 의견이라 *(기획 의견)* 으로 구분했다
- **경고 문구:** 식용/독성을 언급하는 모든 파일 상단에 경고 문구를 넣었다
- **묶음 이름:** 동충하초와 트러플은 여러 종을 묶는 이름이다. 대표종을 정하고, 사실마다 어느 종 이야기인지 적었다

## 첫 10종

| # | 국문명 | 학명 | 한 줄 포인트 | 친숙도 | 파일 |
|---|---|---|---|---|---|
| 01 | 광대버섯 | *Amanita muscaria* | 빨강+흰 점, 버섯 아이콘의 원형 | 진입점 | [01](01-amanita-muscaria.md) |
| 02 | 표고 | *Lentinula edodes* | 원목 재배, 800년 재배사 | 진입점 | [02](02-lentinula-edodes.md) |
| 03 | 송이 | *Tricholoma matsutake* | 살아 있는 소나무 없이는 안 나는 고가 버섯 | 진입점 | [03](03-tricholoma-matsutake.md) |
| 04 | 팽이버섯 | *Flammulina filiformis* | 야생형(갈색)과 재배형(흰 국수 다발)의 반전 | 진입점→발견 | [04](04-flammulina-filiformis.md) |
| 05 | 화경버섯 | *Omphalotus japonicus* | 밤에 빛나는 주름, 느타리 오인 독버섯 | 발견 | [05](05-omphalotus-japonicus.md) |
| 06 | 망태버섯 | *Phallus indusiatus* | 그물 드레스, 냄새로 파리를 부름 | 발견 | [06](06-phallus-indusiatus.md) |
| 07 | 먹물버섯 | *Coprinus comatus* | 스스로 녹아 잉크가 됨 | 발견 | [07](07-coprinus-comatus.md) |
| 08 | 동충하초 | *Cordyceps militaris* 외 | 곤충+곤봉 2단 실루엣 | 진입점+발견 | [08](08-cordyceps.md) |
| 09 | 노루궁뎅이 | *Hericium erinaceus* | 갓 없는 흰 털 뭉치 | 발견 | [09](09-hericium-erinaceus.md) |
| 10 | 트러플 | *Tuber melanosporum* 외 | 보이지 않는 땅속 버섯 | 진입점→발견 | [10](10-tuber.md) |

### 생태 역할 분포 (첫 10종)
- **균근:** 광대버섯, 송이, 트러플
- **부생:** 표고, 팽이, 화경버섯, 망태버섯, 먹물버섯, 노루궁뎅이(부생과 약한 기생의 경계)
- **곤충 기생:** 동충하초

다음 후보에서는 식물 병원균(뽕나무버섯)과 선반·컵·별·젤리 형태로 공백을 채운다.

## 다음에 추가할 후보 10종

> 후보 리서치는 1차 조사다. 각주가 없는 이유 문장은 *(기획 의견)* 이며, 국명과 학명 대응은 국가생물종목록 대조가 필요하다 **(확인 필요)**.

| # | 국문명 | 학명 | 채우는 공백 / 이유 | 근거 |
|---|---|---|---|---|
| 1 | 영지 | *Ganoderma lucidum* 계열 | 첫 **선반형** 실루엣이다. 윤기 나는 콩팥 모양이고, 동아시아에서 장수의 상징('불로초')이다 | 장수 상징 [c1] |
| 2 | 붉은사슴뿔버섯 | *Trichoderma cornu-damae* | 붉은 손가락 모양의 **산호형**이다. 어리거나 마른 상태에서 영지와 매우 비슷해 **영지와 짝을 이루는 함정 카드**가 된다. 맹독 | 영지 오인, 맹독 [c2]. 한국·일본 산지 [c3] |
| 3 | 느타리 | *Pleurotus ostreatus* | 친숙한 식용 버섯인데 실은 **선충을 죽여 소화하는 육식 버섯**이다. 화경버섯의 오인 상대이기도 하다 | 선충 포식 [c4]. 화경 오인은 [05](05-omphalotus-japonicus.md) 참조 |
| 4 | 뽕나무버섯 | *Armillaria* spp. | **나무 병원균**이다. 미국 오리건의 *A. ostoyae* 개체는 세계에서 가장 큰 생물 중 하나로 꼽힌다. 한국 종(*A. mellea* 등)과의 대응은 **(확인 필요)** | 최대 생물 [c5] |
| 5 | 말불버섯 | *Lycoperdon perlatum* | 둥근 **주머니형**이다. 누르거나 빗방울이 떨어지면 구멍으로 포자를 뿜는다 | 빗방울 포자 방출 [c6] |
| 6 | 먼지버섯 | *Astraeus hygrometricus* / *A. koreanus* | **별형** 실루엣이다. 습도에 따라 껍질이 열리고 닫혀 '기압계'로 불린다. *A. koreanus*는 한국·일본에 분포 | 습도 반응, 분포 [c7] |
| 7 | 독우산광대버섯 | *Amanita virosa* | 새하얀 '파괴의 천사'다. 광대버섯과 같은 속이라 **같은 속, 다른 얼굴**의 비교 학습에 좋다 | 치명적 독성 [c8] |
| 8 | 목이 | *Auricularia* spp. (동아시아 식용종은 *A. heimuer*) | **귀 모양 젤리형**이다. 말렸다가 물에 불리면 3~4배로 되살아난다 | 건조와 재수화 [c9] |
| 9 | 꾀꼬리버섯 | *Cantharellus cibarius* | 노란 **깔때기형**이며 균근 버섯이다. 살구 향이 나고, *Omphalotus*와 혼동되는 닮은꼴 쌍이다 | 향, 닮은꼴 [c10] |
| 10 | 붉은주발버섯류 | *Sarcoscypha coccinea* 등 | 새빨간 **컵형**으로, 첫 자낭균 실루엣이다. 수천 개의 자낭이 동시에 터지며 소리를 낸다. 국명과 국내 분포종은 **(확인 필요)** | 포자 방출 소리 [c11] |

**뺀 후보** *(기획 의견)*:
- **싸리버섯:** 산호형 자리가 붉은사슴뿔버섯과 겹친다
- **잎새버섯:** 16px에서 덩어리로 뭉개진다
- **노란달걀버섯:** 광대버섯 속이 이미 둘이다
- **개암버섯:** 실루엣이 평범하다

### 후보 출처
- [c1] Lingzhi (mushroom) — Wikipedia — https://en.wikipedia.org/wiki/Lingzhi_%28mushroom%29
- [c2] 붉은사슴뿔버섯 농촌진흥청 경고 기사 — 시대신문 — https://www.sidae.com/article/2015050707288055016
- [c3] Trichoderma cornu-damae — Wikipedia — https://en.wikipedia.org/wiki/Trichoderma_cornu-damae
- [c4] Pleurotus ostreatus — Wikipedia — https://en.wikipedia.org/wiki/Pleurotus_ostreatus
- [c5] Armillaria ostoyae — Wikipedia — https://en.wikipedia.org/wiki/Armillaria_ostoyae
- [c6] Lycoperdon perlatum — Wikipedia — https://en.wikipedia.org/wiki/Lycoperdon_perlatum
- [c7] Astraeus hygrometricus — Wikipedia — https://en.wikipedia.org/wiki/Astraeus_hygrometricus
- [c8] Amanita virosa — Wikipedia — https://en.wikipedia.org/wiki/Amanita_virosa
- [c9] Auricularia auricula-judae — Wikipedia — https://en.wikipedia.org/wiki/Auricularia_auricula-judae
- [c10] Cantharellus cibarius — Wikipedia — https://en.wikipedia.org/wiki/Cantharellus_cibarius
- [c11] Sarcoscypha coccinea — Wikipedia — https://en.wikipedia.org/wiki/Sarcoscypha_coccinea

## 이번 버전의 한계와 다음 할 일
- **국가생물종목록과 다른 이름:** 화경버섯(목록 국명 화경솔밭버섯), 망태버섯(망태말뚝버섯), 팽이(목록은 *F. velutipes* 유지)는 널리 쓰이는 이름이나 최신 분류를 따랐다. 차이는 각 문서의 메모에 적었다
- **남은 확인 필요 8곳:** 광대버섯 국내 발생 월, 송이 최근 대일 수출 통계, 화경버섯(겹쳐 나는 형태, 백색부후, 연도별 중독 통계, 현행 멸종위기 지정), 먹물버섯 식약처 통계, 노루궁뎅이 국내 기주
- **위키백과 의존:** 일부 사실이 위키백과에 의존한다. 1차 문헌으로 교체하는 것이 다음 버전 과제다
- **시점이 다른 수치:** 가격과 생산량은 기사 시점(연도 표기)의 수치다
