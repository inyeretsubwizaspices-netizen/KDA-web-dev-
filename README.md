<!-- KDA Solution - School System
Single-file HTML + CSS + JS
Colors: cream & black

Open this file in a browser to preview. Edit as needed.
-->
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>KDA Solution — School Management System</title>
  <meta name="description" content="KDA Solution - modern, simple school management system for administrators, teachers and students." />
  <style>
    :root{
      --cream: #F5F0E6;
      --black: #0B0B0B;
      --muted: #7a746f;
      --accent: #a07c4a;
      --glass: rgba(255,255,255,0.6);
      --radius: 12px;
      --max-width: 1100px;
      font-family: Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      background: linear-gradient(180deg,var(--cream), #fff);
      color:var(--black);
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.45;
      padding:30px 20px;
      display:flex;
      justify-content:center;
    }
    .container{width:100%;max-width:var(--max-width)}

    /* NAV */
    header{display:flex;justify-content:space-between;align-items:center;padding:18px 0}
    .brand{display:flex;align-items:center;gap:12px}
    .logo{width:52px;height:52px;border-radius:10px;background:var(--black);display:flex;align-items:center;justify-content:center;color:var(--cream);font-weight:700;font-size:18px}
    nav{display:flex;gap:18px;align-items:center}
    nav a{color:var(--black);text-decoration:none;font-weight:600}
    .cta{padding:10px 16px;border-radius:10px;background:var(--black);color:var(--cream);text-decoration:none;font-weight:700}
    .hero{display:grid;grid-template-columns:1fr 420px;gap:32px;align-items:center;margin-top:18px}

    .hero-card{background:rgba(11,11,11,0.03);padding:28px;border-radius:18px;box-shadow:0 6px 20px rgba(11,11,11,0.06)}
    h1{font-size:30px;margin:0 0 10px}
    p.lead{margin:0 0 18px;color:var(--muted)}
    .features-list{display:flex;gap:10px;flex-wrap:wrap}
    .feature-pill{background:var(--cream);border:1px solid rgba(11,11,11,0.06);padding:8px 12px;border-radius:999px;font-weight:600}

    /* Mock login/dashboard */
    .mock-frame{background:linear-gradient(180deg,rgba(255,255,255,0.8),rgba(255,255,255,0.6));padding:18px;border-radius:14px;border:1px solid rgba(11,11,11,0.06)}
    .dashboard{display:grid;grid-template-columns:1fr 1fr;gap:12px}
    .card{background:var(--cream);padding:12px;border-radius:10px}

    /* How it works */
    .how{display:flex;gap:18px;margin-top:28px;align-items:center}
    .steps{display:flex;flex-direction:column;gap:12px}
    .step{display:flex;gap:12px;align-items:flex-start}
    .step .num{width:36px;height:36px;border-radius:10px;background:var(--black);color:var(--cream);display:flex;align-items:center;justify-content:center;font-weight:700}

    /* Pricing & contact */
    .grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:14px;margin-top:28px}
    .plan{padding:18px;border-radius:14px;background:rgba(11,11,11,0.03);min-height:160px}

    footer{margin-top:40px;padding:22px 0;border-top:1px solid rgba(11,11,11,0.06);display:flex;justify-content:space-between;align-items:center}

    /* Responsive */
    @media (max-width:980px){
      .hero{grid-template-columns:1fr}
      .grid-3{grid-template-columns:1fr}
      .dashboard{grid-template-columns:1fr}
    }

    /* Form */
    .form-row{display:flex;gap:12px}
    input,textarea,button{font:inherit}
    input,textarea{padding:10px;border-radius:8px;border:1px solid rgba(11,11,11,0.08);width:100%}
    textarea{min-height:100px}
    .btn{background:var(--black);color:var(--cream);border-radius:10px;padding:10px 14px;border:none;font-weight:700}

    /* small helpers */
    .muted{color:var(--muted);font-size:14px}
    .center{display:flex;align-items:center;justify-content:center}
    .gap{height:18px}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <div class="logo">KDA</div>
        <div>
          <div style="font-weight:800">KDA Solution</div>
          <div class="muted" style="font-size:13px">School Management System</div>
        </div>
      </div>
      <nav>
        <a href="#home">Home</a>
        <a href="#features">Features</a>
        <a href="#how">How it Works</a>
        <a href="#pricing">Pricing</a>
        <a href="#contact">Contact</a>
        <a class="cta" href="#login">Get Started</a>
      </nav>
    </header>

    <main>
      <section id="home" class="hero">
        <div class="hero-card">
          <h1>Manage your school the simple way</h1>
          <p class="lead">KDA Solution provides a clean, secure and easy-to-use school management platform for administrators, teachers and students — attendance, grades, timetable, communication and reports in one place.</p>

          <div class="features-list">
            <div class="feature-pill">Attendance</div>
            <div class="feature-pill">Gradebook</div>
            <div class="feature-pill">Timetable</div>
            <div class="feature-pill">Parent Portal</div>
            <div class="feature-pill">Reports</div>
          </div>

          <div style="margin-top:18px;display:flex;gap:12px">
            <a class="btn" href="#contact">Request Demo</a>
            <a style="text-decoration:none;padding:10px 14px;border-radius:10px;border:1px solid rgba(11,11,11,0.06);font-weight:700" href="#pricing">See Pricing</a>
          </div>

          <div class="gap"></div>

          <div class="muted">Built for K-12 schools and small colleges — secure, GDPR-ready and cloud-hosted.</div>
        </div>

        <aside class="mock-frame">
          <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px">
            <div style="font-weight:800">Dashboard Preview</div>
            <div class="muted">Admin view</div>
          </div>

          <div class="dashboard">
            <div class="card">
              <div style="font-weight:700">Today: 532</div>
              <div class="muted">Active students</div>
            </div>
            <div class="card">
              <div style="font-weight:700">12</div>
              <div class="muted">New messages</div>
            </div>
          </div>

          <div style="height:12px"></div>

          <div style="display:flex;gap:10px;align-items:center">
            <div style="flex:1">
              <div style="font-size:13px;font-weight:700">Recent announcements</div>
              <div class="muted" style="font-size:13px">Parent-teacher meeting on Friday • Exam schedule released</div>
            </div>
            <div style="width:80px;text-align:right">
              <div class="muted" style="font-size:12px">v1.0</div>
            </div>
          </div>
        </aside>
      </section>

      <section id="features" class="how">
        <div style="flex:1">
          <h2 style="margin:0 0 8px">Key Features</h2>
          <p class="muted">Everything you need to run a school: from enrolment to report cards.</p>

          <div class="steps">
            <div class="step">
              <div class="num">1</div>
              <div>
                <div style="font-weight:700">Student & Staff Management</div>
                <div class="muted">Organize profiles, contact info, roles, and access permissions.</div>
              </div>
            </div>

            <div class="step">
              <div class="num">2</div>
              <div>
                <div style="font-weight:700">Attendance & Timetabling</div>
                <div class="muted">Quickly record attendance, generate registers and publish timetables.</div>
              </div>
            </div>

            <div class="step">
              <div class="num">3</div>
              <div>
                <div style="font-weight:700">Assessment & Reports</div>
                <div class="muted">Flexible gradebook, term reports, transcripts and analytics.</div>
              </div>
            </div>
          </div>
        </div>

        <div style="width:380px">
          <div style="background:linear-gradient(180deg,var(--cream),#fff);padding:16px;border-radius:12px;border:1px solid rgba(11,11,11,0.04)">
            <div style="font-weight:800;margin-bottom:6px">Why schools love KDA</div>
            <ul style="margin:0;padding-left:18px" class="muted">
              <li>Low setup cost & cloud backups</li>
              <li>Role-based access for staff</li>
              <li>Parent & student portals</li>
            </ul>
          </div>
        </div>
      </section>

      <section id="how" style="margin-top:22px">
        <h2 style="margin-bottom:10px">How it works</h2>
        <p class="muted">A quick workflow from enrolment to graduation.</p>
        <div style="display:flex;gap:12px;margin-top:12px;flex-wrap:wrap">
          <div style="flex:1;min-width:220px" class="hero-card">
            <div style="font-weight:800">1. Setup school</div>
            <div class="muted">Create classes, terms, subjects and assign teachers in minutes.</div>
          </div>

          <div style="flex:1;min-width:220px" class="hero-card">
            <div style="font-weight:800">2. Enrol students</div>
            <div class="muted">Use online forms or manual entry. Parent contact details stored securely.</div>
          </div>

          <div style="flex:1;min-width:220px" class="hero-card">
            <div style="font-weight:800">3. Run assessments</div>
            <div class="muted">Teachers enter marks, generate reports and share digitally.</div>
          </div>
        </div>
      </section>

      <section id="pricing">
        <h2 style="margin-top:24px">Pricing</h2>
        <div class="grid-3">
          <div class="plan">
            <div style="font-weight:800">Starter</div>
            <div class="muted">Small schools</div>
            <div style="margin-top:8px;font-weight:800;font-size:20px">$49/mo</div>
            <div class="muted" style="margin-top:10px">Up to 300 students, basic support, core features.</div>
          </div>

          <div class="plan">
            <div style="font-weight:800">Standard</div>
            <div class="muted">Most popular</div>
            <div style="margin-top:8px;font-weight:800;font-size:20px">$129/mo</div>
            <div class="muted" style="margin-top:10px">Unlimited students, priority support, analytics.</div>
          </div>

          <div class="plan">
            <div style="font-weight:800">Enterprise</div>
            <div class="muted">Custom</div>
            <div style="margin-top:8px;font-weight:800;font-size:20px">Contact us</div>
            <div class="muted" style="margin-top:10px">On-prem options, SSO, dedicated account manager.</div>
          </div>
        </div>
      </section>

      <section id="contact" style="margin-top:22px">
        <h2>Contact & Request a Demo</h2>
        <div style="display:grid;grid-template-columns:1fr 320px;gap:18px;margin-top:12px">
          <div class="hero-card">
            <form id="contactForm">
              <div style="margin-bottom:10px">
                <label for="name">Full name</label>
                <input id="name" name="name" placeholder="Your full name" required />
              </div>
              <div style="margin-bottom:10px">
                <label for="email">Email</label>
                <input id="email" name="email" placeholder="you@example.com" required />
              </div>
              <div style="margin-bottom:10px">
                <label for="message">Message</label>
                <textarea id="message" name="message" placeholder="Tell us about your school or request" required></textarea>
              </div>
              <div style="display:flex;gap:8px;align-items:center">
                <button class="btn" type="submit">Send request</button>
                <div class="muted" style="font-size:13px">We respond within 24 hours</div>
              </div>
            </form>
          </div>

          <aside style="background:var(--cream);padding:16px;border-radius:12px">
            <div style="font-weight:800">KDA Solution</div>
            <div class="muted">Email: info@kdasolution.example</div>
            <div class="muted">Phone: +1 (555) 123-4567</div>
            <div style="height:8px"></div>
            <div class="muted">Address: 123 Education Ave, City</div>
          </aside>
        </div>
      </section>

      <footer>
        <div class="muted">© <span id="year"></span> KDA Solution — All rights reserved</div>
        <div class="muted">Made with care • Privacy • Terms</div>
      </footer>
    </main>
  </div>

  <script>
    // small interactive bits
    document.getElementById('year').textContent = new Date().getFullYear();

    // fake contact form handler
    document.getElementById('contactForm').addEventListener('submit', function(e){
      e.preventDefault();
      const name = document.getElementById('name').value;
      const email = document.getElementById('email').value;
      alert('Thanks, ' + (name || 'there') + '! Your demo request has been recorded. We will reach out to ' + (email || 'your email') + '.');
      this.reset();
    });

    // Smooth anchor scroll
    document.querySelectorAll('a[href^="#"]').forEach(a=>{
      a.addEventListener('click', function(e){
        const target = document.querySelector(this.getAttribute('href'));
        if(target){
          e.preventDefault();
          target.scrollIntoView({behavior:'smooth',block:'start'});
        }
      });
    });
  </script>
</body>
</html># KDA-web-dev-
