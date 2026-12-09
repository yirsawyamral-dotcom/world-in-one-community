# world-in-one-community
123YAMAST$@
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>All Public & Community Services</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: system-ui, -apple-system, sans-serif;
    }

    body {
      background-color: #f8fafc;
      color: #1e293b;
      line-height: 1.6;
    }

    .services-container {
      max-width: 1200px;
      margin: 0 auto;
      padding: 4rem 1.5rem;
    }

    .section-header {
      text-align: center;
      margin-bottom: 2.5rem;
    }

    .section-header h1 {
      font-size: 2.25rem;
      color: #0f172a;
      margin-bottom: 0.5rem;
    }

    .section-header p {
      color: #64748b;
      max-width: 650px;
      margin: 0 auto;
    }

    /* Filter Buttons */
    .filter-bar {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 0.5rem;
      margin-bottom: 2.5rem;
    }

    .filter-btn {
      background: #ffffff;
      border: 1px solid #cbd5e1;
      color: #334155;
      padding: 0.5rem 1rem;
      border-radius: 999px;
      font-size: 0.9rem;
      font-weight: 500;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .filter-btn:hover,
    .filter-btn.active {
      background: #2563eb;
      border-color: #2563eb;
      color: #ffffff;
    }

    /* Services Grid */
    .services-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 1.5rem;
    }

    .service-card {
      background: #ffffff;
      border: 1px solid #e2e8f0;
      border-radius: 12px;
      padding: 1.75rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .service-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 10px 20px rgba(0, 0, 0, 0.06);
    }

    .service-card.hidden {
      display: none;
    }

    .card-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 1rem;
    }

    .service-icon {
      font-size: 2rem;
    }

    .category-badge {
      font-size: 0.75rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      background: #eff6ff;
      color: #1d4ed8;
      padding: 0.25rem 0.65rem;
      border-radius: 6px;
    }

    .service-card h2 {
      font-size: 1.25rem;
      color: #0f172a;
      margin-bottom: 0.5rem;
    }

    .service-card p {
      color: #475569;
      font-size: 0.95rem;
      margin-bottom: 1.25rem;
    }

    .service-list {
      list-style: none;
      margin-bottom: 1.5rem;
      font-size: 0.88rem;
      color: #334155;
    }

    .service-list li {
      padding: 0.25rem 0;
      border-bottom: 1px dashed #e2e8f0;
    }

    .service-list li:last-child {
      border-bottom: none;
    }

    .service-link {
      text-decoration: none;
      color: #2563eb;
      font-weight: 600;
      font-size: 0.9rem;
      align-self: flex-start;
    }

    .service-link:hover {
      text-decoration: underline;
    }
  </style>
