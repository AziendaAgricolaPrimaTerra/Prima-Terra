# Prima-Terra
<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no" />
  <meta http-equiv="Cache-Control" content="no-store" />
  <meta http-equiv="Pragma" content="no-cache" />
  <meta http-equiv="Expires" content="0" />
  <title>Prima Terra</title>

  <style>
    * {
      box-sizing: border-box;
    }

    html, body {
      -webkit-text-size-adjust: 100%;
    }

    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Arial, sans-serif;
      background:
        radial-gradient(circle at top, #6f1020 0%, #3e0d16 26%, #1c1717 58%, #111 100%);
      color: #f7f1ea;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 28px;
    }

    .card {
      width: 100%;
      max-width: 540px;
      background: rgba(247, 241, 234, 0.09);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      border: 1px solid rgba(255,255,255,0.16);
      border-radius: 28px;
      padding: 30px 24px 26px;
      box-shadow: 0 20px 60px rgba(0,0,0,0.35);
      text-align: center;
    }

    .eyebrow {
      display: inline-block;
      font-size: 12px;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: #f6d9c0;
      margin-bottom: 12px;
    }

    h1 {
      margin: 0 0 10px;
      font-size: 34px;
      letter-spacing: 0.04em;
    }

    p {
      margin: 0 0 10px;
      color: #f3e7da;
      line-height: 1.5;
      font-size: 16px;
    }

    .location {
      margin: 0 0 22px;
      color: #f6d9c0;
      font-size: 15px;
      font-weight: 600;
    }

    .btn {
      display: block;
      width: 100%;
      text-decoration: none;
      margin: 14px 0;
      padding: 17px 18px;
      border-radius: 18px;
      font-weight: 700;
      font-size: 17px;
      transition: transform .15s ease, opacity .15s ease;
    }

    .btn:hover {
      transform: translateY(-2px) scale(1.02);
      opacity: 0.98;
    }

    .btn-primary {
      background: linear-gradient(135deg, #8b0000, #e63946);
      color: white;
      box-shadow: 0 12px 24px rgba(164, 34, 53, 0.45);
    }

    .btn-secondary {
      background: #f5ede5;
      color: #231919;
      box-shadow: 0 12px 24px rgba(0, 0, 0, 0.18);
    }

    .btn-map {
      background: linear-gradient(135deg, #8b0000, #e63946);
      color: #fff;
      border: none;
      box-shadow: 0 12px 28px rgba(230, 57, 70, 0.45);
    }

    .btn-contacts {
      background: #ffffff;
      color: #3e0d16;
      box-shadow: 0 12px 24px rgba(0,0,0,0.25);
    }

    .divider {
      width: 72px;
      height: 3px;
      background: linear-gradient(90deg, transparent, rgba(255,255,255,0.9), transparent);
      margin: 24px auto 18px;
      border-radius: 99px;
    }

    .logo-wrap {
      margin-top: 14px;
    }

    .logo {
      width: 180px;
      max-width: 72%;
      height: auto;
      border-radius: 18px;
      background: rgba(255,255,255,0.06);
      padding: 8px;
    }

    .footer {
      margin-top: 14px;
      font-size: 13px;
      color: #ead6c6;
      opacity: 0.9;
      letter-spacing: 0.12em;
    }
  </style>
</head>
<body>
  <main class="card">
    <div class="eyebrow">Prima Terra</div>
    <h1>Prima Terra</h1>
    <p>Scegli dove andare.</p>
    <div class="location">Manduria, Puglia</div>

    <a class="btn btn-primary" href="https://www.instagram.com/primaterrawine?igsh=ajY0dzd1MG5sZXB6&utm_source=qr" target="_blank">
      Instagram
    </a>

    <a class="btn btn-secondary" href="https://drive.google.com/file/d/1AsVLHTcZxn-T9b8zXqxGCqpB-nR-114X/view?usp=drivesdk" target="_blank">
      Brochure
    </a>

    <a class="btn btn-map" href="https://www.google.com/maps/search/?api=1&query=Manduria%2C%20Puglia" target="_blank">
      Apri la mappa
    </a>

    <a class="btn btn-contacts" href="https://drive.google.com/file/d/1dsUzsf10ljC5xUHP8GA8Ovn5NgsBAAnf/view?usp=drivesdk" target="_blank">
      Contatti
    </a>

    <div class="divider"></div>

    <div class="logo-wrap">
      <img class="logo" src="logo.png" alt="Logo Prima Terra">
    </div>

    <div class="footer">PRIMA TERRA</div>
  </main>
</body>
</html>
