# MediSkin

**피부 사진과 문진 대화로 피부 병변 유형을 알려주는 AI 서비스**
서울여자대학교 2026 졸업 프로젝트

> 예측 결과는 참고용입니다. MediSkin은 진단을 내리지 않으며, 항상 전문의 진료를 권합니다.

<br>

## 📊 데이터 설명

### 병변 분류 모델 학습 데이터

- **데이터셋**: [PAD-UFES-20](https://data.mendeley.com/datasets/zr7vgbcyr2/1)
- **구성**: 스마트폰으로 찍은 임상 피부 사진 2,298장 + 사진마다 환자·병변 메타데이터 22개

| 클래스 | 설명 | 이미지 수 | 사용 |
|---|---|---:|:---:|
| BCC | 기저세포암 | 845 | ✓ |
| ACK | 광선각화증 | 730 | |
| NEV | 모반(점) | 244 | ✓ |
| SEK | 지루각화증 | 235 | |
| SCC | 편평세포암 | 192 | ✓ |
| MEL | 흑색종 | 52 | ✓ |

- **분류 대상**: NEV / BCC / SCC / MEL 4개 클래스, 총 1,333장
- **ACK·SEK 제외 이유**: BCC·SCC·MEL은 모두 조직검사로 확진됐지만, ACK는 24.4%, SEK는 6.4%만 조직검사로 확진되어 레이블 신뢰도가 낮습니다. 또 ACK는 SCC로 진행할 수 있는 전암성 병변이라 SCC와 경계가 불명확합니다. 일반인이 찍은 사진에서 피부암을 선별하는 것이 목표이므로, 대조 클래스는 흑색종과 감별이 중요한 NEV만 남겼습니다.

### 메타데이터

22개 중 병변 감별과 관련된 **17개를 사용**합니다.

| 구분 | 변수 | 설명 | 사용 |
|---|---|---|:---:|
| 환자 정보 | `age` | 나이 | ✓ |
| | `gender` | 성별 | ✓ |
| | `fitspatrick` | Fitzpatrick 피부 유형 (1~6) | ✓ |
| 병변 정보 | `region` | 발생 부위 (얼굴, 코, 팔, 등 등 14곳) | ✓ |
| | `diameter_1`, `diameter_2` | 병변의 가로·세로 직경 (mm) | ✓ |
| 증상 | `itch` | 가려움 | ✓ |
| | `grew` | 크기가 커짐 | ✓ |
| | `hurt` | 통증 | ✓ |
| | `changed` | 모양·색 변화 | ✓ |
| | `bleed` | 출혈 | ✓ |
| | `elevation` | 융기 | ✓ |
| 생활습관·병력 | `smoke` | 흡연 | ✓ |
| | `drink` | 음주 | ✓ |
| | `pesticide` | 농약 노출 | ✓ |
| | `cancer_history` | 암 병력 | ✓ |
| | `skin_cancer_history` | 피부암 병력 | ✓ |
| 거주 환경·가계 | `background_father`, `background_mother` | 아버지·어머니의 출신 배경 | |
| | `has_piped_water`, `has_sewage_system` | 상수도·하수도 보급 여부 | |
| 진단 과정 | `biopsed` | 조직검사 시행 여부 | |

- **미사용 이유**
  - 출신 배경, 상수도·하수도: 병변 감별과 직접 관련이 적습니다.
  - 조직검사 여부: BCC·SCC·MEL은 모두 조직검사로 확진되어, 이 값이 정답을 드러낼 수 있어(데이터 누수) 제외했습니다.
- **입력에서 제외한 열**: 진단명(`diagnostic`)은 정답 레이블로만 쓰고 입력에 넣지 않습니다. `patient_id`는 데이터 분할에만 쓰고, `lesion_id`와 `img_id`는 식별용입니다.
- **텍스트 변환**: 사용하는 17개 변수는 규칙 기반 템플릿으로 영어 문장으로 바꿔 BiomedCLIP 텍스트 인코더에 넣습니다.
  - 예: *"A clinical skin image of a 45-year-old female with Fitzpatrick skin type 3 showing a lesion on the face…"*
  - True/False 값은 긍정·부정 표현으로 바꿉니다.
  - 결측값(NaN)과 미상값(UNK)은 임의로 채우지 않고 문장에서 뺍니다.

### 분할 및 증강

- **분할**: 환자 ID 기준 5-fold(`StratifiedGroupKFold`)로 테스트 fold를 나눕니다. 각 fold의 학습 데이터에서 환자 약 20%를 다시 떼어 내부 검증(조기 종료·모델 선택)에 씁니다. 같은 환자의 사진은 학습·검증·테스트 중 한 곳에만 들어갑니다.
- **증강**: 학습 데이터에만 적용합니다. 소수 클래스(NEV·SCC·MEL)는 클래스당 최대 400장까지 늘리고, BCC는 원본을 유지합니다. 검증·테스트 데이터는 원본만 사용합니다.

### 챗봇 질환 정보 문서

- 국가암지식정보센터·국가건강정보포털의 질환 설명(BCC, SCC, MEL, NEV)을 정리해 챗봇 답변 근거로 사용합니다.

<br>

## 💻 코드

| 레포 | 내용 | 기술 |
|---|---|---|
| [**MediSkin**](https://github.com/swu-mediskin/MediSkin) | Android 앱 | Kotlin, CameraX, Retrofit |
| [**backend**](https://github.com/swu-mediskin/backend) | API 서버, 문진 챗봇 | FastAPI, LangGraph, Gemini, MySQL, Docker, AWS EC2 |
| [**ai**](https://github.com/swu-mediskin/ai) | 병변 분류 모델 학습·서빙 | PyTorch, BiomedCLIP, W&B, FastAPI |

<br>

## 📑 최종 발표자료

- [최종 발표자료 (PDF)](https://github.com/swu-mediskin/.github/blob/main/docs/Mediskin_%EB%B0%9C%ED%91%9C%EC%9E%90%EB%A3%8C.pdf)

<br>

## 🖼️ 포스터

- [포스터 (PDF)](https://github.com/swu-mediskin/.github/blob/main/docs/Mediskin_A1_poster.pdf)

<br>

## 📝 논문

<!-- TODO: 출판 논문이 있으면 정보 입력, 없으면 이 섹션 삭제 -->
- 제목:
- 학술대회 / 학술지:
- 발표일:
- [논문 (PDF)](https://github.com/swu-mediskin/.github/blob/main/docs/paper.pdf)
