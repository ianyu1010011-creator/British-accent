# British-accent
This web is goal to train English learner to practice thier accent sounds like British.
<!doctype html>
<html lang="zh-Hant">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>:root{color-scheme:light}body{margin:0}img{max-width:100%}[hidden]{display:none!important}</style>
<title>英式口音練習室</title>
<meta name="claude:viewport-fit-sides" content="cover">
<meta name="claude:search" content="A Traditional Chinese practice page that compares British and American English pronunciation for Mandarin speakers. Twelve sound cards each give IPA for both accents, a rough Chinese approximation, common mistakes and practice tips, with buttons that play sample audio. Looks like a clean phonetics study sheet. Also called an accent training chart or pronunciation guide.">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Gentium+Plus:wght@400;700&family=Noto+Sans+TC:wght@400;500;700&display=swap">
<style>
  /* Layout concept: a phonetician's study sheet. One card per sound, each card pairing
     British and American IPA with the slip Mandarin speakers usually make. */
  :root {
    --bg: #edf0f3;
    --surface: #ffffff;
    --surface-2: #f4f6f8;
    --fg: #1a2230;
    --muted: #566172;
    --line: #d3dae3;
    --uk: #1f4fbf;
    --uk-soft: #e3eafa;
    --us: #7a4e00;
    --us-soft: #f5ead2;
    --warn: #a63a28;
    --warn-soft: #f8e3de;
    --font-body: "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", system-ui, sans-serif;
    --font-ipa: "Gentium Plus", "Charis SIL", "Doulos SIL", "Times New Roman", serif;
  }
  @media (prefers-color-scheme: dark) {
    :root:not([data-theme="light"]) {
      --bg: #0f141b;
      --surface: #171e28;
      --surface-2: #1e2733;
      --fg: #e7ebf1;
      --muted: #9ba6b6;
      --line: #2c3746;
      --uk: #93b0ff;
      --uk-soft: #1b2a4d;
      --us: #e3b660;
      --us-soft: #37290f;
      --warn: #f29d8b;
      --warn-soft: #3b1e19;
      color-scheme: dark;
    }
  }
  :root[data-theme="dark"] {
    --bg: #0f141b;
    --surface: #171e28;
    --surface-2: #1e2733;
    --fg: #e7ebf1;
    --muted: #9ba6b6;
    --line: #2c3746;
    --uk: #93b0ff;
    --uk-soft: #1b2a4d;
    --us: #e3b660;
    --us-soft: #37290f;
    --warn: #f29d8b;
    --warn-soft: #3b1e19;
    color-scheme: dark;
  }

  body {
    background: var(--bg);
    color: var(--fg);
    font-family: var(--font-body);
    font-size: 16px;
    line-height: 1.7;
    padding-block: 28px 48px;
    padding-left: max(16px, env(safe-area-inset-left, 0px));
    padding-right: max(16px, env(safe-area-inset-right, 0px));
  }
  .wrap { max-width: 720px; margin: 0 auto; }
  *, *::before, *::after { box-sizing: border-box; }
  button { font-family: inherit; }
  :focus-visible { outline: 3px solid var(--uk); outline-offset: 2px; }

  /* Header */
  h1 {
    font-size: clamp(1.8rem, 7vw, 2.5rem);
    line-height: 1.2;
    margin: 0 0 10px;
    font-weight: 700;
    text-wrap: balance;
  }
  .lead-in { margin: 0 0 18px; color: var(--muted); max-width: 36em; }
  .legend { display: flex; flex-wrap: wrap; gap: 8px; margin: 0 0 18px; padding: 0; list-style: none; font-size: .85rem; }
  .legend li { padding: 2px 10px; border-radius: 999px; font-weight: 500; }
  .legend .l-uk { background: var(--uk-soft); color: var(--uk); }
  .legend .l-us { background: var(--us-soft); color: var(--us); }
  .legend .l-warn { background: var(--warn-soft); color: var(--warn); }

  .controls { display: flex; flex-wrap: wrap; gap: 10px 16px; align-items: center; margin-bottom: 8px; }
  .filters { display: flex; flex-wrap: wrap; gap: 8px; }
  .fchip {
    min-height: 40px; padding: 0 16px; border-radius: 999px; cursor: pointer;
    border: 1px solid var(--line); background: var(--surface); color: var(--fg);
    font-size: .95rem; font-weight: 500;
  }
  .fchip[aria-pressed="true"] { background: var(--fg); color: var(--bg); border-color: var(--fg); }
  .slow { display: inline-flex; align-items: center; gap: 8px; min-height: 40px; font-size: .95rem; cursor: pointer; }
  .slow input, .done input { width: 20px; height: 20px; accent-color: var(--uk); }
  .progress { margin: 0 0 16px; color: var(--muted); font-size: .9rem; font-variant-numeric: tabular-nums; }
  .notice {
    margin: 0 0 16px; padding: 10px 14px; border-radius: 8px;
    background: var(--us-soft); color: var(--us); font-size: .9rem;
  }

  /* Cards */
  .cards { display: grid; gap: 16px; }
  .card {
    background: var(--surface); border: 1px solid var(--line);
    border-radius: 12px; padding: 18px 16px; min-width: 0;
  }
  .card-h { display: flex; flex-direction: column; gap: 6px; margin-bottom: 8px; }
  .tag {
    align-self: flex-start; font-size: .75rem; font-weight: 700; letter-spacing: .12em;
    color: var(--muted); border: 1px solid var(--line); border-radius: 4px; padding: 0 8px;
  }
  h2 { margin: 0; font-size: 1.2rem; line-height: 1.4; font-weight: 700; text-wrap: balance; }
  .sym { font-family: var(--font-ipa); font-weight: 400; color: var(--uk); margin-left: .2em; }
  .lead { margin: 0 0 8px; }

  .ex { list-style: none; margin: 0; padding: 0; }
  .ex li { padding: 12px 0; border-top: 1px solid var(--line); min-width: 0; }
  .ex-top { display: flex; align-items: center; justify-content: space-between; gap: 12px; flex-wrap: wrap; }
  .w { font-family: var(--font-ipa); font-size: 1.6rem; line-height: 1.2; font-weight: 700; }
  .btns { display: flex; gap: 8px; }
  .pl {
    display: inline-flex; align-items: center; gap: 6px; min-height: 40px; padding: 0 14px;
    border: 0; border-radius: 999px; cursor: pointer; font-size: .9rem; font-weight: 700;
  }
  .pl.uk { background: var(--uk-soft); color: var(--uk); }
  .pl.us { background: var(--us-soft); color: var(--us); }
  .pl:active { transform: translateY(1px); }
  .ipa { display: flex; flex-wrap: wrap; gap: 4px 18px; margin-top: 6px; font-family: var(--font-ipa); font-size: 1.1rem; }
  .ipa span { white-space: nowrap; }
  .ipa b {
    font: 700 .75rem var(--font-body); margin-right: 6px; padding: 1px 6px; border-radius: 4px;
  }
  .ipa .i-uk b { background: var(--uk-soft); color: var(--uk); }
  .ipa .i-us b { background: var(--us-soft); color: var(--us); }

  .notes { display: grid; gap: 12px; margin: 6px 0 0; padding-top: 14px; border-top: 1px solid var(--line); }
  .notes > div { display: grid; gap: 4px; min-width: 0; }
  .notes dt {
    justify-self: start; font-size: .8rem; font-weight: 700; letter-spacing: .06em;
    padding: 1px 10px; border-radius: 4px;
  }
  .notes dd { margin: 0; }
  .notes dd ul { margin: 0; padding-left: 1.2em; }
  .notes dd li { margin: 2px 0; }
  .k-approx dt { background: var(--surface-2); color: var(--muted); }
  .k-slip dt { background: var(--warn-soft); color: var(--warn); }
  .k-tips dt { background: var(--uk-soft); color: var(--uk); }

  .done { display: inline-flex; align-items: center; gap: 10px; margin-top: 14px; min-height: 40px; font-size: .95rem; cursor: pointer; }

  footer { margin-top: 28px; color: var(--muted); font-size: .88rem; max-width: 40em; }
  footer a { color: var(--uk); }

  @media (prefers-reduced-motion: no-preference) {
    .pl, .fchip { transition: background-color .15s, color .15s; }
  }
