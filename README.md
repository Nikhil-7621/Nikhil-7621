<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Nikhil Pathak</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      max-width: 700px;
      margin: 30px auto;
      padding: 0 16px;
      background: #fff;
      color: #222;
      line-height: 1.5;
    }
    body.dark { background: #1e1e1e; color: #ddd; }
    h1 { margin-bottom: 4px; }
    .sub { color: #666; margin-top: 0; }
    hr { border: none; border-top: 1px solid #ccc; margin: 20px 0; }
    button {
      padding: 6px 12px;
      cursor: pointer;
      border: 1px solid #999;
      background: #f2f2f2;
      border-radius: 4px;
      margin-right: 6px;
    }
    body.dark button { background: #333; color: #ddd; border-color: #555; }
    .skill {
      display: inline-block;
      border: 1px solid #aaa;
      padding: 3px 8px;
      margin: 3px;
      border-radius: 3px;
      font-size: 14px;
    }
    .skill.hidden { display: none; }
    .project {
      border-left: 3px solid #4a90d9;
      padding-left: 10px;
      margin-bottom: 14px;
    }
    .project a { color: #1a6fc4; }
    body.dark .project a { color: #7ab8ff; }
    .collapse-body { display: none; margin-top: 8px; }
    .collapse-body.open { display: block; }
    #counter { font-size: 14px; color: #888; }
    footer { font-size: 13px; color: #888; margin-top: 30px; }
  </style>
</head>
<body>

  <h1>Nikhil Pathak</h1>
  <p class="sub">B.Tech CSE, K.R. Mangalam University, Gurugram (2024-28)</p>

  <button id="themeBtn">Toggle dark mode</button>
  <span id="counter"></span>

  <hr>

  <h3>About me</h3>
  <p>
    I'm a first year CSE student. I'm learning web development, Java, Python and Linux right now.
    I'm still a beginner, so this page is a place where I keep track of what I'm learning.
  </p>
  <p>Interested in: <em>[Full-Stack / Cybersecurity / AI-ML / Data Science]</em></p>

  <h3>Skills</h3>
  <p>Click a filter to see skills by category:</p>
  <div>
    <button data-filter="all">All</button>
    <button data-filter="web">Web</button>
    <button data-filter="lang">Languages</button>
    <button data-filter="tool">Tools</button>
  </div>
  <div id="skills" style="margin-top:10px;">
    <span class="skill" data-cat="web">HTML</span>
    <span class="skill" data-cat="web">CSS</span>
    <span class="skill" data-cat="web">JavaScript (learning)</span>
    <span class="skill" data-cat="lang">Python (beginner)</span>
    <span class="skill" data-cat="lang">Java (learning)</span>
    <span class="skill" data-cat="lang">Bash</span>
    <span class="skill" data-cat="tool">Git</span>
    <span class="skill" data-cat="tool">GitHub</span>
    <span class="skill" data-cat="tool">VS Code</span>
    <span class="skill" data-cat="tool">Linux terminal</span>
    <span class="skill" data-cat="tool">Postman</span>
  </div>

  <h3>Projects</h3>
  <div class="project">
    <strong>Web development practice</strong><br>
    Small HTML and CSS pages, mostly practice for layouts and styling.<br>
    <a href="https://github.com/Nikhil-7621/webdev" target="_blank">github.com/Nikhil-7621/webdev</a>
  </div>
  <div class="project">
    <strong>CSE103 Lab 3</strong><br>
    Git workflow, calling an API, and writing Markdown docs.<br>
    <a href="https://github.com/Nikhil-7621/cse103-lab-LAB3" target="_blank">github.com/Nikhil-7621/cse103-lab-LAB3</a>
  </div>

  <h3>Currently working on</h3>
  <button id="toggleMore">Show / hide details</button>
  <div class="collapse-body" id="moreInfo">
    <ul>
      <li>Learning JavaScript basics (events, DOM)</li>
      <li>Semester 1 lab work</li>
      <li>Trying to solve one small problem every day</li>
    </ul>
  </div>

  <h3>Contact</h3>
  <p>
    Email: <em>[your email]</em><br>
    LinkedIn: <em>[your LinkedIn URL]</em><br>
    GitHub: <a href="https://github.com/Nikhil-7621" target="_blank">Nikhil-7621</a>
  </p>

  <footer>Made with HTML, CSS and a little JavaScript.</footer>

  <script>
    // dark mode toggle
    const themeBtn = document.getElementById("themeBtn");
    themeBtn.addEventListener("click", function () {
      document.body.classList.toggle("dark");
    });

    // skill filter
    const filterBtns = document.querySelectorAll("[data-filter]");
    const skills = document.querySelectorAll(".skill");
    filterBtns.forEach(function (btn) {
      btn.addEventListener("click", function () {
        const f = btn.getAttribute("data-filter");
        skills.forEach(function (s) {
          if (f === "all" || s.getAttribute("data-cat") === f) {
            s.classList.remove("hidden");
          } else {
            s.classList.add("hidden");
          }
        });
      });
    });

    // collapsible section
    document.getElementById("toggleMore").addEventListener("click", function () {
      document.getElementById("moreInfo").classList.toggle("open");
    });

    // small visit counter using a variable (resets on reload)
    let clicks = 0;
    document.body.addEventListener("click", function () {
      clicks++;
      document.getElementById("counter").textContent = "Clicks on this page: " + clicks;
    });
  </script>

</body>
</html>
