[okabungo.html](https://github.com/user-attachments/files/35614452/okabungo.html)
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="robots" content="noindex, nofollow">
  <title>岡文吾商店｜高崎のこだわり洋食・テイクアウト</title>
  <!-- Google Fontsで一気にプロっぽいフォントにする -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;700&family=Shippori+Mincho:wght@600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --primary: #8b261d;      /* 食欲をそそる深い臙脂（えんじ）色 */
      --accent: #c59b27;       /* 高級感あるゴールド */
      --bg-cream: #f9f6f0;     /* 温かみのある生成り背景 */
      --text-dark: #2b2623;
      --text-muted: #6e655f;
    }
    * { box-sizing: border-box; }
    body {
      font-family: 'Noto Sans JP', sans-serif;
      margin: 0;
      padding: 0;
      background-color: var(--bg-cream);
      color: var(--text-dark);
      line-height: 1.7;
      -webkit-font-smoothing: antialiased;
    }
    .mincho { font-family: 'Shippori Mincho', serif; }

    /* サンプル通知バー */
    .sample-bar {
      background: #1a1817;
      color: #e0d8c8;
      text-align: center;
      font-size: 11px;
      padding: 6px 10px;
      letter-spacing: 0.05em;
    }

    /* ヘッダー */
    header {
      background: #fff;
      padding: 16px 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-bottom: 1px solid #eae2d6;
      position: sticky;
      top: 0;
      z-index: 100;
    }
    .logo-area h1 {
      margin: 0;
      font-size: 21px;
      letter-spacing: 0.08em;
      color: var(--text-dark);
    }
    .logo-area span {
      display: block;
      font-size: 11px;
      color: var(--text-muted);
      margin-top: 2px;
    }
    .header-tel {
      background: var(--primary);
      color: #fff;
      text-decoration: none;
      font-size: 12px;
      font-weight: 700;
      padding: 8px 14px;
      border-radius: 50px;
      box-shadow: 0 2px 8px rgba(139, 38, 29, 0.25);
    }

    /* ヒーローセクション */
    .hero {
      background: linear-gradient(160deg, #2b1d19 0%, #4a251d 60%, #6e2c21 100%);
      color: #fff;
      padding: 48px 20px 54px;
      text-align: center;
      position: relative;
    }
    .hero-badge {
      display: inline-block;
      border: 1px solid var(--accent);
      color: var(--accent);
      font-size: 11px;
      font-weight: 700;
      padding: 4px 14px;
      border-radius: 50px;
      letter-spacing: 0.1em;
      margin-bottom: 16px;
    }
    .hero h2 {
      margin: 0 0 14px;
      font-size: 26px;
      line-height: 1.4;
      letter-spacing: 0.06em;
    }
    .hero p {
      margin: 0 auto 24px;
      font-size: 14px;
      color: #eadfd7;
      max-width: 460px;
    }
    .hero-photo-frame {
      max-width: 520px;
      margin: 0 auto;
      background: rgba(255,255,255,0.08);
      border: 1px dashed rgba(255,255,255,0.35);
      border-radius: 12px;
      padding: 42px 16px;
      font-size: 13px;
      color: #e6d8ce;
    }

    /* メインコンテナ */
    .container {
      max-width: 640px;
      margin: 0 auto;
      padding: 28px 16px;
    }
    .section-title {
      text-align: center;
      margin-bottom: 24px;
    }
    .section-title span {
      display: block;
      font-size: 11px;
      color: var(--primary);
      font-weight: 700;
      letter-spacing: 0.15em;
      text-transform: uppercase;
    }
    .section-title h3 {
      margin: 4px 0 0;
      font-size: 22px;
      color: var(--text-dark);
      letter-spacing: 0.06em;
    }
    .section-title::after {
      content: "";
      display: block;
      width: 36px;
      height: 2px;
      background: var(--accent);
      margin: 10px auto 0;
    }

    /* コンセプトカード */
    .concept-box {
      background: #fff;
      border-radius: 12px;
      padding: 24px 20px;
      margin-bottom: 36px;
      box-shadow: 0 4px 20px rgba(43, 38, 35, 0.05);
      text-align: center;
    }
    .concept-box p {
      margin: 0;
      font-size: 14px;
      color: var(--text-dark);
    }

    /* メニューリスト */
    .menu-grid {
      display: flex;
      flex-direction: column;
      gap: 14px;
      margin-bottom: 36px;
    }
    .menu-card {
      background: #fff;
      border-radius: 12px;
      padding: 18px;
      box-shadow: 0 4px 16px rgba(43, 38, 35, 0.05);
      border-left: 4px solid var(--primary);
    }
    .menu-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 10px;
      margin-bottom: 6px;
    }
    .menu-tag {
      display: inline-block;
      background: #fdf3f2;
      color: var(--primary);
      font-size: 11px;
      font-weight: 700;
      padding: 2px 8px;
      border-radius: 4px;
      margin-bottom: 6px;
    }
    .menu-name {
      font-size: 16px;
      font-weight: 700;
      margin: 0;
    }
    .menu-price {
      font-size: 15px;
      font-weight: 700;
      color: var(--primary);
      white-space: nowrap;
    }
    .menu-desc {
      margin: 0;
      font-size: 13px;
      color: var(--text-muted);
    }

    /* 店舗情報テーブル */
    .info-card {
      background: #fff;
      border-radius: 12px;
      padding: 22px 18px;
      box-shadow: 0 4px 16px rgba(43, 38, 35, 0.05);
      margin-bottom: 24px;
    }
    .info-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 14px;
    }
    .info-table th, .info-table td {
      padding: 12px 8px;
      border-bottom: 1px solid #f0ebe1;
      text-align: left;
      vertical-align: top;
    }
    .info-table tr:last-child th, .info-table tr:last-child td {
      border-bottom: none;
    }
    .info-table th {
      width: 30%;
      color: var(--text-muted);
      font-weight: 500;
    }
    .map-btn {
      display: block;
      width: 100%;
      text-align: center;
      background: var(--bg-cream);
      color: var(--text-dark);
      border: 1px solid #dcd2c0;
      padding: 12px;
      border-radius: 8px;
      text-decoration: none;
      font-weight: 700;
      font-size: 14px;
      margin-top: 14px;
    }

    /* 固定フッターバー */
    .bottom-nav {
      position: fixed;
      bottom: 0;
      left: 0;
      right: 0;
      background: rgba(26, 24, 23, 0.96);
      backdrop-filter: blur(6px);
      display: flex;
      padding: 10px 8px;
      gap: 8px;
      z-index: 200;
    }
    .bottom-nav a {
      flex: 1;
      text-align: center;
      text-decoration: none;
      font-size: 12px;
      font-weight: 700;
      padding: 10px 4px;
      border-radius: 6px;
      color: #fff;
    }
    .btn-call { background: var(--primary); }
    .btn-map { background: #3a3532; }
    .btn-insta { background: linear-gradient(45deg, #f09433 0%, #e6683c 25%, #dc2743 50%, #cc2366 75%, #bc1888 100%); }

    footer {
      text-align: center;
      font-size: 12px;
      color: var(--text-muted);
      padding: 16px 16px 84px;
    }
  </style>
</head>
<body>

  <div class="sample-bar">※こちらはデザイン提案用の試作品（検索非公開サンプル）です</div>

  <header>
    <div class="logo-area">
      <h1 class="mincho">岡文吾商店</h1>
      <span>群馬・高崎のご飯屋さん</span>
    </div>
    <a href="tel:0273440211" class="header-tel">📞 電話予約・注文</a>
  </header>

  <section class="hero">
    <div class="hero-badge">群馬・高崎 ｜ ランチ・ディナー・テイクアウト</div>
    <h2 class="mincho">厚さ5センチの<br>こだわり肉塊トンテキ</h2>
    <p>ボリューム満点の洋食メニューから、ご自宅で楽しめる特製お弁当・窯焼きピザまで心を込めてご提供いたします。</p>
    <div class="hero-photo-frame">
      📷 <strong>【メイン料理写真エリア】</strong><br>
      ※正式導入時に、自慢のトンテキや外観のお写真に差し替えます
    </div>
  </section>

  <div class="container">

    <div class="concept-box">
      <div class="section-title">
        <span>CONCEPT</span>
        <h3 class="mincho">お腹も心も満たす一皿を</h3>
      </div>
      <p>名物の極厚トンテキをはじめ、ハンバーグやチキンステーキ、各種ピザまで幅広くご用意。店内でのご飲食はもちろん、お電話一本でテイクアウトのご注文も承っております。</p>
    </div>

    <div class="section-title">
      <span>MENU</span>
      <h3 class="mincho">看板・テイクアウトメニュー</h3>
    </div>

    <div class="menu-grid">
      <div class="menu-card">
        <span class="menu-tag">名物・人気No.1</span>
        <div class="menu-header">
          <h4 class="menu-name">厚さ5センチのこだわりトンテキ</h4>
          <span class="menu-price">店内・テイクアウト</span>
        </div>
        <p class="menu-desc">圧倒的な厚みとジューシーな旨味が自慢の看板メニュー。ガッツリ食べたい日に最適です。</p>
      </div>

      <div class="menu-card">
        <span class="menu-tag">テイクアウト人気</span>
        <div class="menu-header">
          <h4 class="menu-name">特製お弁当各種（ライス・サラダ・ポテト付）</h4>
          <span class="menu-price">お電話予約可</span>
        </div>
        <p class="menu-desc">和風オニオン・チーズクリーム・デミグラスなど選べるソースのハンバーグ弁当やチキンステーキ弁当をご用意。</p>
      </div>

      <div class="menu-card">
        <span class="menu-tag">テイクアウトOK</span>
        <div class="menu-header">
          <h4 class="menu-name">TAKE OUT ピザ各種（ハーフ＆ハーフ可）</h4>
          <span class="menu-price">600円〜</span>
        </div>
        <p class="menu-desc">定番のマルゲリータから照り焼きチキン、デザート系まで豊富なラインナップ。2枚以上でさらにお得にご注文いただけます。</p>
      </div>
    </div>

    <div class="section-title">
      <span>ACCESS & INFO</span>
      <h3 class="mincho">店舗情報・アクセス</h3>
    </div>

    <div class="info-card">
      <table class="info-table">
        <tr>
          <th>店名</th>
          <td>岡文吾商店</td>
        </tr>
        <tr>
          <th>住所</th>
          <td>〒370-0077<br>群馬県高崎市上小塙町1018-4</td>
        </tr>
        <tr>
          <th>営業時間</th>
          <td>11:00〜15:00 / 18:00〜<br><small>※最新情報はInstagramをご確認ください</small></td>
        </tr>
        <tr>
          <th>電話番号</th>
          <td><a href="tel:0273440211" style="color:var(--primary); font-weight:bold;">027-344-0211</a></td>
        </tr>
      </table>
      <a href="https://www.google.com/maps/search/?api=1&query=岡文吾商店+群馬県高崎市上小塙町1018-4" target="_blank" class="map-btn">📍 Googleマップで場所を開く</a>
    </div>

  </div>

  <footer>
    &copy; 岡文吾商店 All Rights Reserved.
  </footer>

  <nav class="bottom-nav">
    <a href="tel:0273440211" class="btn-call">📞 電話する</a>
    <a href="https://www.google.com/maps/search/?api=1&query=岡文吾商店+群馬県高崎市上小塙町1018-4" target="_blank" class="btn-map">📍 地図</a>
    <a href="https://www.instagram.com/ob.shouten/" target="_blank" class="btn-insta">📷 Instagram</a>
  </nav>

</body>
</html>
