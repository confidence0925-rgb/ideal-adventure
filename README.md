[Uploading index.html…]()
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>의학 CBT 모의고사 & 출제 스튜디오</title>
  <style>
    :root {
      --bg: #f4f6f9;
      --surface: #ffffff;
      --surface-2: #f8fafc;
      --border: #dce3ec;
      --text: #182230;
      --text-muted: #5a687c;
      --primary: #1d4ed8;
      --primary-hover: #1e40af;
      --primary-soft: #eff6ff;
      --accent: #0f766e;
      --accent-soft: #f0fdfa;
      --danger: #dc2626;
      --danger-soft: #fef2f2;
      --warning: #d97706;
      --warning-soft: #fffbeb;
      --success: #15803d;
      --success-soft: #f0fdf4;
      --radius: 12px;
      --shadow: 0 2px 10px rgba(15, 23, 42, 0.06);
    }

    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Pretendard", "Noto Sans KR", "Segoe UI", sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.55;
    }

    /* 상단 헤더 */
    .topbar {
      background: #0f172a;
      color: #fff;
      padding: 14px 20px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      position: sticky;
      top: 0;
      z-index: 30;
      box-shadow: 0 2px 8px rgba(0,0,0,0.18);
    }
    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: 700;
      font-size: 1.08rem;
    }
    .brand-badge {
      background: #2563eb;
      color: #fff;
      font-size: 0.74rem;
      padding: 3px 8px;
      border-radius: 6px;
      letter-spacing: 0.03em;
    }
    .topbar-controls {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }
    select, input[type="text"], input[type="password"], input[type="number"], textarea {
      font-family: inherit;
      font-size: 0.92rem;
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 8px 11px;
      background: #fff;
      color: var(--text);
    }
    select:focus, input:focus, textarea:focus {
      outline: 2px solid #93c5fd;
      border-color: var(--primary);
    }

    .btn {
      border: 1px solid transparent;
      border-radius: 8px;
      padding: 8px 13px;
      font-size: 0.88rem;
      font-weight: 600;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      transition: all 0.15s ease;
      background: var(--surface);
      color: var(--text);
      border-color: var(--border);
    }
    .btn:hover { background: #f1f5f9; }
    .btn-primary {
      background: var(--primary);
      color: #fff;
      border-color: var(--primary);
    }
    .btn-primary:hover { background: var(--primary-hover); }
    .btn-accent {
      background: var(--accent);
      color: #fff;
      border-color: var(--accent);
    }
    .btn-accent:hover { filter: brightness(0.94); }
    .btn-danger {
      background: var(--danger-soft);
      color: var(--danger);
      border-color: #fecaca;
    }
    .btn-danger:hover { background: #fee2e2; }
    .btn-dark-ghost {
      background: rgba(255,255,255,0.1);
      color: #fff;
      border-color: rgba(255,255,255,0.2);
    }
    .btn-dark-ghost:hover { background: rgba(255,255,255,0.18); }
    .btn-sm { padding: 5px 10px; font-size: 0.82rem; }

    /* 서브 바: 카테고리(기출 / 예상문제) & 모드 전환 */
    .subbar {
      background: var(--surface);
      border-bottom: 1px solid var(--border);
      padding: 12px 20px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }
    .seg-group {
      display: inline-flex;
      background: #eef2f6;
      padding: 4px;
      border-radius: 10px;
      gap: 4px;
    }
    .seg-btn {
      border: none;
      background: transparent;
      padding: 7px 14px;
      border-radius: 7px;
      font-size: 0.9rem;
      font-weight: 600;
      color: var(--text-muted);
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }
    .seg-btn.active {
      background: #fff;
      color: var(--primary);
      box-shadow: 0 1px 4px rgba(0,0,0,0.08);
    }
    .count-pill {
      background: #e2e8f0;
      color: #334155;
      font-size: 0.76rem;
      padding: 1px 7px;
      border-radius: 999px;
    }
    .seg-btn.active .count-pill {
      background: var(--primary-soft);
      color: var(--primary);
    }

    /* 레이아웃 */
    .container {
      max-width: 1320px;
      margin: 20px auto;
      padding: 0 18px 48px;
    }
    .exam-grid {
      display: grid;
      grid-template-columns: 1fr 310px;
      gap: 18px;
      align-items: start;
    }
    @media (max-width: 960px) {
      .exam-grid { grid-template-columns: 1fr; }
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding: 22px;
    }
    .card-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 16px;
      padding-bottom: 12px;
      border-bottom: 1px solid var(--border);
    }

    /* 문제 카드 */
    .q-meta {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }
    .badge {
      font-size: 0.78rem;
      font-weight: 700;
      padding: 3px 9px;
      border-radius: 6px;
    }
    .badge-past { background: #eff6ff; color: #1d4ed8; }
    .badge-pred { background: #f0fdfa; color: #0f766e; }
    .badge-tag { background: #f1f5f9; color: #475569; }

    .q-stem {
      font-size: 1.08rem;
      font-weight: 600;
      margin: 14px 0 18px;
      white-space: pre-wrap;
    }
    .options-list {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    .option-item {
      display: flex;
      align-items: flex-start;
      gap: 12px;
      padding: 13px 15px;
      border: 1.5px solid var(--border);
      border-radius: 10px;
      cursor: pointer;
      background: #fff;
      transition: all 0.14s ease;
      text-align: left;
      width: 100%;
      font-size: 0.96rem;
    }
    .option-item:hover {
      border-color: #93c5fd;
      background: #f8fbff;
    }
    .option-item.selected {
      border-color: var(--primary);
      background: var(--primary-soft);
    }
    .option-item.correct {
      border-color: var(--success);
      background: var(--success-soft);
    }
    .option-item.wrong {
      border-color: var(--danger);
      background: var(--danger-soft);
    }
    .opt-num {
      width: 26px;
      height: 26px;
      border-radius: 50%;
      border: 1.5px solid #94a3b8;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-size: 0.82rem;
      font-weight: 700;
      flex-shrink: 0;
      margin-top: 1px;
    }
    .option-item.selected .opt-num {
      background: var(--primary);
      color: #fff;
      border-color: var(--primary);
    }
    .option-item.correct .opt-num {
      background: var(--success);
      color: #fff;
      border-color: var(--success);
    }
    .option-item.wrong .opt-num {
      background: var(--danger);
      color: #fff;
      border-color: var(--danger);
    }

    .explanation-box {
      margin-top: 18px;
      padding: 15px 17px;
      border-radius: 10px;
      background: #f8fafc;
      border-left: 4px solid var(--primary);
      font-size: 0.93rem;
    }
    .explanation-box strong { display: block; margin-bottom: 5px; color: var(--primary); }

    .q-footer {
      margin-top: 22px;
      padding-top: 16px;
      border-top: 1px solid var(--border);
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }

    /* OMR 답안 표기란 */
    .omr-grid {
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      gap: 7px;
      margin-top: 12px;
      max-height: 420px;
      overflow-y: auto;
      padding-right: 2px;
    }
    .omr-cell {
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 7px 4px;
      text-align: center;
      font-size: 0.82rem;
      font-weight: 600;
      cursor: pointer;
      background: #fff;
      position: relative;
    }
    .omr-cell.current {
      outline: 2px solid var(--primary);
    }
    .omr-cell.answered {
      background: var(--primary-soft);
      border-color: #93c5fd;
      color: var(--primary);
    }
    .omr-cell.flagged::after {
      content: "★";
      position: absolute;
      top: 1px;
      right: 3px;
      font-size: 0.65rem;
      color: var(--warning);
    }
    .omr-cell.graded-ok {
      background: var(--success-soft);
      border-color: #86efac;
      color: var(--success);
    }
    .omr-cell.graded-no {
      background: var(--danger-soft);
      border-color: #fca5a5;
      color: var(--danger);
    }

    /* 빈 상태 */
    .empty-state {
      text-align: center;
      padding: 46px 20px;
      color: var(--text-muted);
    }
    .empty-state h3 {
      margin: 0 0 8px;
      color: var(--text);
      font-size: 1.12rem;
    }

    /* 출제 스튜디오 레이아웃 */
    .studio-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 18px;
    }
    @media (max-width: 960px) {
      .studio-grid { grid-template-columns: 1fr; }
    }
    .form-group {
      margin-bottom: 14px;
    }
    .form-group label {
      display: block;
      font-size: 0.86rem;
      font-weight: 700;
      margin-bottom: 6px;
      color: #334155;
    }
    .form-group textarea, .form-group input[type="text"], .form-group select {
      width: 100%;
    }
    .helper-text {
      font-size: 0.8rem;
      color: var(--text-muted);
      margin-top: 4px;
    }
    .q-list-item {
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 13px 15px;
      margin-bottom: 10px;
      background: var(--surface-2);
    }
    .q-list-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 10px;
    }

    /* 결과 배너 */
    .result-banner {
      background: #0f172a;
      color: #fff;
      border-radius: 12px;
      padding: 18px 20px;
      margin-bottom: 18px;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 14px;
    }
    .score-big {
      font-size: 1.65rem;
      font-weight: 800;
      color: #60a5fa;
    }

    .hidden { display: none !important; }
  </style>
</head>
<body>

  <!-- 상단 네비게이션 -->
  <header class="topbar">
    <div class="brand">
      <span>의학 CBT 모의고사</span>
      <span class="brand-badge">기출 · 예상문제 전용</span>
    </div>

    <div class="topbar-controls">
      <select id="subjectSelect" title="과목 선택"></select>
      <button class="btn btn-dark-ghost btn-sm" id="addSubjectBtn">+ 과목 추가</button>
      <button class="btn btn-dark-ghost btn-sm" id="renameSubjectBtn">과목명 수정</button>
      <button class="btn btn-dark-ghost btn-sm" id="deleteSubjectBtn">과목 삭제</button>
      <button class="btn btn-dark-ghost btn-sm" id="exportJsonBtn">현재 과목 JSON 내보내기</button>
      <button class="btn btn-dark-ghost btn-sm" id="importJsonBtn">JSON 가져오기</button>
      <input type="file" id="importJsonFile" accept=".json" class="hidden" />
    </div>
  </header>

  <!-- 카테고리(기출 / 예상문제) 및 뷰 모드 선택 바 -->
  <div class="subbar">
    <div style="display:flex; flex-wrap:wrap; align-items:center; gap:10px;">
      <div class="seg-group" role="tablist" aria-label="문항 유형">
        <button class="seg-btn active" data-category="past" id="tabPast">
          기출문제 <span class="count-pill" id="countPast">0</span>
        </button>
        <button class="seg-btn" data-category="predicted" id="tabPredicted">
          예상문제 <span class="count-pill" id="countPredicted">0</span>
        </button>
      </div>

      <label style="display:inline-flex; align-items:center; gap:5px; font-size:0.86rem; color:var(--text-muted); cursor:pointer;">
        <input type="checkbox" id="wrongOnlyToggle" />
        오답·체크 문항만 보기
      </label>
    </div>

    <div class="seg-group" role="tablist" aria-label="화면 모드">
      <button class="seg-btn active" data-view="exam" id="viewExamBtn">CBT 시험 응시</button>
      <button class="seg-btn" data-view="studio" id="viewStudioBtn">출제 스튜디오 · 문제 관리</button>
    </div>
  </div>

  <main class="container">
    <!-- ==================== 1. CBT 시험 모드 ==================== -->
    <section id="examView">
      <div id="resultBanner" class="result-banner hidden">
        <div>
          <div style="font-size:0.85rem; color:#94a3b8;">채점 결과 요약</div>
          <div class="score-big" id="scoreSummaryText">0점 (0 / 0)</div>
        </div>
        <div style="display:flex; gap:8px; flex-wrap:wrap;">
          <button class="btn btn-dark-ghost btn-sm" id="retryWrongBtn">틀린 문제만 다시 풀기</button>
          <button class="btn btn-primary btn-sm" id="resetAttemptBtn">현재 항목 풀이 초기화</button>
        </div>
      </div>

      <div class="exam-grid">
        <!-- 좌측 문제 영역 -->
        <div class="card" id="questionCard">
          <div id="examEmptyState" class="empty-state hidden">
            <h3 id="emptyTitle">등록된 문항이 없습니다</h3>
            <p id="emptyDesc">상단의 <strong>출제 스튜디오 · 문제 관리</strong> 탭에서 기출문제를 입력하거나 수업자료 기반 예상문제를 생성해 주세요.</p>
            <button class="btn btn-primary" id="goStudioFromEmptyBtn" style="margin-top:10px;">출제 스튜디오로 이동</button>
          </div>

          <div id="questionContent">
            <div class="card-header">
              <div class="q-meta">
                <span class="badge badge-past" id="qCategoryBadge">기출문제</span>
                <strong id="qNumberLabel">1 / 1</strong>
                <span class="badge badge-tag" id="qTagLabel">일반</span>
              </div>
              <div style="display:flex; gap:8px; align-items:center;">
                <button class="btn btn-sm" id="flagBtn">☆ 다시 보기 체크</button>
                <button class="btn btn-sm" id="instantCheckBtn">정답 확인</button>
              </div>
            </div>

            <div class="q-stem" id="qStem"></div>
            <div class="options-list" id="optionsList"></div>

            <div class="explanation-box hidden" id="explanationBox">
              <strong id="explanationHeader">해설</strong>
              <div id="explanationText" style="white-space:pre-wrap;"></div>
            </div>

            <div class="q-footer">
              <div style="display:flex; gap:8px;">
                <button class="btn" id="prevBtn">← 이전 문제</button>
                <button class="btn" id="nextBtn">다음 문제 →</button>
              </div>
              <div style="display:flex; gap:8px;">
                <button class="btn btn-primary" id="submitExamBtn">전체 채점하기</button>
              </div>
            </div>
          </div>
        </div>

        <!-- 우측 OMR 네비게이터 -->
        <aside class="card">
          <div class="card-header" style="margin-bottom:10px;">
            <strong style="font-size:0.98rem;">답안 표기란 (OMR)</strong>
            <span style="font-size:0.82rem; color:var(--text-muted);" id="progressLabel">0 / 0 풀이</span>
          </div>
          <div style="font-size:0.8rem; color:var(--text-muted); display:flex; gap:10px; flex-wrap:wrap;">
            <span>■ 파랑: 선택됨</span>
            <span>★ 별표: 체크</span>
            <span>■ 초록/빨강: 채점</span>
          </div>
          <div class="omr-grid" id="omrGrid"></div>
          <div style="margin-top:14px; padding-top:12px; border-top:1px solid var(--border); display:flex; flex-direction:column; gap:8px;">
            <button class="btn btn-primary" id="submitExamSideBtn" style="width:100%;">전체 답안 제출 및 채점</button>
            <button class="btn btn-sm" id="resetAttemptSideBtn" style="width:100%;">현재 항목 답안 초기화</button>
          </div>
        </aside>
      </div>
    </section>

    <!-- ==================== 2. 출제 스튜디오 · 문제 관리 모드 ==================== -->
    <section id="studioView" class="hidden">
      <div class="studio-grid">
        <!-- 좌측: 수업자료 입력 & 예상문제 자동 생성 -->
        <div class="card">
          <div class="card-header">
            <strong style="font-size:1.05rem;">1. 수업자료 저장 & 예상문제 생성</strong>
            <span class="badge badge-pred">예상문제 항목에 추가</span>
          </div>

          <div class="form-group">
            <label for="studyNotesInput">수업자료 · 핵심 개념 · 족보 요약 텍스트</label>
            <textarea id="studyNotesInput" rows="8" placeholder="강의록 핵심 문장, 정의, 기전, 감별 포인트 등을 붙여넣으세요. 과목별로 자동 저장됩니다."></textarea>
            <div style="display:flex; justify-content:space-between; align-items:center; margin-top:6px;">
              <span class="helper-text">입력한 자료는 현재 선택한 과목에 자동 보관됩니다.</span>
              <button class="btn btn-sm" id="saveNotesBtn">수업자료 저장</button>
            </div>
          </div>

          <div style="display:grid; grid-template-columns:1fr 1fr; gap:10px;" class="form-group">
            <div>
              <label for="genCountInput">생성 문항 수</label>
              <input type="number" id="genCountInput" min="1" max="20" value="5" />
            </div>
            <div>
              <label for="geminiApiKeyInput">Gemini API 키 (선택)</label>
              <input type="password" id="geminiApiKeyInput" placeholder="비워두면 자체 알고리즘 생성" />
            </div>
          </div>

          <div style="display:flex; gap:8px; flex-wrap:wrap;">
            <button class="btn btn-accent" id="generatePredictedBtn" style="flex:1;">수업자료 + 기출 기반 예상문제 생성</button>
          </div>
          <p class="helper-text" style="margin-top:8px;">
            * API 키가 없으면 입력한 수업자료의 핵심 개념과 기출 패턴을 분석해 5지선다형 예상문제를 즉시 생성합니다. Gemini API 키를 입력하면 고난도 임상·기전 문항으로 생성됩니다.
          </p>
        </div>

        <!-- 우측: 기출문제 / 예상문제 직접 등록 & 일괄 붙여넣기 -->
        <div class="card">
          <div class="card-header">
            <strong style="font-size:1.05rem;">2. 기출문제 · 예상문제 직접 등록</strong>
            <span class="badge badge-past">기출 / 예상 선택</span>
          </div>

          <div style="display:grid; grid-template-columns:1fr 1fr; gap:10px;" class="form-group">
            <div>
              <label for="manualCategorySelect">등록할 항목</label>
              <select id="manualCategorySelect">
                <option value="past">기출문제</option>
                <option value="predicted">예상문제</option>
              </select>
            </div>
            <div>
              <label for="manualTagInput">단원 / 태그 (선택)</label>
              <input type="text" id="manualTagInput" placeholder="예: 2025 기출, 염증, 자율신경" />
            </div>
          </div>

          <div class="form-group">
            <label for="manualStemInput">문제 지문</label>
            <textarea id="manualStemInput" rows="3" placeholder="문제 내용을 입력하세요."></textarea>
          </div>

          <div class="form-group">
            <label>선지 입력 (1번~5번) 및 정답 선택</label>
            <div style="display:flex; flex-direction:column; gap:6px;">
              <div style="display:flex; gap:6px; align-items:center;">
                <input type="radio" name="manualCorrect" value="0" checked />
                <input type="text" id="opt0" placeholder="1번 선지" />
              </div>
              <div style="display:flex; gap:6px; align-items:center;">
                <input type="radio" name="manualCorrect" value="1" />
                <input type="text" id="opt1" placeholder="2번 선지" />
              </div>
              <div style="display:flex; gap:6px; align-items:center;">
                <input type="radio" name="manualCorrect" value="2" />
                <input type="text" id="opt2" placeholder="3번 선지" />
              </div>
              <div style="display:flex; gap:6px; align-items:center;">
                <input type="radio" name="manualCorrect" value="3" />
                <input type="text" id="opt3" placeholder="4번 선지" />
              </div>
              <div style="display:flex; gap:6px; align-items:center;">
                <input type="radio" name="manualCorrect" value="4" />
                <input type="text" id="opt4" placeholder="5번 선지" />
              </div>
            </div>
          </div>

          <div class="form-group">
            <label for="manualExpInput">해설 (선택)</label>
            <textarea id="manualExpInput" rows="2" placeholder="정답 근거 및 오답 풀이를 입력하세요."></textarea>
          </div>

          <button class="btn btn-primary" id="addManualQuestionBtn" style="width:100%;">문항 추가하기</button>
        </div>
      </div>

      <!-- 하단: 텍스트 일괄 등록 & 현재 과목 문항 목록 -->
      <div class="card" style="margin-top:18px;">
        <div class="card-header">
          <strong style="font-size:1.05rem;">3. 기출 · 예상문제 텍스트 일괄 붙여넣기</strong>
          <button class="btn btn-sm" id="fillSampleFormatBtn">입력 예시 채우기</button>
        </div>
        <div class="form-group">
          <textarea id="bulkPasteInput" rows="5" placeholder="형식 예시:
Q: 다음 중 급성 염증에서 가장 먼저 혈관 투과성을 증가시키는 매개체는?
1) 히스타민
2) 보체 C5a
3) 프로스타글란딘 E2
4) 류코트리엔 B4
5) 인터루킨-1
A: 1
E: 히스타민은 비만세포에서 즉시 방출되어 세정맥 내피세포 수축을 유도합니다."></textarea>
        </div>
        <div style="display:flex; gap:10px; flex-wrap:wrap; align-items:center;">
          <select id="bulkCategorySelect" style="width:auto;">
            <option value="past">기출문제로 일괄 등록</option>
            <option value="predicted">예상문제로 일괄 등록</option>
          </select>
          <button class="btn btn-primary" id="parseBulkBtn">일괄 분석 후 추가</button>
        </div>
      </div>

      <div class="card" style="margin-top:18px;">
        <div class="card-header">
          <strong style="font-size:1.05rem;" id="manageListTitle">현재 과목 문항 목록</strong>
          <div style="display:flex; gap:8px;">
            <button class="btn btn-danger btn-sm" id="clearCategoryQuestionsBtn">현재 선택 항목(기출/예상) 전체 삭제</button>
          </div>
        </div>
        <div id="manageQuestionList"></div>
      </div>
    </section>
  </main>

  <script>
    const STORAGE_KEY = "med_cbt_past_pred_v1";

    function createEmptySubject(name) {
      return {
        id: "subj_" + Date.now() + "_" + Math.random().toString(36).slice(2, 6),
        name,
        notes: "",
        past: [],
        predicted: [],
        progress: {
          past: { answers: {}, flags: {}, revealed: {}, submitted: false, currentIndex: 0 },
          predicted: { answers: {}, flags: {}, revealed: {}, submitted: false, currentIndex: 0 }
        }
      };
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (parsed && Array.isArray(parsed.subjects) && parsed.subjects.length > 0) {
            return parsed;
          }
        }
      } catch (e) {
        console.error("저장 데이터 불러오기 오류:", e);
      }

      const defaultSubj = createEmptySubject("기본 과목");
      return {
        activeSubjectId: defaultSubj.id,
        activeCategory: "past",
        activeView: "exam",
        wrongOnly: false,
        subjects: [defaultSubj]
      };
    }

    let state = loadState();

    function saveState() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    }

    function getActiveSubject() {
      let subj = state.subjects.find(s => s.id === state.activeSubjectId);
      if (!subj) {
        subj = state.subjects[0];
        state.activeSubjectId = subj.id;
      }
      if (!subj.progress) {
        subj.progress = {
          past: { answers: {}, flags: {}, revealed: {}, submitted: false, currentIndex: 0 },
          predicted: { answers: {}, flags: {}, revealed: {}, submitted: false, currentIndex: 0 }
        };
      }
      return subj;
    }

    function getQuestionsForCategory(subj, cat) {
      return cat === "predicted" ? subj.predicted : subj.past;
    }

    function getFilteredIndices(subj, cat) {
      const list = getQuestionsForCategory(subj, cat);
      const prog = subj.progress[cat];
      const indices = [];
      list.forEach((q, idx) => {
        if (!state.wrongOnly) {
          indices.push(idx);
        } else {
          const userAns = prog.answers[q.id];
          const isWrong = userAns !== undefined && userAns !== q.answer;
          const isFlagged = !!prog.flags[q.id];
          if (isWrong || isFlagged) indices.push(idx);
        }
      });
      return indices;
    }

    function renderAll() {
      const subj = getActiveSubject();
      const cat = state.activeCategory;
      const pastList = subj.past || [];
      const predList = subj.predicted || [];

      const subjectSelect = document.getElementById("subjectSelect");
      subjectSelect.innerHTML = "";
      state.subjects.forEach(s => {
        const opt = document.createElement("option");
        opt.value = s.id;
        opt.textContent = `${s.name} (기출 ${s.past.length} · 예상 ${s.predicted.length})`;
        if (s.id === subj.id) opt.selected = true;
        subjectSelect.appendChild(opt);
      });

      document.getElementById("countPast").textContent = pastList.length;
      document.getElementById("countPredicted").textContent = predList.length;
      document.getElementById("tabPast").classList.toggle("active", cat === "past");
      document.getElementById("tabPredicted").classList.toggle("active", cat === "predicted");
      document.getElementById("wrongOnlyToggle").checked = !!state.wrongOnly;

      const isExam = state.activeView === "exam";
      document.getElementById("viewExamBtn").classList.toggle("active", isExam);
      document.getElementById("viewStudioBtn").classList.toggle("active", !isExam);
      document.getElementById("examView").classList.toggle("hidden", !isExam);
      document.getElementById("studioView").classList.toggle("hidden", isExam);

      if (isExam) {
        renderExamView(subj, cat);
      } else {
        renderStudioView(subj, cat);
      }
    }

    function renderExamView(subj, cat) {
      const fullList = getQuestionsForCategory(subj, cat);
      const prog = subj.progress[cat];
      const filteredIndices = getFilteredIndices(subj, cat);

      const resultBanner = document.getElementById("resultBanner");
      if (prog.submitted && fullList.length > 0) {
        let correctCount = 0;
        fullList.forEach(q => {
          if (prog.answers[q.id] === q.answer) correctCount++;
        });
        const pct = Math.round((correctCount / fullList.length) * 100);
        document.getElementById("scoreSummaryText").textContent = `${pct}점 (${correctCount} / ${fullList.length} 정답)`;
        resultBanner.classList.remove("hidden");
      } else {
        resultBanner.classList.add("hidden");
      }

      const omrGrid = document.getElementById("omrGrid");
      omrGrid.innerHTML = "";
      let answeredTotal = 0;
      fullList.forEach(q => {
        if (prog.answers[q.id] !== undefined) answeredTotal++;
      });
      document.getElementById("progressLabel").textContent = `${answeredTotal} / ${fullList.length} 풀이`;

      if (filteredIndices.length === 0) {
        document.getElementById("examEmptyState").classList.remove("hidden");
        document.getElementById("questionContent").classList.add("hidden");
        if (fullList.length === 0) {
          document.getElementById("emptyTitle").textContent =
            cat === "past" ? "등록된 기출문제가 없습니다" : "등록된 예상문제가 없습니다";
          document.getElementById("emptyDesc").innerHTML =
            "상단의 <strong>출제 스튜디오 · 문제 관리</strong> 탭에서 문항을 추가하거나 예상문제를 생성해 주세요.";
        } else {
          document.getElementById("emptyTitle").textContent = "조건에 맞는 오답·체크 문항이 없습니다";
          document.getElementById("emptyDesc").textContent = "상단 '오답·체크 문항만 보기' 체크를 해제하면 전체 문제를 볼 수 있습니다.";
        }
        return;
      }

      document.getElementById("examEmptyState").classList.add("hidden");
      document.getElementById("questionContent").classList.remove("hidden");

      if (prog.currentIndex >= filteredIndices.length) prog.currentIndex = 0;
      if (prog.currentIndex < 0) prog.currentIndex = 0;

      const realIdx = filteredIndices[prog.currentIndex];
      const q = fullList[realIdx];
      const userAns = prog.answers[q.id];
      const isRevealed = prog.submitted || !!prog.revealed[q.id];

      filteredIndices.forEach((origIdx, pos) => {
        const itemQ = fullList[origIdx];
        const cell = document.createElement("button");
        cell.type = "button";
        cell.className = "omr-cell";
        cell.textContent = origIdx + 1;
        if (pos === prog.currentIndex) cell.classList.add("current");
        if (prog.flags[itemQ.id]) cell.classList.add("flagged");

        const ans = prog.answers[itemQ.id];
        if (prog.submitted || prog.revealed[itemQ.id]) {
          if (ans === itemQ.answer) cell.classList.add("graded-ok");
          else if (ans !== undefined) cell.classList.add("graded-no");
        } else if (ans !== undefined) {
          cell.classList.add("answered");
        }

        cell.addEventListener("click", () => {
          prog.currentIndex = pos;
          saveState();
          renderExamView(subj, cat);
        });
        omrGrid.appendChild(cell);
      });

      const catBadge = document.getElementById("qCategoryBadge");
      catBadge.textContent = cat === "past" ? "기출문제" : "예상문제";
      catBadge.className = "badge " + (cat === "past" ? "badge-past" : "badge-pred");
      document.getElementById("qNumberLabel").textContent = `문항 ${realIdx + 1} (${prog.currentIndex + 1} / ${filteredIndices.length})`;
      document.getElementById("qTagLabel").textContent = q.tag || (cat === "past" ? "기출" : "예상");

      const flagBtn = document.getElementById("flagBtn");
      flagBtn.textContent = prog.flags[q.id] ? "★ 체크됨" : "☆ 다시 보기 체크";

      document.getElementById("qStem").textContent = q.stem;

      const optionsList = document.getElementById("optionsList");
      optionsList.innerHTML = "";
      q.options.forEach((optText, idx) => {
        const btn = document.createElement("button");
        btn.type = "button";
        btn.className = "option-item";
        if (userAns === idx) btn.classList.add("selected");

        if (isRevealed) {
          if (idx === q.answer) btn.classList.add("correct");
          else if (userAns === idx && idx !== q.answer) btn.classList.add("wrong");
        }

        btn.innerHTML = `
          <span class="opt-num">${idx + 1}</span>
          <span>${escapeHtml(optText)}</span>
        `;

        btn.addEventListener("click", () => {
          if (prog.submitted) return;
          prog.answers[q.id] = idx;
          saveState();
          renderExamView(subj, cat);
        });
        optionsList.appendChild(btn);
      });

      const expBox = document.getElementById("explanationBox");
      if (isRevealed) {
        expBox.classList.remove("hidden");
        const isCorrect = userAns === q.answer;
        document.getElementById("explanationHeader").textContent =
          userAns === undefined
            ? `정답: ${q.answer + 1}번 (미선택)`
            : isCorrect
              ? `정답입니다! (정답: ${q.answer + 1}번)`
              : `오답입니다. (선택: ${userAns + 1}번 / 정답: ${q.answer + 1}번)`;
        document.getElementById("explanationText").textContent =
          q.explanation || "등록된 상세 해설이 없습니다.";
      } else {
        expBox.classList.add("hidden");
      }

      document.getElementById("prevBtn").disabled = prog.currentIndex === 0;
      document.getElementById("nextBtn").disabled = prog.currentIndex >= filteredIndices.length - 1;
    }

    function renderStudioView(subj, cat) {
      document.getElementById("studyNotesInput").value = subj.notes || "";
      document.getElementById("manualCategorySelect").value = cat;
      document.getElementById("bulkCategorySelect").value = cat;

      const list = getQuestionsForCategory(subj, cat);
      const label = cat === "past" ? "기출문제" : "예상문제";
      document.getElementById("manageListTitle").textContent = `${subj.name} — ${label} 목록 (${list.length}문항)`;

      const wrap = document.getElementById("manageQuestionList");
      wrap.innerHTML = "";
      if (list.length === 0) {
        wrap.innerHTML = `<div class="empty-state" style="padding:24px;">등록된 ${label}가 아직 없습니다. 위 입력창에서 추가해 보세요.</div>`;
        return;
      }

      list.forEach((q, idx) => {
        const item = document.createElement("div");
        item.className = "q-list-item";
        item.innerHTML = `
          <div class="q-list-top">
            <div>
              <span class="badge ${cat === "past" ? "badge-past" : "badge-pred"}">${label} #${idx + 1}</span>
              <span class="badge badge-tag">${escapeHtml(q.tag || "일반")}</span>
              <div style="font-weight:600; margin-top:6px;">${escapeHtml(q.stem)}</div>
              <div style="font-size:0.85rem; color:var(--text-muted); margin-top:4px;">
                정답: <strong>${q.answer + 1}번</strong> (${escapeHtml(q.options[q.answer] || "")})
              </div>
            </div>
            <button class="btn btn-danger btn-sm" data-del-id="${q.id}">삭제</button>
          </div>
        `;
        item.querySelector("[data-del-id]").addEventListener("click", () => {
          const targetArr = getQuestionsForCategory(subj, cat);
          const targetIdx = targetArr.findIndex(x => x.id === q.id);
          if (targetIdx !== -1) {
            targetArr.splice(targetIdx, 1);
            saveState();
            renderAll();
          }
        });
        wrap.appendChild(item);
      });
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    function generateLocalPredictedQuestions(notes, pastList, count) {
      const cleanLines = notes
        .split(/\n+/)
        .map(s => s.trim())
        .filter(s => s.length >= 12);

      const results = [];
      const fallbackPool = [
        "정상 생리적 항상성 유지를 위해 음성 되먹임 기전이 우선 작동한다.",
        "급성기 반응에서는 혈관 확장과 모세혈관 투과성 증가가 동반된다.",
        "세포막 탈분극은 전압의존성 나트륨 통로의 급격한 개방으로 유발된다.",
        "기저막 손상이 동반되지 않으면 실질세포 재생으로 정상 구조가 회복된다.",
        "교감신경 활성화는 심박출량과 말초혈관 저항을 동시에 상승시킨다."
      ];

      const sourcePool = cleanLines.length > 0 ? cleanLines : fallbackPool;

      for (let i = 0; i < count; i++) {
        const baseFact = sourcePool[i % sourcePool.length];
        const distractors = [];
        for (let d = 1; d <= 4; d++) {
          const other = sourcePool[(i + d) % sourcePool.length];
          if (other !== baseFact) {
            distractors.push(`${other} (비해당 조건)`);
          } else {
            distractors.push(fallbackPool[(i + d) % fallbackPool.length]);
          }
        }

        const correctPos = i % 5;
        const options = [];
        let dIdx = 0;
        for (let slot = 0; slot < 5; slot++) {
          if (slot === correctPos) {
            options.push(baseFact);
          } else {
            options.push(distractors[dIdx++] || fallbackPool[slot]);
          }
        }

        const refPastHint = pastList.length > 0 ? ` (기출 유형 반영 #${(i % pastList.length) + 1})` : "";
        results.push({
          id: "pred_" + Date.now() + "_" + i + "_" + Math.random().toString(36).slice(2, 5),
          tag: "수업자료 예상" + refPastHint,
          stem: `[예상문항 ${i + 1}] 입력된 수업자료 및 기출 경향을 바탕으로 다음 중 옳은 설명을 고르시오.`,
          options,
          answer: correctPos,
          explanation: `핵심 근거: "${baseFact}"`
        });
      }
      return results;
    }

    async function generateWithGeminiOrLocal(subj, count, apiKey) {
      const notes = (subj.notes || "").trim();
      const pastSample = subj.past.slice(0, 8).map((q, i) => `${i + 1}. ${q.stem}`).join("\n");

      if (!apiKey) {
        return generateLocalPredictedQuestions(notes, subj.past, count);
      }

      const prompt = `당신은 의과대학 기초·임상의학 시험 출제위원입니다.
아래 [수업자료]와 [기존 기출문제 경향]을 반영하여 5지선다형 예상문제 ${count}문항을 JSON 배열로만 출력하세요.

[수업자료]
${notes || "일반 기초의학 병태생리 및 진단 원리"}

[기존 기출문제 예시]
${pastSample || "없음"}

반드시 아래 JSON 스키마 배열만 반환하고 마크다운 코드블록 없이 순수 JSON만 출력하세요:
[
  {
    "tag": "단원명",
    "stem": "문제 지문",
    "options": ["선지1", "선지2", "선지3", "선지4", "선지5"],
    "answer": 0,
    "explanation": "해설"
  }
]`;

      const res = await fetch(
        `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${encodeURIComponent(apiKey)}`,
        {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({
            contents: [{ parts: [{ text: prompt }] }],
            generationConfig: { temperature: 0.4 }
          })
        }
      );

      if (!res.ok) {
        throw new Error("API 응답 오류: " + res.status);
      }

      const data = await res.json();
      const rawText = data?.candidates?.[0]?.content?.parts?.[0]?.text || "";
      const cleaned = rawText.replace(/```json|```/g, "").trim();
      const parsed = JSON.parse(cleaned);

      return parsed.map((item, idx) => ({
        id: "pred_ai_" + Date.now() + "_" + idx,
        tag: item.tag || "AI 예상",
        stem: item.stem || "문항 지문",
        options: Array.isArray(item.options) && item.options.length === 5
          ? item.options
          : ["선지 1", "선지 2", "선지 3", "선지 4", "선지 5"],
        answer: typeof item.answer === "number" ? item.answer : 0,
        explanation: item.explanation || ""
      }));
    }

    document.getElementById("subjectSelect").addEventListener("change", e => {
      state.activeSubjectId = e.target.value;
      saveState();
      renderAll();
    });

    document.getElementById("addSubjectBtn").addEventListener("click", () => {
      const name = prompt("새로 추가할 과목 이름을 입력하세요 (예: 기초병리학, 생리학):");
      if (!name || !name.trim()) return;
      const newSubj = createEmptySubject(name.trim());
      state.subjects.push(newSubj);
      state.activeSubjectId = newSubj.id;
      saveState();
      renderAll();
    });

    document.getElementById("renameSubjectBtn").addEventListener("click", () => {
      const subj = getActiveSubject();
      const name = prompt("변경할 과목 이름을 입력하세요:", subj.name);
      if (!name || !name.trim()) return;
      subj.name = name.trim();
      saveState();
      renderAll();
    });

    document.getElementById("deleteSubjectBtn").addEventListener("click", () => {
      if (state.subjects.length <= 1) {
        alert("최소 1개의 과목은 유지되어야 합니다.");
        return;
      }
      const subj = getActiveSubject();
      if (!confirm(`'${subj.name}' 과목과 포함된 기출·예상문제를 모두 삭제할까요?`)) return;
      state.subjects = state.subjects.filter(s => s.id !== subj.id);
      state.activeSubjectId = state.subjects[0].id;
      saveState();
      renderAll();
    });

    ["tabPast", "tabPredicted"].forEach(id => {
      document.getElementById(id).addEventListener("click", e => {
        state.activeCategory = e.currentTarget.dataset.category;
        saveState();
        renderAll();
      });
    });

    ["viewExamBtn", "viewStudioBtn"].forEach(id => {
      document.getElementById(id).addEventListener("click", e => {
        state.activeView = e.currentTarget.dataset.view;
        saveState();
        renderAll();
      });
    });

    document.getElementById("goStudioFromEmptyBtn").addEventListener("click", () => {
      state.activeView = "studio";
      saveState();
      renderAll();
    });

    document.getElementById("wrongOnlyToggle").addEventListener("change", e => {
      state.wrongOnly = e.target.checked;
      const subj = getActiveSubject();
      subj.progress[state.activeCategory].currentIndex = 0;
      saveState();
      renderAll();
    });

    document.getElementById("flagBtn").addEventListener("click", () => {
      const subj = getActiveSubject();
      const cat = state.activeCategory;
      const list = getQuestionsForCategory(subj, cat);
      const prog = subj.progress[cat];
      const filtered = getFilteredIndices(subj, cat);
      if (!filtered.length) return;
      const q = list[filtered[prog.currentIndex]];
      prog.flags[q.id] = !prog.flags[q.id];
      saveState();
      renderExamView(subj, cat);
    });

    document.getElementById("instantCheckBtn").addEventListener("click", () => {
      const subj = getActiveSubject();
      const cat = state.activeCategory;
      const list = getQuestionsForCategory(subj, cat);
      const prog = subj.progress[cat];
      const filtered = getFilteredIndices(subj, cat);
      if (!filtered.length) return;
      const q = list[filtered[prog.currentIndex]];
      prog.revealed[q.id] = true;
      saveState();
      renderExamView(subj, cat);
    });

    document.getElementById("prevBtn").addEventListener("click", () => {
      const subj = getActiveSubject();
      const prog = subj.progress[state.activeCategory];
      if (prog.currentIndex > 0) {
        prog.currentIndex--;
        saveState();
        renderExamView(subj, state.activeCategory);
      }
    });

    document.getElementById("nextBtn").addEventListener("click", () => {
      const subj = getActiveSubject();
      const cat = state.activeCategory;
      const prog = subj.progress[cat];
      const filtered = getFilteredIndices(subj, cat);
      if (prog.currentIndex < filtered.length - 1) {
        prog.currentIndex++;
        saveState();
        renderExamView(subj, cat);
      }
    });

    function handleSubmitExam() {
      const subj = getActiveSubject();
      const cat = state.activeCategory;
      const list = getQuestionsForCategory(subj, cat);
      if (list.length === 0) return;
      subj.progress[cat].submitted = true;
      saveState();
      renderExamView(subj, cat);
    }

    function handleResetAttempt() {
      const subj = getActiveSubject();
      const cat = state.activeCategory;
      if (!confirm("현재 항목의 풀이 기록과 채점 상태를 초기화할까요?")) return;
      subj.progress[cat] = {
        answers: {},
        flags: {},
        revealed: {},
        submitted: false,
        currentIndex: 0
      };
      state.wrongOnly = false;
      saveState();
      renderAll();
    }

    document.getElementById("submitExamBtn").addEventListener("click", handleSubmitExam);
    document.getElementById("submitExamSideBtn").addEventListener("click", handleSubmitExam);
    document.getElementById("resetAttemptBtn").addEventListener("click", handleResetAttempt);
    document.getElementById("resetAttemptSideBtn").addEventListener("click", handleResetAttempt);

    document.getElementById("retryWrongBtn").addEventListener("click", () => {
      state.wrongOnly = true;
      const subj = getActiveSubject();
      subj.progress[state.activeCategory].currentIndex = 0;
      saveState();
      renderAll();
    });

    document.getElementById("saveNotesBtn").addEventListener("click", () => {
      const subj = getActiveSubject();
      subj.notes = document.getElementById("studyNotesInput").value;
      saveState();
      alert("현재 과목의 수업자료가 저장되었습니다.");
    });

    document.getElementById("generatePredictedBtn").addEventListener("click", async () => {
      const subj = getActiveSubject();
      subj.notes = document.getElementById("studyNotesInput").value;
      const count = Math.max(1, Math.min(20, parseInt(document.getElementById("genCountInput").value, 10) || 5));
      const apiKey = document.getElementById("geminiApiKeyInput").value.trim();

      const btn = document.getElementById("generatePredictedBtn");
      const prevText = btn.textContent;
      btn.disabled = true;
      btn.textContent = "예상문제 생성 중...";

      try {
        const generated = await generateWithGeminiOrLocal(subj, count, apiKey);
        subj.predicted.push(...generated);
        state.activeCategory = "predicted";
        saveState();
        renderAll();
        alert(`예상문제 ${generated.length}문항이 추가되었습니다.`);
      } catch (err) {
        alert("예상문제 생성 중 오류가 발생했습니다: " + err.message);
      } finally {
        btn.disabled = false;
        btn.textContent = prevText;
      }
    });

    document.getElementById("addManualQuestionBtn").addEventListener("click", () => {
      const subj = getActiveSubject();
      const targetCat = document.getElementById("manualCategorySelect").value;
      const tag = document.getElementById("manualTagInput").value.trim();
      const stem = document.getElementById("manualStemInput").value.trim();
      const options = [0, 1, 2, 3, 4].map(i => document.getElementById("opt" + i).value.trim());
      const exp = document.getElementById("manualExpInput").value.trim();
      const checkedRadio = document.querySelector('input[name="manualCorrect"]:checked');
      const answer = checkedRadio ? parseInt(checkedRadio.value, 10) : 0;

      if (!stem || options.some(o => !o)) {
        alert("문제 지문과 1~5번 선지를 모두 입력해 주세요.");
        return;
      }

      const newQ = {
        id: `${targetCat}_${Date.now()}_${Math.random().toString(36).slice(2, 5)}`,
        tag: tag || (targetCat === "past" ? "기출" : "예상"),
        stem,
        options,
        answer,
        explanation: exp
      };

      getQuestionsForCategory(subj, targetCat).push(newQ);
      state.activeCategory = targetCat;

      document.getElementById("manualStemInput").value = "";
      [0, 1, 2, 3, 4].forEach(i => (document.getElementById("opt" + i).value = ""));
      document.getElementById("manualExpInput").value = "";

      saveState();
      renderAll();
      alert(`${targetCat === "past" ? "기출문제" : "예상문제"}가 등록되었습니다.`);
    });

    document.getElementById("fillSampleFormatBtn").addEventListener("click", () => {
      document.getElementById("bulkPasteInput").value =
`Q: 다음 중 급성 염증에서 가장 먼저 혈관 투과성을 증가시키는 매개체는?
1) 히스타민
2) 보체 C5a
3) 프로스타글란딘 E2
4) 류코트리엔 B4
5) 인터루킨-1
A: 1
E: 히스타민은 비만세포에서 즉시 방출되어 세정맥 내피세포 수축을 유도합니다.

Q: 정상 성인의 안정 시 심박출량을 결정하는 두 가지 주요 인자는?
1) 일회박출량과 심박수
2) 수축기 혈압과 이완기 혈압
3) 중심정맥압과 폐동맥쐐기압
4) 사구체여과율과 신혈류량
5) 폐활량과 일회호흡량
A: 1
E: 심박출량(CO) = 일회박출량(SV) × 심박수(HR)입니다.`;
    });

    document.getElementById("parseBulkBtn").addEventListener("click", () => {
      const raw = document.getElementById("bulkPasteInput").value.trim();
      const targetCat = document.getElementById("bulkCategorySelect").value;
      if (!raw) {
        alert("붙여넣을 문제 텍스트를 입력해 주세요.");
        return;
      }

      const blocks = raw.split(/\n\s*\n/);
      const added = [];

      blocks.forEach((block, idx) => {
        const lines = block.split("\n").map(l => l.trim()).filter(Boolean);
        let stem = "";
        const opts = [];
        let ans = 0;
        let exp = "";

        lines.forEach(line => {
          if (/^Q[:.]\s*/i.test(line)) {
            stem = line.replace(/^Q[:.]\s*/i, "").trim();
          } else if (/^[1-5][).]\s*/.test(line)) {
            opts.push(line.replace(/^[1-5][).]\s*/, "").trim());
          } else if (/^A[:.]\s*/i.test(line)) {
            const num = parseInt(line.replace(/^A[:.]\s*/i, "").trim(), 10);
            if (num >= 1 && num <= 5) ans = num - 1;
          } else if (/^E[:.]\s*/i.test(line)) {
            exp = line.replace(/^E[:.]\s*/i, "").trim();
          } else if (!stem) {
            stem = line;
          }
        });

        if (stem && opts.length === 5) {
          added.push({
            id: `${targetCat}_bulk_${Date.now()}_${idx}`,
            tag: targetCat === "past" ? "기출 일괄" : "예상 일괄",
            stem,
            options: opts,
            answer: ans,
            explanation: exp
          });
        }
      });

      if (added.length === 0) {
        alert("인식된 문항이 없습니다. Q:, 1)~5), A: 형식을 확인해 주세요.");
        return;
      }

      const subj = getActiveSubject();
      getQuestionsForCategory(subj, targetCat).push(...added);
      state.activeCategory = targetCat;
      document.getElementById("bulkPasteInput").value = "";
      saveState();
      renderAll();
      alert(`${added.length}문항이 일괄 등록되었습니다.`);
    });

    document.getElementById("clearCategoryQuestionsBtn").addEventListener("click", () => {
      const subj = getActiveSubject();
      const cat = state.activeCategory;
      const label = cat === "past" ? "기출문제" : "예상문제";
      if (!confirm(`'${subj.name}' 과목의 ${label}를 모두 삭제할까요?`)) return;
      if (cat === "past") subj.past = [];
      else subj.predicted = [];
      subj.progress[cat] = { answers: {}, flags: {}, revealed: {}, submitted: false, currentIndex: 0 };
      saveState();
      renderAll();
    });

    document.getElementById("exportJsonBtn").addEventListener("click", () => {
      const subj = getActiveSubject();
      const blob = new Blob([JSON.stringify(subj, null, 2)], { type: "application/json" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = `${subj.name}_기출예상_CBT.json`;
      a.click();
      URL.revokeObjectURL(url);
    });

    document.getElementById("importJsonBtn").addEventListener("click", () => {
      document.getElementById("importJsonFile").click();
    });

    document.getElementById("importJsonFile").addEventListener("change", e => {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = ev => {
        try {
          const imported = JSON.parse(ev.target.result);
          if (!imported || !Array.isArray(imported.past) || !Array.isArray(imported.predicted)) {
            alert("올바른 과목 JSON 백업 파일이 아닙니다.");
            return;
          }
          imported.id = "subj_" + Date.now();
          state.subjects.push(imported);
          state.activeSubjectId = imported.id;
          saveState();
          renderAll();
          alert(`'${imported.name}' 과목 데이터를 불러왔습니다.`);
        } catch (err) {
          alert("JSON 파일을 읽는 중 오류가 발생했습니다.");
        }
      };
      reader.readAsText(file);
      e.target.value = "";
    });

    renderAll();
  </script>
</body>
</html>
