# 아키텍처: Life Context Layer

**작성일**: 2025-10-15  
**주제**: 인간-AI 공유 인터페이스 설계

---

## 🏗️ 전체 아키텍처

### -config 생태계에서의 위치

```
┌─────────────────────────────────────────────────┐
│  Layer 7: Knowledge Publishing                  │
│  - notes.junghanacs.com                         │
└─────────────────────────────────────────────────┘
                     ↑
┌─────────────────────────────────────────────────┐
│  Layer 6: Agent Orchestration                   │
│  - meta-config                                  │
└─────────────────────────────────────────────────┘
                     ↑↓
┌─────────────────────────────────────────────────┐
│  Layer 5: Human-AI Shared Interface             │
│  ┌───────────────────────────────────────────┐  │
│  │ memex-kb: 범용 마이그레이션              │  │
│  │ memacs-config: 시간 기반 통합            │  │
│  │                                           │  │
│  │ ★ self-tracking-data ★                   │  │
│  │ → Life Context 데이터 소스               │  │
│  └───────────────────────────────────────────┘  │
└─────────────────────────────────────────────────┘
                     ↑
┌─────────────────────────────────────────────────┐
│  Layer 4: AI Agent Memory                       │
└─────────────────────────────────────────────────┘
```

---

## 📊 데이터 흐름

### 수집 (Collection)

```
매일 자동 수집:
├─ atimelogger
│  └─ 활동 시작/종료 시 자동 기록
│
├─ Samsung Health
│  └─ Galaxy Watch가 자동 측정
│     - 수면: 자동 감지
│     - 심박: 연속 측정
│     - 걸음: 자동 카운트
│
└─ diary.org (Emacs)
   └─ CLOCK 엔트리로 작업 시간 기록
```

### 변환 (Transformation)

```
Memacs Modules:

atimelogger/database.db3
    ↓ memacs_atimelogger.py
~/org/memacs/timelog.org

samsunghealth/sleep.csv
    ↓ memacs_samsung_health.py
~/org/memacs/sleep.org

diary.org CLOCK entries
    ↓ memacs_diary_clocks.py
~/org/memacs/work-sessions.org
```

### 통합 (Integration)

```
~/org/memacs/*.org (통일된 Org 형식)
    ↓↑ (양방향)
┌──────────────┬──────────────┐
│    인간      │      AI      │
│              │              │
│  Emacs       │  Life-       │
│  Org-agenda  │  Context     │
│              │  Agent       │
│  C-c a a     │  reads:      │
│  → Week view │  *.org files │
└──────────────┴──────────────┘
```

---

## 🔄 구체적 예시

### Org 파일 형식 (memacs 출력)

```org
* 2025-10-15 화요일

** [2025-10-15 화 23:30]--[2025-10-16 수 07:15] 수면 😴
   :PROPERTIES:
   :ID:       sleep_20251015_001
   :DURATION: 7.75h
   :QUALITY:  85%
   :DEEP_SLEEP: 2.1h
   :REM_SLEEP: 1.8h
   :LIGHT_SLEEP: 3.85h
   :SOURCE:   Samsung Health
   :END:

** 09:00-11:30 DEEPWORK 🎯
   :PROPERTIES:
   :ID:       timelog_20251015_001
   :CATEGORY: work
   :DURATION: 2.5h
   :PROJECT:  Family-Config
   :ENERGY:   high
   :SOURCE:   atimelogger
   :END:

** 14:00-15:45 Reading 📚
   :PROPERTIES:
   :ID:       timelog_20251015_002
   :CATEGORY: learning
   :DURATION: 1.75h
   :BOOK:     [[zotero:bush1945memex][As We May Think]]
   :SOURCE:   atimelogger + Zotero
   :END:

** [2025-10-15 화 16:30] Git Commit
   :PROPERTIES:
   :REPO:     memacs-config
   :COMMIT:   aa28ecc
   :MESSAGE:  Add comprehensive README
   :SOURCE:   memacs_git.py
   :END:
```

### 인간이 보는 것 (Org-agenda)

```
Week-agenda (W42):
월요일      _______________________________________________________________
  08:30...... TODO Family-Config A2A Server
  09:00-11:30 DEEPWORK 🎯 (2.5h)
  14:00-15:45 Reading 📚 (1.75h)
  23:30...... [수면] 7.75h ⭐ 목표 달성!
  
화요일      _______________________________________________________________
  09:00-12:00 DEEPWORK 🎯 (3h)
  16:30...... [Git] memacs-config commit
  23:45...... [수면] 8.2h ⭐⭐ 회복!
```

### AI가 보는 것 (Life-Context Agent)

