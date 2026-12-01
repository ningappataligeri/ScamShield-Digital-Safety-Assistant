# ScamShield-Digital-Safety-Assistant

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ScamShield | Digital Safety Assistant</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, sans-serif;
  scroll-behavior: smooth;
}

body {
  background: #07111f;
  color: #f1f5f9;
}

header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 8%;
  background: #0b1728;
  border-bottom: 1px solid #1e334d;
  position: sticky;
  top: 0;
  z-index: 10;
}

.logo {
  color: #45c9ff;
  font-size: 25px;
  font-weight: bold;
}

nav a {
  color: #d5e2f0;
  text-decoration: none;
  margin-left: 22px;
  font-size: 14px;
}

nav a:hover {
  color: #45c9ff;
}

.hero {
  min-height: 480px;
  padding: 90px 8%;
  display: flex;
  align-items: center;
  background: linear-gradient(120deg, #0b1728, #102b46);
}

.hero-content {
  max-width: 720px;
}

.hero-tag {
  display: inline-block;
  padding: 8px 14px;
  border: 1px solid #2476a7;
  border-radius: 30px;
  color: #45c9ff;
  margin-bottom: 20px;
}

.hero h1 {
  font-size: 54px;
  margin-bottom: 20px;
}

.hero h1 span {
  color: #45c9ff;
}

.hero p {
  color: #a9bdd2;
  font-size: 17px;
  line-height: 1.8;
}

.btn {
  display: inline-block;
  padding: 13px 24px;
  background: #12a9e8;
  color: #04111e;
  border: none;
  border-radius: 8px;
  font-weight: bold;
  text-decoration: none;
  cursor: pointer;
  margin-top: 25px;
}

.btn:hover {
  background: #58d0ff;
}

.section {
  padding: 70px 8%;
}

.section-title {
  text-align: center;
  font-size: 32px;
  margin-bottom: 15px;
}

.section-description {
  text-align: center;
  color: #9cb1c7;
  margin-bottom: 35px;
  line-height: 1.7;
}

.checker-grid,
.features-grid,
.awareness-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 22px;
}

.card {
  background: #101e30;
  padding: 25px;
  border: 1px solid #203650;
  border-radius: 15px;
}

.card h3 {
  margin-bottom: 15px;
  color: #45c9ff;
}

.card p {
  color: #a9bdd2;
  line-height: 1.7;
}

.card textarea,
.card input,
.card select {
  width: 100%;
  padding: 14px;
  margin-top: 12px;
  border-radius: 8px;
  border: 1px solid #304963;
  background: #07111f;
  color: white;
  outline: none;
}

.card textarea {
  resize: vertical;
  min-height: 125px;
}

.card input:focus,
.card textarea:focus {
  border-color: #45c9ff;
}

.card .btn {
  width: 100%;
}

.result {
  margin-top: 18px;
  padding: 15px;
  border-radius: 9px;
  display: none;
  line-height: 1.7;
  overflow-wrap: anywhere;
}

.result.show {
  display: block;
}

.result.low {
  background: #14392d;
  border: 1px solid #2e9d68;
}

.result.medium {
  background: #44351b;
  border: 1px solid #c99b37;
}

.result.high {
  background: #451f29;
  border: 1px solid #e25265;
}

.features-grid {
  margin-top: 25px;
}

.feature-icon {
  font-size: 30px;
  margin-bottom: 15px;
}

.awareness-card {
  border-left: 3px solid #12a9e8;
}

footer {
  text-align: center;
  padding: 30px;
  background: #0b1728;
  color: #8ca4bc;
  border-top: 1px solid #203650;
}

footer span {
  color: #45c9ff;
}

