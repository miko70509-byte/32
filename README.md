<!DOCTYPE html>
<html lang="ru" data-theme="light">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#fafafa">
<title>Что делаешь?</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300..700&display=swap" rel="stylesheet">

<script>
(function () {
  try {
    var saved = localStorage.getItem('theme');
    var sys = matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light';
    document.documentElement.dataset.theme = saved || sys;
  } catch (e) {}
})();
</script>

<style>
  :root {
    --bg: #fafafa;
    --fg: #111113;
    --muted: #8a8a90;
    --line: #e6e6e8;
    --btn-bg: #111113;
    --btn-fg: #fafafa;
    --glow: rgba(17, 17, 19, .045);
  }

  [data-theme="dark"] {
    --bg: #0d0d0f;
    --fg: #f4f4f6;
    --muted: #8b8b93;
    --line: #2a2a2e;
    --btn-bg: #f4f4f6;
    --btn-fg: #0d0d0f;
    --glow: rgba(255, 255, 255, .055);
  }

  *, *::before, *::after { box-sizing: border-box; }

  html {
    background: var(--bg);
    transition: background-color .45s ease;
  }

  body {
    margin: 0;
    min-height: 100vh;
    min-height: 100dvh;
    display: grid;
    place-items: center;
    padding: 32px 22px;
    overflow: hidden;
    font-family: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    color: var(--fg);
    -webkit-font-smoothing: antialiased;
    transition: color .45s ease;
  }

  /* Едва заметное свечение, следующее за курсором */
  body::before {
    content: "";
    position: fixed;
    inset: 0;
    z-index: -1;
    pointer-events: none;
    background: radial-gradient(
      520px circle at var(--mx, 50%) var(--my, 50%),
      var(--glow),
      transparent 65%
    );
    transition: background .15s linear;
  }

  .theme-toggle {
    position: fixed;
    top: max(18px, env(safe-area-inset-top));
    right: max(18px, env(safe-area-inset-right));
    width: 42px;
    height: 42px;
    padding: 0;
    border: 1px solid var(--line);
    border-radius: 50%;
    background: transparent;
    color: var(--fg);
    cursor: pointer;
    z-index: 10;
    -webkit-tap-highlight-color: transparent;
    transition: border-color .3s, transform .3s, color .45s;
  }

  .theme-toggle:hover { transform: scale(1.06); border-color: var(--muted); }
  .theme-toggle:active { transform: scale(.94); }
  .theme-toggle:focus-visible { outline: 2px solid var(--fg); outline-offset: 3px; }

  .icon {
    position: absolute;
    inset: 0;
    margin: auto;
    width: 18px;
    height: 18px;
    transition: opacity .3s, transform .45s cubic-bezier(.22,.61,.36,1);
  }

  [data-theme="light"] .icon-sun  { opacity: 0; transform: rotate(-90deg) scale(.6); }
  [data-theme="light"] .icon-moon { opacity: 1; transform: none; }
  [data-theme="dark"]  .icon-moon { opacity: 0; transform: rotate(90deg) scale(.6); }
  [data-theme="dark"]  .icon-sun  { opacity: 1; transform: none; }

  .stage {
    display: grid;
    grid-template-areas: "stack";
    place-items: center;
    width: min(760px, 100%);
  }

  .panel {
    grid-area: stack;
    width: 100%;
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    opacity: 1;
    visibility: visible;
    transform: none;
    filter: blur(0);
    transition:
      opacity .45s cubic-bezier(.22,.61,.36,1),
      transform .5s cubic-bezier(.22,.61,.36,1),
      filter .45s ease,
      visibility 0s;
  }

  .panel.is-hidden {
    opacity: 0;
    visibility: hidden;
    pointer-events: none;
    transform: translateY(-14px) scale(.99);
    filter: blur(6px);
    transition:
      opacity .35s ease,
      transform .35s ease,
      filter .35s ease,
      visibility 0s linear .35s;
  }

  .question {
    margin: 0 0 clamp(34px, 8vh, 54px);
    font-size: clamp(2.5rem, 9vw, 5rem);
    font-weight: 500;
    line-height: 1.02;
    letter-spacing: -0.045em;
    text-wrap: balance;
  }

  .form {
    width: min(440px, 100%);
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 28px;
  }

  .field {
    position: relative;
    width: 100%;
  }

  .field input {
    width: 100%;
    padding: 12px 0 14px;
    border: 0;
    border-bottom: 1px solid var(--line);
    border-radius: 0;
    background: transparent;
    color: var(--fg);
    font: inherit;
    font-size: clamp(1rem, 3vw, 1.18rem);
    font-weight: 400;
    text-align: center;
    outline: none;
    appearance: none;
    transition: border-color .3s, color .45s;
  }

  .field input::placeholder {
    color: var(--muted);
    opacity: .7;
  }

  .field::after {
    content: "";
    position: absolute;
    left: 0;
    right: 0;
    bottom: 0;
    height: 1px;
    background: var(--fg);
    transform: scaleX(0);
    transform-origin: center;
    transition: transform .45s cubic-bezier(.22,.61,.36,1), background-color .45s;
  }

  .field:focus-within::after { transform: scaleX(1); }

  .field.shake { animation: shake .4s cubic-bezier(.36,.07,.19,.97); }

  @keyframes shake {
    0%, 100% { transform: translateX(0); }
    20% { transform: translateX(-7px); }
    40% { transform: translateX(6px); }
    60% { transform: translateX(-4px); }
    80% { transform: translateX(2px); }
  }

  .btn {
    padding: 14px 30px;
    border: 1px solid transparent;
    border-radius: 3px;
    background: var(--btn-bg);
    color: var(--btn-fg);
    font: inherit;
    font-size: .94rem;
    font-weight: 500;
    letter-spacing: .005em;
    cursor: pointer;
    -webkit-tap-highlight-color: transparent;
    transition:
      transform .25s cubic-bezier(.22,.61,.36,1),
      background-color .45s,
      color .45s,
      border-color .25s;
  }

  .btn:hover { transform: translateY(-1px); }
  .btn:active { transform: translateY(0) scale(.98); }
  .btn:focus-visible { outline: 2px solid var(--fg); outline-offset: 4px; }

  .btn.ghost {
    background: transparent;
    color: var(--fg);
    border-color: var(--line);
  }

  .btn.ghost:hover { border-color: var(--muted); }

  .done { gap: 0; }

  .eyebrow {
    margin: 0 0 14px;
    font-size: .72rem;
    font-weight: 600;
    letter-spacing: .2em;
    text-transform: uppercase;
    color: var(--muted);
  }

  .confirm-title {
    margin: 0;
    max-width: 22ch;
    font-size: clamp(1.8rem, 5.4vw, 3.1rem);
    font-weight: 500;
    line-height: 1.12;
    letter-spacing: -0.04em;
    text-wrap: balance;
  }

  .answer-echo {
    margin: 20px 0 36px;
    max-width: 40ch;
    font-size: clamp(.93rem, 2.5vw, 1.04rem);
    line-height: 1.5;
    color: var(--muted);
    overflow-wrap: anywhere;
  }

  .answer-echo span {
    color: var(--fg);
    font-weight: 500;
  }

  @media (max-width: 420px) {
    body { padding: 28px 20px; }
    .form { gap: 24px; }
    .btn { width: 100%; max-width: 300px; }
    .theme-toggle { width: 40px; height: 40px; }
  }

  @media (prefers-reduced-motion: reduce) {
    *, *::before, *::after {
      animation-duration: .001ms !important;
      animation-iteration-count: 1 !important;
      transition-duration: .001ms !important;
    }
  }
