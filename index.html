afzalkhan7867.github.io 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Modern Mobile App Calculator</title>
<style>
:root {
--bg-outer: #eef2f5;
--app-bg: #ffffff;
--display-bg: #f8fafc;
--text-primary: #0f172a;
--text-secondary: #64748b;
--btn-num-bg: #f1f5f9;
--btn-num-hover: #e2e8f0;
--btn-func-bg: #e2e8f0;
--btn-func-text: #334155;
--btn-op-bg: #0f4c5c;
--btn-op-hover: #16657a;
--btn-eq-bg: #e36414;
--btn-eq-hover: #f27424;
--shadow: 0 20px 40px rgba(15, 23, 42, 0.12);
}
[data-theme="dark"] {
--bg-outer: #090d16;
--app-bg: #111827;
--display-bg: #1f2937;
--text-primary: #f8fafc;
--text-secondary: #94a3b8;
--btn-num-bg: #1e293b;
--btn-num-hover: #334155;
--btn-func-bg: #334155;
--btn-func-text: #e2e8f0;
--btn-op-bg: #0e7490;
--btn-op-hover: #0891b2;
--btn-eq-bg: #ea580c;
--btn-eq-hover: #f97316;
--shadow: 0 20px 40px rgba(0, 0, 0, 0.5);
}
* {
box-sizing: border-box;
margin: 0;
padding: 0;
font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
-webkit-tap-highlight-color: transparent;
}
body {
background-color: var(--bg-outer);
display: flex;
justify-content: center;
align-items: center;
min-height: 100vh;
transition: background-color 0.3s ease;
}
.phone-frame {
width: 100%;
max-width: 390px;
height: 812px;
max-height: 95vh;
background-color: var(--app-bg);
border-radius: 44px;
box-shadow: var(--shadow);
border: 8px solid #1e293b;
display: flex;
flex-direction: column;
overflow: hidden;
position: relative;
transition: background-color 0.3s ease;
}
.status-bar {
display: flex;
justify-content: space-between;
align-items: center;
padding: 14px 28px 8px;
font-size: 13px;
font-weight: 600;
color: var(--text-primary);
}
.notch {
width: 120px;
height: 22px;
background-color: #1e293b;
border-radius: 12px;
}
.app-header {
display: flex;
justify-content: space-between;
align-items: center;
padding: 10px 24px;
}
.app-title {
font-size: 18px;
font-weight: 700;
color: var(--text-primary);
letter-spacing: -0.3px;
}
.theme-toggle {
background: var(--btn-num-bg);
border: none;
color: var(--text-primary);
padding: 6px 12px;
border-radius: 20px;
font-size: 12px;
font-weight: 600;
cursor: pointer;
transition: background 0.2s;
}
.display-container {
flex: 1;
background-color: var(--display-bg);
margin: 8px 20px 16px;
border-radius: 28px;
padding: 24px;
display: flex;
flex-direction: column;
justify-content: flex-end;
align-items: flex-end;
word-break: break-all;
transition: background-color 0.3s ease;
}
.history-text {
font-size: 18px;
color: var(--text-secondary);
min-height: 24px;
margin-bottom: 8px;
font-weight: 500;
}
.current-text {
font-size: 48px;
font-weight: 700;
color: var(--text-primary);
line-height: 1.1;
letter-spacing: -1px;
}
.keypad {
padding: 0 20px 24px;
display: grid;
grid-template-columns: repeat(4, 1fr);
gap: 14px;
}
.btn {
height: 68px;
border: none;
border-radius: 22px;
font-size: 24px;
font-weight: 600;
cursor: pointer;
display: flex;
justify-content: center;
align-items: center;
transition: transform 0.1s ease, background-color 0.2s ease;
user-select: none;
}
.btn:active {
transform: scale(0.93);
}
.btn-num {
background-color: var(--btn-num-bg);
color: var(--text-primary);
}
.btn-num:hover {
background-color: var(--btn-num-hover);
}
.btn-func {
background-color: var(--btn-func-bg);
color: var(--btn-func-text);
font-size: 20px;
}
.btn-op {
background-color: var(--btn-op-bg);
color: #ffffff;
font-size: 26px;
}
.btn-op:hover {
background-color: var(--btn-op-hover);
}
.btn-eq {
background-color: var(--btn-eq-bg);
color: #ffffff;
font-size: 28px;
}
.btn-eq:hover {
background-color: var(--btn-eq-hover);
}
.span-2 {
grid-column: span 2;
}
.home-indicator {
width: 134px;
height: 5px;
background-color: var(--text-secondary);
opacity: 0.4;
border-radius: 3px;
margin: 0 auto 10px;
}
@media (max-width: 420px) {
.phone-frame {
max-width: 100%;
height: 100vh;
max-height: 100vh;
border-radius: 0;
border: none;
}
.notch {
display: none;
}
}
</style>
</head>
<body>
<div class="phone-frame" id="app">
<div class="status-bar">
<span id="clock">9:41</span>
<div class="notch"></div>
<span>5G 100%</span>
</div>
<div class="app-header">
<span class="app-title">Calculator</span>
<button class="theme-toggle" id="themeBtn">Dark Mode</button>
</div>
<div class="display-container">
<div class="history-text" id="historyDisplay"></div>
<div class="current-text" id="currentDisplay">0</div>
</div>
<div class="keypad">
<button class="btn btn-func" data-action="clear">AC</button>
<button class="btn btn-func" data-action="delete">⌫</button>
<button class="btn btn-func" data-action="percent">%</button>
<button class="btn btn-op" data-operator="÷">÷</button>
<button class="btn btn-num" data-number="7">7</button>
<button class="btn btn-num" data-number="8">8</button>
<button class="btn btn-num" data-number="9">9</button>
<button class="btn btn-op" data-operator="×">×</button>
<button class="btn btn-num" data-number="4">4</button>
<button class="btn btn-num" data-number="5">5</button>
<button class="btn btn-num" data-number="6">6</button>
<button class="btn btn-op" data-operator="-">−</button>
<button class="btn btn-num" data-number="1">1</button>
<button class="btn btn-num" data-number="2">2</button>
<button class="btn btn-num" data-number="3">3</button>
<button class="btn btn-op" data-operator="+">+</button>
<button class="btn btn-num span-2" data-number="0">0</button>
<button class="btn btn-num" data-number=".">.</button>
<button class="btn btn-eq" data-action="equals">=</button>
</div>
<div class="home-indicator"></div>
</div>
<script>
class Calculator {
constructor(historyEl, currentEl) {
this.historyEl = historyEl;
this.currentEl = currentEl;
this.clear();
}
clear() {
this.currentOperand = '0';
this.previousOperand = '';
this.operation = undefined;
this.shouldResetScreen = false;
}
delete() {
if (this.shouldResetScreen) return;
if (this.currentOperand.length === 1 || (this.currentOperand.length === 2 && this.currentOperand.startsWith('-'))) {
this.currentOperand = '0';
} else {
this.currentOperand = this.currentOperand.slice(0, -1);
}
}
appendNumber(number) {
if (this.shouldResetScreen) {
this.currentOperand = '';
this.shouldResetScreen = false;
}
if (number === '.' && this.currentOperand.includes('.')) return;
if (this.currentOperand === '0' && number !== '.') {
this.currentOperand = number;
} else {
if (this.currentOperand.length >= 12) return;
this.currentOperand += number;
}
}
chooseOperation(operation) {
if (this.currentOperand === '') return;
if (this.previousOperand !== '') {
this.compute();
}
this.operation = operation;
this.previousOperand = this.currentOperand;
this.shouldResetScreen = true;
}
applyPercent() {
const current = parseFloat(this.currentOperand);
if (isNaN(current)) return;
this.currentOperand = (current / 100).toString();
}
compute() {
let computation;
const prev = parseFloat(this.previousOperand);
const current = parseFloat(this.currentOperand);
if (isNaN(prev) || isNaN(current)) return;
switch (this.operation) {
case '+':
computation = prev + current;
break;
case '-':
computation = prev - current;
break;
case '×':
computation = prev * current;
break;
case '÷':
if (current === 0) {
this.currentOperand = 'Error';
this.previousOperand = '';
this.operation = undefined;
this.shouldResetScreen = true;
return;
}
computation = prev / current;
break;
default:
return;
}
this.currentOperand = (Math.round(computation * 100000000) / 100000000).toString();
this.operation = undefined;
this.previousOperand = '';
this.shouldResetScreen = true;
}
formatDisplayNumber(number) {
if (number === 'Error') return number;
const stringNumber = number.toString();
const integerDigits = parseFloat(stringNumber.split('.')[0]);
const decimalDigits = stringNumber.split('.')[1];
let integerDisplay;
if (isNaN(integerDigits)) {
integerDisplay = '';
} else {
integerDisplay = integerDigits.toLocaleString('en', { maximumFractionDigits: 0 });
}
if (decimalDigits != null) {
return ${integerDisplay}.${decimalDigits};
} else {
return integerDisplay;
}
}
updateDisplay() {
this.currentEl.innerText = this.formatDisplayNumber(this.currentOperand);
const len = this.currentEl.innerText.length;
this.currentEl.style.fontSize = len > 11 ? '32px' : len > 8 ? '40px' : '48px';
if (this.operation != null) {
this.historyEl.innerText = ${this.formatDisplayNumber(this.previousOperand)} ${this.operation};
} else {
this.historyEl.innerText = '';
}
}
}
const historyDisplay = document.getElementById('historyDisplay');
const currentDisplay = document.getElementById('currentDisplay');
const calculator = new Calculator(historyDisplay, currentDisplay);
document.querySelectorAll('[data-number]').forEach(btn => {
btn.addEventListener('click', () => {
calculator.appendNumber(btn.dataset.number);
calculator.updateDisplay();
});
});
document.querySelectorAll('[data-operator]').forEach(btn => {
btn.addEventListener('click', () => {
calculator.chooseOperation(btn.dataset.operator);
calculator.updateDisplay();
});
});
document.querySelector('[data-action="equals"]').addEventListener('click', () => {
calculator.compute();
calculator.updateDisplay();
});
document.querySelector('[data-action="clear"]').addEventListener('click', () => {
calculator.clear();
calculator.updateDisplay();
});
document.querySelector('[data-action="delete"]').addEventListener('click', () => {
calculator.delete();
calculator.updateDisplay();
});
document.querySelector('[data-action="percent"]').addEventListener('click', () => {
calculator.applyPercent();
calculator.updateDisplay();
});
document.addEventListener('keydown', e => {
if ((e.key >= '0' && e.key <= '9') || e.key === '.') {
calculator.appendNumber(e.key);
} else if (e.key === '+' || e.key === '-') {
calculator.chooseOperation(e.key);
} else if (e.key === '*') {
calculator.chooseOperation('×');
} else if (e.key === '/' || e.key === '÷') {
e.preventDefault();
calculator.chooseOperation('÷');
} else if (e.key === 'Enter' || e.key === '=') {
e.preventDefault();
calculator.compute();
} else if (e.key === 'Backspace') {
calculator.delete();
} else if (e.key === 'Escape') {
calculator.clear();
} else if (e.key === '%') {
calculator.applyPercent();
}
calculator.updateDisplay();
});
const themeBtn = document.getElementById('themeBtn');
themeBtn.addEventListener('click', () => {
const isDark = document.documentElement.getAttribute('data-theme') === 'dark';
if (isDark) {
document.documentElement.removeAttribute('data-theme');
themeBtn.innerText = 'Dark Mode';
} else {
document.documentElement.setAttribute('data-theme', 'dark');
themeBtn.innerText = 'Light Mode';
}
});
function updateClock() {
const now = new Date();
const hours = now.getHours().toString().padStart(2, '0');
const minutes = now.getMinutes().toString().padStart(2, '0');
document.getElementById('clock').innerText = ${hours}:${minutes};
}
updateClock();
setInterval(updateClock, 10000);
</script>
</body>
</html>

