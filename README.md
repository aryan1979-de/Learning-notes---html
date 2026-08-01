# Learning-notes---html
Professionally organized HTML notes for continuous learning, revision, and knowledge sharing.

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<style>
  :root {
    --primary: #0F172A;      /* Deep Navy Blue */
    --secondary: #1E3A8A;    /* Slate Navy */
    --accent: #2563EB;       /* Light / Vibrant Blue */
    --accent-light: #EFF6FF; /* Very Light Blue Tint */
    --text-dark: #1E293B;    /* High Contrast Body Text */
    --text-muted: #64748B;   /* Subtitle Text */
    --border-color: #E2E8F0; /* Soft Gray Borders */
    --bg-card: #FFFFFF;
  }

  body {
    font-family: 'Inter', 'Aptos', 'Poppins', 'Source Sans 3', -apple-system, BlinkMacSystemFont, sans-serif;
    color: var(--text-dark);
    background-color: #F8FAFC;
    line-height: 1.6;
    margin: 0;
    padding: 24px;
  }

  .container {
    max-width: 900px;
    margin: 0 auto;
    background: #FFFFFF;
    border-radius: 12px;
    padding: 40px;
    box-shadow: 0 10px 25px -5px rgba(15, 23, 42, 0.08);
  }

  /* Header & Banner */
  .header-banner {
    border-bottom: 3px solid var(--accent);
    padding-bottom: 20px;
    margin-bottom: 32px;
  }

  .header-banner h1 {
    color: var(--primary);
    font-size: 28px;
    font-weight: 800;
    letter-spacing: -0.5px;
    margin: 0 0 8px 0;
    text-transform: uppercase;
  }

  .header-banner p {
    color: var(--accent);
    font-size: 16px;
    font-weight: 600;
    margin: 0;
  }

  /* Section Titles */
  h2.section-title {
    color: var(--primary);
    font-size: 20px;
    font-weight: 700;
    display: flex;
    align-items: center;
    gap: 10px;
    border-bottom: 2px solid var(--border-color);
    padding-bottom: 8px;
    margin-top: 36px;
    margin-bottom: 20px;
  }

  h3.subsection-title {
    color: var(--secondary);
    font-size: 16px;
    font-weight: 600;
    margin-top: 24px;
    margin-bottom: 12px;
  }

  /* Definition Box */
  .definition-box {
    background-color: var(--accent-light);
    border-left: 4px solid var(--accent);
    border-radius: 0 8px 8px 0;
    padding: 16px 20px;
    margin-bottom: 20px;
  }

  .definition-box strong {
    color: var(--secondary);
  }

  /* Universal Formula Highlight Card */
  .formula-card {
    background: linear-gradient(135deg, var(--primary), var(--secondary));
    color: #FFFFFF;
    text-align: center;
    padding: 20px;
    border-radius: 8px;
    font-size: 18px;
    font-weight: 700;
    letter-spacing: 0.5px;
    margin: 24px 0;
    box-shadow: 0 4px 12px rgba(37, 99, 235, 0.15);
  }

  /* Framework Cards (C-T-I-D Grid) */
  .grid-container {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 16px;
    margin: 20px 0;
  }

  .card {
    background-color: #FFFFFF;
    border: 1px solid var(--border-color);
    border-top: 4px solid var(--accent);
    border-radius: 8px;
    padding: 16px;
    box-shadow: 0 2px 4px rgba(0,0,0,0.02);
  }

  .card-header {
    font-size: 14px;
    font-weight: 700;
    color: var(--secondary);
    text-transform: uppercase;
    margin-bottom: 6px;
  }

  .card-body {
    font-size: 14px;
    color: var(--text-dark);
  }

  /* Key-Value Details Box */
  .details-box {
    background: #F1F5F9;
    border-radius: 8px;
    padding: 20px;
    margin-top: 16px;
  }

  .details-item {
    margin-bottom: 8px;
    font-size: 14px;
  }

  .details-item:last-child {
    margin-bottom: 0;
  }

  .details-label {
    font-weight: 700;
    color: var(--secondary);
    width: 110px;
    display: inline-block;
  }

  /* Scenario Cards & Emails */
  .scenario-card {
    border: 1px solid var(--border-color);
    border-radius: 8px;
    padding: 24px;
    margin: 20px 0;
    background: #FFFFFF;
  }

  .scenario-prompt {
    background-color: #F8FAFC;
    border: 1px dashed var(--accent);
    border-radius: 6px;
    padding: 14px 18px;
    font-style: italic;
    color: var(--text-dark);
    margin: 12px 0 20px 0;
  }

  .email-output {
    background-color: #FFFFFF;
    border: 1px solid var(--border-color);
    border-radius: 6px;
    padding: 20px;
    margin-top: 12px;
  }

  .email-header {
    border-bottom: 1px solid var(--border-color);
    padding-bottom: 8px;
    margin-bottom: 12px;
    font-weight: 600;
    color: var(--primary);
  }

  /* Bullet Lists */
  ul {
    margin: 8px 0;
    padding-left: 20px;
  }

  li {
    margin-bottom: 6px;
  }

  /* Badge / Tag Highlights */
  .takeaway-list {
    list-style: none;
    padding-left: 0;
  }

  .takeaway-list li {
    position: relative;
    padding-left: 28px;
    margin-bottom: 12px;
  }

  .takeaway-list li::before {
    content: "✓";
    position: absolute;
    left: 0;
    top: 0;
    color: #059669;
    font-weight: bold;
    font-size: 16px;
  }

  /* Footer Styling */
  .doc-footer {
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-top: 1px solid var(--border-color);
    margin-top: 40px;
    padding-top: 16px;
    font-size: 12px;
    color: var(--text-muted);
  }

  @media print {
    body { background: none; padding: 0; }
    .container { box-shadow: none; border-radius: 0; }
  }
