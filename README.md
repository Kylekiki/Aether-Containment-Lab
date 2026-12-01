# Aether-Containment-Lab
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>ARCHIVES // RESTRICTED ACCESS</title>
  <style>
    body { background: #0a0c0e; color: #c8d6e5; font-family: monospace; display: flex; justify-content: center; align-items: center; height: 100vh; margin: 0; }
    .terminal { border: 1px solid #334155; padding: 30px; width: 340px; background: #0f1318; }
    input, button { width: 100%; padding: 10px; margin-top: 10px; background: #0a0c0e; border: 1px solid #475569; color: #f8fafc; font-family: monospace; box-sizing: border-box; }
    button { background: #1e293b; cursor: pointer; }
    button:hover { background: #334155; }
    #error { color: #ef4444; margin-top: 10px; font-size: 0.9em; }
  </style>
</head>
<body>
  <div class="terminal">
    <h3>[SECURE ARCHIVE PORTAL]</h3>
    <p>ENTER CREDENTIALS TO ACCESS SUBJECT FILES.</p>
    <input type="text" id="Dr.Anolio" placeholder="OPERATOR ID">
    <input type="password" id="S3ra" placeholder="ACCESS KEY">
    <button onclick="checkLogin()">AUTHENTICATE</button>
    <div id="error"></div>
    <!-- HINT: Check the coordinates of the altar. -->
  </div>

  <script>
    function checkLogin() {
      const u = document.getElementById('user').value.trim().toLowerCase();
      const p = document.getElementById('pass').value.trim().toLowerCase();
      if (u === 'seraph01' && p === 'feathers') {
        window.location.href = 'subject-saparata.html';
      } else {
        document.getElementById('error').innerText = 'ACCESS DENIED // INVALID CREDENTIALS';
      }
    }
  </script>
</body>
</html>
