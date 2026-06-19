# 🥗 NutriVision AI

> 음식 사진 한 장으로 영양소·칼로리를 분석하고, BMR/TDEE 계산부터 다이어트 플래너·맞춤 운동 추천까지 제공하는 AI 기반 웹 애플리케이션

![Version](https://img.shields.io/badge/version-1.1.0-blue)
![Stack](https://img.shields.io/badge/stack-HTML%20%7C%20CSS%20%7C%20JavaScript-orange)
![API](https://img.shields.io/badge/API-Claude%20Vision-purple)
![License](https://img.shields.io/badge/license-MIT-green)

---

## 📌 주요 기능

| 기능 | 설명 |
|------|------|
| 📸 **음식 사진 분석** | 사진 업로드(드래그&드롭)만으로 음식명·칼로리·영양소 즉시 분석 |
| 🔬 **미량 영양소 추정** | 칼슘·철분·비타민D·오메가3·엽산 등 1일 권장량 대비 표시 |
| 🔥 **BMR / TDEE 계산** | Mifflin-St Jeor 공식 적용, 활동 수준별 유지 칼로리 도출 |
| 🎯 **다이어트 플래너** | 감량 목표·기간 입력 후 일일 칼로리 적자 자동 계산 (식이 60% · 운동 40%) |
| 🏃 **운동 추천** | 체중 보정된 종목별 소모 칼로리 및 필요 운동 시간 제안 |
| ⚠️ **안전 감량 경고** | 주당 0.5kg 초과 시 경고, 1.0kg 초과 시 계획 재설정 권고 |
| 🥗 **맞춤 식단 생성** | 부족 영양소 + 목표 칼로리 기반 하루 식단 자동 생성 |
| 💾 **분석 이력 저장** | localStorage 기반 날짜별 칼로리·영양소 기록 관리 |

---

## 🖥️ 데모

**Live Demo** → [curvy-smart-plate-scan.base44.app](https://curvy-smart-plate-scan.base44.app)

---

## 🛠️ 기술 스택

- **Frontend** — HTML5 · CSS3 · Vanilla JavaScript (ES2022+)
- **API** — Anthropic Claude Vision (claude-sonnet-4-6)
- **이미지 처리** — FileReader API (base64 인코딩)
- **저장소** — localStorage
- **외부 의존성** — 없음 (단일 HTML 파일)

---

## 🚀 로컬 실행 방법

### 1. 저장소 클론

```bash
git clone https://github.com/YOUR_USERNAME/nutrivision-ai.git
cd nutrivision-ai
```

### 2. API 키 설정

`config.js` 파일을 열고 API 키를 입력합니다.

```js
const CONFIG = {
  ANTHROPIC_API_KEY: 'sk-ant-xxxxxxxxxxxxxxxx',
  MODEL: 'claude-sonnet-4-6',
  PROVIDER: 'anthropic'
};
```

> API 키 발급: https://console.anthropic.com

### 3. 로컬 서버 실행

index.html을 직접 열면 CORS 오류가 발생합니다. 반드시 로컬 서버를 통해 실행하세요.

```bash
# Python 3
python -m http.server 8080

# Node.js
npx serve .
```

### 4. 브라우저 접속

```
http://localhost:8080
```

---

## 📁 프로젝트 구조

```
nutrivision-ai/
├── index.html      # 전체 앱 (단일 파일)
├── config.js       # API 키 설정 (⚠️ .gitignore 필수)
├── .gitignore      # config.js 제외 설정
└── README.md
```

---

## ⚙️ 칼로리 계산 로직

### BMR — Mifflin-St Jeor 공식

```
여성: (10 x 체중kg) + (6.25 x 키cm) - (5 x 나이) - 161
남성: (10 x 체중kg) + (6.25 x 키cm) - (5 x 나이) + 5
```

### TDEE — 활동 수준별 계수

| 활동 수준 | 계수 |
|-----------|------|
| 거의 활동 없음 | x 1.2 |
| 가벼운 활동 (주 1~3회) | x 1.375 |
| 보통 활동 (주 3~5회) | x 1.55 |
| 활동적 (주 6~7회) | x 1.725 |
| 매우 활동적 | x 1.9 |

### 다이어트 칼로리 적자 분배

```
일일 적자 = (주당 목표 감량kg x 7,700) / 7
식이 감소  = 적자 x 60%
운동 소모  = 적자 x 40%
```

---

## ⚠️ 보안 주의사항

- `config.js`는 반드시 `.gitignore`에 추가하여 API 키가 GitHub에 노출되지 않도록 합니다.
- 이 앱은 로컬/개인용 목적으로 설계되었습니다.
- 실제 서비스 배포 시 백엔드 프록시 서버를 통해 API 키를 관리해야 합니다.

```
# .gitignore
config.js
```

---

## 📋 면책 고지

본 앱의 영양소 분석 결과는 AI 기반 참고용 추정치이며, 의학적 진단이나 처방을 대체하지 않습니다.
정확한 영양 정보는 전문 의료인 또는 영양사와 상담하시기 바랍니다.

---

## 📄 라이선스

MIT License 2026
