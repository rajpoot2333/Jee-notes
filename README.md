<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pr's JEE Notes</title>

<style>
body{
  font-family: Arial, sans-serif;
  margin:0;
  background:#f4f7ff;
  color:#222;
}

header{
  background:#1e3a8a;
  color:white;
  padding:20px;
  text-align:center;
}

nav{
  background:#2563eb;
  padding:10px;
  text-align:center;
}

nav a{
  color:white;
  margin:0 15px;
  text-decoration:none;
  font-weight:bold;
}

.hero{
  padding:40px;
  text-align:center;
  background:white;
}

.container{
  padding:20px;
  max-width:1000px;
  margin:auto;
}

.card{
  background:white;
  padding:20px;
  margin:20px 0;
  border-radius:12px;
  box-shadow:0 4px 10px rgba(0,0,0,0.1);
}

.card h2{
  color:#1e3a8a;
}

button{
  background:#2563eb;
  color:white;
  border:none;
  padding:10px 18px;
  border-radius:6px;
  cursor:pointer;
  font-size:16px;
}

button:hover{
  background:#1e40af;
}

footer{
  text-align:center;
  padding:15px;
  background:#1e3a8a;
  color:white;
  margin-top:30px;
}

/* Dark mode */
.dark{
  background:#111;
  color:#eee;
}

.dark .card{
  background:#1e1e1e;
}

.dark header, .dark nav, .dark footer{
  background:#000;
}
</style>
</head>

<body>

<header>
  <h1>📚 Pr's JEE Study Notes</h1>
  <p>Your Free IIT JEE Preparation Hub 🚀</p>
</header>

<nav>
  <a href="#">Home</a>
  <a href="#physics">Physics</a>
  <a href="#chemistry">Chemistry</a>
  <a href="#maths">Maths</a>
  <a href="#planner">Planner</a>
  <a href="#tips">Tips</a>
</nav>

<div class="hero">
  <h2>Crack IIT JEE with Smart Study 💡</h2>
  <p>Notes • PYQs • Formula Sheets • Tips</p>
  <button onclick="toggleDark()">🌙 Dark Mode</button>
</div>

<div class="container">

  <div class="card" id="physics">
    <h2>⚡ Physics Notes</h2>
    <p>Concepts, derivations & important formulas</p>
    <button>Download Notes</button>
  </div>

  <div class="card" id="chemistry">
    <h2>🧪 Chemistry Notes</h2>
    <p>Reactions, mechanisms & shortcuts</p>
    <button>Download Notes</button>
  </div>

  <div class="card" id="maths">
    <h2>📐 Mathematics Notes</h2>
    <p>Concepts, tricks & solved examples</p>
    <button>Download Notes</button>
  </div>

  <div class="card" id="planner">
    <h2>📅 Study Planner</h2>
    <p>Daily and weekly study plans for JEE</p>
    <button>View Planner</button>
  </div>

  <div class="card" id="tips">
    <h2>🧠 Exam Tips & Tricks</h2>
    <p>Time management, strategy & common mistakes</p>
    <button>Read Tips</button>
  </div>

</div>

<footer>
  <p>© 2026 Pr's JEE Notes | Made for JEE Aspirants ❤️</p>
</footer>

<script>
function toggleDark(){
  document.body.classList.toggle("dark");
}
</script>

</body>
</html>
