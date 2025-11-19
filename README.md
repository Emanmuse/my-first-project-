<!DOCTYPE html>
<html>
<head>
    <title>Subtraction</title>
</head>
<body>

    <h2>Subtraction Program</h2>

    <label>Enter first number:</label>
    <input type="number" id="num1"><br><br>

    <label>Enter second number:</label>
    <input type="number" id="num2"><br><br>

    <button onclick="subtract()">Subtract</button>

    <h3>Result: <span id="result"></span></h3>

    <script>
        function subtract() {
            let a = parseFloat(document.getElementById("num1").value);
            let b = parseFloat(document.getElementById("num2").value);
            let c = a - b;
            document.getElementById("result").innerText = c;
        }
    </script>

</body>
</html>