</head>
<body>

  <section class="services-container" aria-labelledby="services-heading">
    <header class="section-header">
      <h1 id="services-heading">All Services Directory</h1>
      <p>Browse essential services across health, education, finance, infrastructure, and community support.</p>
    </header>

    <!-- Category Filter Buttons -->
    <nav class="filter-bar" aria-label="Service categories">
      <button class="filter-btn active" data-filter="all">All Sectors</button>
      <button class="filter-btn" data-filter="health">Health</button>
      <button class="filter-btn" data-filter="education">Education</button>
      <button class="filter-btn" data-filter="finance">Finance & Business</button>
      <button class="filter-btn" data-filter="infrastructure">Transport & Utilities</button>
      <button class="filter-btn" data-filter="social">Legal & Social</button>
    </nav>

    <div class="services-grid">
      <!-- 1. Health -->
      <article class="service-card" data-category="health">
        <div>
          <div class="card-top">
            <span class="service-icon" aria-hidden="true">🏥</span>
            <span class="category-badge">Health</span>
          </div>
          <h2>Healthcare & Medical</h2>
          <p>Primary care, specialized clinics, diagnostics, and emergency medical support.</p>
          <ul class="service-list">
            <li>• General & Specialist Consultations</li>
            <li>• Maternal & Child Health</li>
            <li>• Pharmacy & Laboratory Tests</li>
          </ul>
        </div>
        <a href="#health" class="service-link">Explore Health Services &rarr;</a>
      </article>

      <!-- 2. Education -->
      <article class="service-card" data-category="education">
        <div>
          <div class="card-top">
            <span class="service-icon" aria-hidden="true">🎓</span>
            <span class="category-badge">Education</span>
          </div>
          <h2>Education & Training</h2>
          <p>Academic institutions, vocational skill centers, and digital learning programs.</p>
          <ul class="service-list">
            <li>• Primary, Secondary & Higher Education</li>
            <li>• Technical & Vocational Training</li>
            <li>• Scholarships & Online Courses</li>
          </ul>
        </div>
        <a href="#education" class="service-link">Explore Education Services &rarr;</a>
      </article>

      <!-- 3. Finance -->
      <article class="service-card" data-category="finance">
        <div>
          <div class="card-top">
            <span class="service-icon" aria-hidden="true">🏦</span>
            <span class="category-badge">Finance</span>
          </div>
          <h2>Banking & Financial Services</h2>
          <p>Personal banking, microfinance, insurance, and business registration support.</p>
          <ul class="service-list">
            <li>• Savings, Loans & Mobile Banking</li>
            <li>• Tax & Business Licensing</li>
            <li>• Health & Property Insurance</li>
          </ul>
        </div>
        <a href="#finance" class="service-link">Explore Financial Services &rarr;</a>
      </article>

      <!-- 4. Transportation -->
      <article class="service-card" data-category="infrastructure">
        <div>
          <div class="card-top">
            <span class="service-icon" aria-hidden="true">🚌</span>
            <span class="category-badge">Transport</span>
          </div>
          <h2>Transportation & Logistics</h2>
          <p>Public transit schedules, driver licensing, vehicle registration, and freight.</p>
          <ul class="service-list">
            <li>• Public Bus & Rail Transit</li>
            <li>• Driver's License & Vehicle Inspection</li>
            <li>• Delivery & Cargo Logistics</li>
          </ul>
        </div>
        <a href="#transport" class="service-link">Explore Transport Services &rarr;</a>
      </article>

      <!-- 5. Utilities & Telecom -->
      <article class="service-card" data-category="infrastructure">
        <div>
          <div class="card-top">
            <span class="service-icon" aria-hidden="true">⚡</span>
            <span class="category-badge">Utilities</span>
          </div>
          <h2>Utilities & Telecommunications</h2>
          <p>Essential household infrastructure, billing, and internet connectivity.</p>
          <ul class="service-list">
            <li>• Electricity & Water Supply</li>
            <li>• Mobile Network & Fiber Internet</li>
            <li>• Waste Management & Sanitation</li>
          </ul>
        </div>
        <a href="#utilities" class="service-link">Explore Utility Services &rarr;</a>
      </article>

      <!-- 6. Legal & Civil -->
      <article class="service-card" data-category="social">
        <div>
          <div class="card-top">
            <span class="service-icon" aria-hidden="true">⚖️</span>
            <span class="category-badge">Legal</span>
          </div>
          <h2>Legal & Civil Documentation</h2>
          <p>Identity records, notary services, legal aid, and property registration.</p>
          <ul class="service-list">
            <li>• National ID, Birth & Marriage Certificates</li>
            <li>• Passport & Immigration Services</li>
            <li>• Land Title & Contract Verification</li>
          </ul>
        </div>
        <a href="#legal" class="service-link">Explore Legal Services &rarr;</a>
      </article>

      <!-- 7. Agriculture & Food -->
      <article class="service-card" data-category="finance">
        <div>
          <div class="card-top">
            <span class="service-icon" aria-hidden="true">🌾</span>
            <span class="category-badge">Agriculture</span>
          </div>
          <h2>Agriculture & Food Supply</h2>
          <p>Farming support, veterinary care, market pricing, and food safety standards.</p>
          <ul class="service-list">
            <li>• Seeds, Fertilizer & Extension Support</li>
            <li>• Livestock & Veterinary Clinics</li>
            <li>• Cooperative & Market Access</li>
          </ul>
        </div>
        <a href="#agriculture" class="service-link">Explore Agriculture Services &rarr;</a>
      </article>

      <!-- 8. Housing & Construction -->
      <article class="service-card" data-category="infrastructure">
        <div>
          <div class="card-top">
            <span class="service-icon" aria-hidden="true">🏠</span>
            <span class="category-badge">Housing</span>
          </div>
          <h2>Housing & Real Estate</h2>
          <p>Residential rentals, building permits, urban planning, and home maintenance.</p>
          <ul class="service-list">
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>All Subjects & Grades Educational Game</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: system-ui, -apple-system, sans-serif;
    }

    body {
      background: #f1f5f9;
      color: #0f172a;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      padding: 1rem;
    }

    .game-container {
      background: #ffffff;
      width: 100%;
      max-width: 650px;
      border-radius: 16px;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.08);
      padding: 2rem;
    }

    header {
      text-align: center;
      margin-bottom: 1.5rem;
    }

    header h1 {
      font-size: 1.75rem;
      color: #1e3a8a;
      margin-bottom: 0.25rem;
    }

    header p {
      color: #64748b;
      font-size: 0.95rem;
    }

    .controls {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 1rem;
      margin-bottom: 1.5rem;
    }

    .control-group label {
      display: block;
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 0.35rem;
      color: #334155;
    }

    select, button.start-btn {
      width: 100%;
      padding: 0.65rem;
      border-radius: 8px;
      border: 1px solid #cbd5e1;
      font-size: 0.95rem;
      background: #fff;
    }

    button.start-btn {
      grid-column: span 2;
      background: #2563eb;
      color: #ffffff;
      border: none;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.2s;
    }

    button.start-btn:hover {
      background: #1d4ed8;
    }

    .stats-bar {
      display: flex;
      justify-content: space-between;
      background: #eff6ff;
      padding: 0.75rem 1rem;
      border-radius: 8px;
      margin-bottom: 1.5rem;
      font-weight: 600;
      color: #1e40af;
      font-size: 0.9rem;
    }

    .question-box {
      margin-bottom: 1.25rem;
    }

    .badge {
      display: inline-block;
      background: #dbeafe;
      color: #1d4ed8;
      font-size: 0.75rem;
      font-weight: 700;
      padding: 0.2rem 0.6rem;
      border-radius: 999px;
      margin-bottom: 0.5rem;
      text-transform: uppercase;
    }

    .question-text {
      font-size: 1.2rem;
      font-weight: 600;
      line-height: 1.4;
    }

    .options-grid {
      display: grid;
      gap: 0.75rem;
      margin-bottom: 1.25rem;
    }

    .option-btn {
      text-align: left;
      padding: 0.9rem 1rem;
      border: 2px solid #e2e8f0;
      border-radius: 10px;
      background: #ffffff;
      font-size: 1rem;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .option-btn:hover:not(:disabled) {
      border-color: #2563eb;
      background: #f8fafc;
    }

    .option-btn.correct {
      background: #dcfce7;
      border-color: #16a34a;
      color: #14532d;
      font-weight: 600;
    }

    .option-btn.wrong {
      background: #fee2e2;
      border-color: #dc2626;
      color: #7f1d1d;
    }

    .feedback {
      text-align: center;
      font-weight: 600;
      min-height: 1.5rem;
      margin-bottom: 1rem;
    }

    .next-btn {
      width: 100%;
      padding: 0.8rem;
      background: #0f172a;
      color: #ffffff;
      border: none;
      border-radius: 8px;
      font-size: 1rem;
      font-weight: 600;
      cursor: pointer;
      display: none;
    }

    .hidden {
      display: none;
    }
  </style>
</head>
<body>

  <div class="game-container">
    <header>
      <h1>🎓 SmartLearn Quiz Hub</h1>
      <p>Select your grade level and subject to start playing</p>
    </header>

    <!-- Grade & Subject Selectors -->
    <div class="controls">
      <div class="control-group">
        <label for="grade-select">Grade Level</label>
        <select id="grade-select">
          <option value="all">All Grades</option>
          <option value="elementary">Elementary (Grades 1–5)</option>
          <option value="middle">Middle School (Grades 6–8)</option>
          <option value="high">High School (Grades 9–12)</option>
        </select>
      </div>

      <div class="control-group">
        <label for="subject-select">Subject</label>
        <select id="subject-select">
          <option value="all">All Subjects</option>
          <option value="Math">Mathematics</option>
          <option value="Science">Science</option>
          <option value="English">English</option>
          <option value="Geography">Geography</option>
          <option value="History">History</option>
        </select>
      </div>

      <button class="start-btn" onclick="startGame()">Start / Reset Game</button>
    </div>

    <!-- Active Game Area -->
    <div id="quiz-area" class="hidden">
      <div class="stats-bar">
        <span id="progress-text">Question 1 of 5</span>
        <span id="score-text">Score: 0</span>
      </div>

      <div class="question-box">
        <span id="question-badge" class="badge">Subject • Grade</span>
        <div id="question-text" class="question-text">Question goes here...</div>
      </div>

      <div id="options-grid" class="options-grid"></div>
      <div id="feedback" class="feedback"></div>
      <button id="next-btn" class="next-btn" onclick="nextQuestion()">Next Question &rarr;</button>
    </div>
  </div>

  <script>
    const questionBank = [
      // Elementary
      { grade: "elementary", subject: "Math", q: "What is 8 × 7?", options: ["54", "56", "64", "48"], answer: 1 },
      { grade: "elementary", subject: "Science", q: "Which part of a plant absorbs water from the soil?", options: ["Leaves", "Stem", "Roots", "Flower"], answer: 2 },
      { grade: "elementary", subject: "English", q: "Which word is an adjective in: 'The blue bird sang loudly'?", options: ["Bird", "Blue", "Sang", "Loudly"], answer: 1 },
      { grade: "elementary", subject: "Geography", q: "How many continents are there on Earth?", options: ["5", "6", "7", "8"], answer: 2 },
      { grade: "elementary", subject: "History", q: "Who built the ancient pyramids of Giza?", options: ["Romans", "Egyptians", "Greeks", "Mayans"], answer: 1 },

      // Middle School
      { grade: "middle", subject: "Math", q: "Solve for x: 3x + 5 = 20", options: ["3", "5", "15", "7"], answer: 1 },
      { grade: "middle", subject: "Science", q: "What is the powerhouse of the cell?", options: ["Nucleus", "Ribosome", "Mitochondria", "Cell Wall"], answer: 2 },
      { grade: "middle", subject: "English", q: "What is a comparison using 'like' or 'as' called?", options: ["Metaphor", "Simile", "Alliteration", "Hyperbole"], answer: 1 },
      { grade: "middle", subject: "Geography", q: "Which is the longest river in Africa?", options: ["Congo River", "Niger River", "Nile River", "Zambezi River"], answer: 2 },
      { grade: "middle", subject: "History", q: "In which year did World War II end?", options: ["1939", "1942", "1945", "1950"], answer: 2 },

      // High School
      { grade: "high", subject: "Math", q: "What is the derivative of f(x) = x²?", options: ["x", "2x", "x²", "2"], answer: 1 },
      { grade: "high", subject: "Science", q: "Which subatomic particle determines an element's atomic number?", options: ["Neutron", "Electron", "Proton", "Photon"], answer: 2 },
      { grade: "high", subject: "English", q: "Who wrote the play 'Macbeth'?", options: ["Charles Dickens", "William Shakespeare", "Jane Austen", "George Orwell"], answer: 1 },
      { grade: "high", subject: "Geography", q: "Which tectonic plate boundary creates mid-ocean ridges?", options: ["Convergent", "Divergent", "Transform", "Subduction"], answer: 1 },
      { grade: "high", subject: "History", q: "Which empire was ruled by Mansa Musa in the 14th century?", options: ["Songhai Empire", "Mali Empire", "Aksumite Empire", "Zulu Kingdom"], answer: 1 }
    ];

    let currentQuestions = [];
    let currentIndex = 0;
    let score = 0;

    function startGame() {
      const selectedGrade = document.getElementById("grade-select").value;
      const selectedSubject = document.getElementById("subject-select").value;

      currentQuestions = questionBank.filter(item => {
        const gradeMatch = selectedGrade === "all" || item.grade === selectedGrade;
        const subjectMatch = selectedSubject === "all" || item.subject === selectedSubject;
        return gradeMatch && subjectMatch;
      });

      // Shuffle questions
      currentQuestions.sort(() => Math.random() - 0.5);

      currentIndex = 0;
      score = 0;
      document.getElementById("quiz-area").classList.remove("hidden");
      loadQuestion();
    }

    function loadQuestion() {
      const feedback = document.getElementById("feedback");
      const nextBtn = document.getElementById("next-btn");
      const optionsGrid = document.getElementById("options-grid");

      feedback.textContent = "";
      nextBtn.style.display = "none";
      optionsGrid.innerHTML = "";

      if (currentQuestions.length === 0) {
        document.getElementById("question-text").textContent = "No questions found for this filter.";
        return;
      }

      const qObj = currentQuestions[currentIndex];
      document.getElementById("progress-text").textContent = `Question ${currentIndex + 1} of ${currentQuestions.length}`;
      document.getElementById("score-text").textContent = `Score: ${score}`;
      document.getElementById("question-badge").textContent = `${qObj.subject} • ${qObj.grade} school`;
      document.getElementById("question-text").textContent = qObj.q;

      qObj.options.forEach((opt, idx) => {
        const btn = document.createElement("button");
        btn.className = "option-btn";
        btn.textContent = opt;
        btn.onclick = () => checkAnswer(idx, btn);
        optionsGrid.appendChild(btn);
      });
    }

    function checkAnswer(selectedIndex, clickedBtn) {
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>SmartLearn Quiz Hub</title>
  <style>
    :root {
      --bg-gradient: linear-gradient(135deg, #4f46e5 0%, #7c3aed 50%, #ec4899 100%);
      --card-bg: #ffffff;
      --surface-soft: #f8fafc;
      --primary: #4f46e5;
      --primary-hover: #4338ca;
      --accent: #f59e0b;
      --accent-hover: #d97706;
      --text-main: #1e1b4b;
      --text-muted: #64748b;
      --border-light: #e2e8f0;
      --success-bg: #dcfce7;
      --success-border: #10b981;
      --success-text: #065f46;
      --error-bg: #fee2e2;
      --error-border: #ef4444;
      --error-text: #991b1b;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    }

    body {
      background: var(--bg-gradient);
      color: var(--text-main);
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      padding: 1.25rem;
    }

    .game-container {
      background: var(--card-bg);
      width: 100%;
      max-width: 660px;
      border-radius: 24px;
      box-shadow: 0 20px 45px rgba(15, 23, 42, 0.25);
      padding: 2.25rem;
      border: 4px solid rgba(255, 255, 255, 0.4);
    }

    header {
      text-align: center;
      margin-bottom: 1.75rem;
    }

    header h1 {
      font-size: 2rem;
      font-weight: 800;
      background: linear-gradient(90deg, #4f46e5, #db2777);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      margin-bottom: 0.35rem;
    }

    header p {
      color: var(--text-muted);
      font-size: 0.95rem;
    }

    .controls {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 1rem;
      background: var(--surface-soft);
      padding: 1.25rem;
      border-radius: 16px;
      border: 1px solid var(--border-light);
      margin-bottom: 1.5rem;
    }

    .control-group label {
      display: block;
      font-size: 0.8rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      margin-bottom: 0.4rem;
      color: var(--primary);
    }

    select {
      width: 100%;
      padding: 0.7rem 0.85rem;
      border-radius: 10px;
      border: 2px solid var(--border-light);
      font-size: 0.95rem;
      font-weight: 600;
      color: var(--text-main);
      background: #ffffff;
      cursor: pointer;
      transition: border-color 0.2s;
    }

    select:focus {
      outline: none;
      border-color: var(--primary);
    }

    button.start-btn {
      grid-column: span 2;
      padding: 0.85rem;
      border-radius: 12px;
      border: none;
      background: linear-gradient(90deg, #4f46e5, #6366f1);
      color: #ffffff;
      font-size: 1rem;
      font-weight: 700;
      letter-spacing: 0.02em;
      cursor: pointer;
      box-shadow: 0 6px 15px rgba(79, 70, 229, 0.3);
      transition: transform 0.15s ease, box-shadow 0.15s ease;
    }

    button.start-btn:hover {
      transform: translateY(-2px);
      box-shadow: 0 8px 20px rgba(79, 70, 229, 0.4);
    }

    .stats-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: #eef2ff;
      border: 1px solid #c7d2fe;
      padding: 0.75rem 1.25rem;
      border-radius: 12px;
      margin-bottom: 1.5rem;
      font-weight: 700;
      color: #3730a3;
      font-size: 0.9rem;
    }

    .score-pill {
      background: var(--accent);
      color: #ffffff;
      padding: 0.25rem 0.75rem;
      border-radius: 999px;
      font-weight: 800;
    }

    .question-box {
      margin-bottom: 1.5rem;
    }

    .badge {
      display: inline-block;
      font-size: 0.75rem;
      font-weight: 800;
      padding: 0.3rem 0.8rem;
      border-radius: 999px;
      margin-bottom: 0.65rem;
      text-transform: uppercase;
      letter-spacing: 0.05em;
    }

    /* Subject Color Coding */
    .badge-Math { background: #dbeafe; color: #1d4ed8; }
    .badge-Science { background: #d1fae5; color: #047857; }
    .badge-English { background: #fce7f3; color: #be185d; }
    .badge-Geography { background: #fef3c7; color: #b45309; }
    .badge-History { background: #ede9fe; color: #6d28d9; }
    .badge-Default { background: #e2e8f0; color: #334155; }

    .question-text {
      font-size: 1.25rem;
      font-weight: 700;
      line-height: 1.45;
      color: var(--text-main);
    }

    .options-grid {
      display: grid;
      gap: 0.85rem;
      margin-bottom: 1.25rem;
    }

    .option-btn {
      display: flex;
      align-items: center;
      gap: 0.75rem;
      text-align: left;
      padding: 0.95rem 1.15rem;
      border: 2px solid var(--border-light);
      border-radius: 14px;
      background: #ffffff;
      font-size: 1rem;
      font-weight: 600;
      color: var(--text-main);
      cursor: pointer;
      transition: all 0.18s ease;
    }

    .option-letter {
      display: inline-flex;
      justify-content: center;
      align-items: center;
      width: 28px;
      height: 28px;
      border-radius: 8px;
      background: #f1f5f9;
      color: var(--primary);
      font-weight: 800;
      font-size: 0.85rem;
      flex-shrink: 0;
    }

    .option-btn:hover:not(:disabled) {
      border-color: var(--primary);
      background: #eef2ff;
      transform: translateX(4px);
    }

    .option-btn:hover:not(:disabled) .option-letter {
      background: var(--primary);
      color: #ffffff;
    }

    .option-btn.correct {
      background: var(--success-bg);
      border-color: var(--success-border);
      color: var(--success-text);
    }

    .option-btn.correct .option-letter {
      background: var(--success-border);
      color: #ffffff;
    }

    .option-btn.wrong {
      background: var(--error-bg);
      border-color: var(--error-border);
      color: var(--error-text);
    }

    .option-btn.wrong .option-letter {
      background: var(--error-border);
      color: #ffffff;
    }

    .feedback {
      text-align: center;
      font-weight: 700;
      font-size: 1rem;
      min-height: 1.5rem;
      margin-bottom: 1rem;
    }

    .next-btn {
      width: 100%;
      padding: 0.9rem;
      background: linear-gradient(90deg, #f59e0b, #f97316);
      color: #ffffff;
      border: none;
      border-radius: 12px;
      font-size: 1rem;
      font-weight: 800;
      cursor: pointer;
      box-shadow: 0 6px 15px rgba(245, 158, 11, 0.3);
      display: none;
      transition: transform 0.15s ease;
    }

    .next-btn:hover {
      transform: translateY(-2px);
    }

    .hidden {
      display: none;
    }
  </style>
</head>
<body>

  <div class="game-container">
    <header>
      <h1>🎓 SmartLearn Quiz Hub</h1>
      <p>Pick your grade & subject to test your brainpower!</p>
    </header>

    <div class="controls">
      <div class="control-group">
        <label for="grade-select">Grade Level</label>
        <select id="grade-select">
          <option value="all">All Grades</option>
          <option value="elementary">Elementary (Grades 1–5)</option>
          <option value="middle">Middle School (Grades 6–8)</option>
          <option value="high">High School (Grades 9–12)</option>
        </select>
      </div>

      <div class="control-group">
        <label for="subject-select">Subject</label>
        <select id="subject-select">
          <option value="all">All Subjects</option>
          <option value="Math">Mathematics</option>
          <option value="Science">Science</option>
          <option value="English">English</option>
          <option value="Geography">Geography</option>
          <option value="History">History</option>
        </select>
      </div>

      <button class="start-btn" onclick="startGame()">🚀 Start / Reset Game</button>
    </div>

    <div id="quiz-area" class="hidden">
      <div class="stats-bar">
        <span id="progress-text">Question 1 of 5</span>
        <span id="score-text" class="score-pill">Score: 0</span>
      </div>

      <div class="question-box">
        <span id="question-badge" class="badge badge-Default">Subject • Grade</span>
        <div id="question-text" class="question-text">Question goes here...</div>
      </div>

      <div id="options-grid" class="options-grid"></div>
      <div id="feedback" class="feedback"></div>
      <button id="next-btn" class="next-btn" onclick="nextQuestion()">Next Question &rarr;</button>
    </div>
  </div>

  <script>
    const questionBank = [
      // Elementary
      { grade: "elementary", subject: "Math", q: "What is 8 × 7?", options: ["54", "56", "64", "48"], answer: 1 },
      { grade: "elementary", subject: "Science", q: "Which part of a plant absorbs water from the soil?", options: ["Leaves", "Stem", "Roots", "Flower"], answer: 2 },
      { grade: "elementary", subject: "English", q: "Which word is an adjective in: 'The blue bird sang loudly'?", options: ["Bird", "Blue", "Sang", "Loudly"], answer: 1 },
      { grade: "elementary", subject: "Geography", q: "How many continents are there on Earth?", options: ["5", "6", "7", "8"], answer: 2 },
      { grade: "elementary", subject: "History", q: "Who built the ancient pyramids of Giza?", options: ["Romans", "Egyptians", "Greeks", "Mayans"], answer: 1 },

      // Middle School
      { grade: "middle", subject: "Math", q: "Solve for x: 3x + 5 = 20", options: ["3", "5", "15", "7"], answer: 1 },
      { grade: "middle", subject: "Science", q: "What is the powerhouse of the cell?", options: ["Nucleus", "Ribosome", "Mitochondria", "Cell Wall"], answer: 2 },
      { grade: "middle", subject: "English", q: "What is a comparison using 'like' or 'as' called?", options: ["Metaphor", "Simile", "Alliteration", "Hyperbole"], answer: 1 },
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Community Portal | Services & Educational Games</title>
  <style>
    :root {
      --bg-page: #f4f7fb;
      --nav-bg: linear-gradient(135deg, #312e81 0%, #4f46e5 60%, #7c3aed 100%);
      --card-bg: #ffffff;
      --primary: #4f46e5;
      --primary-hover: #4338ca;
      --accent: #f59e0b;
      --accent-hover: #d97706;
      --text-main: #1e1b4b;
      --text-muted: #64748b;
      --border-light: #e2e8f0;
      --success-bg: #dcfce7;
      --success-border: #10b981;
      --success-text: #065f46;
      --error-bg: #fee2e2;
      --error-border: #ef4444;
      --error-text: #991b1b;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    }

    body {
      background-color: var(--bg-page);
      color: var(--text-main);
      line-height: 1.6;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    /* Top Header & Navigation */
    .portal-header {
      background: var(--nav-bg);
      color: #ffffff;
      padding: 1.25rem 1.5rem;
      box-shadow: 0 4px 20px rgba(49, 46, 129, 0.25);
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .header-inner {
      max-width: 1200px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 0.75rem;
    }

    .brand-logo {
      background: var(--accent);
      color: #1e1b4b;
      width: 42px;
      height: 42px;
      border-radius: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.4rem;
      font-weight: 800;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.15);
    }

    .brand-text h1 {
      font-size: 1.4rem;
      font-weight: 800;
      letter-spacing: -0.02em;
    }

    .brand-text span {
      font-size: 0.8rem;
      color: #c7d2fe;
      display: block;
    }

    .main-nav {
      display: flex;
      gap: 0.6rem;
      background: rgba(255, 255, 255, 0.12);
      padding: 0.35rem;
      border-radius: 12px;
    }

    .nav-tab {
      background: transparent;
      border: none;
      color: #e0e7ff;
      padding: 0.55rem 1.15rem;
      border-radius: 9px;
      font-size: 0.95rem;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .nav-tab:hover {
      color: #ffffff;
      background: rgba(255, 255, 255, 0.1);
    }

    .nav-tab.active {
      background: #ffffff;
      color: var(--primary);
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
    }

    /* Main Content Container */
    main {
      flex: 1;
      max-width: 1200px;
      width: 100%;
      margin: 0 auto;
      padding: 2.5rem 1.5rem 4rem;
    }

    .view-section {
      display: none;
    }

    .view-section.active {
      display: block;
      animation: fadeIn 0.25s ease;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .section-hero {
      text-align: center;
      margin-bottom: 2.25rem;
    }

    .section-hero h2 {
      font-size: 2rem;
      font-weight: 800;
      color: var(--text-main);
      margin-bottom: 0.4rem;
    }

    .section-hero p {
      color: var(--text-muted);
      max-width: 620px;
      margin: 0 auto;
    }

    /* ==================== SERVICES DIRECTORY STYLES ==================== */
    .filter-bar {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 0.55rem;
      margin-bottom: 2.25rem;
    }

    .filter-btn {
      background: #ffffff;
      border: 1.5px solid var(--border-light);
      color: var(--text-main);
      padding: 0.5rem 1.1rem;
      border-radius: 999px;
      font-size: 0.88rem;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .filter-btn:hover,
    .filter-btn.active {
      background: var(--primary);
      border-color: var(--primary);
      color: #ffffff;
      box-shadow: 0 4px 12px rgba(79, 70, 229, 0.25);
    }

    .services-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(310px, 1fr));
      gap: 1.5rem;
    }

    .service-card {
      background: var(--card-bg);
      border: 1px solid var(--border-light);
      border-radius: 16px;
      padding: 1.75rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      box-shadow: 0 4px 14px rgba(15, 23, 42, 0.04);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .service-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 12px 24px rgba(79, 70, 229, 0.1);
    }

    .service-card.hidden {
      display: none;
    }

    .card-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 1rem;
    }

    .service-icon {
      font-size: 2.1rem;
    }

    .category-badge {
      font-size: 0.72rem;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      padding: 0.28rem 0.7rem;
      border-radius: 999px;
    }

    .badge-health { background: #d1fae5; color: #047857; }
    .badge-education { background: #dbeafe; color: #1d4ed8; }
    .badge-finance { background: #fef3c7; color: #b45309; }
    .badge-infra { background: #ede9fe; color: #6d28d9; }
    .badge-social { background: #fce7f3; color: #be185d; }

    .service-card h3 {
      font-size: 1.25rem;
      font-weight: 700;
      margin-bottom: 0.45rem;
      color: var(--text-main);
    }

    .service-card p {
      color: var(--text-muted);
      font-size: 0.92rem;
      margin-bottom: 1.15rem;
    }

    .service-list {
      list-style: none;
      margin-bottom: 1.4rem;
      font-size: 0.88rem;
      color: #334155;
    }

    .service-list li {
      padding: 0.32rem 0;
      border-bottom: 1px dashed var(--border-light);
    }

    .service-list li:last-child {
      border-bottom: none;
    }

    .card-action {
      display: inline-block;
      text-decoration: none;
      background: #eef2ff;
      color: var(--primary);
      font-weight: 700;
      font-size: 0.88rem;
      padding: 0.55rem 1rem;
      border-radius: 10px;
      border: none;
      cursor: pointer;
      text-align: center;
      transition: background 0.2s, color 0.2s;
    }

    .card-action:hover {
      background: var(--primary);
      color: #ffffff;
    }

    /* ==================== EDUCATIONAL GAME STYLES ==================== */
    .game-wrapper {
      max-width: 680px;
      margin: 0 auto;
      background: var(--card-bg);
      border-radius: 22px;
      padding: 2rem;
      box-shadow: 0 15px 35px rgba(49, 46, 129, 0.1);
      border: 1px solid var(--border-light);
    }

    .controls {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 1rem;
      background: #f8fafc;
      padding: 1.25rem;
      border-radius: 16px;
      border: 1px solid var(--border-light);
      margin-bottom: 1.5rem;
    }

    .control-group label {
      display: block;
      font-size: 0.78rem;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      margin-bottom: 0.35rem;
      color: var(--primary);
    }

    select {
      width: 100%;
      padding: 0.68rem 0.85rem;
      border-radius: 10px;
      border: 2px solid var(--border-light);
      font-size: 0.95rem;
      font-weight: 600;
      color: var(--text-main);
      background: #ffffff;
      cursor: pointer;
    }

    select:focus {
      outline: none;
      border-color: var(--primary);
    }

    .start-btn {
      grid-column: span 2;
      padding: 0.85rem;
      border-radius: 12px;
      border: none;
      background: linear-gradient(90deg, #4f46e5, #7c3aed);
      color: #ffffff;
      font-size: 1rem;
      font-weight: 700;
      cursor: pointer;
      box-shadow: 0 6px 15px rgba(79, 70, 229, 0.28);
      transition: transform 0.15s ease;
    }

    .start-btn:hover {
      transform: translateY(-2px);
    }

    .stats-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: #eef2ff;
      border: 1px solid #c7d2fe;
      padding: 0.75rem 1.25rem;
      border-radius: 12px;
      margin-bottom: 1.5rem;
      font-weight: 700;
      color: #3730a3;
      font-size: 0.9rem;
    }

    .score-pill {
      background: var(--accent);
      color: #ffffff;
      padding: 0.25rem 0.8rem;
      border-radius: 999px;
      font-weight: 800;
    }

    .question-box {
      margin-bottom: 1.4rem;
    }

    .q-badge {
      display: inline-block;
      font-size: 0.75rem;
      font-weight: 800;
      padding: 0.28rem 0.75rem;
      border-radius: 999px;
      margin-bottom: 0.6rem;
      text-transform: uppercase;
    }

    .badge-Math { background: #dbeafe; color: #1d4ed8; }
    .badge-Science { background: #d1fae5; color: #047857; }
    .badge-English { background: #fce7f3; color: #be185d; }
    .badge-Geography { background: #fef3c7; color: #b45309; }
    .badge-History { background: #ede9fe; color: #6d28d9; }
    .badge-Default { background: #e2e8f0; color: #334155; }

    .question-text {
      font-size: 1.22rem;
      font-weight: 700;
      line-height: 1.45;
    }

    .options-grid {
      display: grid;
      gap: 0.8rem;
      margin-bottom: 1.25rem;
    }

    .option-btn {
      display: flex;
      align-items: center;
      gap: 0.75rem;
      text-align: left;
      padding: 0.9rem 1.1rem;
      border: 2px solid var(--border-light);
      border-radius: 14px;
      background: #ffffff;
      font-size: 1rem;
      font-weight: 600;
      color: var(--text-main);
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Community Portal | Classic Arcade Games</title>
  <style>
    :root {
      --bg-page: #f4f7fb;
      --header-bg: linear-gradient(135deg, #312e81 0%, #4f46e5 60%, #7c3aed 100%);
      --card-bg: #ffffff;
      --primary: #4f46e5;
      --primary-hover: #4338ca;
      --accent: #f59e0b;
      --text-main: #1e1b4b;
      --text-muted: #64748b;
      --border-light: #e2e8f0;
      --success: #10b981;
      --danger: #ef4444;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    }

    body {
      background: var(--bg-page);
      color: var(--text-main);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    header {
      background: var(--header-bg);
      color: #ffffff;
      padding: 1.5rem;
      text-align: center;
      box-shadow: 0 4px 20px rgba(49, 46, 129, 0.25);
    }

    header h1 {
      font-size: 1.85rem;
      font-weight: 800;
      margin-bottom: 0.25rem;
    }

    header p {
      color: #c7d2fe;
      font-size: 0.95rem;
    }

    .container {
      max-width: 720px;
      width: 100%;
      margin: 2rem auto;
      padding: 0 1.25rem;
      flex: 1;
    }

    /* Game Selector Tabs */
    .game-tabs {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 0.65rem;
      margin-bottom: 1.75rem;
    }

    .tab-btn {
      background: #ffffff;
      border: 2px solid var(--border-light);
      color: var(--text-main);
      padding: 0.65rem 1.25rem;
      border-radius: 12px;
      font-size: 0.95rem;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .tab-btn:hover {
      border-color: var(--primary);
      color: var(--primary);
    }

    .tab-btn.active {
      background: var(--primary);
      border-color: var(--primary);
      color: #ffffff;
      box-shadow: 0 6px 15px rgba(79, 70, 229, 0.25);
    }

    /* Game Panel */
    .game-card {
      background: var(--card-bg);
      border-radius: 22px;
      padding: 2rem;
      box-shadow: 0 12px 30px rgba(15, 23, 42, 0.08);
      border: 1px solid var(--border-light);
      text-align: center;
      display: none;
    }

    .game-card.active {
      display: block;
      animation: fadeIn 0.25s ease;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .game-card h2 {
      font-size: 1.5rem;
      margin-bottom: 0.35rem;
    }

    .status-banner {
      display: inline-block;
      background: #eef2ff;
      color: var(--primary);
      font-weight: 700;
      padding: 0.45rem 1.1rem;
      border-radius: 999px;
      margin: 0.75rem 0 1.5rem;
      font-size: 0.95rem;
    }

    .action-btn {
      background: linear-gradient(90deg, #f59e0b, #f97316);
      color: #ffffff;
      border: none;
      padding: 0.75rem 1.5rem;
      border-radius: 12px;
      font-size: 0.95rem;
      font-weight: 800;
      cursor: pointer;
      margin-top: 1.25rem;
      box-shadow: 0 4px 12px rgba(245, 158, 11, 0.3);
      transition: transform 0.15s ease;
    }

    .action-btn:hover {
      transform: translateY(-2px);
    }

    /* ==================== 1. TIC-TAC-TOE ==================== */
    .ttt-board {
      display: grid;
      grid-template-columns: repeat(3, 95px);
      gap: 0.65rem;
      justify-content: center;
      margin: 0 auto;
    }

    .ttt-cell {
      width: 95px;
      height: 95px;
      background: #f8fafc;
      border: 2px solid var(--border-light);
      border-radius: 14px;
      font-size: 2.25rem;
      font-weight: 800;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      transition: all 0.15s ease;
    }

    .ttt-cell:hover:empty {
      background: #eef2ff;
      border-color: var(--primary);
    }

    .ttt-cell.x { color: #4f46e5; }
    .ttt-cell.o { color: #ec4899; }

    /* ==================== 2. MEMORY MATCH ==================== */
    .memory-grid {
      display: grid;
      grid-template-columns: repeat(4, 75px);
      gap: 0.65rem;
      justify-content: center;
      margin: 0 auto;
    }

    .mem-card {
      width: 75px;
      height: 75px;
      background: var(--primary);
      color: #ffffff;
      border-radius: 12px;
      font-size: 1.8rem;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      user-select: none;
      transition: transform 0.2s, background 0.2s;
    }

    .mem-card.flipped, .mem-card.matched {
      background: #eef2ff;
      border: 2px solid var(--primary);
      color: var(--text-main);
    }

    .mem-card.matched {
      background: #dcfce7;
      border-color: var(--success);
    }

    /* ==================== 3. ROCK PAPER SCISSORS ==================== */
    .rps-choices {
      display: flex;
      justify-content: center;
      gap: 1rem;
      margin: 1rem 0;
    }

    .rps-btn {
      background: #f8fafc;
      border: 2px solid var(--border-light);
      border-radius: 16px;
      padding: 1rem 1.25rem;
      font-size: 1.1rem;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.15s ease;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 0.35rem;
      min-width: 105px;
    }

    .rps-btn span.emoji {
      font-size: 2.25rem;
    }

    .rps-btn:hover {
      border-color: var(--primary);
      background: #eef2ff;
      transform: translateY(-3px);
    }

    .rps-score {
      display: flex;
      justify-content: center;
      gap: 2rem;
      font-weight: 800;
      font-size: 1rem;
      margin-top: 1rem;
      color: var(--text-main);
    }
  </style>
</head>
<body>

  <header>
    <h1>🕹️ Community Portal Arcade</h1>
    <p>Take a break and play classic casual games</p>
  </header>

  <div class="container">
    <!-- Game Switcher -->
    <div class="game-tabs">
      <button class="tab-btn active" onclick="showGame('ttt', this)">❌⭕ Tic-Tac-Toe</button>
      <button class="tab-btn" onclick="showGame('memory', this)">🃏 Memory Match</button>
      <button class="tab-btn" onclick="showGame('rps', this)">✊✋✌️ Rock Paper Scissors</button>
    </div>

    <!-- Game 1: Tic-Tac-Toe -->
    <div id="ttt-game" class="game-card active">
      <h2>Tic-Tac-Toe (2 Players)</h2>
      <div id="ttt-status" class="status-banner">Player X's Turn</div>
      <div id="ttt-board" class="ttt-board"></div>
      <button class="action-btn" onclick="resetTTT()">🔄 Restart Tic-Tac-Toe</button>
    </div>

    <!-- Game 2: Memory Card Match -->
    <div id="memory-game" class="game-card">
      <h2>Memory Card Match</h2>
      <div id="mem-status" class="status-banner">Moves: 0 | Matches: 0 / 6</div>
      <div id="memory-grid" class="memory-grid"></div>
      <button class="action-btn" onclick="initMemory()">🔄 Shuffle & Restart</button>
    </div>

    <!-- Game 3: Rock Paper Scissors -->
    <div id="rps-game" class="game-card">
      <h2>Rock, Paper, Scissors</h2>
      <div id="rps-status" class="status-banner">Choose your move below!</div>
      <div class="rps-choices">
        <button class="rps-btn" onclick="playRPS('Rock')"><span class="emoji">✊</span>Rock</button>
        <button class="rps-btn" onclick="playRPS('Paper')"><span class="emoji">✋</span>Paper</button>
        <button class="rps-btn" onclick="playRPS('Scissors')"><span class="emoji">✌️</span>Scissors</button>
      </div>
      <div class="rps-score">
        <span>You: <strong id="player-score">0</strong></span>
        <span>Computer: <strong id="cpu-score">0</strong></span>
      </div>
      <button class="action-btn" onclick="resetRPS()">🔄 Reset Score</button>
    </div>
  </div>

  <script>
    // Switch between games
    function showGame(gameId, btn) {
      document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
      document.querySelectorAll('.game-card').forEach(c => c.classList.remove('active'));
      document.getElementById(gameId + '-game').classList.add('active');
    }

    // ==================== 1. TIC-TAC-TOE LOGIC ====================
    let tttCells = Array(9).fill("");
    let currentPlayer = "X";
    let tttActive = true;
    const winPatterns = [, [3,4,5], [6,7,8],
, [1,4,7], [2,5,8],
, [2,4,6]
    ];

    function renderTTT() {
      const board = document.getElementById("ttt-board");
      board.innerHTML = "";
      tttCells.forEach((val, idx) => {
        const cell = document.createElement("div");
        cell.className = "ttt-cell " + val.toLowerCase();
        cell.textContent = val;
        cell.onclick = () => handleTTTClick(idx);
        board.appendChild(cell);
      });
    }

    function handleTTTClick(idx) {
      if (!tttActive || tttCells[idx] !== "") return;
      tttCells[idx] = currentPlayer;
      renderTTT();

      if (winPatterns.some(p => p.every(i => tttCells[i] === currentPlayer))) {
        document.getElementById("ttt-status").textContent = `🎉 Player ${currentPlayer} Wins!`;
        tttActive = false;
        return;
      }

      if (!tttCells.includes("")) {
        document.getElementById("ttt-status").textContent = "🤝 It's a Draw!";
        tttActive = false;
        return;
      }

      currentPlayer = currentPlayer === "X" ? "O" : "X";
      document.getElementById("ttt-status").textContent = `Player ${currentPlayer}'s Turn`;
    }

    function resetTTT() {
      tttCells = Array(9).fill("");
      currentPlayer = "X";
      tttActive = true;
      document.getElementById("ttt-status").textContent = "Player X's Turn";
      renderTTT();
    }

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Community Portal | Complete Services Directory</title>
  <style>
    :root {
      --bg-page: #f4f7fb;
      --header-bg: linear-gradient(135deg, #1e1b4b 0%, #3730a3 55%, #4f46e5 100%);
      --card-bg: #ffffff;
      --primary: #4f46e5;
      --primary-dark: #3730a3;
      --accent: #f59e0b;
      --accent-hover: #d97706;
      --text-main: #0f172a;
      --text-muted: #475569;
      --border-light: #e2e8f0;
      --success: #10b981;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    }

    body {
      background-color: var(--bg-page);
      color: var(--text-main);
      line-height: 1.6;
      display: flex;
      flex-direction: column;
      min-height: 100vh;
    }

    /* Header & Hero */
    .portal-header {
      background: var(--header-bg);
      color: #ffffff;
      padding: 2.5rem 1.5rem 3.5rem;
      text-align: center;
      box-shadow: 0 10px 30px rgba(30, 27, 75, 0.2);
    }

    .brand-pill {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      background: rgba(255, 255, 255, 0.15);
      padding: 0.35rem 1rem;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 700;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      margin-bottom: 1rem;
      color: #e0e7ff;
    }

    .portal-header h1 {
      font-size: 2.5rem;
      font-weight: 800;
      letter-spacing: -0.02em;
      margin-bottom: 0.65rem;
    }

    .portal-header p {
      max-width: 680px;
      margin: 0 auto 1.75rem;
      color: #c7d2fe;
      font-size: 1.05rem;
    }

    /* Search Bar */
    .search-wrapper {
      max-width: 620px;
      margin: 0 auto;
      position: relative;
    }

    .search-input {
      width: 100%;
      padding: 1rem 1.25rem 1rem 3rem;
      border-radius: 14px;
      border: none;
      font-size: 1rem;
      color: var(--text-main);
      background: #ffffff;
      box-shadow: 0 10px 25px rgba(15, 23, 42, 0.2);
    }

    .search-input:focus {
      outline: 3px solid var(--accent);
    }

    .search-icon {
      position: absolute;
      left: 1.1rem;
      top: 50%;
      transform: translateY(-50%);
      font-size: 1.15rem;
      color: var(--text-muted);
    }

    /* Main Layout */
    main {
      max-width: 1280px;
      width: 100%;
      margin: -1.75rem auto 4rem;
      padding: 0 1.5rem;
      flex: 1;
    }

    /* Quick Stats Strip */
    .stats-strip {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 1rem;
      background: #ffffff;
      padding: 1.25rem;
      border-radius: 16px;
      box-shadow: 0 8px 20px rgba(15, 23, 42, 0.06);
      border: 1px solid var(--border-light);
      margin-bottom: 2rem;
      text-align: center;
    }

    .stat-item strong {
      display: block;
      font-size: 1.4rem;
      font-weight: 800;
      color: var(--primary);
    }

    .stat-item span {
      font-size: 0.82rem;
      font-weight: 600;
      color: var(--text-muted);
      text-transform: uppercase;
    }

    /* Category Filter Pills */
    .filter-bar {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 0.5rem;
      margin-bottom: 2rem;
    }

    .filter-btn {
      background: #ffffff;
      border: 1.5px solid var(--border-light);
      color: var(--text-main);
      padding: 0.5rem 1rem;
      border-radius: 999px;
      font-size: 0.86rem;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .filter-btn:hover,
    .filter-btn.active {
      background: var(--primary);
      border-color: var(--primary);
      color: #ffffff;
      box-shadow: 0 4px 12px rgba(79, 70, 229, 0.25);
    }

    /* Services Grid */
    .services-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
      gap: 1.5rem;
    }

    .service-card {
      background: var(--card-bg);
      border: 1px solid var(--border-light);
      border-radius: 18px;
      padding: 1.75rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      box-shadow: 0 4px 14px rgba(15, 23, 42, 0.04);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .service-card:hover {
      transform: translateY(-5px);
      box-shadow: 0 14px 28px rgba(79, 70, 229, 0.12);
    }

    .service-card.hidden {
      display: none;
    }

    .card-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 1rem;
    }

    .icon-box {
      width: 50px;
      height: 50px;
      border-radius: 14px;
      background: #eef2ff;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.75rem;
    }

    .sector-tag {
      font-size: 0.72rem;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      padding: 0.3rem 0.75rem;
      border-radius: 999px;
    }

    .tag-health { background: #d1fae5; color: #065f46; }
    .tag-education { background: #dbeafe; color: #1e40af; }
    .tag-finance { background: #fef3c7; color: #92400e; }
    .tag-infra { background: #ede9fe; color: #5b21b6; }
    .tag-civic { background: #fce7f3; color: #9d174d; }
    .tag-community { background: #ffedd5; color: #9a3412; }

    .service-card h2 {
      font-size: 1.25rem;
      font-weight: 800;
      margin-bottom: 0.45rem;
      color: var(--text-main);
    }

    .service-desc {
      font-size: 0.92rem;
      color: var(--text-muted);
      margin-bottom: 1.15rem;
    }

    .sub-services {
      list-style: none;
      margin-bottom: 1.5rem;
      font-size: 0.88rem;
      color: #334155;
      background: #f8fafc;
      padding: 0.75rem 1rem;
      border-radius: 12px;
      border: 1px solid #f1f5f9;
    }

    .sub-services li {
      padding: 0.32rem 0;
      border-bottom: 1px dashed #e2e8f0;
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    .sub-services li:last-child {
      border-bottom: none;
    }

    .card-footer {
      display: flex;
      gap: 0.65rem;
    }

    .btn-primary {
      flex: 1;
      background: var(--primary);
      color: #ffffff;
      border: none;
      padding: 0.65rem 1rem;
      border-radius: 10px;
      font-size: 0.88rem;
      font-weight: 700;
      cursor: pointer;
      transition: background 0.2s;
    }

    .btn-primary:hover {
      background: var(--primary-dark);
    }

    .btn-outline {
      background: #ffffff;
      color: var(--text-main);
      border: 1.5px solid var(--border-light);
      padding: 0.65rem 0.9rem;
      border-radius: 10px;
      font-size: 0.85rem;
      font-weight: 700;
      text-decoration: none;
      transition: border-color 0.2s;
    }

    .btn-outline:hover {
      border-color: var(--primary);
      color: var(--primary);
    }

    .no-results {
      text-align: center;
      padding: 3rem 1rem;
      background: #ffffff;
      border-radius: 16px;
      border: 1px dashed #cbd5e1;
      display: none;
      margin-top: 1rem;
    }

    /* Interactive Service Request Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.65);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 1rem;
      z-index: 1000;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-box {
      background: #ffffff;
      width: 100%;
      max-width: 480px;
      border-radius: 20px;
      padding: 2rem;
      box-shadow: 0 25px 50px rgba(0, 0, 0, 0.25);
    }

    .modal-box h3 {
      font-size: 1.35rem;
      margin-bottom: 0.35rem;
    }

    .modal-box p {
      font-size: 0.9rem;
      color: var(--text-muted);
      margin-bottom: 1.25rem;
    }

    .form-group {
      margin-bottom: 1rem;
    }

    .form-group label {
      display: block;
      font-size: 0.82rem;
      font-weight: 700;
      margin-bottom: 0.3rem;
    }

    .form-group input,
    .form-group textarea {
      width: 100%;
      padding: 0.65rem 0.85rem;
      border: 1.5px solid var(--border-light);
      border-radius: 10px;
      font-size: 0.95rem;
    }

    .modal-actions {
      display: flex;
      justify-content: flex-end;
      gap: 0.65rem;
      margin-top: 1.25rem;
    }

    footer {
      background: #1e1b4b;
      color: #c7d2fe;
      text-align: center;
      padding: 2rem 1.5rem;
      font-size: 0.9rem;
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header class="portal-header">
    <div class="brand-pill">🌐 Community Portal • Official Service Hub</div>
    <h1>All Community & Public Services</h1>
    <p>Explore comprehensive services across healthcare, education, banking, utilities, legal records, agriculture, housing, and emergency support.</p>
    <div class="search-wrapper">
      <span class="search-icon">🔍</span>
      <input type="text" id="service-search" class="search-input" placeholder="Search any service (e.g., hospital, school, passport, electricity, loan)...">
    </div>
  </header>

  <!-- Main Content -->
  <main>
    <!-- Summary Stats -->
    <div class="stats-strip">
      <div class="stat-item"><strong>15</strong><span>Service Sectors</span></div>
      <div class="stat-item"><strong>60+</strong><span>Specialized Programs</span></div>
      <div class="stat-item"><strong>24/7</strong><span>Emergency Dispatch</span></div>
      <div class="stat-item"><strong>100%</strong><span>Digital Access</span></div>
    </div>

    <!-- Category Filters -->
    <nav class="filter-bar" aria-label="Filter services by category">
      <button class="filter-btn active" data-filter="all">All Services (15)</button>

