<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Тебе эмоция ❤️</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Caveat:wght@400;600&family=Marck+Script&display=swap');

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: 'Caveat', cursive;
      background: #1a0b12;
      color: #fff;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      overflow: hidden;
    }

    .screen {
      width: 100%;
      max-width: 400px;
      height: 100vh;
      max-height: 800px;
      display: none;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      padding: 20px;
      position: relative;
      background: radial-gradient(circle at center, #3d1a2a 0%, #14060c 100%);
    }

    .screen.active { display: flex; }

    /* --- Экран 1: Замок --- */
    .lock-title {
      font-size: 2.2rem;
      text-align: center;
      margin-bottom: 10px;
      color: #fce4ec;
      text-shadow: 0 0 10px rgba(255, 182, 193, 0.5);
    }

    .lock-subtitle {
      font-size: 1.5rem;
      color: #ff9eb5;
      margin-bottom: 30px;
      font-style: italic;
    }

    .input-word {
      width: 80%;
      padding: 15px;
      border-radius: 30px;
      border: 1px solid #ff9eb5;
      background: rgba(255, 255, 255, 0.05);
      color: #fff;
      font-family: 'Caveat', cursive;
      font-size: 1.4rem;
      text-align: center;
      outline: none;
      margin-bottom: 20px;
    }

    .input-word::placeholder { color: rgba(255, 255, 255, 0.3); }

    .btn {
      background: linear-gradient(135deg, #ff9eb5, #ff6b8b);
      border: none;
      padding: 12px 30px;
      border-radius: 30px;
      color: #fff;
      font-family: 'Caveat', cursive;
      font-size: 1.4rem;
      cursor: pointer;
      box-shadow: 0 0 20px rgba(255, 107, 139, 0.5);
      transition: transform 0.2s;
    }

    .btn:active { transform: scale(0.95); }

    .error-text {
      color: #ff6b8b;
      margin-top: 15px;
      font-size: 1.2rem;
      display: none;
    }

    /* --- Экран 2: Конверт --- */
    .envelope-wrapper {
      perspective: 1000px;
      margin-bottom: 30px;
      cursor: pointer;
    }

    .envelope {
      width: 240px;
      height: 160px;
      background: #fce4ec;
      border-radius: 10px;
      position: relative;
      box-shadow: 0 0 40px rgba(255, 182, 193, 0.6);
      display: flex;
      justify-content: center;
      align-items: center;
      transition: transform 0.5s;
    }

    .envelope::before {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      border-left: 120px solid transparent;
      border-right: 120px solid transparent;
      border-top: 80px solid #f8bbd0;
      border-radius: 10px 10px 0 0;
    }

    .seal {
      width: 40px;
      height: 40px;
      background: #ff6b8b;
      border-radius: 50%;
      position: absolute;
      z-index: 2;
      box-shadow: 0 0 10px rgba(0,0,0,0.3);
    }

    .name-on-env {
      position: absolute;
      bottom: 20px;
      font-size: 1.8rem;
      color: #d81b60;
      z-index: 2;
    }

    .open-text {
      color: #ff9eb5;
      font-size: 1.5rem;
      font-style: italic;
      animation: pulse 2s infinite;
    }

    @keyframes pulse {
      0%, 100% { opacity: 0.6; }
      50% { opacity: 1; }
    }

    /* --- Экран 3: Письмо --- */
    .letter-card {
      background: #fce4ec;
      color: #4a1525;
      width: 90%;
      padding: 25px;
      border-radius: 15px;
      box-shadow: 0 0 30px rgba(255, 182, 193, 0.4);
      max-height: 82vh;
      overflow-y: auto;
      position: relative;
    }

    .letter-card h1 {
      font-family: 'Marck Script', cursive;
      font-size: 1.8rem;
      color: #d81b60;
      margin-bottom: 15px;
    }

    .letter-card p {
      font-size: 1.3rem;
      line-height: 1.4;
      margin-bottom: 15px;
      color: #5d2035;
    }

    .letter-photo {
      width: 100%;
      border-radius: 10px;
      margin-top: 15px;
      margin-bottom: 15px;
      border: 4px solid #fff;
      box-shadow: 0 5px 15px rgba(0,0,0,0.2);
    }

    .choice-btn {
      display: block;
      width: 100%;
      background: #ff6b8b;
      color: #fff;
      border: none;
      padding: 14px;
      border-radius: 25px;
      font-family: 'Caveat', cursive;
      font-size: 1.5rem;
      margin-top: 15px;
      cursor: pointer;
      transition: background 0.3s;
      box-shadow: 0 0 15px rgba(255, 107, 139, 0.5);
    }

    .choice-btn:hover { background: #e91e63; }

    /* --- Экран 4: Финал --- */
    .final-text {
      font-size: 2.2rem;
      text-align: center;
      color: #fce4ec;
      animation: fadeIn 1.5s;
      padding: 20px;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body>

  <!-- Экран 1: Замок -->
  <div class="screen active" id="screen-lock">
    <div class="lock-title">Эта эмоция закрыта словом</div>
    <div class="lock-subtitle">Ты любишь меня</div>
    <input type="text" id="secretInput" class="input-word" placeholder="слово...">
    <button class="btn" onclick="checkWord()">Открыть</button>
    <div class="error-text" id="errorText">Не то слово, попробуй ещё ❤️</div>
  </div>

  <!-- Экран 2: Конверт -->
  <div class="screen" id="screen-envelope">
    <div class="envelope-wrapper" onclick="openEnvelope()">
      <div class="envelope">
        <div class="seal"></div>
        <div class="name-on-env">Анита</div>
      </div>
    </div>
    <div class="open-text">открой, это тебе</div>
  </div>

  <!-- Экран 3: Письмо -->
  <div class="screen" id="screen-letter">
    <div class="letter-card">
      <h1>это тебе, Анита</h1>
      
      <p>Анита, привет. Я не умею красиво говорить, поэтому скажу как есть.</p>
      
      <p>Мы общаемся всего месяц, но ты уже стала для меня очень важной. Я жду твоих сообщений, улыбаюсь, когда вижу их, и вспоминаю наши разговоры.</p>
      
      <p>Ты прекрасная девушка. Не только красивая, но и настоящая — с тобой легко и интересно. Я хочу узнавать тебя дальше.</p>
      
      <p>Я бы очень хотел, чтобы ты стала моей девушкой. Я не тороплю и не давлю, просто честно говорю, что чувствую.</p>
      
      <p>Если ты чувствуешь то же самое — нажми на кнопку ниже. Я очень жду ответа ❤️</p>
      
      <!-- Фото снизу, отображается сразу -->
      <img src="IMG_20261228_185839.jpg" alt="Наше фото" class="letter-photo">
      
      <button class="choice-btn" onclick="finishChoice()">Да ❤️</button>
    </div>
  </div>

  <!-- Экран 4: Финал -->
  <div class="screen" id="screen-final">
    <div class="final-text" id="finalMessage">Ты сказала «да»... Я самый счастливый на свете ❤️</div>
  </div>

  <script>
    // ПРАВИЛЬНОЕ СЛОВО
    const SECRET_WORD = "да"; 

    function checkWord() {
      const input = document.getElementById('secretInput').value.trim().toLowerCase();
      const error = document.getElementById('errorText');
      
      if (input === SECRET_WORD) {
        document.getElementById('screen-lock').classList.remove('active');
        document.getElementById('screen-envelope').classList.add('active');
      } else {
        error.style.display = 'block';
        const screen = document.getElementById('screen-lock');
        screen.style.animation = 'shake 0.5s';
        setTimeout(() => screen.style.animation = '', 500);
      }
    }

    function openEnvelope() {
      document.getElementById('screen-envelope').classList.remove('active');
      document.getElementById('screen-letter').classList.add('active');
    }

    function finishChoice() {
      document.getElementById('screen-letter').classList.remove('active');
      document.getElementById('screen-final').classList.add('active');
    }
  </script>
</body>
</html>