</style>

</head>
<body>
<main class="wrap" lang="zh-Hant">
  <header>
    <h1>英式口音練習室</h1>
    <p class="lead-in">給中文母語者的英式發音對照。每個重點都有英式與美式的音標、中文近似音、常見錯誤和練習要點。點「英」或「美」聽示範。</p>
    <ul class="legend" aria-label="顏色說明">
      <li class="l-uk">英式</li>
      <li class="l-us">美式(對照用)</li>
      <li class="l-warn">中文母語者常見錯誤</li>
    </ul>
    <div class="controls">
      <div class="filters" role="group" aria-label="篩選類別">
        <button class="fchip" type="button" data-f="全部" aria-pressed="true">全部</button>
        <button class="fchip" type="button" data-f="母音" aria-pressed="false">母音</button>
        <button class="fchip" type="button" data-f="子音" aria-pressed="false">子音</button>
        <button class="fchip" type="button" data-f="節奏" aria-pressed="false">節奏</button>
      </div>
      <label class="slow" for="slow"><input type="checkbox" id="slow"> 慢速播放</label>
    </div>
    <p class="progress" id="progress" aria-live="polite"></p>
    <p class="notice" id="notice" hidden></p>
  </header>

  <section class="cards" id="cards" aria-label="發音重點"></section>

  <footer>
    <p>中文近似音只是方便理解的比喻,不等於英語的實際發音,請以示範音為準。示範音由你的裝置語音合成,品質會因裝置而異。想聽真人錄音,可以到 <a href="https://dictionary.cambridge.org/" target="_blank" rel="noopener">劍橋字典</a> 查單字,它同時提供英式與美式發音。</p>
  </footer>