</style>
</head>

<body>
  <button class="theme-toggle" id="themeToggle" type="button" aria-label="Переключить тему">
    <svg class="icon icon-moon" viewBox="0 0 24 24" fill="none" stroke="currentColor"
         stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
      <path d="M20.8 13.4A8.6 8.6 0 1 1 10.6 3.2a6.9 6.9 0 0 0 10.2 10.2Z"/>
    </svg>
    <svg class="icon icon-sun" viewBox="0 0 24 24" fill="none" stroke="currentColor"
         stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
      <circle cx="12" cy="12" r="4.1"/>
      <path d="M12 2.4v2.2M12 19.4v2.2M2.4 12h2.2M19.4 12h2.2M5.3 5.3l1.6 1.6M17.1 17.1l1.6 1.6M18.7 5.3l-1.6 1.6M6.9 17.1l-1.6 1.6"/>
    </svg>
  </button>

  <main class="stage">
    <section class="panel" id="askPanel">
      <h1 class="question">Что делаешь?</h1>

      <form class="form" id="form" autocomplete="off" novalidate>
        <div class="field" id="field">
          <input id="answer" type="text" maxlength="120" placeholder="Пишу код…"
                 aria-label="Твой ответ" enterkeyhint="send" spellcheck="false">
        </div>
        <button class="btn" type="submit">Отправить</button>
      </form>
    </section>

    <section class="panel done is-hidden" id="donePanel" aria-hidden="true">
      <p class="eyebrow">Принято</p>
      <h1 class="confirm-title" id="confirmTitle">Продуктивного тебе занятия!</h1>
      <p class="answer-echo">«<span id="echo"></span>»</p>
      <button class="btn ghost" id="againBtn" type="button">Ответить заново</button>
    </section>
  </main>

