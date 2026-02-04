<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Will You Be My Valentine? 💘</title>
<style>
body {
  font-family: "Comic Sans MS", cursive;
  background: linear-gradient(135deg, #ff9a9e, #fad0c4);
  text-align: center;
  height: 100vh;
  margin: 0;
  display: flex;
  justify-content: center;
  align-items: center;
}

.card {
  background: white;
  padding: 25px;
  border-radius: 20px;
  width: 90%;
  max-width: 380px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.2);
}

h1 {
  color: #ff4d6d;
}

button {
  padding: 12px 25px;
  border: none;
  border-radius: 30px;
  font-size: 18px;
  cursor: pointer;
  margin: 10px;
}

#yesBtn {
  background: #ff4d6d;
  color: white;
}

#noBtn {
  background: #ccc;
  position: relative;
}

#message {
  margin-top: 20px;
  font-size: 18px;
  color: #333;
}
</style>
</head>

<body>
<div class="card">
  <h1>💌 Hey Love 💌</h1>
  <p>Will you be my Valentine? 🌹</p>

  <button id="yesBtn" onclick="yesClicked()">YES 💖</button>
  <button id="noBtn" onmouseover="moveNo()">NO 🙄</button>

  <div id="message"></div>
</div>

<script>
let noCount = 0;

function yesClicked() {
  document.querySelector(".card").innerHTML = `
    <h1>💖 YAYYY 💖</h1>
    <p>
      Thank you for choosing me ❤️<br><br>
      You make my days warmer, my heart calmer,
      and my life more beautiful just by being in it 🌸<br><br>
      No matter what, I promise to care for you,
      support you, and annoy you only a little 😄<br><br>
      Happy Valentine’s Day, my love 💕
    </p>
  `;
}

function moveNo() {
  noCount++;
  const noBtn = document.getElementById("noBtn");

  const x = Math.random() * 200 - 100;
  const y = Math.random() * 200 - 100;

  noBtn.style.transform = `translate(${x}px, ${y}px)`;

  const messages = [
    "Hey! Why no? 😏",
    "Come on… think again 😌",
    "That button is shy 😂",
    "No is not an option 😤",
    "My heart says YES already 💔",
    "Stop teasing me 😭"
  ];

  document.getElementById("message").innerText =
    messages[Math.min(noCount - 1, messages.length - 1)];
}
</script>
</body>
</html>