```typescript
// Life-Context Agent
async function getCurrentContext() {
  // 동일한 Org 파일 읽기
  const sleepData = await parseOrgFile('~/org/memacs/sleep.org');
  const timelogData = await parseOrgFile('~/org/memacs/timelog.org');
  const gitData = await parseOrgFile('~/org/memacs/git.org');
  
  // 분석
  const avgSleep = calculateAverage(sleepData, 7); // 최근 7일
  const deepworkHours = sumByProperty(timelogData, 'CATEGORY', 'work');
  const commitCount = gitData.entries.length;
  
  // 패턴 발견
  const correlation = analyzeSleepProductivity(sleepData, timelogData);
  // → "수면 7h+ 시 딥워크 2배 증가"
  // → "금요일 에너지 저하 패턴"
  // → "오전 9-12시 최적 집중 시간대"
  
  return {
    sleep_avg: avgSleep,
    deepwork_hours: deepworkHours,
    productivity_pattern: correlation,
    recommendation: generateRecommendation(avgSleep, deepworkHours)
  };
}
```

---

## 💡 단일 진실의 원천 (Single Source of Truth)

### 문제: 데이터 중복

**기존 시스템**:
```
인간용 대시보드: Grafana, 웹 UI
    ↓ (별도)
AI용 데이터베이스: PostgreSQL, MongoDB
    ↓
문제:
- 동기화 필요
- 진실의 원천 불명확
- 데이터 불일치 가능
```

### 해결: Memacs

```
단일 데이터: ~/org/memacs/*.org
    ↓↑ (동일 파일)
┌──────────┬──────────┐
│  인간    │   AI     │
│  (읽기)  │  (읽기)  │
└──────────┴──────────┘

장점:
- 동기화 불필요
- 진실의 원천 명확
- 데이터 일관성 보장
- 투명성 (텍스트 파일)
```

---

## 🎯 기술적 세부사항

### Memacs 모듈 개발

**기존 모듈 (novoid/Memacs)**:
- memacs_git.py
- memacs_photos.py
- memacs_ical.py
- memacs_sms.py
- memacs_rss.py

**신규 모듈 (개발 예정)**:
- memacs_atimelogger.py
- memacs_samsung_health.py
- memacs_diary_clocks.py
- memacs_zotero.py

### 데이터 파이프라인

```python
# 1. 데이터 읽기
raw_data = read_sqlite('atimelogger/database.db3')

# 2. Org 형식 변환
org_entries = []
for row in raw_data:
    entry = OrgFormat.create_entry(
        timestamp=row['start_time'],
        duration=row['duration'],
        category=row['category'],
        properties={
            'DURATION': f"{row['duration']}h",
            'CATEGORY': row['category']
        }
    )
    org_entries.append(entry)

# 3. Org 파일 쓰기
write_org_file('~/org/memacs/timelog.org', org_entries)

# 4. Git 커밋
git_commit('~/org/memacs', 'Update timelog')
```

---

## 🔐 프라이버시 설계

### 계층적 접근 제어

```yaml
Public (이 저장소):
  - 철학, 방법론
  - 데이터 구조 설명
  - 샘플 (익명화)

Private (실제 데이터):
  - 원본 DB, CSV
  - 개인 식별 정보
  - 생체 수치

Local Only (Memacs 출력):
  - ~/org/memacs/*.org
  - Git private repo
  - 또는 로컬만
```

### 데이터 최소화

```
필요한 것만:
- 수면: 시작/종료 시각, 총 시간, 품질
- 시간추적: 카테고리, 시간
- 제외: 위치 정보, 개인 식별자
```

---

## 🌟 기대 효과

### 개인적

```
1년 후:
- 내 패턴 명확히 이해
- 최적 시간대 발견
- 에너지 관리 개선

3년 후:
- AI와 완벽한 협업
- 물질적 생존 확보
- 인간 고유 영역 집중

5년 후:
- "표준화 불가능한 개인"
- 존재의 아우라 강화
- 새로운 지식 창출
```

### 사회적

```
공개된 철학으로:
- 영감: "나도 해볼까?"
- 패러다임: "살기 위한 데이터"
- 커뮤니티: 도구 공유, 개선

결과:
- 개인 주권 회복
- 탈중앙화 AI
- 인간-AI 공존
```

---

## 🔗 참고 자료

### 철학적 배경

- Memex (1945) - Vannevar Bush
- Personal Information Management
- Quantified Self Movement
- Digital Garden 철학

### 기술적 참조

- [Memacs](https://github.com/novoid/Memacs) by Karl Voit
- [Org-mode](https://orgmode.org/)
- [Emacs](https://www.gnu.org/software/emacs/)

---

**"당신의 데이터는 당신의 삶입니다. 통제하세요."**
