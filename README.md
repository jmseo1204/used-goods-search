# 중고 매물 탐색 스킬 (used-goods-search)

번개장터, 당근, 중고나라, 후루츠패밀리에서 중고 매물을 찾아 비교하고, 살 만한 것을 골라 주는 AI용 스킬입니다. Claude용과 ChatGPT용이 함께 들어 있습니다.

- **매물 비교:** 네 플랫폼의 매물을 한 표로 모으고, 중복과 광고, 이미 팔린 글을 걸러냅니다.
- **옷 사이즈 추정:** 판매처에 적힌 새 상품 실측과 체형이 비슷한 구매자의 후기를 찾아 맞는 사이즈를 추정합니다.
- **가격 평가:** 정가뿐 아니라 지금 살 수 있는 새 상품 가격과도 비교합니다. 새 상품이 더 나으면 그렇게 알려 줍니다.

조회만 합니다. 로그인, 채팅, 찜, 가격 제안, 구매는 하지 않습니다.

## 사용 예

```text
키 175에 70kg이야. 출근할 때 입을 검정 슬랙스를 5만 원 아래 중고로 찾아줘. 동네는 서울 마포구 합정동.
```

```text
아이폰 15 128GB 중고 시세 알려주고, 괜찮은 매물 3개만 골라줘.
```

당근을 함께 찾으려면 동네를, 옷 사이즈를 추정하려면 키와 몸무게를 알려 주세요. 빠뜨리면 AI가 한 번 묻습니다.

## Claude에 설치

### Claude 앱과 웹

1. [used-goods-search-claude.zip](downloads/used-goods-search-claude.zip)을 내려받습니다. 압축은 풀지 않습니다.
2. [claude.ai/plugins](https://claude.ai/plugins)에서 Add, Upload plugin을 차례로 눌러 올립니다. 메뉴가 Customize로 보이면 Customize, Skills에서 올립니다.
3. 개인 요금제는 Settings, Capabilities에서 코드 실행과 파일 생성 기능을 켭니다.

### Claude Code

```bash
claude plugin marketplace add jmseo1204/used-goods-search
claude plugin install used-goods-search@jmseo-shopping
```

## ChatGPT에 설치

요금제와 앱에 따라 쓸 수 있는 방법이 다릅니다.

### 스킬 업로드 메뉴가 있을 때

OpenAI 도움말은 Business, Enterprise, Healthcare, Edu 요금제를 대상으로 안내합니다.

1. [used-goods-search-chatgpt.zip](downloads/used-goods-search-chatgpt.zip)을 내려받습니다. 압축은 풀지 않습니다.
2. ChatGPT 사이드바에서 Plugins, Skills 탭을 차례로 엽니다.
3. Add, Upload from your computer를 차례로 눌러 올립니다.

데스크톱 앱과 웹은 자동으로 동기화되지 않으므로 각각 올려야 합니다.

### Codex CLI

```bash
codex plugin marketplace add jmseo1204/used-goods-search
codex plugin add used-goods-search@jmseo-shopping
```

### 업로드 메뉴가 없을 때

[ChatGPT용 SKILL.md](chatgpt/skills/used-goods-search/SKILL.md)를 내려받아 대화에 첨부하고 이렇게 요청합니다.

```text
첨부한 SKILL.md의 절차대로 중고 매물을 찾아줘. 찾을 물건은 ...
```

자주 쓴다면 프로젝트를 만들어 이 파일을 올리고, 프로젝트 지침에 "중고 매물을 찾을 때는 SKILL.md의 절차를 따른다"라고 적어 둡니다.

## 브라우저가 필요한 기능

웹 페이지를 읽는 기능만 있어도 쓸 수 있지만, 브라우저를 조작하는 기능이 없으면 범위가 줄어듭니다.

| 기능 | 브라우저 있음 | 브라우저 없음 |
|---|---|---|
| 번개장터, 중고나라 | 검색, 상세, 사진 | 검색, 상세 |
| 당근 | 검색, 상세, 사진 | 건너뜀 |
| 후루츠패밀리 | 가격, 사이즈 필터 사용 | 필터 없이 40건 |
| 무신사 실측과 후기 | 실측표, 체형별 후기 | 후기 수와 평점 |

ChatGPT의 클라우드 브라우저는 유료 요금제의 ChatGPT Work에서 쓸 수 있고, Free와 Go는 제외됩니다. 지역과 설정에 따라 다를 수 있습니다.

## 알아둘 점

- **검색 횟수:** 번개장터는 요청 한 번에 최대 200회까지 검색합니다. 이 스킬이 정한 상한이며 사이트 약관이 허용한 수치가 아닙니다. 15회를 넘으면 중간 결과를 보여 주고 계속할지 묻습니다. 줄이고 싶으면 `SKILL.md`의 "지켜야 할 한계"에서 숫자를 바꾸세요.
- **약관:** 각 사이트의 이용약관을 지킬 책임은 사용자에게 있습니다. 접속이 막히거나 CAPTCHA가 나오면 우회하지 않고 멈춥니다. 매물을 대량으로 모으거나 반복해서 감시하는 용도로 쓰지 마세요.
- **정확도:** 사이즈는 추정입니다. 시세는 판매자가 올린 희망 가격 기준이며 실제 거래가가 아닙니다.
- **사이트 변경:** 플랫폼의 검색 주소와 필터는 2026년 12월 31일에 확인했습니다. 사이트가 바뀌면 일부 기능이 작동하지 않을 수 있습니다. 이슈로 알려 주시면 고치겠습니다.
- **확인 범위:** Claude에서 만들고 써 온 스킬입니다. ChatGPT용은 Codex CLI 설치까지만 확인했고, ChatGPT에서 실제 매물을 찾아 보는 시험은 아직 하지 않았습니다.

이 프로젝트는 번개장터, 당근, 중고나라, 후루츠패밀리, 무신사, Anthropic, OpenAI와 관련이 없습니다.

## 고칠 때

두 버전의 `SKILL.md`는 "실행 환경 확인"의 도구 설명만 다르고 나머지는 같습니다. 한쪽을 고치면 다른 쪽과 `downloads`의 zip도 함께 고쳐 주세요.

[MIT 라이선스](LICENSE)