<script>
(function () {
  'use strict';

  var root = document.documentElement;
  var themeToggle = document.getElementById('themeToggle');
  var themeMeta = document.querySelector('meta[name="theme-color"]');

  function applyTheme(theme, persist) {
    root.dataset.theme = theme;
    if (themeMeta) {
      themeMeta.setAttribute('content', theme === 'dark' ? '#0d0d0f' : '#fafafa');
    }
    if (persist) {
      try { localStorage.setItem('theme', theme); } catch (e) {}
    }
  }

  themeToggle.addEventListener('click', function () {
    applyTheme(root.dataset.theme === 'dark' ? 'light' : 'dark', true);
  });

  // Мягкое свечение за курсором
  var reduceMotion = matchMedia('(prefers-reduced-motion: reduce)').matches;

  if (!reduceMotion) {
    window.addEventListener('pointermove', function (e) {
      root.style.setProperty('--mx', e.clientX + 'px');
      root.style.setProperty('--my', e.clientY + 'px');
    }, { passive: true });
  }

  var form = document.getElementById('form');
  var field = document.getElementById('field');
  var input = document.getElementById('answer');
  var askPanel = document.getElementById('askPanel');
  var donePanel = document.getElementById('donePanel');
  var echo = document.getElementById('echo');
  var confirmTitle = document.getElementById('confirmTitle');
  var againBtn = document.getElementById('againBtn');

  /* ---------- Правила ответов ---------- */
  var rules = [
    { re: /(код|программ|разработ|верста|деплой|баг|пишу.*бот|сайт)/i,
      msg: ['Продуктивного тебе занятия!', 'Хорошего кода и минимум багов!', 'Пусть всё компилируется с первого раза!'] },

    { re: /(работ|задач|проект|дедлайн|созвон|собрани|офис)/i,
      msg: ['Продуктивного тебе занятия!', 'Хорошего рабочего дня!', 'Пусть дедлайны будут добрыми.'] },

    { re: /(учусь|учу|изуча|лекци|экзамен|домашк|сессия|школ|универ)/i,
      msg: ['Успехов в учёбе!', 'Хорошего урока!', 'Пусть знания заходят легко.'] },

    { re: /(отдых|отдыха|сплю|спать|лежу|расслаб|ничего не делаю)/i,
      msg: ['Хорошего отдыха!', 'Отдых — тоже дело. Приятного!', 'Расслабляйся на здоровье.'] },

    { re: /(ем|кушаю|обед|ужин|завтрак|кофе|чай|перекус|готовлю|ем\b)/i,
      msg: ['Приятного аппетита!', 'Вкусного перерыва!', 'Хорошего чая и спокойной минуты.'] },

    { re: /(гуля|прогул|иду|еду|дорог|путь|трениров|бега|спорт|зал)/i,
      msg: ['Хорошей дороги!', 'Лёгкой прогулки!', 'Хорошей тренировки!'] },

    { re: /(чита|книг|статья|статью)/i,
      msg: ['Приятного чтения!', 'Хорошей книги!', 'Пусть текст будет увлекательным.'] },

    { re: /(игра|игру|гейм|steam|ps\d|xbox)/i,
      msg: ['Хорошей игры!', 'Побед в игре!', 'Пусть всё получается.'] },

    { re: /(смотр|фильм|сериал|видео|ютуб|youtube|кино)/i,
      msg: ['Приятного просмотра!', 'Хорошего фильма!', 'Уютного сеанса.'] },

    { re: /(слуша|музык|подкаст|аудио)/i,
      msg: ['Приятного прослушивания!', 'Хорошей музыки!', 'Пусть играет что-то любимое.'] },

    { re: /(дума|размышл|мечта|планир)/i,
      msg: ['Хорошо подумать!', 'Пусть мысли сложатся в план.', 'Мечтай с удовольствием.'] },

    { re: /(скучно|ничего|бездель|нечего)/i,
      msg: ['Иногда ничего не делать — тоже дело.', 'Скука — тоже состояние. Принято.', 'Пусть появится что-то интересное.'] },

    { re: /(тебя|ты как|как ты|ты что|а ты)/i,
      msg: ['У меня всё отлично — отвечаю на вопросы :)', 'Я тут, слушаю тебя внимательно.', 'Всё хорошо. А ты молодец, что ответил.'] },

    { re: /(писать|текст|статья|пост|блог|редакт)/i,
      msg: ['Хорошего текста!', 'Пусть слова находятся легко.', 'Творческого настроения!'] }
  ];

  var fallback = [
    'Записал. Хорошего дня!',
    'Принято. Пусть всё получится!',
    'Отлично. Так держать!',
    'Понял тебя. Хорошего занятия!',
    'Принято. Хорошего настроения!'
  ];

  function pickResponse(text) {
    for (var i = 0; i < rules.length; i++) {
      if (rules[i].re.test(text)) {
        var m = rules[i].msg;
        return Array.isArray(m) ? m[Math.floor(Math.random() * m.length)] : m;
      }
    }
    return fallback[Math.floor(Math.random() * fallback.length)];
  }

  /* ---------- Логика интерфейса ---------- */
  function showPanel(show, hide) {
    hide.classList.add('is-hidden');
    hide.setAttribute('aria-hidden', 'true');
    show.classList.remove('is-hidden');
    show.removeAttribute('aria-hidden');
  }

  function shake() {
    field.classList.remove('shake');
    void field.offsetWidth;
    field.classList.add('shake');
  }

  field.addEventListener('animationend', function () {
    field.classList.remove('shake');
  });

  form.addEventListener('submit', function (e) {
    e.preventDefault();

    var value = input.value.replace(/\s+/g, ' ').trim();

    if (!value) {
      shake();
      input.focus({ preventScroll: true });
      return;
    }

    echo.textContent = value;
    confirmTitle.textContent = pickResponse(value);
    showPanel(donePanel, askPanel);

    setTimeout(function () {
      againBtn.focus({ preventScroll: true });
    }, 420);
  });

  againBtn.addEventListener('click', function () {
    input.value = '';
    showPanel(askPanel, donePanel);

    setTimeout(function () {
      input.focus({ preventScroll: true });
    }, 380);
  });

  if (matchMedia('(hover: hover) and (pointer: fine)').matches) {
    setTimeout(function () {
      input.focus({ preventScroll: true });
    }, 500);
  }
})();
</script>
</body>
</html>
