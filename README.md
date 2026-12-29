<!DOCTYPE html>
<html lang="kk">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Кешірім</title>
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
    }
    h1 {
      font-size: 28px;
      margin-bottom: 24px;
      color: #111;
    }
    .btns {
      display: flex;
      gap: 16px;
      position: relative;
    }
    button {
      border: none;
      padding: 12px 28px;
      font-size: 18px;
      border-radius: 8px;
      color: #fff;
      cursor: pointer;
    }
    #yes { background: #16a34a; }
    #no  { background: #dc2626; position: relative; }
  </style>
</head>
<body>
  <h1 id="title">Айпатша мені кешірші</h1>
  <div class="btns">
    <button id="yes">Иә</button>
    <button id="no">Жоқ</button>
  </div>

  <script>
    const noBtn = document.getElementById('no');
    const yesBtn = document.getElementById('yes');
    const title = document.getElementById('title');

    function moveNo() {
      const x = (Math.random() - 0.5) * 260;
      const y = (Math.random() - 0.5) * 260;
      noBtn.style.transform = `translate(${x}px, ${y}px)`;
    }

    noBtn.addEventListener('mouseenter', moveNo);
    noBtn.addEventListener('touchstart', (e) => { e.preventDefault(); moveNo(); });

    yesBtn.addEventListener('click', () => {
      title.textContent = 'Рақмет! Жақсы көремін ❤️';
      noBtn.style.display = 'none';
    });
  </script>
</body>
</html>
