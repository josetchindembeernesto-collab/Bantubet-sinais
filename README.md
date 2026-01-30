# Bantubet-sinais
Bantubet sinais
<!DOCTYPE html>
<html lang="pt">
<head>
  <meta charset="UTF-8">
  <title>Sinais BantuBet</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f2f2f2;
      margin: 0;
      padding: 0;
    }
    .container {
      max-width: 420px;
      margin: auto;
      background: #fff;
      padding: 16px;
      border-radius: 12px;
      margin-top: 20px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
      text-align: center;
    }
    .cover {
      width: 100%;
      border-radius: 12px;
      max-height: 160px;
      object-fit: cover;
      margin-bottom: 10px;
    }
    h1 {
      font-size: 20px;
      margin: 6px 0;
    }
    .prediction {
      font-size: 22px;
      margin: 12px 0;
      font-weight: bold;
      color: #0a7c2f;
    }
    button, a.button {
      display: block;
      width: 100%;
      padding: 14px;
      margin-top: 10px;
      font-size: 16px;
      border-radius: 8px;
      border: none;
      cursor: pointer;
      text-decoration: none;
    }
    .change {
      background: #222;
      color: #fff;
    }
    .affiliate {
      background: #0a7c2f;
      color: #fff;
      font-weight: bold;
    }
  </style>
</head>
<body>

<div class="container">
  <img src="https://i.imgur.com/6Z8FZQx.jpg" class="cover" alt="Capa">

  <h1>BantuBet – Sinais</h1>

  <div class="prediction" id="prediction">
    Previsão: 1.85x
  </div>

  <button class="change" onclick="changePrediction()">
    Alterar previsão
  </button>

  <a class="button affiliate"
     href="https://bantubet.co.ao/affiliates/?btag=2331866"
     target="_blank">
     CRIAR CONTA NA BANTUBET
  </a>
</div>

<script>
function changePrediction() {
  const nova = prompt("Digite a nova previsão (ex: 2.10x):");
  if (nova) {
    document.getElementById("prediction").innerText =
      "Previsão: " + nova;
  }
}
</script>

</body>
</html>