</main>

<script>
(function () {
  var PLAY = '<svg viewBox="0 0 10 10" width="10" height="10" aria-hidden="true"><path d="M2 1l7 4-7 4z" fill="currentColor"/></svg>';

  var cards = [
    {
      id: 'c-water', cat: '母音',
      title: 'water 的 a<span class="sym">/ɔː/</span>',
      lead: '英式把 water、daughter 這類字的母音唸成 /ɔː/,嘴型接近拉長的「喔」,不是拼字看起來的「阿」。',
      ex: [
        ['water', '/ˈwɔːtə/', '/ˈwɑːt̬ɚ/'],
        ['daughter', '/ˈdɔːtə/', '/ˈdɑːt̬ɚ/'],
        ['talk', '/tɔːk/', '/tɑːk/'],
        ['thought', '/θɔːt/', '/θɑːt/']
      ],
      approx: '/ɔː/ 接近拉長的「喔」,雙唇圓起、下巴放鬆。字尾的 /ə/ 是輕短的「呃」。',
      slip: '照拼字唸成「哇特」,或把字尾 -er 捲舌成「特兒」。',
      tips: ['先擺出「喔」的圓唇嘴型,再發聲並拉長。', '/t/ 要清楚點出,不要變成軟軟的 d。', '字尾 -er 不捲舌,輕輕收成「呃」。']
    },
    {
      id: 'c-r', cat: '子音',
      title: '不捲舌的 r<span class="sym">car /kɑː/</span>',
      lead: '英式在字尾或子音前不發 r,美式才會捲舌。r 只在母音前才發音,例如 red、very。',
      ex: [
        ['car', '/kɑː/', '/kɑːr/'],
        ['park', '/pɑːk/', '/pɑːrk/'],
        ['teacher', '/ˈtiːtʃə/', '/ˈtiːtʃɚ/'],
        ['here', '/hɪə/', '/hɪr/'],
        ['red', '/red/', '/red/']
      ],
      approx: '不發 r 時,car 近似拉長的「卡~」,後面不加「兒」。',
      slip: '每個 r 都捲舌,把 car 唸成「卡兒」,把字尾 -er 唸成「兒」。',
      tips: ['字尾的 r、-er、-or 都不捲舌,只留下母音。', 'r 後面接母音時(red、very)才要發 r。', '連音時,car alarm 的 r 會因為後面接母音而出現,這是英式的連接 r。']
    },
    {
      id: 'c-bath', cat: '母音',
      title: 'bath 的 a<span class="sym">/ɑː/</span>',
      lead: 'bath、dance、answer 這類字,英式唸長的 /ɑː/,美式則唸 /æ/。',
      ex: [
        ['bath', '/bɑːθ/', '/bæθ/'],
        ['dance', '/dɑːns/', '/dæns/'],
        ['class', '/klɑːs/', '/klæs/'],
        ['answer', '/ˈɑːnsə/', '/ˈænsɚ/'],
        ["can't", '/kɑːnt/', '/kænt/']
      ],
      approx: '/ɑː/ 接近拉長的「啊」,嘴張大、舌頭放低。美式的 /æ/ 介於「欸」和「啊」之間,嘴角向兩側拉開。',
      slip: '套用美式的 /æ/,或唸成短促的「阿」。',
      tips: ['常見字:bath、class、grass、fast、last、ask、dance、answer、half、can\'t。', '不是所有 a 都變長:bad、cat、hand 在英式仍唸 /æ/。', 'can\'t 唸 /kɑːnt/,和 can /kæn/ 差別明顯,聽力上也靠這個分辨。']
    },
    {
      id: 'c-lot', cat: '母音',
      title: 'hot 的 o<span class="sym">/ɒ/</span>',
      lead: '英式的 hot、stop 使用短而圓唇的 /ɒ/,美式則是張口的 /ɑː/。',
      ex: [
        ['hot', '/hɒt/', '/hɑːt/'],
        ['stop', '/stɒp/', '/stɑːp/'],
        ['clock', '/klɒk/', '/klɑːk/'],
        ['not', '/nɒt/', '/nɑːt/'],
        ['want', '/wɒnt/', '/wɑːnt/']
      ],
      approx: '/ɒ/ 接近短促的「喔」,嘴型圓,開口比 water 的 /ɔː/ 稍大。美式的 /ɑː/ 接近「啊」。',
      slip: '唸成美式的「阿」,或拉長成 /ɔː/。',
      tips: ['要短、要圓,不拉長。', '對比練習:hot /hɒt/(短)與 thought /θɔːt/(長)。', '嘴唇保持圓形,直到發完。']
    },
    {
      id: 'c-go', cat: '母音',
      title: 'go 的 o<span class="sym">/əʊ/</span>',
      lead: '英式 go、no、home 的母音從放鬆的「呃」開始,滑向「烏」。美式則從圓唇的 /o/ 開始。',
      ex: [
        ['go', '/ɡəʊ/', '/ɡoʊ/'],
        ['no', '/nəʊ/', '/noʊ/'],
        ['home', '/həʊm/', '/hoʊm/'],
        ['phone', '/fəʊn/', '/foʊn/']
      ],
      approx: '英式像「呃-烏」快速連起來滑動。美式像「歐-烏」。',
      slip: '唸成不滑動的單音「歐」,或用力過度變成「勾」。',
      tips: ['先放鬆嘴型發「呃」,再慢慢收圓。', '起音不要太圓,這是英式和美式最容易聽出的差別之一。', 'home、phone 結尾的 m、n 要確實閉合。']
    },
    {
      id: 'c-t', cat: '子音',
      title: '清楚的 t<span class="sym">butter /ˈbʌtə/</span>',
      lead: '標準英式保留清楚的 /t/。美式在兩個母音之間,常把 t 唸成輕快的 d 音。',
      ex: [
        ['butter', '/ˈbʌtə/', '/ˈbʌt̬ɚ/'],
        ['better', '/ˈbetə/', '/ˈbet̬ɚ/'],
        ['city', '/ˈsɪti/', '/ˈsɪt̬i/'],
        ['bottle', '/ˈbɒtl̩/', '/ˈbɑːt̬l̩/']
      ],
      approx: '/t/ 像「特」的聲母,舌尖點上齒齦後放開,帶一點氣流。',
      slip: '受美式影響,把 butter 唸成「巴得」,t 變成 d。或唸得太重,後面多出一個母音。',
      tips: ['舌尖明確點一下上齒齦,輕而短。', '倫敦等地的日常口語常把 t 換成喉塞音,學習時先掌握清楚的 /t/ 即可。', '連續練習:better butter bottle。']
    },
    {
      id: 'c-th', cat: '子音',
      title: 'th 的兩個音<span class="sym">/θ/ /ð/</span>',
      lead: '英式與美式相同,但中文沒有這兩個音,最需要刻意練習。',
      ex: [
        ['think', '/θɪŋk/', '/θɪŋk/'],
        ['this', '/ðɪs/', '/ðɪs/'],
        ['three', '/θriː/', '/θriː/'],
        ['mother', '/ˈmʌðə/', '/ˈmʌðɚ/'],
        ['breathe', '/briːð/', '/briːð/']
      ],
      approx: '中文沒有對應音。常被替代成「思」(s)、「弗」(f) 或「得」(d)。',
      slip: '把 think 唸成 sink,把 this 唸成 dis。',
      tips: ['舌尖輕放在上下門牙之間,讓氣流從縫隙擠出。', '/θ/ 不震動聲帶(think),/ð/ 要震動(this)。', '對比練習:think / sink、three / free。']
    },
    {
      id: 'c-v', cat: '子音',
      title: 'v 與 w 要分清楚<span class="sym">/v/ /w/</span>',
      lead: '中文沒有 /v/,常被唸成 /w/。兩者在英式與美式相同。',
      ex: [
        ['very', '/ˈveri/', '/ˈveri/'],
        ['voice', '/vɔɪs/', '/vɔɪs/'],
        ['vine', '/vaɪn/', '/vaɪn/'],
        ['wine', '/waɪn/', '/waɪn/'],
        ['west', '/west/', '/west/']
      ],
      approx: '/w/ 像「烏」的圓唇開頭。/v/ 沒有對應音,是上齒咬下唇的「夫」再加上聲帶震動。',
      slip: '把 very 唸成「威瑞」,vine 與 wine 聽起來一樣。',
      tips: ['/v/:上齒輕壓下唇,同時震動聲帶,可以用手摸喉嚨確認。', '/w/:雙唇圓起,牙齒不碰嘴唇。', '對比練習:vine / wine、vest / west。']
    },
    {
      id: 'c-end', cat: '子音',
      title: '字尾子音<span class="sym">/t/ /d/ /k/ /p/</span>',
      lead: '中文音節多半以母音結尾,所以英文字尾的子音常被吞掉,或被多加一個母音。',
      ex: [
        ['bed', '/bed/', '/bed/'],
        ['cat', '/kæt/', '/kæt/'],
        ['help', '/help/', '/help/'],
        ['bag', '/bæɡ/', '/bæɡ/'],
        ['book', '/bʊk/', '/bʊk/']
      ],
      approx: '字尾輕輕閉合即可,不需要像中文「特」、「克」那樣補上母音。',
      slip: '把 bed 唸成「貝」(吞掉 d),或唸成「貝的」(多加母音)。',
      tips: ['字尾 /t/ /d/ /k/ /p/ 做出閉合動作就好,輕、短、不加母音。', 'bed 與 bet 的差別在母音長短:字尾 d 前的母音較長。', '連音:cat on 會自然連成 ca-ton。']
    },
    {
      id: 'c-vowel', cat: '母音',
      title: '長短母音<span class="sym">/iː/ /ɪ/ /uː/ /ʊ/</span>',
      lead: '英式與美式相同。中文只有一個「一」和一個「烏」,英語則分長短、緊鬆。',
      ex: [
        ['sheep', '/ʃiːp/', '/ʃiːp/'],
        ['ship', '/ʃɪp/', '/ʃɪp/'],
        ['fool', '/fuːl/', '/fuːl/'],
        ['full', '/fʊl/', '/fʊl/'],
        ['leave', '/liːv/', '/liːv/'],
        ['live', '/lɪv/', '/lɪv/']
      ],
      approx: '/iː/ 接近拉長的「一」。/ɪ/ 短促放鬆,介於「一」和「欸」之間。/uː/ 像拉長圓唇的「烏」。/ʊ/ 短而放鬆。',
      slip: '都唸成中文的「一」或「烏」,sheep 與 ship、fool 與 full 聽起來沒有差別。',
      tips: ['/iː/ 嘴角向兩側拉開。/ɪ/ 嘴型放鬆。', '/uː/ 雙唇用力圓起。/ʊ/ 圓而放鬆。', '對比練習:sheep / ship、fool / full、leave / live。']
    },
    {
      id: 'c-l', cat: '子音',
      title: '字尾的 l<span class="sym">milk /mɪlk/</span>',
      lead: '字尾或子音前的 l 是後縮的「暗 L」。母音前的 l 則是清亮的「亮 L」。',
      ex: [
        ['light', '/laɪt/', '/laɪt/'],
        ['feel', '/fiːl/', '/fiːl/'],
        ['milk', '/mɪlk/', '/mɪlk/'],
        ['people', '/ˈpiːpl̩/', '/ˈpiːpl̩/'],
        ['full', '/fʊl/', '/fʊl/']
      ],
      approx: '亮 L 像「勒」的聲母。暗 L 的音色接近「歐」,但舌尖仍然要頂在上齒齦後方。',
      slip: '把 feel 唸成「飛歐」(舌尖沒有頂上去),或多加母音唸成「飛爾呃」。',
      tips: ['舌尖頂在上齒齦後方,停住不放開。', '不要在字尾加母音。', '對比練習:light 的 l 與 feel 的 l,感受舌頭位置的不同。']
    },
    {
      id: 'c-stress', cat: '節奏',
      title: '重音與節奏',
      lead: '中文每個字的長度差不多,英文則由重音撐起節奏,非重音音節會被壓短、變弱。',
      ex: [
        ['banana', '/bəˈnɑːnə/', '/bəˈnænə/'],
        ['yesterday', '/ˈjestədeɪ/', '/ˈjest̬ɚdeɪ/'],
        ['important', '/ɪmˈpɔːtənt/', '/ɪmˈpɔːrt̬ənt/'],
        ['photograph', '/ˈfəʊtəɡrɑːf/', '/ˈfoʊt̬əɡræf/'],
        ['computer', '/kəmˈpjuːtə/', '/kəmˈpjuːt̬ɚ/']
      ],
      approx: '重音音節較長、較響、音高較高。非重音音節縮短,母音多半弱化成 /ə/,接近輕短的「呃」。',
      slip: '每個音節都唸得一樣長、一樣清楚,聽起來像一個字一個字拆開。',
      tips: ['先找重音:ba-NA-na、im-POR-tant。', '重音節拉長加強,其他音節輕而短。', '句子裡的 of、to、a、the 也要輕讀。']
    }
  ];

  function esc(s) {
    return String(s).replace(/[&<>"]/g, function (c) {
      return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;' }[c];
    });
  }

  function render() {
    var html = cards.map(function (c) {
      var rows = c.ex.map(function (e) {
        var w = esc(e[0]);
        return '<li>' +
          '<div class="ex-top"><span class="w">' + w + '</span>' +
          '<span class="btns">' +
          '<button class="pl uk" type="button" data-w="' + w + '" data-l="en-GB" aria-label="播放英式發音 ' + w + '">英 ' + PLAY + '</button>' +
          '<button class="pl us" type="button" data-w="' + w + '" data-l="en-US" aria-label="播放美式發音 ' + w + '">美 ' + PLAY + '</button>' +
          '</span></div>' +
          '<div class="ipa"><span class="i-uk"><b>英</b>' + esc(e[1]) + '</span><span class="i-us"><b>美</b>' + esc(e[2]) + '</span></div>' +
          '</li>';
      }).join('');
      var tips = c.tips.map(function (t) { return '<li>' + esc(t) + '</li>'; }).join('');
      return '<article class="card" id="' + c.id + '" data-cat="' + c.cat + '">' +
        '<div class="card-h"><span class="tag">' + c.cat + '</span><h2>' + c.title + '</h2></div>' +
        '<p class="lead">' + esc(c.lead) + '</p>' +
        '<ul class="ex">' + rows + '</ul>' +
        '<dl class="notes">' +
        '<div class="k-approx"><dt>中文近似音</dt><dd>' + esc(c.approx) + '</dd></div>' +
        '<div class="k-slip"><dt>常見錯誤</dt><dd>' + esc(c.slip) + '</dd></div>' +
        '<div class="k-tips"><dt>練習要點</dt><dd><ul>' + tips + '</ul></dd></div>' +
        '</dl>' +
        '<label class="done" for="done-' + c.id + '"><input type="checkbox" id="done-' + c.id + '" data-id="' + c.id + '"> 我練習過了</label>' +
        '</article>';
    }).join('');
    document.getElementById('cards').innerHTML = html;
  }

  /* Speech */
  var voices = [];
  var hasSpeech = 'speechSynthesis' in window;
  function norm(l) { return String(l).toLowerCase().replace('_', '-'); }
  function loadVoices() {
    try { voices = window.speechSynthesis.getVoices() || []; } catch (e) { voices = []; }
    updateNotice();
  }
  function pick(lang) {
    var t = norm(lang);
    for (var i = 0; i < voices.length; i++) {
      if (norm(voices[i].lang) === t) return voices[i];
    }
    return null;
  }
  function updateNotice() {
    var n = document.getElementById('notice');
    if (!hasSpeech) {
      n.textContent = '這個瀏覽器不支援示範音。你仍然可以對照音標和說明練習,或到劍橋字典聽真人發音。';
      n.hidden = false;
    } else if (voices.length && !pick('en-GB')) {
      n.textContent = '你的裝置沒有英式英語語音,「英」按鈕會改用其他英語發音,英式與美式可能聽起來差不多。可以到系統的語音設定下載 English (UK)。';
      n.hidden = false;
    } else {
      n.hidden = true;
    }
  }
  function speak(text, lang) {
    if (!hasSpeech) { updateNotice(); return; }
    try {
      window.speechSynthesis.cancel();
      var u = new SpeechSynthesisUtterance(text);
      u.lang = lang;
      var v = pick(lang);
      if (v) u.voice = v;
      u.rate = document.getElementById('slow').checked ? 0.55 : 0.9;
      window.speechSynthesis.speak(u);
    } catch (e) { /* ignore */ }
  }

  /* Progress, saved only in this browser */
  var KEY = 'british-accent-lab-done';
  var done = {};
  try { done = JSON.parse(localStorage.getItem(KEY) || '{}') || {}; } catch (e) { done = {}; }
  function saveDone() { try { localStorage.setItem(KEY, JSON.stringify(done)); } catch (e) { /* ignore */ } }
  function updateProgress() {
    var n = 0;
    cards.forEach(function (c) { if (done[c.id]) n++; });
    document.getElementById('progress').textContent = '已練習 ' + n + ' / ' + cards.length + ' 項';
  }

  render();
  cards.forEach(function (c) {
    var box = document.getElementById('done-' + c.id);
    if (box && done[c.id]) box.checked = true;
  });
  updateProgress();

  document.getElementById('cards').addEventListener('click', function (ev) {
    var b = ev.target.closest('.pl');
    if (b) speak(b.getAttribute('data-w'), b.getAttribute('data-l'));
  });
  document.getElementById('cards').addEventListener('change', function (ev) {
    var t = ev.target;
    if (t && t.matches('input[data-id]')) {
      if (t.checked) done[t.getAttribute('data-id')] = 1; else delete done[t.getAttribute('data-id')];
      saveDone();
      updateProgress();
    }
  });

  var chips = document.querySelectorAll('.fchip');
  Array.prototype.forEach.call(chips, function (chip) {
    chip.addEventListener('click', function () {
      var f = chip.getAttribute('data-f');
      Array.prototype.forEach.call(chips, function (x) {
