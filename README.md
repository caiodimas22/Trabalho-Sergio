# Trabalho-Sergio
<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <title>Exercícios HTML & CSS</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      background-color: #f0f0f0;
    }
    section {
      padding: 50px 20px;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
    }
    h1.section-title {
      text-align: center;
      margin-bottom: 30px;
      width: 100%;
      font-size: 28px;
      color: #222;
    }

    /* 1. Cartão de Perfil */
    .perfil {
      text-align: center;
    }
    .perfil img {
      width: 120px;
      height: 120px;
      border-radius: 50%;
      margin-bottom: 15px;
    }
    .perfil h2 {
      font-size: 22px;
      color: #333;
    }
    .perfil p {
      color: #666;
      margin-bottom: 20px;
    }
    .perfil a {
      display: block;
      background-color: #0077b6;
      color: #fff;
      padding: 10px;
      margin: 8px auto;
      border-radius: 8px;
      text-decoration: none;
      width: 200px;
      transition: 0.3s;
    }
    .perfil a:hover {
      background-color: #023e8a;
    }

    /* 2. Card de Filme */
    .card {
      width: 220px;
      background-color: #222;
      border-radius: 10px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.5);
      color: #fff;
      overflow: hidden;
    }
    .card img {
      width: 100%;
      border-top-left-radius: 10px;
      border-top-right-radius: 10px;
    }
    .card-content {
      padding: 10px;
    }
    .card h2 {
      font-size: 18px;
      margin: 8px 0;
    }
    .favorito {
      color: #ffd60a;
    }
    .card p {
      font-size: 14px;
      color: #bbb;
    }
    .nota {
      font-weight: bold;
      color: #06d6a0;
    }

    /* 3. To-Do List */
    .tarefa {
      width: 300px;
      background-color: #fff;
      border-radius: 8px;
      padding: 15px;
      margin: 10px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    }
    .tarefa h3 {
      margin: 0 0 8px;
    }
    .tarefa p {
      font-size: 14px;
      color: #555;
    }
    .status {
      display: inline-block;
      margin-top: 10px;
      padding: 5px 10px;
      border-radius: 6px;
      font-size: 13px;
    }
    .status-pendente {
      background-color: #ff6b6b;
      color: #fff;
    }
    .status-progresso {
      background-color: #ffd166;
      color: #000;
    }
    .status-concluida {
      background-color: #06d6a0;
      color: #fff;
    }
    .concluida h3 {
      text-decoration: line-through;
    }

    /* 4. Evento */
    .evento {
      background-image: url('https://via.placeholder.com/600x300');
      background-size: cover;
      background-position: center;
      padding: 30px;
      text-align: center;
      border-radius: 12px;
      color: #fff;
      width: 500px;
    }
    .evento h2 {
      margin-bottom: 10px;
    }
    .evento p {
      margin: 5px 0 15px;
    }
    .evento ul {
      list-style: none;
      padding: 0;
      margin: 15px 0;
    }
    .evento ul li {
      margin: 5px 0;
    }
    .evento a {
      display: inline-block;
      background-color: #0077b6;
      color: #fff;
      padding: 10px 20px;
      border-radius: 8px;
      text-decoration: none;
      transition: 0.3s;
    }
    .evento a:hover {
      background-color: #023e8a;
    }

    /* 5. Depoimento */
    .depoimento {
      width: 400px;
      background-color: #fff;
      border-radius: 8px;
      padding: 20px;
      margin: auto;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    }
    blockquote {
      font-style: italic;
      font-size: 16px;
      color: #444;
      margin: 0 0 15px;
      border-left: 4px solid #0077b6;
      padding-left: 10px;
    }
    .autor {
      font-weight: bold;
      text-align: right;
      margin-bottom: 10px;
    }
    .estrelas {
      color: gold;
      text-align: right;
    }
  </style>
</head>
<body>

  <!-- 1. Cartão de Perfil -->
  <section style="background-color:#f5f5f5;">
    <div>
      <h1 class="section-title">1. Cartão de Perfil</h1>
      <div class="perfil">
        <img src="https://via.placeholder.com/120" alt="Foto de Perfil">
        <h2>João Silva</h2>
        <p>Desenvolvedor Web | Criando ideias digitais</p>
        <a href="#">🌐 Portfólio</a>
        <a href="#">💼 LinkedIn</a>
        <a href="#">💻 GitHub</a>
      </div>
    </div>
  </section>

  <!-- 2. Card de Filme -->
  <section style="background-color:#111;">
    <div>
      <h1 class="section-title" style="color:#fff;">2. Card de Filme</h1>
      <div class="card">
        <img src="https://via.placeholder.com/220x300" alt="Capa Filme">
        <div class="card-content">
          <h2 class="favorito">Inception</h2>
          <p>2010 | Ficção Científica</p>
          <p class="nota">Nota: 8.8/10</p>
        </div>
      </div>
    </div>
  </section>

  <!-- 3. To-Do List -->
  <section style="background-color:#e9ecef;">
    <div>
      <h1 class="section-title">3. To-Do List</h1>
      <div class="tarefa concluida">
        <h3>Finalizar Exercícios de HTML</h3>
        <p>Concluir os exemplos da aula prática</p>
        <span class="status status-concluida">Concluída</span>
      </div>
      <div class="tarefa">
        <h3>Estudar CSS Avançado</h3>
        <p>Revisar seletores e pseudo-classes</p>
        <span class="status status-progresso">Em Progresso</span>
      </div>
    </div>
  </section>

  <!-- 4. Evento -->
  <section>
    <div>
      <h1 class="section-title">4. Evento/Workshop</h1>
      <div class="evento">
        <h2>Workshop de Frontend</h2>
        <p>📅 25 de Setembro, às 19h</p>
        <ul>
          <li>Introdução ao HTML & CSS</li>
          <li>Construindo seu primeiro site</li>
          <li>Perguntas e Respostas</li>
        </ul>
        <a href="#">Inscreva-se Agora!</a>
      </div>
    </div>
  </section>

  <!-- 5. Depoimento -->
  <section style="background-color:#f1f1f1;">
    <div>
      <h1 class="section-title">5. Depoimento</h1>
      <div class="depoimento">
        <blockquote>
          "O curso foi incrível! Consegui aprender HTML e CSS de forma prática e rápida."
        </blockquote>
        <p class="autor">– Maria Souza</p>
        <div class="estrelas">⭐️⭐️⭐️⭐️⭐️</div>
      </div>
    </div>
  </section>

</body>
</html>
