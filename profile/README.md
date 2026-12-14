# MediSkin

**피부 사진과 문진 대화로 피부 병변 유형을 알려주는 AI 서비스**
서울여자대학교 2026 졸업 프로젝트

> 예측 결과는 참고용입니다. MediSkin은 진단을 내리지 않으며, 항상 전문의 진료를 권합니다.

<br>

## 📊 데이터 설명

### 병변 분류 모델 학습 데이터

- **데이터셋**: [PAD-UFES-20](https://data.mendeley.com/datasets/zr7vgbcyr2/1)
- **구성**: 스마트폰으로 찍은 임상 피부 사진 2,298장 + 환자·병변 메타데이터(나이, 성별, 부위, 크기, 가려움·출혈 등 증상, 흡연·음주·가족력 등)

| 클래스 | 설명 | 이미지 수 | 사용 |
|---|---|---:|:---:|
| BCC | 기저세포암 | 845 | ✓ |
| ACK | 광선각화증 | 730 | |
| NEV | 모반(점) | 244 | ✓ |
| SEK | 지루각화증 | 235 | |
| SCC | 편평세포암 | 192 | ✓ |
| MEL | 흑색종 | 52 | ✓ |

- **분류 대상**: NEV / BCC / SCC / MEL 4개 클래스
- **분할**: 환자 단위 5-fold (`StratifiedGroupKFold`). 같은 환자의 사진이 학습·검증에 함께 들어가지 않습니다.
- **증강**: 학습 데이터에만 클래스별 증강을 적용하고, 검증 데이터는 원본만 사용합니다.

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

<!-- TODO: PDF 업로드 후 링크 연결 -->
- [최종 발표자료 (PDF)](https://github.com/swu-mediskin/.github/blob/main/docs/final_presentation.pdf)

<br>

## 🖼️ 포스터

<!-- TODO: PDF 업로드 후 링크 연결 -->
- [포스터 (PDF)](https://github.com/swu-mediskin/.github/blob/main/docs/poster.pdf)

<br>

## 📝 논문

<!-- TODO: 출판 논문이 있으면 정보 입력, 없으면 이 섹션 삭제 -->
- 제목:
- 학술대회 / 학술지:
- 발표일:
- [논문 (PDF)](https://github.com/swu-mediskin/.github/blob/main/docs/paper.pdf)
