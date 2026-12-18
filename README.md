<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>老婆，我爱你</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      overflow: hidden;
      font-family: "Microsoft YaHei", "PingFang SC", sans-serif;
      background: linear-gradient(135deg, #ffe0e8, #fff1f4 55%, #ffd1dc);
      color: #b4234d;
    }
    .message {
      text-align: center;
      padding: 32px;
      animation: appear 1.2s ease-out both;
    }
    h1 {
      margin: 0;
      font-size: clamp(42px, 9vw, 88px);
      letter-spacing: 0.12em;
      text-shadow: 0 8px 24px rgba(180, 35, 77, 0.16);
    }
    p {
      margin-top: 22px;
      font-size: clamp(16px, 3vw, 22px);
      color: #9f4963;
      letter-spacing: 0.18em;
    }
    .heart {
      position: fixed;
      bottom: -40px;
      color: rgba(210, 65, 110, 0.55);
      font-size: 24px;
      animation: float 8s linear infinite;
      user-select: none;
    }
    .heart:nth-of-type(2) { left: 12%; animation-delay: 1s; font-size: 30px; }
    .heart:nth-of-type(3) { left: 32%; animation-delay: 3s; font-size: 18px; }
    .heart:nth-of-type(4) { left: 68%; animation-delay: 0.5s; font-size: 34px; }
    .heart:nth-of-type(5) { left: 88%; animation-delay: 2.5s; font-size: 22px; }
    @keyframes float {
      from { transform: translateY(0) rotate(0deg); opacity: 0; }
      15% { opacity: 1; }
      to { transform: translateY(-115vh) rotate(25deg); opacity: 0; }
    }
    @keyframes appear {
      from { opacity: 0; transform: scale(.88); }
      to { opacity: 1; transform: scale(1); }
    }
  </style>
</head>
<body>
  <div class="message">
    <h1>老婆我爱你</h1>
    <p>往后余生，只有俺的小璐梅 ♡</p>
  </div>
  <span class="heart" style="left:5%">♥</span>
  <span class="heart">♥</span>
  <span class="heart">♥</span>
  <span class="heart">♥</span>
  <span class="heart">♥</span>
</body>
</html>
