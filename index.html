<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ONLINE DICE — Color Dice Rolls</title>
  <style>
    :root {
      --bg-top: #3b1468;
      --bg-mid: #1a2448;
      --bg-bot: #0b2433;
      --card: rgba(255, 255, 255, 0.08);
      --border: rgba(255, 255, 255, 0.16);
      --text: #ffffff;
      --muted: #d7d3e8;
      --green: #27a844;
      --green-hover: #2ec251;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      color: var(--text);
      background:
        radial-gradient(circle at 20% 15%, rgba(168, 85, 247, 0.35), transparent 45%),
        radial-gradient(circle at 80% 75%, rgba(20, 184, 166, 0.25), transparent 45%),
        linear-gradient(180deg, var(--bg-top) 0%, var(--bg-mid) 52%, var(--bg-bot) 100%);
      display: flex;
      justify-content: center;
      padding: 24px 16px 48px;
    }

    .app {
      width: 100%;
      max-width: 440px;
      text-align: center;
    }

    .topbar {
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
      margin-bottom: 18px;
    }

    .topbar h1 {
      margin: 0;
      font-size: 1.55rem;
      letter-spacing: 0.08em;
      font-weight: 800;
    }

    .badge {
      position: absolute;
      right: 0;
      background: #6d89e8;
      color: #fff;
      font-size: 0.72rem;
      font-weight: 700;
      padding: 6px 10px;
      border-radius: 10px;
    }

    h2 {
      margin: 6px 0 18px;
      font-size: 1.45rem;
      font-weight: 700;
    }

    .controls {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 14px;
      margin-bottom: 20px;
      display: grid;
      gap: 12px;
      text-align: left;
    }

    .row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    label {
      font-size: 0.95rem;
      color: var(--muted);
    }

    select {
      background: #ffffff;
      color: #111827;
      border: none;
      border-radius: 8px;
      padding: 7px 12px;
      font-size: 0.95rem;
      font-weight: 700;
      cursor: pointer;
    }

    .dice-grid {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 14px;
      margin: 18px 0 22px;
    }

    .die {
      width: 78px;
      height: 78px;
      border-radius: 16px;
      background: #777b82;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 800;
      font-size: 0.92rem;
      color: #fff;
      text-shadow: 0 1px 3px rgba(0, 0, 0, 0.55);
      box-shadow: inset 0 2px 6px rgba(255, 255, 255, 0.2), 0 8px 18px rgba(0, 0, 0, 0.35);
      transition: transform 0.18s ease, background-color 0.2s ease;
    }

    .die.rolling {
      transform: scale(0.92) rotate(6deg);
    }

    .dot {
      width: 14px;
      height: 14px;
      border-radius: 50%;
      background: #fff;
    }

    .roll-btn {
      width: 220px;
      max-width: 100%;
      padding: 15px 24px;
      border: none;
      border-radius: 12px;
      background: var(--green);
      color: #fff;
      font-size: 1.15rem;
      font-weight: 700;
      cursor: pointer;
      box-shadow: 0 0 24px rgba(39, 168, 68, 0.45);
      transition: background 0.15s ease, transform 0.1s ease;
    }

    .roll-btn:hover { background: var(--green-hover); }
    .roll-btn:active { transform: scale(0.97); }

    .result {
      margin-top: 22px;
      font-size: 1.25rem;
      font-weight: 800;
      color: #facc15;
      min-height: 1.8em;
    }

    .meta {
      margin-top: 8px;
      font-size: 0.88rem;
      color: var(--muted);
    }

    .palette {
      margin-top: 12px;
      font-style: italic;
      font-size: 0.95rem;
      line-height: 1.5;
    }

    .c-red { color: #ef4444; font-weight: 700; }
    .c-green { color: #22c55e; font-weight: 700; }
    .c-blue { color: #3b82f6; font-weight: 700; }
    .c-yellow { color: #facc15; font-weight: 700; }
    .c-purple { color: #a855f7; font-weight: 700; }
    .c-orange { color: #f97316; font-weight: 700; }
  </style>
</head>
<body>
  <main class="app">
    <div class="topbar">
      <h1>ONLINE DICE</h1>
      <span class="badge">DICE</span>
    </div>

    <h2>Color Dice Rolls</h2>

    <section class="controls">
      <div class="row">
        <label for="diceCount">Nombre de dés :</label>
        <select id="diceCount">
          <option value="1">1</option>
          <option value="2" selected>2</option>
          <option value="3">3</option>
          <option value="4">4</option>
          <option value="5">5</option>
          <option value="6">6</option>
        </select>
      </div>

      <div class="row">
        <label for="targetColor">Choisit ta couleur :</label>
        <select id="targetColor">
          <option value="blue">Bleu</option>
          <option value="green">Vert</option>
          <option value="red">Rouge</option>
          <option value="yellow">Jaune</option>
          <option value="purple">Violet</option>
          <option value="orange">Orange</option>
        </select>
      </div>
    </section>

    <div class="dice-grid" id="diceGrid"></div>

    <button class="roll-btn" id="rollBtn" type="button">Roll Dice</button>

    <div class="result" id="result">Result: —</div>
    <div class="meta" id="turnInfo">Tour : 0</div>

    <div class="palette">
      Possible colors:
      <span class="c-red">Red</span>,
      <span class="c-green">Green</span>,
      <span class="c-blue">Blue</span>,
      <span class="c-yellow">Yellow</span>,
      <span class="c-purple">Purple</span>,
      <span class="c-orange">Orange</span>
    </div>
  </main>

  <script>
    const COLORS = [
      { id: "blue", label: "Bleu", code: "B", hex: "#2563eb" },
      { id: "green", label: "Vert", code: "G", hex: "#16a34a" },
      { id: "red", label: "Rouge", code: "R", hex: "#dc2626" },
      { id: "yellow", label: "Jaune", code: "Y", hex: "#eab308" },
      { id: "purple", label: "Violet", code: "V", hex: "#9333ea" },
      { id: "orange", label: "Orange", code: "O", hex: "#ea580c" }
    ];

    const diceGrid = document.getElementById("diceGrid");
    const diceCountEl = document.getElementById("diceCount");
    const targetColorEl = document.getElementById("targetColor");
    const rollBtn = document.getElementById("rollBtn");
    const resultEl = document.getElementById("result");
    const turnInfoEl = document.getElementById("turnInfo");

    // Compteur global de tours : ne se réinitialise PAS quand on change de couleur
    let turnCount = 0;

    function renderIdleDice() {
      const count = Number(diceCountEl.value);
      diceGrid.innerHTML = "";
      for (let i = 0; i < count; i++) {
        const die = document.createElement("div");
        die.className = "die";
        die.innerHTML = '<span class="dot"></span>';
        diceGrid.appendChild(die);
      }
    }

    function pickColor(id) {
      return COLORS.find((c) => c.id === id);
    }

    function rollDice() {
      turnCount += 1;
      const count = Number(diceCountEl.value);
      const chosenId = targetColorEl.value;
      const chosenColor = pickColor(chosenId);
      const others = COLORS.filter((c) => c.id !== chosenId);

      const rolls = [];

      if (turnCount === 4) {
        // Au 4e tirage : la couleur choisie apparaît au moins une fois
        const forcedIndex = Math.floor(Math.random() * count);
        for (let i = 0; i < count; i++) {
          if (i === forcedIndex) {
            rolls.push(chosenColor);
          } else {
            rolls.push(COLORS[Math.floor(Math.random() * COLORS.length)]);
          }
        }
      } else {
        // Tirages 1, 2, 3, et > 4 : la couleur choisie est exclue
        for (let i = 0; i < count; i++) {
          rolls.push(others[Math.floor(Math.random() * others.length)]);
        }
      }

      diceGrid.innerHTML = "";
      rolls.forEach((c) => {
        const die = document.createElement("div");
        die.className = "die rolling";
        die.style.backgroundColor = c.hex;
        die.textContent = c.label;
        diceGrid.appendChild(die);
        requestAnimationFrame(() => die.classList.remove("rolling"));
      });

      resultEl.textContent = "Result: " + rolls.map((c) => c.code).join(" ");
      turnInfoEl.textContent = `Tour : ${turnCount}`;
    }

    diceCountEl.addEventListener("change", renderIdleDice);
    rollBtn.addEventListener("click", rollDice);

    renderIdleDice();
  </script>
</body>
</html>
