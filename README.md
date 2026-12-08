afzalkhan7867.github.io 


<!DOCTYPE html>
<html lang="ur">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="بہترین آن لائن ٹولز اور کیلکولیٹر۔ آسانی سے حساب لگائیں۔">
    <meta name="keywords" content="آن لائن ٹول, کیلکولیٹر, یونٹ کنورٹر, free online tools">
    <title>آل ان ون کیلکولیٹر اور ٹولز</title>
    <style>
        body { font-family: Arial, sans-serif; text-align: center; margin: 50px; background-color: #f4f4f4; }
        .container { background: white; padding: 20px; border-radius: 10px; display: inline-block; box-shadow: 0px 0px 10px rgba(0,0,0,0.1); }
        input { padding: 10px; width: 80px; margin: 5px; }
        button { padding: 10px 20px; background-color: #28a745; color: white; border: none; border-radius: 5px; cursor: pointer; }
    </style>
</head>
<body>

<div class="container">
    <h2>آسان کیلکولیٹر</h2>
    <input type="number" id="num1" placeholder="عدد 1"> +
    <input type="number" id="num2" placeholder="عدد 2">
    <br><br>
    <button onclick="calculate()">نتیجہ دیکھیں</button>
    <h3>جواب: <span id="result">0</span></h3>
</div>

<script>
    function calculate() {
        var n1 = parseFloat(document.getElementById('num1').value) || 0;
        var n2 = parseFloat(document.getElementById('num2').value) || 0;
        document.getElementById('result').innerText = n1 + n2;
    }
</script>

</body>
</html>
