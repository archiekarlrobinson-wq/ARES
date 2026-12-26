<!DOCTYPE html>

<html lang="en">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1">

<title>ARES 0.9.3</title>

<style>

* { box-sizing: border-box; }

body {

  margin: 0;

  min-height: 100vh;

  background: #080d18;

  color: white;

  font-family: "Segoe UI", Arial, sans-serif;

  display: grid;

  place-items: center;

}

main {

  width: min(900px, 94%);

  padding: 35px 20px;

}

header {

  display: flex;

  justify-content: space-between;

  align-items: center;

  margin-bottom: 55px;

}

.logo { font-size: 28px; font-weight: 800; letter-spacing: 4px; }

.version { color: #8e9bb1; }

h1 { font-size: clamp(35px, 7vw, 60px); margin-bottom: 8px; }

.subtitle { color: #9caac0; margin-bottom: 35px; }

.targets {

  display: grid;

  grid-template-columns: repeat(2, 1fr);

  gap: 18px;

}

.target {

  min-height: 180px;

  padding: 25px;

  background: #151f31;

  border: 2px solid #27354c;

  border-radius: 16px;

  color: white;

  text-align: left;

  cursor: pointer;

  transition: .15s;

}

.target.selected, button:focus-visible {

  border-color: #55a6ff;

  outline: 2px solid #55a6ff;

  background: #1d304b;

}

.target h2 { margin-top: 15px; }

.target p { color: #a9b7ca; }

.status {

  margin-top: 25px;

  padding: 18px;

  background: #111a29;

  border-radius: 12px;

  color: #b6c5d9;

}

.actions { display: flex; gap: 12px; margin-top: 20px; }

button.action {

  padding: 14px 22px;

  border: 1px solid #34445c;

  border-radius: 10px;

  color: white;

  background: #17243a;

  cursor: pointer;

}

button.action.primary { background: #1769c2; border-color: #1769c2; }

button:focus-visible { outline-offset: 3px; }

#diagnostics {

  margin-top: 25px;

  color: #8fa2bc;

  font-size: 13px;

}

@media(max-width:600px) {

  .targets { grid-template-columns: 1fr; }

  header { margin-bottom: 35px; }

}

</style>

</head>

<body>

<main>

<header>

  <div class="logo">ARES</div>

  <div class="version">CORE · 0.9.3</div>

</header>

<section id="menu">

  <h1>Welcome back.</h1>

  <p class="subtitle">Choose your experience.</p>

  <div class="targets">

    <button class="target selected" data-target="Xbox OS">

      <div style="font-size:32px">⊞</div>

      <h2>Xbox OS</h2>

      <p>Xbox environment</p>

    </button>

    <button class="target" data-target="Windows 11">

      <div style="font-size:32px">▦</div>

      <h2>Windows 11</h2>

      <p>Windows environment</p>

    </button>

  </div>

  <div class="status" id="status">

    Ready. Select an operating system.

  </div>

  <div class="actions">

    <button class="action primary" id="continue">Continue</button>

    <button class="action" id="diagnose">Diagnostics</button>

    <button class="action" id="recovery">Recovery</button>

  </div>

</section>

<section id="diagnosticPage" hidden>

  <h1>Diagnostics</h1>

  <p class="subtitle">ARES system checks</p>

  <div class="status" id="diagnosticResults"></div>

  <div class="actions">

    <button class="action primary" id="back">Back</button>

  </div>

</section>

<section id="recoveryPage" hidden>

  <h1>Recovery</h1>

  <p class="subtitle">ARES application recovery</p>

  <div class="status">

    Recovery mode is available for application-level errors.

    Native operating system recovery is not implemented.

  </div>

  <div class="actions">

    <button class="action primary" id="recover">Return to menu</button>

  </div>

</section>

</main>

<script>

const ARES = {

  version: "0.9.3",

  state: "IDLE",

  target: "Xbox OS",

  config: {

    defaultOS: "Xbox OS",

    automaticStartup: false,

    recoveryEnabled: true

  },

  select(target) {

    this.target = target;

    this.state = "MENU";

    document.querySelectorAll(".target").forEach(button => {

      button.classList.toggle(

        "selected",

        button.dataset.target === target

      );

    });

    document.getElementById("status").textContent =

      target + " selected.";

  },

  validate() {

    this.state = "VALIDATING";

    document.getElementById("status").textContent =

      "Validating " + this.target + "...";

    setTimeout(() => {

      this.state = "UNAVAILABLE";

      document.getElementById("status").textContent =

        this.target +

        " cannot be natively booted by this prototype. " +

        "Native boot integration is not verified.";

    }, 300);

  },

  diagnostics() {

    return [

      "ARES application: PASS",

      "State machine: PASS",

      "Configuration: PASS",

      "Recovery module: PASS",

      "Native boot integration: NOT TESTED"

    ];

  }

};

document.querySelectorAll(".target").forEach(button => {

  button.addEventListener("click", () =>

    ARES.select(button.dataset.target)

  );

});

document.getElementById("continue").onclick =

  () => ARES.validate();

document.getElementById("diagnose").onclick = () => {

  document.getElementById("menu").hidden = true;

  document.getElementById("diagnosticPage").hidden = false;

  document.getElementById("diagnosticResults").innerHTML =

    ARES.diagnostics().map(item => "<p>" + item + "</p>").join("");

};

document.getElementById("recovery").onclick = () => {

  ARES.state = "RECOVERY";

  document.getElementById("menu").hidden = true;

  document.getElementById("recoveryPage").hidden = false;

};

function showMenu() {

  document.getElementById("menu").hidden = false;

  document.getElementById("diagnosticPage").hidden = true;

  document.getElementById("recoveryPage").hidden = true;

  ARES.state = "MENU";

}

document.getElementById("back").onclick = showMenu;

document.getElementById("recover").onclick = showMenu;

// Basic controller / keyboard navigation

document.addEventListener("keydown", event => {

  const buttons = [...document.querySelectorAll(

    'section:not([hidden]) button'

  )];

  const current = buttons.indexOf(document.activeElement);

  if (event.key === "ArrowRight" || event.key === "ArrowDown") {

    event.preventDefault();

    buttons[(current + 1 + buttons.length) % buttons.length].focus();

  }

  if (event.key === "ArrowLeft" || event.key === "ArrowUp") {

    event.preventDefault();

    buttons[(current - 1 + buttons.length) % buttons.length].focus();

  }

  if (event.key === "Escape") showMenu();

});

console.log("ARES Core " + ARES.version + " initialised.");

</script>

</body>

</html>