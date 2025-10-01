<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <h2> Anonymous Function </h2>
    <button id="btn">Click Me</button>
    <p id="demo3" class="out"></p>
    <script>
        document.getElementById("btn").onclick = function() {
            document.getElementById("demo3").innerText = "Button Clicked using Aunonymous Function";
        }
    </script>
</body>
</html>
