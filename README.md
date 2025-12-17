<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>IPTV Premium</title>

<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">

<style>
  body {
    font-family: 'Inter', sans-serif;
    margin: 0;
    background: #0e1a2b;
    color: #fff;
    display: flex;
    flex-direction: column;
    align-items: center;
  }

  header {
    width: 100%;
    background: #112240;
    padding: 20px;
    text-align: center;
    font-size: 28px;
    font-weight: 700;
    color: #22c55e;
    border-bottom: 3px solid #22c55e;
  }

  .container {
    margin-top: 30px;
    display: grid;
    gap: 20px;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    width: 90%;
    max-width: 1000px;
  }

  .card {
    background: #1e2a3a;
    border-radius: 12px;
    padding: 18px;
    text-align: center;
    box-shadow: 0 4px 12px rgba(0,0,0,0.25);
    transition: transform 0.2s ease, background 0.2s ease;
  }

  .card:hover {
    transform: translateY(-6px);
    background: #253349;
  }

  .card h2 {
    font-size: 22px;
    margin: 10px 0;
    color: #22c55e;
  }
  .card p {
    font-size: 18px;
    margin: 8px 0;
  }

  .btn {
    display: inline-block;
    margin-top: 12px;
    background: #22c55e;
    border: none;
    outline: none;
    padding: 10px 18px;
    border-radius: 8px;
    cursor: pointer;
    font-size: 16px;
    font-weight: 600;
    color: #000;
    transition: background 0.2s ease;
  }
  .btn:hover {
    background: #16a34a;
    color: #fff;
  }
</style>
</head>

<body>

<header>📺 IPTV Premium — Planos</header>

<div class="container">

  <div class="card">
    <h2>1 Mês</h2>
    <p>R$ 25</p>
    <button class="btn">Assinar</button>
  </div>

  <div class="card">
    <h2>2 Meses</h2>
    <p>R$ 50</p>
    <button class="btn">Assinar</button>
  </div>

  <div class="card">
    <h2>3 Meses</h2>
    <p>R$ 75</p>
    <button class="btn">Assinar</button>
  </div>

  <div class="card">
    <h2>4 Meses</h2>
    <p>R$ 100</p>
    <button class="btn">Assinar</button>
  </div>

  <div class="card">
    <h2>1 Ano</h2>
    <p>R$ 250</p>
    <button class="btn">Assinar</button>
  </div>

</div>

</body>
</html>
