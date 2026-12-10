
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>TOBY AI</title>
<style>
* {box-sizing:border-box}
body {
  margin:0;
  font-family:Arial,sans-serif;
  background:#fffbea;
  color:#222;
}
header {
  background:#ffcc00;
  padding:18px;
  text-align:center;
  font-size:25px;
  font-weight:bold;
}
main {
  max-width:600px;
  margin:auto;
  padding:15px;
}
#messages {
  height:65vh;
  overflow-y:auto;
  background:white;
  border-radius:15px;
  padding:12px;
  box-shadow:0 2px 8px #ddd;
}
.message {
  padding:12px;
  margin:10px 0;
  border-radius:12px;
  max-width:85%;
  line-height:1.5;
  overflow-wrap:anywhere;
}
.bot {background:#fff0a8}
.user {
  background:#e5e5e5;
  margin-left:auto;
}
form {
  display:flex;
  gap:8px;
  margin-top:12px;
}
input {
  flex:1;
  min-width:0;
  padding:14px;
  border:1px solid #ddd;
  border-radius:12px;
  font-size:16px;
}
button {
  background:#ffcc00;
  border:0;
  border-radius:12px;
  padding:12px 18px;
  font-weight:bold;
  cursor:pointer;
}
small {
  display:block;
  text-align:center;
  margin-top:12px;
  color:#777;
}
</style>
</head>
<body>

<header>🟡 TOBY AI</header>

<main>
<div id="messages">
<div class="message bot">
Bonjour ! Je suis TOBY AI. 👋<br>
Comment puis-je t'aider aujourd'hui ?
</div>
</div>

<form id="chat">
<input id="question" placeholder="Écris ton message..." required>
<button type="submit">Envoyer</button>
</form>
<small>TOBY AI – Ton assistant intelligent</small>
</main>

<script>
const form = document.getElementById("chat");
const input = document.getElementById("question");
const messages = document.getElementById("messages");

form.addEventListener("submit", function(e) {
  e.preventDefault();
  const question = input.value.trim();
  if (!question) return;

  const user = document.createElement("div");
  user.className = "message user";
  user.textContent = question;
  messages.appendChild(user);

  const bot = document.createElement("div");
  bot.className = "message bot";
  bot.textContent = "Bonjour ! Je suis TOBY AI. Mon intelligence artificielle doit encore être connectée pour répondre à toutes tes questions.";
  messages.appendChild(bot);

  input.value = "";
  messages.scrollTop = messages.scrollHeight;
});
</script>

</body>
</html>
