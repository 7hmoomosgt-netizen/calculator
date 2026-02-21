<!DOCTYPE html>
<html>
<head>
    <title>Ultimate Scientific Calculator</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="calculator">
        <input type="text" id="display" placeholder="0" disabled><br>

        <div class="buttons">
            <!-- Row 1 -->
            <button onclick="memoryClear()">MC</button>
            <button onclick="memoryRecall()">MR</button>
            <button onclick="memoryAdd()">M+</button>
            <button onclick="memorySubtract()">M-</button>

            <!-- Row 2 -->
            <button onclick="press('sin(')">sin</button>
            <button onclick="press('cos(')">cos</button>
            <button onclick="press('tan(')">tan</button>
            <button onclick="press('Math.sqrt(')">√</button>

            <!-- Row 3 -->
            <button onclick="press('7')">7</button>
            <button onclick="press('8')">8</button>
            <button onclick="press('9')">9</button>
            <button onclick="press('/')">÷</button>

            <!-- Row 4 -->
            <button onclick="press('4')">4</button>
            <button onclick="press('5')">5</button>
            <button onclick="press('6')">6</button>
            <button onclick="press('*')">×</button>

            <!-- Row 5 -->
            <button onclick="press('1')">1</button>
            <button onclick="press('2')">2</button>
            <button onclick="press('3')">3</button>
            <button onclick="press('-')">-</button>

            <!-- Row 6 -->
            <button onclick="press('0')">0</button>
            <button onclick="press('.')">.</button>
            <button onclick="calculate()">=</button>
            <button onclick="press('+')">+</button>

            <!-- Row 7 -->
            <button onclick="press('Math.log(')">log</button>
            <button onclick="press('Math.LN10*')">ln</button>
            <button onclick="press('**2')">x²</button>
            <button onclick="press('**3')">x³</button>

            <!-- Row 8 -->
            <button onclick="press('Math.pow(')">x^y</button>
            <button onclick="press('1/')">1/x</button>
            <button onclick="press('%')">%</button>
            <button onclick="press('factorial(')">!</button>

            <!-- Clear -->
            <button onclick="clearDisplay()" class="wide">Clear</button>
        </div>
    </div>

    <script src="script.js"></script>
</body>
</html>