</style>
</head>
<body>

<div class="container">

  <!-- Document Header -->
  <header class="header-banner">
    <h1>WRITING PROMPTS TECHNIQUE</h1>
    <p>Mastering AI Communication &amp; Prompt Engineering — Complete Reference &amp; Framework</p>
  </header>

  <!-- Section 1 -->
  <section>
    <h2 class="section-title"><span>📘</span> 1. FUNDAMENTALS OF PROMPTING</h2>
    
    <div class="definition-box">
      <strong>What is a Prompt?</strong><br>
      A prompt is the instruction, question, or context given to an AI so it knows what to do and how to do it.
    </div>

    <h3 class="subsection-title">Why Do We Need Clear Prompts?</h3>
    <p>AI cannot read your mind. The clearer and more structured your prompt, the better, more relevant, and accurate the AI's response will be.</p>

    <div class="formula-card">
      THE UNIVERSAL PROMPT FORMULA<br>
      <span style="font-size: 16px; font-weight: 400; opacity: 0.9;">PROMPT = INSTRUCTIONS + INFORMATION + GOAL</span>
    </div>
  </section>

  <!-- Section 2 -->
  <section>
    <h2 class="section-title"><span>⚙️</span> 2. THE 4-PART CORE FRAMEWORK (C-T-I-D)</h2>
    <p>Structure every prompt using these 4 fundamental components:</p>

    <div class="grid-container">
      <div class="card">
        <div class="card-header">1. CONTEXT</div>
        <div class="card-body">Who or what the AI should act as (Role, Persona, or Setting).</div>
      </div>
      <div class="card">
        <div class="card-header">2. TASK</div>
        <div class="card-body">The primary goal or action you want the AI to perform.</div>
      </div>
      <div class="card">
        <div class="card-header">3. INSTRUCTIONS</div>
        <div class="card-body">Specific guidelines on execution (tone, style, formatting, length).</div>
      </div>
      <div class="card">
        <div class="card-header">4. DATA</div>
        <div class="card-body">The raw inputs, details, or facts the AI must incorporate.</div>
      </div>
    </div>
  </section>

  <!-- Section 3 -->
  <section>
    <h2 class="section-title"><span>💼</span> 3. PRACTICAL CASE STUDY: PRODUCT DESCRIPTION</h2>
    <h3 class="subsection-title">Case 1: Bluetooth Speaker Marketing Copy</h3>
    
    <div class="details-box">
      <div class="details-item"><span class="details-label">Context:</span> Marketing assistant at a consumer electronics company.</div>
      <div class="details-item"><span class="details-label">Task:</span> Write a compelling product description for a portable speaker.</div>
      <div class="details-item"><span class="details-label">Instruction:</span> Friendly, engaging tone; highlight portability and battery life.</div>
      <div class="details-item"><span class="details-label">Data:</span> Waterproof, 12-hour battery, compact build, crisp sound quality.</div>
    </div>
  </section>

  <!-- Section 4 -->
  <section>
    <h2 class="section-title"><span>📊</span> COMPARATIVE ANALYSIS: DIRECT vs FRAMEWORK PROMPTING</h2>

    <!-- Scenario 1 -->
    <div class="scenario-card">
      <h3 class="subsection-title" style="margin-top: 0; color: #B91C1C;">4. SCENARIO 1: DIRECT UNSTRUCTURED PROMPTING</h3>
      
      <strong>Direct Prompt:</strong>
      <div class="scenario-prompt">
        "For Data Analytics services, I want to write an email to many companies to sell my data analytics consulting services. I am highly skilled in data analytics, and I can help businesses turn their data into actionable insights, improve decision-making, and optimize business performance. Write that email."
      </div>

      <strong>Generated Output:</strong>
      <div class="email-output">
        <div class="email-header">Subject: Helping Your Team Turn Data into Better Business Decisions</div>
        <p>Hi,</p>
        <p>I hope you're doing well.</p>
        <p>My name is [Your Name], and I specialize in Data Analytics Consulting. I help businesses transform raw data into actionable insights that improve decision-making, optimize operations, and drive business growth.</p>
        <p>Using tools such as Excel, SQL, Python, and Power BI, I can help your team:</p>
        <ul>
          <li>Build interactive dashboards and reports</li>
          <li>Analyze business and customer data</li>
          <li>Identify trends and growth opportunities</li>
          <li>Improve data quality and reporting</li>
        </ul>
        <p>If your team is looking to unlock more value from its data, I'd be happy to discuss how I can contribute.</p>
        <p>Best regards,<br><strong>[Your Name]</strong> | Data Analytics Consultant</p>
      </div>
    </div>

    <!-- Scenario 2 -->
    <div class="scenario-card">
      <h3 class="subsection-title" style="margin-top: 0; color: #047857;">5. SCENARIO 2: STRUCTURED FRAMEWORK PROMPTING</h3>
      
      <strong>Structured C-T-I-D Prompt:</strong>
      <div class="details-box" style="margin-bottom: 16px;">
        <div class="details-item"><span class="details-label">• Context:</span> Data Analytics Consultant reaching out to potential client companies.</div>
        <div class="details-item"><span class="details-label">• Task:</span> Write a professional cold outreach email offering consulting services.</div>
        <div class="details-item"><span class="details-label">• Instruction:</span> Clearly group technical skillsets in bullet points, focus on efficiency/growth, professional &amp; polite tone.</div>
        <div class="details-item"><span class="details-label">• Data:</span> Services: Data Cleaning, EDA, SQL, Python (Pandas), Power BI, KPI Reporting.</div>
      </div>

      <strong>Generated Output:</strong>
      <div class="email-output">
        <div class="email-header">Subject: Data Analytics Consulting to Drive Better Business Decisions</div>
        <p>Dear Hiring Manager,</p>
        <p>I hope you are doing well.</p>
        <p>I am reaching out to introduce my Data Analytics consulting services. I help businesses transform raw data into meaningful insights that support smarter decision-making, improve operational efficiency, identify growth opportunities, and optimize overall business performance.</p>
        <p><strong>My expertise includes:</strong></p>
        <ul>
          <li>Data Cleaning &amp; Preprocessing</li>
          <li>Exploratory Data Analysis (EDA)</li>
          <li>SQL &amp; Database Analysis</li>
          <li>Python (Pandas) for Data Analysis</li>
          <li>Excel &amp; Power BI Dashboards</li>
          <li>KPI Reporting &amp; Business Intelligence</li>
          <li>Data Visualization and Insight Generation</li>
        </ul>
        <p>Whether you need to analyze customer behavior, improve business processes, track key performance metrics, or build interactive dashboards, I can deliver data-driven solutions tailored to your business goals.</p>
        <p>I would appreciate the opportunity to discuss how my expertise can support your organization. If you're interested, I'd be happy to schedule a brief call at your convenience.</p>
        <p>Thank you for your time and consideration. I look forward to hearing from you.</p>
        <p>Kind regards,<br>
        <strong>[Your Name]</strong><br>
        Data Analytics Consultant<br>
        <span style="color: var(--text-muted); font-size: 13px;">[Email Address] | [Phone Number] | [LinkedIn Profile] | [Portfolio/Website]</span>
        </p>
      </div>
    </div>
  </section>

  <!-- Section 6 -->
  <section>
    <h2 class="section-title"><span>🚀</span> 6. COMPARATIVE ANALYSIS &amp; KEY TAKEAWAYS</h2>
    <h3 class="subsection-title">Why Scenario 2 Output is Superior:</h3>

    <ul class="takeaway-list">
      <li><strong>High Clarity &amp; Structure:</strong> Explicitly lists technical competencies (EDA, SQL, Python, Power BI, KPI Reporting), making it far more impactful for hiring managers and recruiters.</li>
      <li><strong>Action-Oriented Messaging:</strong> Clearly details specific business use cases (tracking KPIs, analyzing customer behavior).</li>
      <li><strong>Complete Sign-off Block:</strong> Includes placeholders for Email, Phone, LinkedIn, and Portfolio links.</li>
    </ul>
  </section>

  <!-- Footer -->
  <footer class="doc-footer">
    <span>Prompt Engineering Reference &amp; Study Guide</span>
    <span>Page 1 of 1</span>
  </footer>

</div>

</body>
</html>
