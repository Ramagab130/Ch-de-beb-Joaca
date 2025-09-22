<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Chá de Bebê do Joaquim</title>
  <link href="https://fonts.googleapis.com/css2?family=Pacifico&family=Roboto&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Roboto', sans-serif;
      margin: 0;
      padding: 0;
      background-color: #e6f2ff;
      color: #003366;
      overflow-x: hidden;
    }

    .container {
      max-width: 600px;
      margin: 30px auto;
      background-color: rgba(255,255,255,0.95);
      padding: 25px;
      border-radius: 20px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.1);
      text-align: center;
      position: relative;
      z-index: 1;
    }

    h1 {
      font-family: 'Pacifico', cursive;
      font-size: 36px;
      margin-bottom: 10px;
    }

    h2 {
      font-family: 'Pacifico', cursive;
      font-size: 28px;
      margin-top: 30px;
      margin-bottom: 15px;
      color: #0066cc;
    }

    p {
      font-size: 18px;
      margin: 5px 0 20px;
    }

    .btn {
      display: inline-block;
      margin: 15px 0;
      padding: 12px 25px;
      background-color: #3399ff;
      color: white;
      text-decoration: none;
      border-radius: 12px;
      font-size: 18px;
      transition: background 0.3s;
    }

    .btn:hover {
      background-color: #2673cc;
    }

    form {
      display: flex;
      flex-direction: column;
      gap: 12px;
      align-items: center;
      margin-bottom: 20px;
    }

    input[type="text"], input[type="email"] {
      width: 90%;
      padding: 12px;
      border-radius: 10px;
      border: 1px solid #ccc;
      font-size: 16px;
    }

    input[type="submit"] {
      width: 50%;
      padding: 12px;
      font-size: 18px;
      border-radius: 12px;
      border: none;
      background-color: #3399ff;
      color: white;
      cursor: pointer;
      transition: background 0.3s;
    }

    input[type="submit"]:hover {
      background-color: #2673cc;
    }

    ul {
      list-style: none;
      padding: 0;
      margin-top: 10px;
    }

    li {
      background-color: #cce0ff;
      margin: 6px 0;
      padding: 12px;
      border-radius: 10px;
      font-size: 16px;
    }

    /* Elefantes animados */
    .elephant {
      position: absolute;
      width: 100px;
      opacity: 0.3;
      animation: float 6s ease-in-out infinite alternate;
    }

    .elephant.left { top: -20px; left: -20px; }
    .elephant.right { bottom: -20px; right: -20px; animation-delay: 3s; }

    @keyframes float {
      0% { transform: translateY(0) rotate(-10deg); }
      100% { transform: translateY(15px) rotate(10deg); }
    }

    /* Confetes */
    .confetti {
      position: fixed;
      width: 10px;
      height: 10px;
      background-color: #ff99cc;
      top: -10px;
      animation: fall 3s linear infinite;
      opacity: 0.8;
      border-radius: 50%;
      z-index: 0;
    }

    @keyframes fall {
      0% { transform: translateY(0) rotate(0deg); }
      100% { transform: translateY(100vh) rotate(360deg); }
    }

    @media (max-width: 600px) {
      h1 { font-size: 28px; }
      h2 { font-size: 24px; }
      input[type="submit"] { width: 70%; }
    }
  </style>
</head>
<body>
  <div class="container">
    <img src="https://i.imgur.com/ZbF1fRe.png" alt="Elefante" class="elephant left">
    <img src="https://i.imgur.com/ZbF1fRe.png" alt="Elefante" class="elephant right">

    <h1>Chá de Bebê do Joaquim</h1>
    <p>Dia 14/12 às 15h<br>Associação dos Moradores da Borda do Campo</p>

    <a class="btn" href="https://www.google.com/maps/search/?api=1&query=Associação+dos+Moradores+da+Borda+do+Campo" target="_blank">
      Ver no Google Maps
    </a>

    <h2>Confirme sua presença</h2>
    <form id="rsvp-form">
      <input type="text" name="nome" placeholder="Seu nome" required>
      <input type="email" name="email" placeholder="Seu e-mail" required>
      <input type="submit" value="Confirmar Presença">
    </form>

    <h2>Ideias de presente</h2>
    <ul>
      <li>Body e macacões</li>
      <li>Fraldas</li>
      <li>Produtos de higiene (shampoo, sabonete, etc.)</li>
      <li>Brinquedos educativos</li>
      <li>Cobertores e mantas</li>
    </ul>
  </div>

  <script>
    // Função para criar confetes
    function createConfetti() {
      for(let i=0; i<50; i++) {
        const confetti = document.createElement('div');
        confetti.classList.add('confetti');
        confetti.style.left = Math.random() * window.innerWidth + 'px';
        confetti.style.backgroundColor = `hsl(${Math.random()*360}, 70%, 70%)`;
        confetti.style.animationDuration = 2 + Math.random() * 3 + 's';
        document.body.appendChild(confetti);
        setTimeout(() => confetti.remove(), 5000);
      }
    }

    // Confetes ao enviar formulário
    document.getElementById('rsvp-form').addEventListener('submit', function(e){
      e.preventDefault();
      alert('Presença confirmada! 🎉');
      createConfetti();
      this.reset();
    });
  </script>
</body>
</html>