@media (max-width: 700px) {
  header {
    flex-direction: column;
    gap: 15px;
  }

  nav a {
    margin: 0 7px;
    font-size: 12px;
  }

  .hero {
    padding: 65px 7%;
  }

  .hero h1 {
    font-size: 38px;
  }

  .section {
    padding: 50px 7%;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">🛡 ScamShield</div>
  <nav>
    <a href="#home">Home</a>
    <a href="#checkers">Scam Check</a>
    <a href="#awareness">Awareness</a>
    <a href="#about">About</a>
  </nav>
</header>

<section class="hero" id="home">
  <div class="hero-content">
    <div class="hero-tag">Digital Safety Assistant</div>
    <h1>Think Before You <span>Click.</span></h1>
    <p>
      Stay one step ahead of online scams. Check suspicious messages,
      links and job offers before trusting them.
      Protect yourself and your loved ones with ScamShield.
    </p>
    <a href="#checkers" class="btn">Start Scam Check →</a>
  </div>
</section>

<section class="section" id="checkers">
  <h2 class="section-title">Smart Scam Checkers</h2>
  <p class="section-description">
    Check suspicious content and learn its warning signs.
  </p>

  <div class="checker-grid">

    <!-- Message Checker -->
    <div class="card">
      <h3>📩 Message Checker</h3>
      <p>Paste a suspicious SMS, email or WhatsApp message.</p>
      <textarea id="messageInput"
        placeholder="Paste suspicious message here..."></textarea>
      <button class="btn" onclick="checkMessage()">Analyze Message</button>
      <div id="messageResult" class="result"></div>
    </div>

    <!-- Link Checker -->
    <div class="card">
      <h3>🔗 Link Checker</h3>
      <p>Check a website address for suspicious patterns.</p>
      <input id="linkInput" type="text"
        placeholder="https://example.com">
      <button class="btn" onclick="checkLink()">Check Link</button>
      <div id="linkResult" class="result"></div>
    </div>

    <!-- Job Checker -->
    <div class="card">
      <h3>💼 Job Scam Checker</h3>
      <p>Analyze a job offer for common warning signs.</p>
      <textarea id="jobInput"
        placeholder="Paste job offer details here..."></textarea>
      <button class="btn" onclick="checkJob()">Check Job Offer</button>
      <div id="jobResult" class="result"></div>
    </div>

  </div>
</section>

<section class="section" id="awareness">
  <h2 class="section-title">Scam Awareness</h2>
  <p class="section-description">
    Learn how common online scams work and how to stay safe.
  </p>

  <div class="awareness-grid">

    <div class="card awareness-card">
      <h3>🎣 Phishing Scam</h3>
      <p>Fake messages or websites that try to steal personal information.
      Avoid unknown links and verify the sender.</p>
    </div>

    <div class="card awareness-card">
      <h3>💰 Payment Scam</h3>
      <p>Fraudsters pretend to send or request money.
      Always verify transactions inside your official payment app.</p>
    </div>

    <div class="card awareness-card">
      <h3>💼 Job Scam</h3>
      <p>Fake jobs may promise high salaries or ask you to pay fees.
      Verify the employer through official sources.</p>
    </div>

    <div class="card awareness-card">
      <h3>🛒 Shopping Scam</h3>
      <p>Fake shopping websites may advertise unbelievable deals.
      Check reviews, seller details and secure payment options.</p>
    </div>

    <div class="card awareness-card">
      <h3>🎁 Lottery Scam</h3>
      <p>Fake prize messages may ask you to pay money to claim rewards.
      Never pay a fee for an unexpected prize.</p>
    </div>

    <div class="card awareness-card">
      <h3>👤 Identity Scam</h3>
      <p>Someone may impersonate a friend, company or official.
      Confirm their identity using a separate trusted contact method.</p>
    </div>

  </div>
</section>

<section class="section" id="about">
  <h2 class="section-title">About ScamShield</h2>
  <div class="card" style="max-width:850px; margin:auto;">
    <p>
      ScamShield is a digital safety awareness project designed to help
      people recognize possible online fraud. It checks messages,
      website links and job offers for common suspicious indicators
      and explains why they may need extra caution.
    </p>
    <br>
    <p>
      Our goal is to make digital safety easy, accessible and useful
      for everyone — students, parents, teachers and the general public.
    </p>
    <br>
    <p>
      <b>Note:</b> This prototype uses simple pattern-based checks.
      It cannot confirm whether something is genuine or fraudulent.
      Always independently verify suspicious communications.
    </p>
  </div>
</section>

<footer>
  <p>🛡 <span>ScamShield</span> — Think Before You Click.</p>
  <p style="margin-top:10px;">Digital Safety Assistant | Student Design Thinking Project</p>
</footer>

<script>
function showResult(elementId, risk, title, explanation, tips) {
  const box = document.getElementById(elementId);
  box.className = "result show " + risk;
  box.innerHTML = "<strong>" + title + "</strong><br>" +
    explanation + "<br><br><strong>Safety advice:</strong><br>" + tips;
}

function analyzeText(text, patterns) {
  let found = [];
  patterns.forEach(item => {
    if (item.pattern.test(text)) {
      found.push(item.label);
    }
  });
  return found;
}

// Message Checker
function checkMessage() {
  const text = document.getElementById("messageInput").value.trim();

  if (!text) {
    alert("Please paste a message first.");
    return;
  }

  const patterns = [
    {pattern: /otp|verification code/i, label: "Requests for a verification code"},
    {pattern: /urgent|immediately|act now|within \d+ hours/i, label: "Urgent pressure"},
    {pattern: /click here|click the link|open this link/i, label: "Link-click instructions"},
    {pattern: /won|winner|prize|lottery|reward/i, label: "Unexpected prize or reward"},
    {pattern: /bank account|account blocked|account suspended/i, label: "Bank or account threat"},
    {pattern: /send money|transfer money|pay now/i, label: "Payment request"},
    {pattern: /password|verify your account|login details/i, label: "Account or login information request"}
  ];

  const found = analyzeText(text, patterns);

  if (found.length >= 3) {
    showResult("messageResult", "high",
      "⚠️ High number of warning signs",
      "This message contains several suspicious indicators: " + found.join(", "),
      "Do not click links or share private information. Verify using the official app or website.");
  } else if (found.length >= 1) {
    showResult("messageResult", "medium",
      "⚠️ Some warning signs found",
      "Possible warning signs: " + found.join(", "),
      "Verify the sender independently before taking action.");
  } else {
    showResult("messageResult", "low",
      "ℹ️ No common warning patterns detected",
      "Our basic checker did not detect common warning phrases.",
      "This does not mean the message is genuine. Check the sender and verify independently.");
  }
}

// Link Checker
function checkLink() {
  const text = document.getElementById("linkInput").value.trim();

  if (!text) {
    alert("Please enter a website link.");
    return;
  }

  let warnings = [];

  try {
    const url = new URL(text.startsWith("http") ? text : "https://" + text);
    const host = url.hostname.toLowerCase();

    if (url.protocol !== "https:") warnings.push("Not using HTTPS");
    if (host.includes("@")) warnings.push("Contains unusual @ symbol");
    if (/(\d{1,3}\.){3}\d{1,3}/.test(host)) warnings.push("Uses an IP address as domain");
    if (host.split(".").length > 4) warnings.push("Many subdomains");
    if (host.includes("xn--")) warnings.push("Encoded domain name (punycode)");
    if (host.length > 50) warnings.push("Unusually long domain");
    if (/[^\w.-]/.test(host)) warnings.push("Unusual characters in domain");
    if (/(login|verify|secure|update|account|bank)/i.test(host))
      warnings.push("Words often used in impersonation links");

    if (warnings.length >= 2) {
      showResult("linkResult", "high",
        "⚠️ Multiple suspicious link indicators",
        warnings.join("; "),
        "Avoid opening this link. Navigate to the official website by typing its address yourself.");
    } else if (warnings.length === 1) {
      showResult("linkResult", "medium",
        "⚠️ One warning sign found",
        warnings.join("; "),
        "Verify the domain independently. HTTPS alone does not prove a site is trustworthy.");
    } else {
      showResult("linkResult", "low",
        "ℹ️ No common link warning signs detected",
        "No obvious suspicious pattern was found in the entered URL.",
        "This is not a safety guarantee. The website could still be fraudulent.");
    }

  } catch (error) {
    showResult("linkResult", "high",
      "⚠️ Invalid website address",
      "The entered text could not be parsed as a valid URL.",
      "Check the website address carefully before using it.");
  }
}

// Job Scam Checker
function checkJob() {
  const text = document.getElementById("jobInput").value.trim();

  if (!text) {
    alert("Please paste job details first.");
    return;
  }

  const patterns = [
    {pattern: /registration fee|processing fee|pay.*fee|deposit.*job/i, label: "Requests payment for employment"},
    {pattern: /guaranteed job|100% placement|sure job/i, label: "Guaranteed job claim"},
    {pattern: /no interview|without interview/i, label: "No interview required"},
    {pattern: /earn \₹?\d+|salary \₹?\d{5,}|easy money/i, label: "Unrealistic earning claim"},
    {pattern: /urgent hiring|limited vacancies|apply immediately/i, label: "Pressure to apply quickly"},
    {pattern: /bank details|otp|password/i, label: "Sensitive information request"}
  ];

  const found = analyzeText(text, patterns);

  if (found.length >= 3) {
    showResult("jobResult", "high",
      "⚠️ Multiple job offer warning signs",
      found.join("; "),
      "Do not pay recruitment fees or share OTPs/passwords. Verify the employer through official channels.");
  } else if (found.length >= 1) {
    showResult("jobResult", "medium",
      "⚠️ Possible job offer warning signs",
      found.join("; "),
      "Research the company and independently confirm the job details before proceeding.");
  } else {
    showResult("jobResult", "low",
      "ℹ️ No common job warning patterns detected",
      "The checker found no common suspicious phrases.",
      "Always verify the company and job offer. A clean result is not proof of legitimacy.");
  }
}
</script>

</body>
</html>
