# Life Context Architecture: 시간과정신의방 데이터 철학

> "AI랑 쓰려고 만든 데이터가 아니라, 살려고 기록한 데이터"

**상태**: 🟢 PUBLIC - 철학과 방법론 공유
**업데이트**: 2025-10-15
**작성자**: Junghan Kim (junghanacs)

---

## ⚠️ 이 저장소는

**실제 데이터를 포함하지 않습니다.**

하지만 데이터보다 더 중요한 것을 담고 있습니다:
- **왜** 기록하는가? (철학)
- **어떻게** 기록하는가? (방법론)
- **무엇을 위해** 기록하는가? (목적)

---

## 💡 핵심 철학: "살기 위한 데이터"

### Big Tech의 데이터 vs 나의 데이터

|          | Big Tech                       | 나의 접근                  |
|----------|--------------------------------|----------------------------|
| **목적** | AI 학습, 상업적 가치           | 내 삶의 이해               |
| **특징** | 표준화, 익명화, 대량           | 개인화, 고유성, 진정성     |
| **주체** | "당신은 데이터 포인트 중 하나" | "나는 나다, 통계가 아니다" |
| **통제** | 그들이 소유                    | 내가 완전 통제             |

### "살려고 기록한 데이터"의 의미

```
AI를 위한 데이터:
- 목적: AI 성능 향상
- 특징: 최적화, 정제, 라벨링
- 문제: 인위적, 목적 지향적

살기 위한 데이터:
- 목적: 내 삶의 이해, 건강 관리
- 특징: 날것 (Raw), 불완전, 진짜
- 가치: 진정성 (Authenticity)

→ 진정한 Life Context는 "살기 위한 데이터"에서만 나온다
```

---

## 🏗️ 아키텍처: -config 생태계 통합

### 전체 그림

```
Human (존재)
    ↓ articulation (언어화)
Life Context (시간의 흔적) ← 이 저장소가 다루는 영역
    ↓ context
Meta Agent (조율)
    ↓ delegation
Domain Agents (전문화)
    ↓ execution
Material World (생존 확보)
    ↓ insights
Human (새로운 통찰)
    → 순환
```

### Life Context Layer

```
다양한 데이터 소스:
├─ atimelogger (시간 추적, 5년)
├─ Samsung Health (생체 데이터, 11년)
├─ diary.org (CLOCK 엔트리, 18,954줄)
├─ journal/ (일일 노트, 5년)
└─ Zotero (링크/서지정보, 156k+ lines)

    ↓ Memacs Modules (변환)

~/org/memacs/*.org (통일된 Org 형식)

    ↓↑ (양방향)

┌──────────────┬──────────────┐
│    인간      │      AI      │
│  Org-agenda  │  File Read   │
│  (시각화)    │  (Context)   │
└──────────────┴──────────────┘
```

---

## 📊 실제 데이터 구모 (Private 저장소에)

**기간**: 2019-2025 (약 5-6년)
**용량**: 950MB
**파일**: 97,000+ 개

### atimelogger (시간 추적)

- **용량**: 8.4MB
- **형식**: SQLite DB
- **내용**: 펀치카드 방식 시간 기록
- **기간**: 2019-2025

### Samsung Health (생체 데이터)

- **용량**: 942MB
- **형식**: CSV + JSON
- **기간**: 2014-2025 (11년!)

**주요 데이터**:
- 수면: 4,214 엔트리 (거의 매일!)
- 심박수: 15MB
- 심박변이도 (HRV): 266KB
- 스트레스: 6MB
- 운동, 걸음 수, 체중, 식단...

---

## 🎯 활용 방법

### 1. Memacs로 Org-mode 변환

```bash
# atimelogger → timelog.org
memacs_atimelogger.py \
  -d atimelogger/database.db3 \
  -o ~/org/memacs/timelog.org

# Samsung Health → sleep.org
memacs_samsung_health.py \
  -f samsunghealth_*/com.samsung.shealth.sleep.*.csv \
  -o ~/org/memacs/sleep.org
```

### 2. Org-agenda에서 확인

```elisp
;; Emacs 설정
(setq org-agenda-files
      '("~/org/"
        "~/org/memacs/"))

;; C-c a a → Week view
```

### 3. Life-Context Agent가 읽음

```typescript
// AI Agent
const sleepData = parseOrgFile('~/org/memacs/sleep.org');
const timelogData = parseOrgFile('~/org/memacs/timelog.org');

// 분석
const correlation = analyzeSleepProductivity(sleepData, timelogData);
// → "수면 7h+ 시 딥워크 2배 증가"

// 제안
if (avgSleep < 6.5) {
  return "수면 부족. 프로젝트 일정 조정 권장";
}
```

