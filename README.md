<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Simple Calculator</title>
  <style>
    # {
      box-sizing: border-box;
    }

    body {
      min-height: 100vh;
      margin: 0;
      display: grid;
      place-items: center;
      background: #f1f3f5;
      font-family: system-ui, sans-serif;
    }

    .calculator {
      width: min(320px, 90vw);
      padding: 20px;
      border-radius: 16px;
      background: #222;
      box-shadow: 0 12px 30px #0003;
    }

    #display {
      width: 100%;
      height: 72px;
      margin-bottom: 14px;
      padding: 12px;
      border: 0;
      border-radius: 8px;
      background: #f8f9fa;
      color: #222;
      font: inherit;
      font-size: 2rem;
      text-align: right;
    }

    .buttons {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 10px;
    }

    button {
      min-height: 56px;
      border: 0;
      border-radius: 8px;
      background: #444;
      color: white;
      font: inherit;
      font-size: 1.2rem;
      cursor: pointer;
    }

    button:hover {
      background: #555;
    }

    button.operator {
      background: #f09a36;
    }

    button.operator:hover {
      background: #ffad4d;
    }

    button.utility {
      background: #68717a;
    }

    button.equals {
      grid-column: span 2;
      background: #2f9e64;
    }

    button.equals:hover {
      background: #38b875;
    }
  </style>
</head>
<body>
  <main class="calculator" aria-label="Calculator">
    <input id="display" type="text" value="0" aria-label="Calculator display" readonly>
    <div class="buttons">
      <button class="utility" data-action="clear">C</button>
      <button class="utility" data-action="delete">⌫</button>
      <button class="operator" data-value="/">÷</button>
      <button class="operator" data-value="*">×</button>

      <button data-value="7">7</button>
      <button data-value="8">8</button>
      <button data-value="9">9</button>
      <button class="operator" data-value="-">−</button>

      <button data-value="4">4</button>
      <button data-value="5">5</button>
      <button data-value="6">6</button>
      <button class="operator" data-value="+">+</button>

      <button data-value="1">1</button>
      <button data-value="2">2</button>
      <button data-value="3">3</button>
      <button data-value=".">.</button>

      <button data-value="0">0</button>
      <button class="equals" data-action="calculate">=</button>
    </div>
  </main>

  <script>
    const display = document.querySelector("#display");
    const buttons = document.querySelector(".buttons");
    let expression = "";

    buttons.addEventListener("click", (event) => {
      const button = event.target.closest("button");
      if (!button) return;

      const { action, value } = button.dataset;

      if (action === "clear") {
        expression = "";
      } else if (action === "delete") {
        expression = expression.slice(0, -1);
      } else if (action === "calculate") {
        calculate();
        return;
      } else if (value) {
        expression += value;
      }

      display.value = expression || "0";
    });

    function calculate() {
      // Only allow numbers and basic arithmetic operators.
      if (!expression || !/^[\d+\-*/.() ]+$/.test(expression)) return;

      try {
        const result = Function(`"use strict"; return (${expression})`)();
        if (!Number.isFinite(result)) throw new Error("Invalid result");

        expression = String(Number(result.toFixed(10)));
        display.value = expression;
      } catch {
        display.value = "Error";
        expression = "";
      }
    }
  </script>
</body>
</html>
