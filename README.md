<!DOCTYPE html>
<html lang="kk">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Керей хан — өмірбаяны</title>
  <style>
    :root{
      --bg:#fffceb;
      --card:#fff;
      --accent:#f6c84c;
      --text:#1b1b1b;
      --muted:#555;
      --radius:14px;
      --pad:20px;
      --maxw:900px;
    }
    body{
      background: linear-gradient(180deg, var(--bg), #fff);
      color:var(--text);
      font-family: Inter, "Helvetica Neue", Arial, sans-serif;
      margin:0;
      padding:40px 16px;
      display:flex;
      justify-content:center;
      -webkit-font-smoothing:antialiased;
    }
    .wrap{
      width:100%;
      max-width:var(--maxw);
    }
    header{
      display:flex;
      gap:16px;
      align-items:center;
      margin-bottom:18px;
    }
    .logo{
      width:72px;
      height:72px;
      border-radius:16px;
      background:linear-gradient(135deg, var(--accent), #f08b3a);
      display:flex;
      align-items:center;
      justify-content:center;
      font-weight:700;
      color:#3a2300;
      box-shadow:0 6px 18px rgba(0,0,0,0.08);
    }
    h1{margin:0; font-size:1.6rem;}
    .card{
      background:var(--card);
      border-radius:var(--radius);
      padding:var(--pad);
      box-shadow:0 8px 30px rgba(23,23,23,0.06);
      line-height:1.6;
    }
    h2{margin-top:0.6rem;}
    p{margin:0.6rem 0; color:var(--muted);}
    ul{margin:0.4rem 0 0 1.1rem; color:var(--muted);}
    footer{margin-top:16px; font-size:0.9rem; color:#6b6b6b;}
    .meta{font-size:0.95rem; color:#3a3a3a; margin-bottom:8px;}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="logo">КХ</div>
      <div>
        <h1>Керей хан — өмірбаяны</h1>
        <div class="meta">XV ғасыр ортасы — Қазақ хандығының негізін қалаушылардың бірі</div>
      </div>
    </header>

    <article class="card">
      <section id="intro">
        <h2>Кіріспе</h2>
        <p>
          Керей (Керей хан) — қазақ халқының қалыптасуындағы маңызды тұлға. Ол
          Жәнібек (Жәнібек хан) деген басқа көсеммен бірге XV ғасырдың ортасында
          Қазақ хандығын құруда жетекшілік жасаған.
        </p>
      </section>

      <section id="early-life">
        <h2>Бастапқы өмірі</h2>
        <p>
          Керей мен Жәнібек Солтүс­тік-Шығыс Түркістан мен Сырдария арнасындағы
          саяси жағдайдан бөлек, өз тайпаларын жинап, тәуелсіздікке ұмтылған.
          Олар Орта Азиядағы үлкен ұлыс — қазақ этностық қауымдастығын құруға
          бастау алған көшбасшылар ретінде танымал.
        </p>
      </section>

      <section id="rule">
        <h2>Хандық қызметі және рөлі</h2>
        <p>
          Керей хан — Қазақ хандығының алғашқы хандарының бірі. Ол мен Жәнібек
          бірігіп өзбек хандығынан бөлініп шыққан адамдарды біріктіріп, жаңа
          мемлекет құруға үлес қосты. Керейдің билігі кезінде көшпелі қоғамның
          дәстүрлері мен рулық-саяси құрылымдары нығая бастады.
        </p>
      </section>

      <section id="achievements">
        <h2>Маңызды жетістіктері</h2>
        <ul>
          <li>Қазақ хандығының құрылуына қатысу — ең басты мұрасы.</li>
          <li>Рулық одақтар мен тайпаларды біріктіру арқылы тұрақты саяси негіз қалаған.</li>
          <li>Халықаралық қатынастарда және көрші халықтармен қарым-қатынаста маңызды рөл атқарған.</li>
        </ul>
      </section>

      <section id="legacy">
        <h2>Мұрасы</h2>
        <p>
          Керей ханның және Жәнібек ханның істері қазіргі қазақ мемлекетінің тарихи
          негізін қалады. Олардың есімдері қазақ халқының тарихында ұлықталып,
          көптеген аңыздар мен тарихи еңбектерде сақталған.
        </p>
      </section>

      <section id="sources">
        <h2>Қосымша ақпарат (ұсыныс)</h2>
        <p>
          Бұл бет қысқаша шолу береді. Толық әрі дәл дерек үшін тарих жайлы
          кітаптарға, ғалымдардың еңбектеріне және ұлттық музейлердің ресми
          материалдарына жүгінуді ұсынамын.
        </p>
      </section>

      <footer>
        Автор: дайындалған үлгі. Бұл HTML-файлды өзіңнің GitHub репозиториіңе
        жүктеп, атауын <code>index.html</code> қылып қойсаң — сайт жұмыс істейді.
      </footer>
    </article>
  </div>
</body>
</html>
