<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Feliz Aniversário ❤️</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, Helvetica, sans-serif;
    }

    body {
      background: linear-gradient(135deg, #0f172a, #111827, #1e293b);
      color: white;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 20px;
      overflow: hidden;
    }

    .container {
      width: 100%;
      max-width: 800px;
      background: rgba(255,255,255,0.05);
      border: 1px solid rgba(255,255,255,0.1);
      backdrop-filter: blur(10px);
      border-radius: 24px;
      padding: 40px;
      text-align: center;
      box-shadow: 0 0 40px rgba(0,0,0,0.4);
      position: relative;
      z-index: 2;
    }

    h1 {
      font-size: 3rem;
      margin-bottom: 10px;
    }

    .subtitle {
      color: #cbd5e1;
      margin-bottom: 30px;
      font-size: 1.1rem;
    }

    .photo {
      width: 180px;
      height: 180px;
      border-radius: 50%;
      object-fit: cover;
      border: 4px solid #38bdf8;
      margin-bottom: 25px;
      box-shadow: 0 0 30px rgba(56,189,248,0.5);
    }

    .message {
      font-size: 1.2rem;
      line-height: 1.8;
      margin-bottom: 30px;
      color: #e2e8f0;
    }

    .code-box {
      background: #020617;
      border-radius: 16px;
      padding: 20px;
      text-align: left;
      overflow-x: auto;
      border: 1px solid rgba(255,255,255,0.08);
      margin-bottom: 30px;
    }

    code {
      color: #67e8f9;
      font-size: 0.95rem;
      line-height: 1.8;
    }

    .counter {
      margin-top: 20px;
      font-size: 1.2rem;
      color: #f8fafc;
    }

    .heart {
      position: absolute;
      color: rgba(255,255,255,0.08);
      animation: float 10s linear infinite;
      font-size: 24px;
    }

    @keyframes float {
      from {
        transform: translateY(100vh);
      }
      to {
        transform: translateY(-120vh);
      }
    }

    button {
      margin-top: 25px;
      padding: 14px 28px;
      border: none;
      border-radius: 14px;
      background: #38bdf8;
      color: #0f172a;
      font-weight: bold;
      font-size: 1rem;
      cursor: pointer;
      transition: 0.3s;
    }

    button:hover {
      transform: scale(1.05);
      background: #67e8f9;
    }

    .hidden-message {
      display: none;
      margin-top: 25px;
      font-size: 1.1rem;
      color: #f8fafc;
      animation: fade 1s ease;
    }

    @keyframes fade {
      from {
        opacity: 0;
        transform: translateY(10px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
  </style>
</head>
<body>

  <div class="container">
    <img class="photo" src="https://i.imgur.com/2DhmtJ4.jpeg" alt="Foto de vocês" />

    <h1>Feliz Aniversário ❤️</h1>
    <p class="subtitle">Para a programadora mais incrível desse mundo.</p>

    <div class="message">
      Mesmo eu não entendendo tanto de programação quanto você,
      eu sei reconhecer quando encontrei o melhor projeto da minha vida.
      <br><br>
      Obrigado por fazer meus dias mais felizes, mais leves e muito mais especiais.
    </div>

    <div class="code-box">
      <code>
const girlfriend = "O amor da minha vida";<br><br>

function motivoDoMeuSorriso() {<br>
&nbsp;&nbsp;&nbsp;&nbsp;return girlfriend;<br>
}<br><br>

while(true) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;console.log("Eu te amo ❤️");<br>
}
      </code>
    </div>

    <div class="counter" id="counter"></div>

    <button onclick="showMessage()">Clique aqui</button>

    <div class="hidden-message" id="hiddenMessage">
      Você é meu bug favorito que eu nunca quero corrigir ❤️
    </div>
  </div>

  <script>
    const startDate = new Date('2025-01-01');

    function updateCounter() {
      const now = new Date();
      const diff = now - startDate;

      const days = Math.floor(diff / (1000 * 60 * 60 * 24));

      document.getElementById('counter').innerHTML =
        `Estamos criando memórias incríveis há <strong>${days} dias</strong> ❤️`;
    }

    updateCounter();

    function showMessage() {
      document.getElementById('hiddenMessage').style.display = 'block';
    }

    for (let i = 0; i < 25; i++) {
      const heart = document.createElement('div');
      heart.classList.add('heart');
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * 100 + 'vw';
      heart.style.animationDuration = (Math.random() * 5 + 5) + 's';
      heart.style.fontSize = (Math.random() * 20 + 10) + 'px';
      document.body.appendChild(heart);
    }
  </script>

</body>
</html>
