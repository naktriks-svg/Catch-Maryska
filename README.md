# Catch-Maryska
Чат для кошек Марусек
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Catch Maryska</title>
  <style>
    body { font-family: Arial, sans-serif; background: #f9f9f9; }
    #chat { border: 1px solid #aaa; width: 100%; height: 400px; overflow-y: auto; padding: 10px; background: white; }
    .message { margin: 5px 0; }
    .admin { color: purple; font-weight: bold; }
    input, button { margin: 5px; padding: 5px; }
  </style>
</head>
<body>
  <h2>Catch Maryska</h2>

  <div id="login">
    <p>Enter your name (English only):</p>
    <input type="text" id="username">
    <button onclick="login()">Join Chat</button>
  </div>

  <div id="chatUI" style="display:none;">
    <div id="chat"></div>
    <input type="text" id="msg" placeholder="Type message...">
    <button onclick="send()">Send</button>
    <br>
    <input type="text" id="adminKey" placeholder="Enter admin code">
    <button onclick="becomeAdmin()">Submit</button>
  </div>

  <script>
    let username = "";
    let isAdmin = false;

    function login() {
      const name = document.getElementById("username").value.trim();
      if (!name.match(/^[A-Za-z0-9]+$/)) {
        alert("Name must be English letters or numbers only!");
        return;
      }
      username = name;
      document.getElementById("login").style.display = "none";
      document.getElementById("chatUI").style.display = "block";
    }

    function send() {
      const text = document.getElementById("msg").value.trim();
      if (text === "") return;
      const chat = document.getElementById("chat");

      const div = document.createElement("div");
      div.classList.add("message");

      let nick = isAdmin ? `<span class="admin">[ADMIN] ${username}</span>` : username;
      div.innerHTML = `<b>${nick}:</b> ${text}`;
      chat.appendChild(div);

      document.getElementById("msg").value = "";
      chat.scrollTop = chat.scrollHeight;
    }

    function becomeAdmin() {
      const key = document.getElementById("adminKey").value.trim();
      if (key === "Naktricts") {
        isAdmin = true;
        alert("You are now an ADMIN!");
      } else {
        alert("Wrong code!");
      }
      document.getElementById("adminKey").value = "";
    }
  </script>
</body>
</html>
