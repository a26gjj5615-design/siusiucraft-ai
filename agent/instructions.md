<!DOCTYPE html>
<html lang="ko">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Minecraft Site</title>
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <header class="topbar">
      <div class="logo">MineCraft</div>
      <nav>
        <a href="#home">홈</a>
        <a href="#game">게임</a>
        <a href="#about">소개</a>
      </nav>
    </header>

    <main>
      <section id="home" class="hero">
        <h1>블록을 쌓고, 세상을 탐험하세요</h1>
        <p>마인크래프트 스타일 웹 게임 사이트</p>
        <button id="playBtn">게임 시작</button>
      </section>

      <section id="game" class="game-panel">
        <canvas id="gameCanvas" width="960" height="540"></canvas>
      </section>

      <section id="about" class="about">
        <h2>게임 소개</h2>
        <p>블록 설치, 이동, 채집, 월드 생성 기능을 가진 웹 게임.</p>
      </section>
    </main>

    <script src="app.js"></script>
  </body>
</html>