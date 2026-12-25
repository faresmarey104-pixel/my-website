<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>متابع التمارين — Pro</title>
  <style>
    :root {
      --bg: #090d16;
      --card: #111827;
      --card-2: #1f2937;
      --text: #f9fafb;
      --muted: #9ca3af;
      --accent: #10b981;
      --accent-2: #38bdf8;
      --danger: #ef4444;
      --border: #283548;
    }
    * { box-sizing: border-box; font-family: system-ui, -apple-system, "Segoe UI", sans-serif; }
    body {
      margin: 0;
      min-height: 100vh;
      background: radial-gradient(circle at top right, #132238, var(--bg) 55%);
      color: var(--text);
      padding: 24px 14px;
    }
    .wrap {
      max-width: 680px;
      margin: 0 auto;
      display: grid;
      gap: 14px;
    }
    .card {
      background: rgba(17, 24, 39, 0.92);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 18px;
      box-shadow: 0 18px 40px rgba(0, 0, 0, 0.35);
    }
    .top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
    }
    h1 { margin: 0; font-size: 22px; }
    .sub { color: var(--muted); font-size: 13px; margin-top: 4px; }
    .badge {
      background: rgba(16, 185, 129, 0.14);
      color: #6ee7b7;
      border: 1px solid rgba(16, 185, 129, 0.35);
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 700;
    }
    .bar-bg {
      height: 10px;
      background: var(--card-2);
      border-radius: 999px;
      overflow: hidden;
      margin-top: 14px;
    }
    .bar-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, var(--accent), var(--accent-2));
      transition: width 0.25s ease;
    }
    .timer-box {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
    }
    .timer-time {
      font-size: 28px;
      font-weight: 800;
      font-variant-numeric: tabular-nums;
      color: #7dd3fc;
    }
    .btn-row { display: flex; gap: 8px; flex-wrap: wrap; }
    form {
      display: grid;
      grid-template-columns: 1.4fr 1fr 0.8fr auto;
      gap: 8px;
    }
    @media (max-width: 600px) {
      form { grid-template-columns: 1fr 1fr; }
      form button { grid-column: span 2; }
    }
    input, select {
      background: var(--bg);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 11px;
      padding: 10px 12px;
      font-size: 14px;
      outline: none;
    }
    input:focus, select:focus { border-color: var(--accent-2); }
    button {
      border: 0;
      border-radius: 11px;
      padding: 10px 14px;
      font-weight: 700;
      cursor: pointer;
      font-size: 13px;
    }
    .btn-primary { background: var(--accent); color: #052e16; }
    .btn-soft { background: var(--card-2); color: var(--text); border: 1px solid var(--border); }
    .btn-danger { background: rgba(239, 68, 68, 0.16); color: #fca5a5; border: 1px solid rgba(239, 68, 68, 0.35); }
    .filters {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
      margin-bottom: 12px;
    }
    .list { display: grid; gap: 9px; }
    .item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 13px;
      padding: 12px;
    }
    .item-main { display: flex; align-items: center; gap: 10px; }
    .item-title { font-weight: 700; font-size: 15px; }
    .item-meta { color: var(--muted); font-size: 12px; margin-top: 2px; }
    .done .item-title { text-decoration: line-through; color: var(--muted); }
    .empty { text-align: center; color: var(--muted); padding: 20px 8px; font-size: 14px; }
  </style>
</head>
<body>
  <div class="wrap">
    <section class="card">
      <div class="top">
        <div>
          <h1>متابع التمارين</h1>
          <div class="sub">حفظ تلقائي • مؤقّت راحة • تقسيم حسب اليوم</div>
        </div>
        <div class="badge" id="progressText">0% منجز</div>
      </div>
      <div class="bar-bg"><div class="bar-fill" id="progressBar"></div></div>
    </section>

    <section class="card timer-box">
      <div>
        <div class="sub" style="margin:0">مؤقّت الراحة بين المجموعات</div>
        <div class="timer-time" id="timerDisplay">01:30</div>
      </div>
      <div class="btn-row">
        <button class="btn-soft" onclick="setTimer(60)">60ث</button>
        <button class="btn-soft" onclick="setTimer(90)">90ث</button>
        <button class="btn-primary" id="toggleTimerBtn" onclick="toggleTimer()">ابدأ</button>
        <button class="btn-soft" onclick="resetTimer()">تصفير</button>
      </div>
    </section>

    <section class="card">
      <form id="addForm">
        <input id="title" type="text" placeholder="اسم التمرين (مثال: بنش برس)" required />
        <input id="sets" type="text" placeholder="المجموعات (مثال: 4×10)" />
        <select id="day">
          <option value="السبت">السبت</option>
          <option value="الأحد">الأحد</option>
          <option value="الاثنين">الاثنين</option>
          <option value="الثلاثاء">الثلاثاء</option>
          <option value="الأربعاء">الأربعاء</option>
          <option value="الخميس">الخميس</option>
          <option value="الجمعة">الجمعة</option>
        </select>
        <button class="btn-primary" type="submit">إضافة</button>
      </form>
    </section>

    <section class="card">
      <div class="filters">
        <div class="btn-row">
          <button class="btn-soft" data-filter="all" onclick="setFilter('all')">الكل</button>
          <button class="btn-soft" data-filter="active" onclick="setFilter('active')">المتبقي</button>
          <button class="btn-soft" data-filter="done" onclick="setFilter('done')">المنجز</button>
        </div>
        <div class="btn-row">
          <button class="btn-soft" onclick="exportData()">تصدير JSON</button>
          <button class="btn-danger" onclick="clearDone()">مسح المنجز</button>
        </div>
      </div>
      <div class="list" id="list"></div>
    </section>
  </div>

  <script>
    const STORAGE_KEY = "workout_pro_v1";
    let workouts = JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]");
    let filter = "all";

    const listEl = document.getElementById("list");
    const progressBar = document.getElementById("progressBar");
    const progressText = document.getElementById("progressText");
    const addForm = document.getElementById("addForm");

    const esc = (s) => String(s).replace(/[&<>"']/g, (c) => ({
      "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;"
    }[c]));

    function save() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(workouts));
      render();
    }

    function render() {
      const total = workouts.length;
      const done = workouts.filter((w) => w.done).length;
      const pct = total ? Math.round((done / total) * 100) : 0;
      progressBar.style.width = pct + "%";
      progressText.textContent = `${pct}% منجز (${done}/${total})`;

      const visible = workouts.filter((w) =>
        filter === "all" ? true : filter === "done" ? w.done : !w.done
      );

      if (!visible.length) {
        listEl.innerHTML = `<div class="empty">لا توجد تمارين في هذا القسم حالياً.</div>`;
        return;
      }

      listEl.innerHTML = visible.map((w) => `
        <div class="item ${w.done ? "done" : ""}">
          <div class="item-main">
            <input type="checkbox" ${w.done ? "checked" : ""} onchange="toggleWorkout('${w.id}')" />
            <div>
              <div class="item-title">${esc(w.title)}</div>
              <div class="item-meta">${esc(w.day)}${w.sets ? " • " + esc(w.sets) : ""}</div>
            </div>
          </div>
          <button class="btn-danger" onclick="deleteWorkout('${w.id}')">حذف</button>
        </div>
      `).join("");
    }

    addForm.addEventListener("submit", (e) => {
      e.preventDefault();
      const title = document.getElementById("title").value.trim();
      const sets = document.getElementById("sets").value.trim();
      const day = document.getElementById("day").value;
      if (!title) return;
      workouts.unshift({ id: crypto.randomUUID ? crypto.randomUUID() : String(Date.now() + Math.random()), title, sets, day, done: false });
      addForm.reset();
      document.getElementById("day").value = day;
      save();
    });

    window.toggleWorkout = (id) => {
      workouts = workouts.map((w) => w.id === id ? { ...w, done: !w.done } : w);
      save();
    };

    window.deleteWorkout = (id) => {
      workouts = workouts.filter((w) => w.id !== id);
      save();
    };

    window.clearDone = () => {
      workouts = workouts.filter((w) => !w.done);
      save();
    };

    window.setFilter = (f) => {
      filter = f;
      render();
    };

    window.exportData = () => {
      const blob = new Blob([JSON.stringify(workouts, null, 2)], { type: "application/json" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "workouts-backup.json";
      a.click();
      URL.revokeObjectURL(url);
    };

    // مؤقت الراحة
    let timerSeconds = 90;
    let baseSeconds = 90;
    let intervalId = null;
    const timerDisplay = document.getElementById("timerDisplay");
    const toggleTimerBtn = document.getElementById("toggleTimerBtn");

    function updateTimerDisplay() {
      const m = String(Math.floor(timerSeconds / 60)).padStart(2, "0");
      const s = String(timerSeconds % 60).padStart(2, "0");
      timerDisplay.textContent = `${m}:${s}`;
    }

    window.setTimer = (sec) => {
      clearInterval(intervalId);
      intervalId = null;
      baseSeconds = timerSeconds = sec;
      toggleTimerBtn.textContent = "ابدأ";
      updateTimerDisplay();
    };

    window.toggleTimer = () => {
      if (intervalId) {
        clearInterval(intervalId);
        intervalId = null;
        toggleTimerBtn.textContent = "استئناف";
        return;
      }
      toggleTimerBtn.textContent = "إيقاف";
      intervalId = setInterval(() => {
        if (timerSeconds > 0) {
          timerSeconds--;
          updateTimerDisplay();
        } else {
          clearInterval(intervalId);
          intervalId = null;
          toggleTimerBtn.textContent = "ابدأ";
          alert("خلص وقت الراحة!");
        }
      }, 1000);
    };

    window.resetTimer = () => setTimer(baseSeconds);

    updateTimerDisplay();
    render();
  </script>
</body>
</html>
# my-website
