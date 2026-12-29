# Re:Fit

옷장에 있지만 오래 입지 않은 옷을 먼저 골라 코디를 추천하는 앱입니다. 왜 그 옷을 골랐는지도 함께 설명하고, 90일 넘게 안 입은 옷과 비슷한 옷이 많은 종류를 알려 줍니다.

| 홈 | 코디 추천 | 착용 기록 | 옷장 진단 |
| :---: | :---: | :---: | :---: |
| <img src="docs/images/home.jpg" width="190" alt="홈 화면" /> | <img src="docs/images/recommend.jpg" width="190" alt="코디 추천 화면" /> | <img src="docs/images/history.jpg" width="190" alt="착용 기록 화면" /> | <img src="docs/images/analysis.jpg" width="190" alt="옷장 진단 화면" /> |

## 만든 이유

옷이 많아도 자주 입는 옷만 돌려 입게 됩니다. 안 입는 옷은 잊어버리고, 입을 옷이 없다고 느껴 비슷한 옷을 또 사기도 합니다. 그래서 가지고 있는 옷을 더 골고루 입도록 돕는 앱을 만들었습니다.

## 주요 기능

- 내 옷장: 옷을 사진과 함께 등록하고 종류, 계절, 소재, 가격을 관리합니다. 한 번 입는 데 든 비용과 소재별 관리 방법도 볼 수 있습니다.
- 코디 추천: 날씨와 외출 목적에 맞는 코디를 추천하고 이유를 보여 줍니다.
- 착용 기록: 입은 옷과 함께 더웠는지 추웠는지, 상황에 어울렸는지를 남깁니다. 마지막으로 입은 날짜는 다음 추천에 쓰입니다.
- 옷장 진단: 최근 30일 동안 입은 옷의 비율, 90일 넘게 입지 않은 옷, 비슷한 옷이 많은 종류를 보여 줍니다.

## 기술 스택

- 앱: React Native, Expo, TypeScript
- 서버: Python, FastAPI, SQLAlchemy, SQLite, JWT
- 외부 API: Gemini, 기상청 단기예보, OpenStreetMap
- 테스트: pytest

## 코디 추천 방식

먼저 정해 둔 규칙으로 옷을 거르고, 남은 옷만 Gemini에 보내 코디를 만듭니다.

```mermaid
flowchart LR
    A[내 옷장] --> B[규칙으로 거르기]
    W[날씨와 상황] --> B
    B --> C[오래 안 입은 순서로 정렬]
    C --> D[종류별 3~5벌 선택]
    D --> E[Gemini가 코디 구성]
    E --> F[코디와 추천 이유]
```

1. 25도 이상이면 두꺼운 옷을, 14도 이하면 얇은 옷을 뺍니다. 비나 눈이 오면 가죽 옷을 빼고, 계절이 맞지 않는 옷도 뺍니다.
2. 면접, 운동, 여행 등 9가지 상황마다 권장하는 스타일과 피할 스타일을 정해 함께 전달합니다.
3. 상의나 하의 후보가 2벌보다 적으면 그 종류의 계절과 두께 조건을 적용하지 않습니다. 옷이 적어도 추천을 받을 수 있게 하기 위해서입니다.

코드: [`backend/routers/recommend.py`](backend/routers/recommend.py) · [`backend/tpo_rules.py`](backend/tpo_rules.py)

## 시스템 구성

```mermaid
flowchart LR
    App[React Native 앱] --> API[FastAPI 서버]
    API --> DB[(SQLite)]
    API --> G[Gemini API]
    API --> K[기상청 단기예보 API]
    API --> N[OpenStreetMap 주소 검색]
```

```text
├── backend/
│   ├── routers/        # 인증, 옷, 추천, 날씨, 착용 기록, 통계 API
│   ├── tests/          # 단위 테스트
│   ├── tpo_rules.py    # 상황별 추천 규칙
│   └── models.py       # 데이터베이스 모델
└── ClosetApp/
    ├── app/            # 화면
    └── components/     # 공용 부품
```

## 실행 방법

Python 3.11 이상과 Node.js 18 이상이 필요합니다.

### 백엔드

```bash
git clone https://github.com/2023040024/Smart_Closet_Management_System
cd Smart_Closet_Management_System/backend
pip install -r requirements.txt
cp .env.example .env      # 파일을 열어 발급받은 키를 입력
uvicorn main:app --reload # http://localhost:8000/docs
```

### 앱

새 터미널에서 실행합니다.

```bash
cd Smart_Closet_Management_System/ClosetApp
npm install
npx expo start
```

실행하기 전에 `ClosetApp` 폴더에 `.env` 파일을 만들고 아래 한 줄을 넣습니다.

```text
EXPO_PUBLIC_API_URL=http://localhost:8000
```

실제 휴대폰에서 실행하려면 `localhost`를 PC의 IP 주소로 바꾸고, 백엔드를 `--host 0.0.0.0` 옵션으로 실행합니다.

### 테스트

```bash
cd backend
pytest --cov=. --cov-report=term-missing
```

단위 테스트는 210개이고, 테스트 코드를 뺀 백엔드 커버리지는 89%입니다.

## 한계와 개선할 점

- 옷 정보를 하나씩 직접 입력해야 합니다. 사진을 분석해 자동으로 채우는 API는 만들었지만 아직 앱에 연결하지 않았습니다.
- Gemini 무료 사용량을 넘으면 추천을 받을 수 없습니다. 추천 결과를 저장해 두고 다시 쓰는 방법을 생각하고 있습니다.
- SQLite를 쓰고 있어 동시에 접속하는 사람이 많아지면 느려질 수 있습니다. 사용자가 늘면 PostgreSQL로 바꿀 계획입니다.
- 착용 기록에 남긴 평가로 추천을 조절하는 API는 만들었지만 아직 앱에 연결하지 않았습니다.

## 팀

| 이름 | GitHub | 맡은 부분 |
| --- | --- | --- |
| 박선호 (팀장) | [@2023040024](https://github.com/2023040024) | 추천 로직 (Gemini 추천, 상황별 규칙, 필터) |
| 김용민 | [@aepr23](https://github.com/aepr23) | 프론트엔드 (UI/UX, 화면 구현) |
| 이승찬 | [@imgoce](https://github.com/imgoce) | 백엔드, DB, 인증 (옷 등록·수정·삭제 API) |
| 이준원 | [@junsilva21](https://github.com/junsilva21) | 착용 기록, 통계, 피드백 |

## 라이선스

[MIT License](LICENSE)
