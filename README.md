[index (1).html](https://github.com/user-attachments/files/31527441/index.1.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Morgan Williams — Case File</title>
<meta name="description" content="Morgan Williams — Mortgage Underwriter transitioning to Software Engineering. Resume.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Serif:ital,wght@0,400;0,500;0,600;0,700;1,400&family=IBM+Plex+Sans:wght@400;500;600;700&family=IBM+Plex+Mono:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --ink:#141c26;
    --paper:#efe9da;
    --paper-raised:#f7f3e8;
    --brass:#a2793f;
    --brass-dim:#8a6a3d;
    --ledger:#4a5d4f;
    --ledger-line:#c9bfa4;
    --steel:#33506a;
    --muted:#6d6656;
    --red-stamp:#8c3a2d;
    --shadow: 0 1px 0 rgba(20,28,38,0.08);
    --serif: 'IBM Plex Serif', Georgia, serif;
    --sans: 'IBM Plex Sans', -apple-system, sans-serif;
    --mono: 'IBM Plex Mono', 'Courier New', monospace;
  }

  *{box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    margin:0;
    background:var(--paper);
    color:var(--ink);
    font-family:var(--sans);
    font-size:16px;
    line-height:1.6;
    -webkit-font-smoothing:antialiased;
  }
  @media (prefers-reduced-motion: reduce){
    html{scroll-behavior:auto;}
    *{animation-duration:0.01ms !important; transition-duration:0.01ms !important;}
  }

  a{color:var(--steel); text-decoration-thickness:1px;}
  a:hover{color:var(--brass-dim);}
  a:focus-visible, button:focus-visible{outline:2px solid var(--steel); outline-offset:3px;}

  ::selection{background:var(--brass); color:var(--paper-raised);}

  .paper-texture{
    background-image:
      repeating-linear-gradient(180deg, rgba(20,28,38,0.02) 0px, rgba(20,28,38,0.02) 1px, transparent 1px, transparent 32px);
  }

  /* ===== Header / letterhead ===== */
  header.letterhead{
    background:var(--ink);
    color:var(--paper-raised);
    padding:56px 24px 40px;
    position:relative;
    overflow:hidden;
  }
  .letterhead-inner{
    max-width:920px;
    margin:0 auto;
    position:relative;
    z-index:2;
  }
  .file-meta{
    font-family:var(--mono);
    font-size:12px;
    letter-spacing:0.12em;
    text-transform:uppercase;
    color:var(--brass);
    display:flex;
    justify-content:space-between;
    flex-wrap:wrap;
    gap:8px;
    border-bottom:1px solid rgba(239,233,218,0.2);
    padding-bottom:14px;
    margin-bottom:28px;
  }
  h1.name{
    font-family:var(--serif);
    font-weight:600;
    font-size:clamp(2.4rem, 6vw, 4rem);
    margin:0 0 6px;
    letter-spacing:-0.01em;
  }
  .role-line{
    font-family:var(--mono);
    font-size:14px;
    color:#c9c2ac;
    letter-spacing:0.03em;
    margin-bottom:22px;
  }
  .role-line .arrow{color:var(--brass); padding:0 8px;}
  .contact-row{
    display:flex;
    flex-wrap:wrap;
    gap:6px 22px;
    font-family:var(--mono);
    font-size:13px;
    color:#d8d2bd;
  }
  .contact-row a{color:#d8d2bd; border-bottom:1px dotted rgba(216,210,189,0.5);}
  .contact-row a:hover{color:var(--brass); border-bottom-color:var(--brass);}

  /* subtle ledger rules behind header */
  header.letterhead::before{
    content:"";
    position:absolute; inset:0;
    background-image:repeating-linear-gradient(180deg, rgba(239,233,218,0.035) 0px, rgba(239,233,218,0.035) 1px, transparent 1px, transparent 40px);
    z-index:1;
  }

  /* ===== Tab navigation (Encompass-style folder tabs) ===== */
  nav.tabs{
    background:var(--paper-raised);
    border-bottom:2px solid var(--ink);
    position:sticky;
    top:0;
    z-index:50;
  }
  .tabs-inner{
    max-width:920px;
    margin:0 auto;
    display:flex;
    overflow-x:auto;
    scrollbar-width:none;
  }
  .tabs-inner::-webkit-scrollbar{display:none;}
  nav.tabs a{
    font-family:var(--mono);
    font-size:12px;
    letter-spacing:0.08em;
    text-transform:uppercase;
    color:var(--muted);
    text-decoration:none;
    padding:14px 18px;
    white-space:nowrap;
    border-right:1px solid var(--ledger-line);
    position:relative;
    transition:color 0.15s ease, background 0.15s ease;
  }
  nav.tabs a::before{
    content:attr(data-num);
    color:var(--brass);
    margin-right:8px;
    opacity:0.7;
  }
  nav.tabs a:hover{color:var(--ink); background:rgba(162,121,63,0.08);}
  nav.tabs a.active{color:var(--ink); background:var(--paper);}
  nav.tabs a.active::after{
    content:"";
    position:absolute; left:0; right:0; bottom:-2px;
    height:2px; background:var(--brass);
  }

  main{max-width:920px; margin:0 auto; padding:0 24px;}

  section{
    padding:56px 0;
    border-bottom:1px solid var(--ledger-line);
    opacity:0;
    transform:translateY(14px);
    transition:opacity 0.6s ease, transform 0.6s ease;
  }
  section.in-view{opacity:1; transform:translateY(0);}
  section:last-of-type{border-bottom:none;}

  .section-label{
    font-family:var(--mono);
    font-size:12px;
    letter-spacing:0.14em;
    text-transform:uppercase;
    color:var(--brass-dim);
    display:flex;
    align-items:center;
    gap:12px;
    margin-bottom:24px;
  }
  .section-label::after{
    content:"";
    flex:1;
    height:1px;
    background:var(--ledger-line);
  }
  h2.section-title{
    font-family:var(--serif);
    font-size:clamp(1.5rem, 3vw, 2rem);
    margin:0 0 24px;
    font-weight:600;
  }

  /* ===== Summary + stamp signature ===== */
  .summary-wrap{
    display:grid;
    grid-template-columns:1fr auto;
    gap:32px;
    align-items:start;
  }
  .summary-text{font-size:1.05rem; max-width:60ch; color:var(--ink);}
  .summary-text strong{color:var(--steel);}

  .stamp{
    width:150px;
    height:150px;
    border:3px solid var(--red-stamp);
    border-radius:50%;
    display:flex;
    align-items:center;
    justify-content:center;
    transform:rotate(-9deg);
    flex-shrink:0;
    color:var(--red-stamp);
    font-family:var(--mono);
    text-align:center;
    position:relative;
    opacity:0.88;
    animation:stampIn 0.5s ease-out 0.2s both;
  }
  @keyframes stampIn{
    from{opacity:0; transform:rotate(-9deg) scale(1.4);}
    to{opacity:0.88; transform:rotate(-9deg) scale(1);}
  }
  .stamp::before{
    content:"";
    position:absolute; inset:8px;
    border:1px solid var(--red-stamp);
    border-radius:50%;
  }
  .stamp-text{font-size:11px; letter-spacing:0.06em; line-height:1.5; text-transform:uppercase; font-weight:600;}
  .stamp-text .big{font-size:15px; display:block; margin-bottom:2px;}

  /* ===== Systems flow diagram (signature element) ===== */
  .flow-caption{font-family:var(--mono); font-size:12px; color:var(--muted); margin-bottom:18px; letter-spacing:0.02em;}
  .flow-diagram{
    display:flex;
    align-items:center;
    gap:0;
    flex-wrap:wrap;
    margin:8px 0 4px;
  }
  .flow-box{
    font-family:var(--mono);
    font-size:12.5px;
    padding:12px 14px;
    border:1px solid var(--ink);
    background:var(--paper-raised);
    min-width:120px;
    text-align:center;
    line-height:1.4;
  }
  .flow-box.merge{
    border-color:var(--steel);
    color:var(--steel);
    font-weight:600;
    background:rgba(51,80,106,0.06);
  }
  .flow-arrow{
    font-family:var(--mono);
    color:var(--brass);
    padding:0 10px;
    font-size:16px;
  }
  .flow-group{
    display:flex;
    flex-direction:column;
    gap:6px;
  }

  /* ===== Skills / ledger grid ===== */
  .ledger-grid{
    display:grid;
    grid-template-columns:repeat(auto-fit, minmax(240px, 1fr));
    gap:0;
    border-top:1px solid var(--ledger-line);
  }
  .ledger-row{
    padding:16px 0;
    border-bottom:1px solid var(--ledger-line);
    display:flex;
    flex-direction:column;
    gap:6px;
  }
  .ledger-row dt{
    font-family:var(--mono);
    font-size:11px;
    letter-spacing:0.1em;
    text-transform:uppercase;
    color:var(--brass-dim);
  }
  .ledger-row dd{
    margin:0;
    font-size:14.5px;
    color:var(--ink);
  }

  /* ===== Experience ===== */
  .job{margin-bottom:8px;}
  .job-head{
    display:flex;
    justify-content:space-between;
    align-items:baseline;
    flex-wrap:wrap;
    gap:8px 16px;
    margin-bottom:4px;
  }
  .job-title{font-family:var(--serif); font-weight:600; font-size:1.25rem;}
  .job-dates{font-family:var(--mono); font-size:12.5px; color:var(--muted);}
  .job-org{font-family:var(--mono); font-size:13px; color:var(--steel); margin-bottom:16px;}
  ul.bullets{margin:0; padding-left:0; list-style:none;}
  ul.bullets li{
    position:relative;
    padding-left:24px;
    margin-bottom:12px;
    font-size:14.5px;
  }
  ul.bullets li::before{
    content:"§";
    position:absolute;
    left:0;
    top:0;
    color:var(--brass);
    font-family:var(--mono);
    font-size:13px;
  }

  /* ===== Projects ===== */
  .project{
    padding:20px 0;
    border-top:1px dashed var(--ledger-line);
  }
  .project:first-child{border-top:none;}
  .project-head{
    display:flex;
    justify-content:space-between;
    align-items:baseline;
    flex-wrap:wrap;
    gap:8px 16px;
    margin-bottom:6px;
  }
  .project-title{font-family:var(--serif); font-weight:600; font-size:1.15rem;}
  .project-stack{font-family:var(--mono); font-size:12px; color:var(--muted);}
  ul.bullets.small li{font-size:14px;}

  /* ===== Education ===== */
  .edu-row{
    display:flex;
    justify-content:space-between;
    flex-wrap:wrap;
    gap:6px 16px;
    padding:14px 0;
    border-top:1px solid var(--ledger-line);
  }
  .edu-row:first-of-type{border-top:none;}
  .edu-degree{font-family:var(--serif); font-weight:600; font-size:1.05rem;}
  .edu-school{font-family:var(--mono); font-size:12.5px; color:var(--steel);}
  .edu-date{font-family:var(--mono); font-size:12.5px; color:var(--muted);}

  /* ===== Footer ===== */
  footer{
    padding:32px 24px 48px;
    text-align:center;
    font-family:var(--mono);
    font-size:12px;
    color:var(--muted);
  }
  footer a{color:var(--steel);}

  @media (max-width:640px){
    .summary-wrap{grid-template-columns:1fr;}
    .stamp{margin:0 auto;}
    .flow-diagram{flex-direction:column; align-items:flex-start;}
    .flow-arrow{transform:rotate(90deg); padding:6px 0; align-self:center;}
    .job-head, .project-head{flex-direction:column; gap:2px;}
  }
</style>
</head>
<body>

<header class="letterhead">
  <div class="letterhead-inner">
    <div class="file-meta">
      <span>File: Career Transition</span>
      <span>Status: Active</span>
      <span>Sector: Financial Services → Software</span>
    </div>
    <h1 class="name">Morgan Williams</h1>
    <div class="role-line">Mortgage Underwriter <span class="arrow">→</span> Software Engineer</div>
    <div class="contact-row">
      <span>Columbia, MO</span>
      <a href="tel:+16606766990">660-676-6990</a>
      <a href="mailto:morgwilliams7@gmail.com">morgwilliams7@gmail.com</a>
      <a href="https://github.com/MusicalAntlers" target="_blank" rel="noopener">github.com/MusicalAntlers</a>
      <a href="https://linkedin.com/in/morgan-p-williams" target="_blank" rel="noopener">linkedin.com/in/morgan-p-williams</a>
    </div>
  </div>
</header>

<nav class="tabs" aria-label="Section navigation">
  <div class="tabs-inner">
    <a href="#summary" data-num="01" class="active">Summary</a>
    <a href="#systems" data-num="02">Systems</a>
    <a href="#experience" data-num="03">Experience</a>
    <a href="#projects" data-num="04">Projects</a>
    <a href="#education" data-num="05">Education</a>
  </div>
</nav>

<main>

  <section id="summary" class="paper-texture">
    <div class="section-label">01 — Summary</div>
    <div class="summary-wrap">
      <p class="summary-text">
        Early-career software engineer with <strong>10+ years</strong> of professional experience in financial services —
        underwriting VA mortgage loans under strict regulatory and compliance requirements — now pursuing a
        <strong>B.S. in Computer Science</strong> (expected Spring 2028) and building full-stack software independently,
        including a REST API layer connecting a React frontend to a Node.js / PostgreSQL backend. Brings a rare combination
        of deep fluency in regulated, compliance-driven financial workflows and hands-on engineering skill, sharpened by
        <strong>6+ months</strong> evaluating AI-generated output for accuracy through Veterans United's internal
        AI Development Pilot Program. Comfortable troubleshooting issues across system boundaries, built from
        10+ years coordinating four interdependent platforms under compliance deadlines.
      </p>
      <div class="stamp">
        <div class="stamp-text"><span class="big">Cleared</span>for<br>Deployment</div>
      </div>
    </div>

    <div style="margin-top:44px;">
      <div class="flow-caption">// how the transition actually works — one set of systems-thinking skills, two domains</div>
      <div class="flow-diagram">
        <div class="flow-group">
          <div class="flow-box">Encompass</div>
          <div class="flow-box">Blitzdocs</div>
          <div class="flow-box">VU+</div>
          <div class="flow-box">VA WebLGY</div>
        </div>
        <span class="flow-arrow">→</span>
        <div class="flow-box merge">Cross-system fluency<br>under compliance deadlines</div>
        <span class="flow-arrow">→</span>
        <div class="flow-group">
          <div class="flow-box">React</div>
          <div class="flow-box">Node.js</div>
          <div class="flow-box">PostgreSQL</div>
        </div>
      </div>
    </div>
  </section>

  <section id="systems">
    <div class="section-label">02 — Systems &amp; Skills</div>
    <dl class="ledger-grid">
      <div class="ledger-row">
        <dt>Web / Full-Stack</dt>
        <dd>React, TypeScript (learning), JavaScript, Node.js, REST APIs, HTML/CSS, PostgreSQL, SQL</dd>
      </div>
      <div class="ledger-row">
        <dt>Languages</dt>
        <dd>TypeScript, JavaScript, Python, C#, C++17, SQL</dd>
      </div>
      <div class="ledger-row">
        <dt>Systems &amp; Tools</dt>
        <dd>Git/GitHub, Agile/Scrum exposure, Win32 API, GDI, Chrome DevTools, AppleScript, Encompass</dd>
      </div>
      <div class="ledger-row">
        <dt>CS Fundamentals</dt>
        <dd>Data structures, algorithms, OOP &amp; design patterns, state machines, systems analysis (UML, class/sequence diagrams)</dd>
      </div>
      <div class="ledger-row">
        <dt>AI-Assisted Development</dt>
        <dd>6+ months hands-on evaluating and refining AI model output for production use (Veterans United AI Development Pilot Program)</dd>
      </div>
      <div class="ledger-row">
        <dt>Domain</dt>
        <dd>Financial services / regulated-industry workflows, compliance and audit requirements, cross-system data handoffs</dd>
      </div>
    </dl>
  </section>

  <section id="experience">
    <div class="section-label">03 — Professional Experience</div>
    <div class="job">
      <div class="job-head">
        <span class="job-title">Mortgage Underwriter</span>
        <span class="job-dates">Nov 2014 – Present</span>
      </div>
      <div class="job-org">Veterans United</div>
      <ul class="bullets">
        <li>Underwrite VA mortgage loans in a heavily regulated financial services environment, developing direct, day-to-day fluency in the compliance, auditability, and data-isolation concerns that define finance-domain software.</li>
        <li>Operate across four integrated systems (Encompass, Blitzdocs, VU+, VA WebLGY) to process and track loan data reliably under strict compliance deadlines, identifying and resolving issues that span system boundaries rather than staying within one tool.</li>
        <li>Analyze and validate 10–15 complex data files daily against regulatory requirements, building systematic, repeatable approaches to document verification that reduced processing errors.</li>
        <li>Selected for an internal AI Development Pilot Program: evaluated AI-generated output against real underwriting cases and fed corrections back into the system, staying accountable for accuracy rather than trusting AI output at face value.</li>
        <li>Collaborate daily with cross-functional teams and third-party vendors under shifting priorities and incomplete information, driving issues to resolution without waiting for perfect instructions.</li>
      </ul>
    </div>
  </section>

  <section id="projects">
    <div class="section-label">04 — Relevant Projects</div>

    <div class="project">
      <div class="project-head">
        <span class="project-title">Virtual Pet — Desktop &amp; Full-Stack Web App</span>
        <span class="project-stack">C++17 / Win32 / GDI → React / Node.js / PostgreSQL</span>
      </div>
      <ul class="bullets small">
        <li>Built a native Windows desktop application with a teammate as a software engineering capstone: GDI-based rendering, WM_TIMER-driven stat decay, two minigames, and binary file I/O for save/load, working directly against the Win32 API without a game engine or framework.</li>
        <li>Independently rebuilt the application as a full-stack web app using React, Node.js, and PostgreSQL, implementing eight software design patterns across data persistence, game-state logic, and a REST API layer between client and server — full ownership of a feature end-to-end, from design through implementation.</li>
      </ul>
    </div>

    <div class="project">
      <div class="project-head">
        <span class="project-title">Mac Queue Monitor &amp; Automation Suite</span>
        <span class="project-stack">Python / AppleScript / Chrome DevTools</span>
      </div>
      <ul class="bullets small">
        <li>Identified a real, time-sensitive problem outside any assigned task and independently designed and shipped a monitoring tool that polls page state via AppleScript-injected JavaScript, triggering iMessage/SMS and macOS push notifications on status change.</li>
      </ul>
    </div>
  </section>

  <section id="education">
    <div class="section-label">05 — Education</div>
    <div class="edu-row">
      <div>
        <div class="edu-degree">B.S. in Computer Science</div>
        <div class="edu-school">Columbia College</div>
      </div>
      <div class="edu-date">Expected Spring 2028</div>
    </div>
    <div class="edu-row">
      <div>
        <div class="edu-degree">B.S. in Hospitality Management</div>
        <div class="edu-school">University of Missouri</div>
      </div>
      <div class="edu-date">Aug 2012</div>
    </div>
  </section>

</main>

<footer>
  <p>Morgan Williams — Columbia, MO — <a href="mailto:morgwilliams7@gmail.com">morgwilliams7@gmail.com</a></p>
</footer>

<script>
  // Scroll-spy for tab nav + reveal-on-scroll for sections
  const sections = document.querySelectorAll('main section');
  const tabs = document.querySelectorAll('nav.tabs a');

  const revealObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if(entry.isIntersecting){
        entry.target.classList.add('in-view');
      }
    });
  }, { threshold: 0.12 });
  sections.forEach(s => revealObserver.observe(s));

  const spyObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if(entry.isIntersecting){
        const id = entry.target.getAttribute('id');
        tabs.forEach(t => {
          t.classList.toggle('active', t.getAttribute('href') === '#' + id);
        });
      }
    });
  }, { rootMargin: '-40% 0px -50% 0px', threshold: 0 });
  sections.forEach(s => spyObserver.observe(s));
</script>

</body>
</html>
