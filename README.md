<!DOCTYPE html>
<html lang="kk">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Фатима</title>
  <style>
    body {
      margin: 0;
      height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      background: #f7c6d0;
      font-family: Arial, sans-serif;
      overflow: hidden;
      text-align: center;
      padding: 16px;
    }
    h1 {
      font-size: 28px;
      margin-bottom: 24px;
      color: #111;
    }
    .btns {
      display: flex;
      gap: 16px;
      align-items: center;
      justify-content: center;
      flex-wrap: wrap;
    }
    button {
      border: none;
      border-radius: 8px;
      color: #fff;
      cursor: pointer;
      transition: transform 0.2s ease, font-size 0.2s ease, padding 0.2s ease, opacity 0.2s ease;
    }
    #yes {
      background: #16a34a;
      font-size: 26px;
      padding: 18px 44px;
    }
    #no {
      background: #dc2626;
      font-size: 13px;
      padding: 7px 14px;
    }
  </style>
</head>
<body>
  <h1 id="title">сен лохснба?</h1>
  <div class="btns">
    <button id="yes">Иә</button>
    <button id="no">Жоқ</button>
  </div>

  <script>
    const noBtn = document.getElementById('no');
    const yesBtn = document.getElementById('yes');
    const title = document.getElementById('title');

    let noScale = 1;
    let yesScale = 1;
    let clicks = 0;

    noBtn.addEventListener('click', () => {
      clicks += 1;
      noScale = Math.max(0.2, noScale - 0.16);
      yesScale = Math.min(1.8, yesScale + 0.12);

      noBtn.style.transform = `scale(${noScale})`;
      yesBtn.style.transform = `scale(${yesScale})`;

      if (clicks >= 5) {
        noBtn.style.opacity = '0.35';
      }
    });

    yesBtn.addEventListener('click', () => {
      title.textContent = 'былген едым лох екенынды';
      noBtn.style.display = 'none';
      yesBtn.style.transform = 'scale(1.1)';
    });
  </script>
</body>
</html>