---

## 🌟 왜 이것이 중요한가?

### "표준화 불가능한 개인"

```
Big Tech의 AI:
- 학습 데이터: 수억 명의 평균
- 답변: "통계적으로 당신은..."
- 문제: 나는 평균이 아니다

Life-Context Agent:
- 학습 데이터: 나의 5년
- 답변: "당신의 패턴은..."
- 가치: 완전히 개인화
```

### "존재 대 존재의 협업"

```yaml
인간이_제공:
  - 삶의_맥락: 5년 기록
  - 고유한_패턴: 수면, 시간 사용
  - 진정성: 살려고 기록한 것

AI가_제공:
  - 패턴_분석: 상관관계 발견
  - 최적화: 시간 할당 제안
  - 예측: 생산성 예측

협업_결과:
  - 물질적_생존: 효율적 시간 사용
  - 정신적_여유: 인간 고유 영역 집중
```

---

## 🛠️ 시작하기

### 도구 준비

```bash
# 1. atimelogger 앱 설치
# Android: Play Store

# 2. Samsung Health (또는 대안)
# Android: 기본 앱
# iOS: Apple Health
# 기타: Google Fit, Fitbit

# 3. Emacs + Org-mode
# 설정: doomemacs-config 참고
```

### 기록 시작

```
1단계: 그냥 시작하세요
   - 완벽하지 않아도 됩니다
   - "살아가는 대로" 기록

2단계: 지속하세요
   - 하루, 일주일, 한 달...
   - 패턴이 보이기 시작합니다

3단계: Memacs 통합
   - Org-mode로 변환
   - Org-agenda로 시각화

4단계: AI 협업 (선택)
   - Life-Context Agent
   - 패턴 분석, 최적화
```

---

## 📚 관련 프로젝트

**-config 생태계** (8개):

| Layer | Project                                                                     | 역할                 |
|-------|-----------------------------------------------------------------------------|----------------------|
| 6     | [meta-config](https://github.com/junghanacs/meta-config)                    | 계층적 에이전트 조율 |
| 5a    | [memex-kb](https://github.com/junghan0611/memex-kb)                         | 범용 마이그레이션    |
| 5b    | [memacs-config](https://github.com/junghan0611/memacs-config)               | 시간 기반 통합       |
| 4     | [claude-config](https://github.com/junghanacs/claude-config)                | AI 메모리 (Private)  |
| 3     | [zotero-config](https://github.com/junghan0611/zotero-config)               | 서지 관리            |
| 2     | [doomemacs-config](https://github.com/junghan0611/doomemacs-config)         | Emacs 환경           |
| 2     | [emacs-fulllab-config](https://github.com/junghan0611/emacs-fulllab-config) | 실험 환경            |
| 1     | [nixos-config](https://github.com/junghan0611/nixos-config)                 | OS 환경              |

**외부 참조**:
- [Memacs](https://github.com/novoid/Memacs) by Karl Voit - Original project
- [acp.el](https://github.com/xenodium/acp.el) by xenodium - Emacs ↔ AI

---

## 🔒 프라이버시 노트

**이 저장소**: 철학 + 방법론 (Public)
**실제 데이터**: [Private 저장소] - 접근 불가

---

## 💬 메시지

이 문서를 보는 당신에게:

> "당신도 기록하세요.
>  AI를 위해서가 아니라,
>  당신 자신을 위해서.
>
>  완벽하지 않아도 됩니다.
>  그냥 살아가는 대로 기록하세요.
>
>  5년 후, 그것이 AI와 협업할 때
>  가장 강력한 컨텍스트가 될 것입니다."

---

## 🙏 철학적 기반

**Memex (1945)**: Vannevar Bush - 개인 아카이브의 비전
**Memacs (2012)**: Karl Voit - Org-mode로 실현
**시간과정신의방 (2025)**: 존재 대 존재의 협업

**참고 문서**:
<!-- - [인간과-AI의-존재론적-관계](https://notes.junghanacs.com) -->
- [힣's 디지털가든](https://notes.junghanacs.com)

---

## 📝 라이선스

MIT License - 자유롭게 사용, 수정, 배포 가능

---

**작성자**: Junghan Kim (junghanacs)
**Email**: junghanacs@gmail.com
**GitHub**: [@junghan0611](https://github.com/junghan0611)
**Website**: [힣's 디지털가든](https://notes.junghanacs.com)

---

**"The Room of Time and Mind: Where Human and AI Intelligence Meet"**
