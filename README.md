<!DOCTYPE html>
<html lang="cs">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>J.A.R.V.I.S.</title>
<style>
body {
  background: #020b16;
  color: #00d9ff;
  font-family: Arial, sans-serif;
  text-align: center;
  padding: 25px;
}
h1 {
  margin-top: 60px;
  font-size: 38px;
  text-shadow: 0 0 20px #00d9ff;
}
.circle {
  width: 190px;
  height: 190px;
  border: 3px solid #00d9ff;
  border-radius: 50%;
  margin: 45px auto;
  box-shadow: 0 0 35px #00d9ff;
  animation: pulse 2s infinite;
}
@keyframes pulse {
  50% { box-shadow: 0 0 65px #00d9ff; }
}
button {
  background: transparent;
  color: #00d9ff;
  border: 2px solid #00d9ff;
  padding: 15px 25px;
  border-radius: 25px;
  font-size: 17px;
}
</style>
</head>
<body>
<h1>J.A.R.V.I.S.</h1>
<p>JUST A RATHER VERY INTELLIGENT SYSTEM</p>
<div class="circle"></div>
<p id="status">SYSTEM ONLINE</p>
<button onclick="startJarvis()">ACTIVATE JARVIS</button>
<script>
function startJarvis() {
  document.getElementById("status").innerText =
  "J.A.R.V.I.S. JE PŘIPRAVEN";
  let voice = new SpeechSynthesisUtterance(
    "Dobrý den. Jsem Jarvis. Jak vám mohu pomoci?"
  );
  voice.lang = "cs-CZ";
  speechSynthesis.speak(voice);
}
</script>
</body>
</html>