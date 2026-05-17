<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8"/>
  <meta name="viewport" content="width=device-width,initial-scale=1"/>
  <title>S.trading — Candles Demo</title>
  <link rel="stylesheet" href="style.css">
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
</head>
<body>
  <div class="frame">
    <header class="topbar">
      <div class="left"><div class="logo">SA</div><div class="title">S.trading</div></div>
      <div class="right">Demo Candles</div>
    </header>

    <main class="main">
      <section class="chart-area">
        <canvas id="candleChart" width="1000" height="520"></canvas>
        <div id="crosshair" class="crosshair" style="display:none"></div>
      </section>

      <aside class="panel">
        <div class="pair">BTC/USDT</div>
        <div class="price" id="livePrice">29,500.00</div>
        <div class="controls">
          <button id="start">Start</button>
          <button id="stop">Stop</button>
          <button id="reset">Reset</button>
        </div>
        <h4>Orders (demo)</h4>
        <ul id="orders"></ul>
      </aside>
    </main>
  </div>

  <script src="app.js"></script>
</body>
</html>
