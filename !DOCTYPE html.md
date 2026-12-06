<!DOCTYPE html>  
<html lang="ja">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>**セーシェル・オデッセイ** **〜ウミガメの帰還〜**</title>  
<style>  
  :root {  
    --bg-deep: #041527;  
    --bg-card: #0a2540;  
    --accent: #38bdf8;  
    --accent-hover: #0284c7;  
    --text-main: #f1f5f9;  
    --text-muted: #94a3b8;  
    --gold: #fbbf24;  
    --danger: #f87171;  
    --success: #34d399;  
  }  
  * { box-sizing: border-box; }  
  body {  
    margin: 0;  
    font-family: "Hiragino Kaku Gothic ProN", "Yu Gothic", "Meiryo", sans-serif;  
    background: radial-gradient(circle at top, #0c3559 0%, var(--bg-deep) 80%);  
    color: var(--text-main);  
    min-height: 100vh;  
    display: flex;  
    flex-direction: column;  
    align-items: center;  
    padding: 16px;  
  }  
  .container {  
    width: 100%;  
    max-width: 760px;  
    background: rgba(10, 37, 64, 0.92);  
    border: 1px solid rgba(56, 189, 248, 0.25);  
    border-radius: 16px;  
    padding: 24px;  
    box-shadow: 0 20px 50px rgba(0, 0, 0, 0.6);  
  }  
  header {  
    display: flex;  
    flex-wrap: wrap;  
    justify-content: space-between;  
    align-items: center;  
    border-bottom: 1px solid rgba(255,255,255,0.1);  
    padding-bottom: 14px;  
    margin-bottom: 18px;  
    gap: 10px;  
  }  
  h1 {  
    font-size: 1.3rem;  
    margin: 0;  
    color: var(--accent);  
    letter-spacing: 0.05em;  
  }  
  .audio-controls {  
    display: flex;  
    flex-wrap: wrap;  
    gap: 8px;  
    align-items: center;  
  }  
  button.ctrl-btn {  
    background: rgba(255,255,255,0.08);  
    color: var(--text-main);  
    border: 1px solid rgba(255,255,255,0.2);  
    border-radius: 8px;  
    padding: 6px 12px;  
    font-size: 0.85rem;  
    cursor: pointer;  
    transition: all 0.2s;  
  }  
  button.ctrl-btn:hover { background: rgba(56, 189, 248, 0.25); }  
  button.ctrl-btn.active {  
    background: var(--accent);  
    color: #041527;  
    font-weight: bold;  
    border-color: var(--accent);  
  }  
  .status-bar {  
    display: grid;  
    grid-template-columns: repeat(4, 1fr);  
    gap: 8px;  
    background: rgba(0, 0, 0, 0.3);  
    padding: 12px;  
    border-radius: 10px;  
    margin-bottom: 20px;  
    font-size: 0.85rem;  
    text-align: center;  
  }  
  .stat-item span {  
    display: block;  
    font-size: 1.05rem;  
    font-weight: bold;  
    color: var(--gold);  
    margin-top: 2px;  
  }  
  .chapter-badge {  
    display: inline-block;  
    background: rgba(56, 189, 248, 0.15);  
    color: var(--accent);  
    padding: 4px 12px;  
    border-radius: 20px;  
    font-size: 0.8rem;  
    font-weight: bold;  
    margin-bottom: 10px;  
  }  
  .scene-title {  
    font-size: 1.35rem;  
    margin: 0 0 14px 0;  
    color: #fff;  
  }  
  .story-text {  
    font-size: 1.05rem;  
    line-height: 1.85;  
    margin-bottom: 24px;  
    white-space: pre-line;  
    background: rgba(255, 255, 255, 0.03);  
    padding: 18px;  
    border-radius: 12px;  
    border-left: 4px solid var(--accent);  
  }  
  .choices {  
    display: flex;  
    flex-direction: column;  
    gap: 12px;  
  }  
  button.choice-btn {  
    background: linear-gradient(135deg, rgba(2, 132, 199, 0.25), rgba(14, 116, 144, 0.35));  
    color: var(--text-main);  
    border: 1px solid rgba(56, 189, 248, 0.4);  
    border-radius: 12px;  
    padding: 15px 18px;  
    font-size: 1rem;  
    text-align: left;  
    cursor: pointer;  
    transition: transform 0.15s, background 0.2s, border-color 0.2s;  
    display: flex;  
    align-items: center;  
    gap: 12px;  
  }  
  button.choice-btn:hover {  
    background: linear-gradient(135deg, rgba(56, 189, 248, 0.4), rgba(2, 132, 199, 0.5));  
    border-color: var(--accent);  
    transform: translateY(-2px);  
  }  
  .choice-num {  
    background: var(--accent);  
    color: #041527;  
    font-weight: bold;  
    width: 28px;  
    height: 28px;  
    border-radius: 50%;  
    display: flex;  
    align-items: center;  
    justify-content: center;  
    flex-shrink: 0;  
  }  
  .voice-panel {  
    margin-top: 20px;  
    padding-top: 16px;  
    border-top: 1px solid rgba(255,255,255,0.1);  
    display: flex;  
    flex-wrap: wrap;  
    align-items: center;  
    justify-content: space-between;  
    gap: 12px;  
  }  
  #mic-btn {  
    background: linear-gradient(135deg, #ec4899, #8b5cf6);  
    color: white;  
    border: none;  
    border-radius: 30px;  
    padding: 12px 22px;  
    font-size: 0.95rem;  
    font-weight: bold;  
    cursor: pointer;  
    display: flex;  
    align-items: center;  
    gap: 8px;  
    box-shadow: 0 4px 15px rgba(236, 72, 153, 0.4);  
  }  
  #mic-btn.listening {  
    animation: pulse 1.2s infinite;  
    background: #ef4444;  
  }  
  @keyframes pulse {  
    0% { box-shadow: 0 0 0 0 rgba(239, 68, 68, 0.7); }  
    70% { box-shadow: 0 0 0 14px rgba(239, 68, 68, 0); }  
    100% { box-shadow: 0 0 0 0 rgba(239, 68, 68, 0); }  
  }  
  #voice-status {  
    font-size: 0.88rem;  
    color: var(--text-muted);  
    flex: 1;  
  }  
  select {  
    background: #0f2942;  
    color: white;  
    border: 1px solid rgba(255,255,255,0.2);  
    border-radius: 6px;  
    padding: 5px 8px;  
    font-size: 0.82rem;  
  }  
  @media (max-width: 600px) {  
    .status-bar { grid-template-columns: repeat(2, 1fr); }  
    .container { padding: 16px; }  
  }  
</style>  
</head>  
<body>  
  
<div class="container">  
  <header>  
    <h1>🐢 **セーシェル・オデッセイ**</h1>  
    <div class="audio-controls">  
      <button id="tts-toggle" class="ctrl-btn active" onclick="toggleTTS()">🔊 **読み上げ**: ON</button>  
      <button class="ctrl-btn" onclick="speakCurrentScene()">🔁 **もう一度聞く**</button>  
      <select id="rate-select" onchange="changeRate()" title="**読み上げ速度**">  
        <option value="0.9">**速度**: **ゆっくり**</option>  
        <option value="1.05" selected>**速度**: **標準**</option>  
        <option value="1.25">**速度**: **速め**</option>  
        <option value="1.5">**速度**: **倍速**</option>  
      </select>  
    </div>  
  </header>  
  
  <div class="status-bar">  
    <div class="stat-item">**年齢** / **成長**<span id="stat-age">0**歳（孵化）**</span></div>  
    <div class="stat-item">**体力**<span id="stat-hp">100</span></div>  
    <div class="stat-item">**海の知恵**<span id="stat-wisdom">10</span></div>  
    <div class="stat-item">**絆・記憶**<span id="stat-bond">10</span></div>  
  </div>  
  
  <div id="chapter-badge" class="chapter-badge">**第**1**章：誕生の砂浜**</div>  
  <h2 id="scene-title" class="scene-title">**月夜のセーシェル**</h2>  
  <div id="story-text" class="story-text"></div>  
  <div id="choices" class="choices"></div>  
  
  <div class="voice-panel">  
    <button id="mic-btn" onclick="startVoiceInput()">🎤 **音声で選ぶ**</button>  
    <div id="voice-status">**「**1**」「**2**」などの番号、または選択肢の言葉を話してください。**</div>  
  </div>  
</div>  
  
<script>  
// **ゲーム状態**  
let state = {  
  hp: 100,  
  wisdom: 10,  
  bond: 10,  
  age: "0**歳（孵化）**",  
  hasPearl: false,  
  savedFriend: false,  
  knowsCurrent: false  
};  
  
let ttsEnabled = true;  
let speechRate = 1.05;  
let currentSceneId = "start";  
  
// **物語データ（分岐と合流構造）**  
const scenes = {  
  start: {  
    chapter: "**第**1**章：誕生の砂浜**",  
    title: "**月夜のセーシェル、殻を破るとき**",  
    age: "0**歳（孵化）**",  
    text: "**インド洋の真珠と謳われる楽園、セーシェル諸島・アルダブラ環礁の砂浜。銀色の月明かりが白砂を照らし、穏やかな波の音が響いています。**\n\n**あなたは今、温かい砂の中で硬い卵の殻を破り、小さな頭を地上へと突き出しました。潮の香りとひんやりとした夜風が頬を撫でます。周囲には同じ巣から孵ったばかりの兄弟たちが、砂を掻き分けて這い出してきています。**\n\n**最初にどんな行動をとりますか？**",  
    choices: **[**  
      { text: "**すぐに立ち止まり、周囲の気配と風向きを慎重に観察する**", next: "beach_observe", effect: { wisdom: 10 } },  
      { text: "**月明かりが反射する海面へ向かって、一目散に砂浜を駆け出す**", next: "beach_dash", effect: { hp: -5, wisdom: 5 } },  
      { text: "**まだ砂から出られずにいる隣りの兄弟に寄り添い、砂を掻いて助ける**", next: "beach_brother", effect: { bond: 15, hp: -5 } }  
    **]**  
  },  
  beach_observe: {  
    chapter: "**第**1**章：誕生の砂浜**",  
    title: "**砂浜の影**",  
    age: "0**歳（孵化）**",  
    text: "**あなたが息を潜めて周囲を見渡すと、ヤシの木の根元から巨大なヤシガニと、夜行性のスナガニの群れがハサミを鳴らしながら近づいてくるのが見えました。**\n\n**さらに空を見上げると、海鳥のグンカンドリが月を横切って旋回しています。早く海へ入らなければなりませんが、カニたちが進路を塞いでいます。**",  
    choices: **[**  
      { text: "**近くの流木とサンゴ岩の陰に身を隠し、カニが通り過ぎるのを待つ**", next: "beach_hide", effect: { wisdom: 10 } },  
      { text: "**兄弟たちと一斉に別々の方向へ散らばり、カニの注意を分散させる**", next: "beach_scatter", effect: { bond: 10, hp: -10 } },  
      { text: "**波が打ち寄せるタイミングを見計らい、濡れた砂の斜面を滑り降りる**", next: "beach_slide", effect: { wisdom: 15 } }  
    **]**  
  },  
  beach_dash: {  
    chapter: "**第**1**章：誕生の砂浜**",  
    title: "**波打ち際への疾走**",  
    age: "0**歳（孵化）**",  
    text: "**小さなヒレを必死に動かし、あなたは海へ向かって突き進みます。しかし無防備に飛び出したため、横合いから飛び出してきたスナガニに甲羅の端を挟まれてしまいました！**\n\n**痛みをこらえて振り払い、波打ち際まであと数メートルという地点までたどり着きます。背後からはさらなる足音が迫っています。**",  
    choices: **[**  
      { text: "**力を振り絞り、押し寄せる大きな波の中に頭から飛び込む**", next: "sea_entry", effect: { hp: -10, wisdom: 5 } },  
      { text: "**岩陰に一度滑り込み、呼吸を整えてから次の引き波に乗る**", next: "beach_hide", effect: { wisdom: 10 } }  
    **]**  
  },  
  beach_brother: {  
    chapter: "**第**1**章：誕生の砂浜**",  
    title: "**小さな約束**",  
    age: "0**歳（孵化）**",  
    text: "**あなたが砂を掻き分けると、少し小柄な兄弟が「ありがとう、一緒に海へ行こう！」と目を輝かせて這い出してきました。彼には甲羅に星のような白い模様があります。**\n\n**二匹で並んで海を目指していると、上空からグンカンドリが急降下してきました！**",  
    choices: **[**  
      { text: "**「伏せて！」と叫び、二人で海藻の塊の下へ潜り込む**", next: "beach_hide", effect: { bond: 15, wisdom: 10 }, flag: "savedFriend" },  
      { text: "**自分が囮になってジグザグに走り、兄弟を先に海へ逃がす**", next: "sea_entry", effect: { bond: 20, hp: -15 }, flag: "savedFriend" }  
    **]**  
  },  
  beach_hide: {  
    chapter: "**第**1**章：誕生の砂浜**",  
    title: "**静寂のあとで**",  
    age: "0**歳（孵化）**",  
    text: "**岩陰と海藻の隙間で息を殺していると、ザザザと砂を掻くカニの足音と、海鳥の羽音が頭上を通り過ぎていきました。**\n\n**やがて浜辺に静寂が戻ります。目の前には、月の光を砕いてキラキラと輝くインド洋の波打ち際が広がっています。**",  
    choices: **[**  
      { text: "**深呼吸をして、寄せては返す波の中へ一歩を踏み出す**", next: "sea_entry", effect: { wisdom: 5 } }  
    **]**  
  },  
  beach_scatter: {  
    chapter: "**第**1**章：誕生の砂浜**",  
    title: "**それぞれの旅立ち**",  
    age: "0**歳（孵化）**",  
    text: "**兄弟たちと合図を交わし、四方八方へ散らばって駆け出しました。カニたちは獲物を絞りきれず混乱しています。あなたは砂のくぼみをうまく使い、ついに冷たい海水へと到達しました。**",  
    choices: **[**  
      { text: "**波の力に身を任せ、沖合へと泳ぎ出す**", next: "sea_entry", effect: { bond: 5 } }  
    **]**  
  },  
  beach_slide: {  
    chapter: "**第**1**章：誕生の砂浜**",  
    title: "**波のリズム**",  
    age: "0**歳（孵化）**",  
    text: "**満ちてきた波が砂浜を濡らした瞬間、あなたは平らな腹甲を滑らせて一気に波打ち際へと滑り込みました。カニたちは波を嫌って後ずさりします。見事な判断でした。**",  
    choices: **[**  
      { text: "**引き波の力に乗って、広大なインド洋へと漕ぎ出す**", next: "sea_entry", effect: { wisdom: 10 } }  
    **]**  
  },  
  
  // --- **第**1**合流ポイント：海への旅立ち** ---  
  sea_entry: {  
    chapter: "**第**2**章：サンゴ礁の揺りかご**",  
    title: "**青の世界へのダイブ**",  
    age: "0**歳（幼年期）**",  
    text: "**冷たく心地よい海水が全身を包み込みます。無重力のように体がふわりと浮かび上がり、あなたのヒレはまるで翼のように水を捉えました。**\n\n**セーシェルの浅瀬には、色とりどりのテーブルサンゴと、太陽の光が差し込む美しい海藻の森（海草藻場）が広がっています。ここから数年間、あなたは海で生き抜く術を学ばなければなりません。**",  
    choices: **[**  
      { text: "**海藻が茂る「海草の森」に身を寄せ、じっくり体力を蓄える**", next: "reef_grass", effect: { hp: 15, wisdom: 5 } },  
      { text: "**カラフルな魚たちが集まる「サンゴの迷宮」を探検する**", next: "reef_coral", effect: { wisdom: 15, bond: 10 } },  
      { text: "**海流の流れが速い「外洋の境界線」まで泳いでみる**", next: "reef_current", effect: { wisdom: 20, hp: -10 }, flag: "knowsCurrent" }  
    **]**  
  },  
  reef_grass: {  
    chapter: "**第**2**章：サンゴ礁の揺りかご**",  
    title: "**緑のゆりかご**",  
    age: "2**歳（成長期）**",  
    text: "**柔らかな海草のベッドは、大型の肉食魚から身を隠すのに最適でした。美味しい海藻を食べて過ごすうち、あなたの甲羅は手のひらサイズから立派な盾のように成長しました。**\n\n**ある日、海草の陰で光る「不思議な真珠貝」と、網に絡まって動けなくなっている「メガネモチノウオ（ナポレオンフィッシュ）」を見つけます。**",  
    choices: **[**  
      { text: "**危険を承知でナポレオンフィッシュの網を噛み切って助ける**", next: "reef_help_fish", effect: { bond: 20, hp: -10 } },  
      { text: "**光る真珠貝を調べ、海の底に沈む古の記憶に触れる**", next: "reef_pearl", effect: { wisdom: 20 }, flag: "hasPearl" },  
      { text: "**君子危うきに近寄らず。静かにその場を離れて食事を続ける**", next: "reef_reunion", effect: { hp: 10 } }  
    **]**  
  },  
  reef_coral: {  
    chapter: "**第**2**章：サンゴ礁の揺りかご**",  
    title: "**サンゴ礁の学び舎**",  
    age: "2**歳（成長期）**",  
    text: "**サンゴの迷宮では、チョウチョウウオやクマノミたちが海のルールを教えてくれました。「潮の満ち引きの読み方」「毒を持つオニヒトデやウミヘビの見分け方」。**\n\n**そこへ、甲羅に星のような模様を持つウミガメが泳いできました。生まれた夜に別れた兄弟との再会です！**",  
    choices: **[**  
      { text: "**再会を喜び合い、一緒にサンゴ礁のパトロールをする**", next: "reef_reunion", effect: { bond: 25, hp: 10 }, flag: "savedFriend" },  
      { text: "**兄弟から外洋の海流の噂を聞き、旅に出る準備を始める**", next: "reef_reunion", effect: { wisdom: 15, bond: 10 } }  
    **]**  
  },  
  reef_current: {  
    chapter: "**第**2**章：サンゴ礁の揺りかご**",  
    title: "**南赤道海流の呼び声**",  
    age: "3**歳（若年期）**",  
    text: "**外洋の縁では、インド洋を横断する巨大な「南赤道海流」が轟々と流れていました。激しい水流に揉まれながらも、あなたは地球の磁場と海流の匂いを感じ取る感覚を研ぎ澄ませました。**\n\n**「この流れの記憶さえあれば、世界のどこへ行っても必ずセーシェルへ帰ってこられる」と直感します。**",  
    choices: **[**  
      { text: "**海流の地図を頭に刻み込み、一度サンゴ礁へ戻る**", next: "reef_reunion", effect: { wisdom: 20 } }  
    **]**  
  },  
  reef_help_fish: {  
    chapter: "**第**2**章：サンゴ礁の揺りかご**",  
    title: "**海の賢者の恩返し**",  
    age: "3**歳（若年期）**",  
    text: "**頑丈なクチバシで何十回も網を噛み切り、ついにナポレオンフィッシュを解放しました。彼はコブのある頭を深く下げ、「若きウミガメよ、困ったときは深海の海溝で私の名を呼ぶがいい」と言い残して去っていきました。**",  
    choices: **[**  
      { text: "**誇らしい気持ちで、外洋への旅立ちの時を待つ**", next: "reef_reunion", effect: { bond: 15 } }  
    **]**  
  },  
  reef_pearl: {  
    chapter: "**第**2**章：サンゴ礁の揺りかご**",  
    title: "**星屑の真珠**",  
    age: "3**歳（若年期）**",  
    text: "**古いシャコガイの殻の中に、セーシェルの星空を閉じ込めたような美しい真珠が眠っていました。あなたが触れると、真珠は淡く光り、甲羅のくぼみにぴったりと収まりました。不思議な温もりが体中に広がります。**",  
    choices: **[**  
      { text: "**真珠の加護を胸に、広大な外洋へと泳ぎ出す決意をする**", next: "reef_reunion", effect: { wisdom: 10, hp: 10 } }  
    **]**  
  },  
  
  // --- **第**2**合流ポイント：外洋への大回遊** ---  
  reef_reunion: {  
    chapter: "**第**3**章：インド洋の大回遊**",  
    title: "**大海原への旅立ち**",  
    age: "5**歳（若年期）**",  
    text: "**歳月が流れ、あなたの甲羅は大きく黒光りする立派な姿になりました。セーシェルの浅瀬を卒業し、インド洋の広大な外洋へと旅立つときが来ました。**\n\n**目の前には三つの海路が広がっています。どこへ向かいますか？**",  
    choices: **[**  
      { text: "**東の「チャゴス諸島」方面へ。豊富なクラゲを求めて進む**", next: "ocean_east", effect: { hp: 15 } },  
      { text: "**西の「アフリカ東岸・ザンジバル海峡」へ。多くの生き物と出会う旅**", next: "ocean_west", effect: { bond: 20 } },  
      { text: "**南の「マダガスカル沖」へ。荒波に揉まれて己を鍛えるルート**", next: "ocean_south", effect: { wisdom: 20, hp: -10 } }  
    **]**  
  },  
  ocean_east: {  
    chapter: "**第**3**章：インド洋の大回遊**",  
    title: "**光のクラゲと白い罠**",  
    age: "8**歳（壮年期）**",  
    text: "**東の海には、幻想的に発光するミズクラゲの大群が漂っていました。夢中で食べていると、その中に「透き通った奇妙なクラゲ」が混ざっていることに気づきます。**\n\n**人間が海に流したプラスチックのレジ袋です！食べてしまえば命に関わります。**",  
    choices: **[**  
      { text: "**海の知恵を働かせ、匂いと動きの違いを見極めて慎重に避ける**", next: "ocean_plastic_safe", effect: { wisdom: 15 } },  
      { text: "**空腹に負けて勢いよく飲み込んでしまう！**", next: "ocean_plastic_eat", effect: { hp: -35 } }  
    **]**  
  },  
  ocean_plastic_safe: {  
    chapter: "**第**3**章：インド洋の大回遊**",  
    title: "**賢明な選択**",  
    age: "10**歳（壮年期）**",  
    text: "**あなたはヒレで水を起こし、偽物のクラゲを押し流しました。本物のクラゲだけをしっかり食べ、体力は満ち溢れています。そこへ、巨大なジンベエザメが悠然と横を通り過ぎ、外洋の安全な進路を教えてくれました。**",  
    choices: **[**  
      { text: "**ジンベエザメの後ろにつき、さらなる深海エリアへと進む**", next: "trial_gate", effect: { wisdom: 10, bond: 10 } }  
    **]**  
  },  
  ocean_plastic_eat: {  
    chapter: "**第**3**章：インド洋の大回遊**",  
    title: "**苦しい試練**",  
    age: "10**歳（壮年期）**",  
    text: "**喉に違和感が走り、激しい腹痛に襲われました！体力が大きく奪われ、海面で呼吸するのもやっとの状態です。**\n\n**しかし、通りかかったアオウミガメの群れが海藻を運んでくれ、数日かけてなんとか吐き出すことができました。命の尊さを痛感する出来事でした。**",  
    choices: **[**  
      { text: "**仲間の優しさに感謝し、慎重に旅を続ける**", next: "trial_gate", effect: { bond: 15, wisdom: 10 } }  
    **]**  
  },  
  ocean_west: {  
    chapter: "**第**3**章：インド洋の大回遊**",  
    title: "**ザンジバルの歌声**",  
    age: "9**歳（壮年期）**",  
    text: "**アフリカ大陸に近づく海で、あなたはザトウクジラの親子と出会いました。クジラたちは低音の美しい歌を響かせ、海の向こうで起きている変化を歌い継いでいます。**\n\n**「北の海から巨大な鉄の船（トロール漁船）と、嵐の低気圧が近づいているぞ」とクジラが警告してくれました。**",  
    choices: **[**  
      { text: "**クジラの歌に耳を傾け、嵐を避ける安全な深層海流を教わる**", next: "trial_gate", effect: { wisdom: 20, bond: 15 } },  
      { text: "**クジラの子どもたちと泳ぎを競い、強いヒレの筋肉を鍛える**", next: "trial_gate", effect: { hp: 20, bond: 10 } }  
    **]**  
  },  
  ocean_south: {  
    chapter: "**第**3**章：インド洋の大回遊**",  
    title: "**マダガスカルの荒波**",  
    age: "9**歳（壮年期）**",  
    text: "**南の海はうねりが高く、冷たい海流と温かい海流が激しくぶつかり合っています。あなたは逆巻く波に翻弄されながらも、流線型の甲羅を活かして水の抵抗を最小限に抑える泳ぎ方をマスターしました。**\n\n**途中、流木に掴まって漂流していた海鳥のカツオドリを背中に乗せて休ませてあげました。**",  
    choices: **[**  
      { text: "**カツオドリから上空から見た「海の地図」を教えてもらう**", next: "trial_gate", effect: { wisdom: 20, bond: 15 } }  
    **]**  
  },  
  
  // --- **第**3**合流ポイント：最大の試練** ---  
  trial_gate: {  
    chapter: "**第**4**章：嵐と鋼鉄の試練**",  
    title: "**暗雲立ち込める帰路**",  
    age: "15**歳（成熟期）**",  
    text: "15**年の歳月が経ち、あなたは体長**1**メートルを超える立派な大人のウミガメへと成長しました。体の奥底から、不思議な衝動が湧き上がってきます。**\n\n**「生まれ故郷のセーシェルへ帰らなければ」**——**。**\n\n**しかし、セーシェルへと続く海域には、漆黒のスーパーストーム（巨大台風）と、無数の漁網が仕掛けられた危険地帯が立ちはだかっています！**",  
    choices: **[**  
      { text: "**海面近くの激しい嵐に正面から挑み、最短距離で突き進む**", next: "trial_storm", effect: { hp: -25, wisdom: 10 } },  
      { text: "**肺に限界まで空気を溜め、嵐が届かない深海ルートを潜水して抜ける**", next: "trial_deep", effect: { wisdom: 20, hp: -10 } },  
      { text: "**これまでの旅で出会った海の仲間たちの気配を頼りに迂回路を探す**", next: "trial_friends", effect: { bond: 20 } }  
    **]**  
  },  
  trial_storm: {  
    chapter: "**第**4**章：嵐と鋼鉄の試練**",  
    title: "**怒涛の海**",  
    age: "15**歳（成熟期）**",  
    text: "**ビルの高さほどもある大波が何度も襲いかかります。息継ぎをするのも命がけです。雷鳴が海面を叩き、方向感覚が失われそうになります。**\n\n**そのとき、あなたの頭の中に「生まれ故郷の地球磁場」の記憶が強く脈打ちました！**",  
    choices: **[**  
      { text: "**磁場の感覚だけを信じ、波の谷間を縫って北西へ泳ぎ切る！**", next: "trial_net", effect: { wisdom: 15 } }  
    **]**  
  },  
  trial_deep: {  
    chapter: "**第**4**章：嵐と鋼鉄の試練**",  
    title: "**静寂の深海行**",  
    age: "15**歳（成熟期）**",  
    text: "**水深**100**メートル近い暗い海の底では、上の嵐が嘘のように静まり返っています。心拍数を極限まで下げ、酸素を節約しながら、あなたはただひたすらに故郷の方角へとヒレを動かし続けました。**\n\n**やがて頭上に光が差し込み始めたとき、最後の関門が現れます。**",  
    choices: **[**  
      { text: "**ゆっくりと浮上し、周囲の安全を確認する**", next: "trial_net", effect: { wisdom: 15 } }  
    **]**  
  },  
  trial_friends: {  
    chapter: "**第**4**章：嵐と鋼鉄の試練**",  
    title: "**海の絆の導き**",  
    age: "15**歳（成熟期）**",  
    text: "**あなたが海中に響く低い声を放つと、遠くからイルカの群れやかつて助けた魚たちが駆けつけてくれました！**\n\n**彼らは嵐の切れ目と、安全な潮の流れを先導してくれます。孤独だったはずの大海原が、今は温かい仲間の輪で満ちています。**",  
    choices: **[**  
      { text: "**仲間たちの声援を受け、セーシェル近海へと突入する**", next: "trial_net", effect: { hp: 15, bond: 15 } }  
    **]**  
  },  
  trial_net: {  
    chapter: "**第**4**章：嵐と鋼鉄の試練**",  
    title: "**最後の障壁・ゴーストネット**",  
    age: "15**歳（成熟期）**",  
    text: "**ついに水平線の向こうに、花崗岩の島々とヤシの緑**——**セーシェル諸島のシルエットが見えてきました！**\n\n**しかしその直前、海に捨てられた巨大な漁網（ゴーストネット）が壁のように立ちはだかり、数匹の若いウミガメが絡まって苦しんでいます！**",  
    choices: **[**  
      { text: "**自分の危険を顧みず、網を噛み切って若いウミガメたちを救出する**", next: "ending_check_hero", effect: { bond: 25, hp: -15 } },  
      { text: "**知恵を絞り、網の重りが外れている底の隙間を見つけて全員を誘導する**", next: "ending_check_wise", effect: { wisdom: 25 } },  
      { text: "**自分の命を優先し、網の端をすり抜けて一目散に故郷の浜を目指す**", next: "ending_check_solo", effect: { hp: 5 } }  
    **]**  
  },  
  
  // --- **エンディング分岐判定用中継** ---  
  ending_check_hero: {  
    chapter: "**最終章：約束の砂浜へ**",  
    title: "**歓喜の帰還**",  
    age: "16**歳（帰還）**",  
    text: "**あなたは傷つきながらも網を切り裂き、若いウミガメたちを解放しました。彼らは感謝の泡を吹き上げ、あなたを囲むようにして一緒に泳ぎ始めます。**\n\n**懐かしい潮の匂い。温かいエメラルドグリーンの浅瀬。そして、あの日卵から孵った月夜の白い砂浜が目の前に広がっています。**",  
    choices: **[**  
      { text: "**波に押され、**16**年ぶりにセーシェルの砂浜へ上陸する**", next: "CALCULATE_ENDING" }  
    **]**  
  },  
  ending_check_wise: {  
    chapter: "**最終章：約束の砂浜へ**",  
    title: "**導きの帰還**",  
    age: "16**歳（帰還）**",  
    text: "**あなたは潮の流れを読み、網の下にできたわずかな隙間から全員を安全に誘導しました。一匹の犠牲も出さず、あなたは堂々と故郷のサンゴ礁へと帰ってきました。**\n\n**月明かりが降り注ぐセーシェルの浜辺が、あなたの帰りを静かに待っています。**",  
    choices: **[**  
      { text: "**波に押され、**16**年ぶりにセーシェルの砂浜へ上陸する**", next: "CALCULATE_ENDING" }  
    **]**  
  },  
  ending_check_solo: {  
    chapter: "**最終章：約束の砂浜へ**",  
    title: "**静かなる帰還**",  
    age: "16**歳（帰還）**",  
    text: "**あなたは厳しい自然の掟に従い、ただ生き延びて故郷へ帰るという使命を果たしました。**\n\n16**年前、小さな体で必死に駆け抜けたセーシェルの白い砂浜が、今も変わらぬ美しさで目の前に広がっています。**",  
    choices: **[**  
      { text: "**波に押され、**16**年ぶりにセーシェルの砂浜へ上陸する**", next: "CALCULATE_ENDING" }  
    **]**  
  },  
  
  // --- 4**つのエンディング** ---  
  ending_legend: {  
    chapter: "**エンディング** **①：伝説の守護神**",  
    title: "**【真エンディング】星を継ぐ海の守護者**",  
    age: "20**歳〜（伝説）**",  
    text: "**セーシェルの砂浜に上陸したあなたの甲羅は、月の光と潮の結晶を浴びて神々しく輝いています。**\n\n**あなたは浜辺に新しい命の卵を産み落としたあと、セーシェル近海の「守護神」として語り継がれる存在になりました。あなたが泳ぐ場所には豊かなサンゴが育ち、クジラやイルカ、そして迷える子ガメたちが自然と集まってきます。**\n\n**生まれた場所から世界を知り、すべてを愛して戻ってきたあなたの物語は、次の世代の小さな命へと受け継がれていきます。**\n\n―― **ゲームクリア！おめでとうございます！** ――",  
    choices: **[**  
      { text: "🔄 **最初からもう一度プレイする（別のルートを試す）**", next: "RESTART" }  
    **]**  
  },  
  ending_sage: {  
    chapter: "**エンディング** **②：大洋の賢者**",  
    title: "**【グッドエンディング】海流を知る賢き旅人**",  
    age: "20**歳〜（賢者）**",  
    text: "**豊富な海の知恵を身につけたあなたは、無事に生まれ故郷セーシェルの砂浜へとたどり着きました。**\n\n**温かい砂を掘り、未来へと命を繋いだあなたは、その後もインド洋の海流と季節を読み解く「賢者」として生き続けます。嵐が来る前には仲間に危険を知らせ、安全な海草の森へと導くあなたの姿は、セーシェルの海になくてはならない道標となりました。**\n\n―― **ゲームクリア！おめでとうございます！** ――",  
    choices: **[**  
      { text: "🔄 **最初からもう一度プレイする（別のルートを試す）**", next: "RESTART" }  
    **]**  
  },  
  ending_normal: {  
    chapter: "**エンディング** **③：命の輪廻**",  
    title: "**【ノーマルエンディング】白砂の記憶**",  
    age: "16**歳（帰還）**",  
    text: "**長い長い旅路の果てに、あなたはついにセーシェルの砂浜へと戻ってきました。**\n\n**かつてカニや海鳥に怯えながら海へ飛び込んだ小さな赤ちゃんは、今やどんな荒波にも負けない立派なウミガメです。寄せては返す波の音に包まれながら、あなたは静かに砂を掘り、新しい命のバトンをこの美しい島に託しました。**\n\n**月明かりの下、また新しい物語が始まろうとしています。**\n\n―― **ゲームクリア！お疲れさまでした！** ――",  
    choices: **[**  
      { text: "🔄 **最初からもう一度プレイする（別のルートを試す）**", next: "RESTART" }  
    **]**  
  },  
  gameover: {  
    chapter: "**ゲームオーバー**",  
    title: "**大洋の藻屑となって**",  
    age: "**力尽きる**",  
    text: "**過酷な海の試練の前に、ついに体力が尽きてしまいました**……**。冷たい海流に体を預けながら、遠くセーシェルの温かい砂浜を夢見て目を閉じます。**\n\n**自然界で大人のウミガメになれるのは、数千匹に一匹とも言われています。次はきっと、故郷へたどり着けるはずです。**",  
    choices: **[**  
      { text: "🔄 **最初からもう一度挑戦する**", next: "RESTART" }  
    **]**  
  }  
};  
  
// **シーン描画処理**  
function renderScene(sceneId) {  
  if (sceneId === "RESTART") {  
    state = { hp: 100, wisdom: 10, bond: 10, age: "0**歳（孵化）**", hasPearl: false, savedFriend: false, knowsCurrent: false };  
    sceneId = "start";  
  }  
  
  if (sceneId === "CALCULATE_ENDING") {  
    if (state.wisdom >= 55 && state.bond >= 55) {  
      sceneId = "ending_legend";  
    } else if (state.wisdom >= 50) {  
      sceneId = "ending_sage";  
    } else {  
      sceneId = "ending_normal";  
    }  
  }  
  
  currentSceneId = sceneId;  
  const scene = scenes**[**sceneId**]**;  
  
  // **ステータス更新**  
  if (scene.age) state.age = scene.age;  
  document.getElementById("stat-age").textContent = state.age;  
  document.getElementById("stat-hp").textContent = Math.max(0, state.hp);  
  document.getElementById("stat-wisdom").textContent = state.wisdom;  
  document.getElementById("stat-bond").textContent = state.bond;  
  
  // **テキスト更新**  
  document.getElementById("chapter-badge").textContent = scene.chapter;  
  document.getElementById("scene-title").textContent = scene.title;  
  document.getElementById("story-text").textContent = scene.text;  
  
  // **選択肢ボタン生成**  
  const choicesDiv = document.getElementById("choices");  
  choicesDiv.innerHTML = "";  
  scene.choices.forEach((choice, idx) => {  
    const btn = document.createElement("button");  
    btn.className = "choice-btn";  
    btn.innerHTML = `<span class="choice-num">${idx + 1}</span><span>${choice.text}</span>`;  
    btn.onclick = () => selectChoice(idx);  
    choicesDiv.appendChild(btn);  
  });  
  
  // **自動読み上げ**  
  if (ttsEnabled) {  
    speakCurrentScene();  
  }  
}  
  
// **選択肢実行**  
function selectChoice(index) {  
  const scene = scenes**[**currentSceneId**]**;  
  const choice = scene.choices**[**index**]**;  
  if (!choice) return;  
  
  if (choice.effect) {  
    if (choice.effect.hp) state.hp += choice.effect.hp;  
    if (choice.effect.wisdom) state.wisdom += choice.effect.wisdom;  
    if (choice.effect.bond) state.bond += choice.effect.bond;  
  }  
  if (choice.flag) {  
    state**[**choice.flag**]** = true;  
  }  
  
  // **体力**0**判定**  
  if (state.hp <= 0 && choice.next !== "RESTART") {  
    renderScene("gameover");  
    return;  
  }  
  
  renderScene(choice.next);  
}  
  
// --- **音声読み上げ機能** (Web Speech API - TTS) ---  
function speakCurrentScene() {  
  if (!("speechSynthesis" in window)) return;  
  window.speechSynthesis.cancel();  
  
  const scene = scenes**[**currentSceneId**]**;  
  let speechText = `${scene.title}**。**${scene.text}**。選択肢は、**`;  
  scene.choices.forEach((c, i) => {  
    speechText += `${i + 1}**番、**${c.text}**。**`;  
  });  
  
  const utter = new SpeechSynthesisUtterance(speechText);  
  utter.lang = "ja-JP";  
  utter.rate = speechRate;  
  window.speechSynthesis.speak(utter);  
}  
  
function toggleTTS() {  
  ttsEnabled = !ttsEnabled;  
  const btn = document.getElementById("tts-toggle");  
  if (ttsEnabled) {  
    btn.textContent = "🔊 **読み上げ**: ON";  
    btn.classList.add("active");  
    speakCurrentScene();  
  } else {  
    btn.textContent = "🔇 **読み上げ**: OFF";  
    btn.classList.remove("active");  
    window.speechSynthesis.cancel();  
  }  
}  
  
function changeRate() {  
  speechRate = parseFloat(document.getElementById("rate-select").value);  
  if (ttsEnabled) speakCurrentScene();  
}  
  
// --- **音声入力機能** (Web Speech API - STT) ---  
function startVoiceInput() {  
  const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;  
  const statusEl = document.getElementById("voice-status");  
  const micBtn = document.getElementById("mic-btn");  
  
  if (!SpeechRecognition) {  
    statusEl.textContent = "**お使いのブラウザは音声認識に対応していません（**Chrome**や**Edge**をお試しください）。**";  
    return;  
  }  
  
  // **読み上げ中なら止める**  
  window.speechSynthesis.cancel();  
  
  const recognition = new SpeechRecognition();  
  recognition.lang = "ja-JP";  
  recognition.interimResults = false;  
  recognition.maxAlternatives = 1;  
  
  recognition.onstart = () => {  
    micBtn.classList.add("listening");  
    micBtn.textContent = "🎙️ **聞き取り中**...";  
    statusEl.textContent = "**「**1**」「**2**」「**3**」または選択肢の言葉を話してください**...";  
  };  
  
  recognition.onresult = (event) => {  
    const transcript = event.results**[**0**][**0**]**.transcript.trim();  
    statusEl.textContent = `**認識結果：「**${transcript}**」**`;  
    handleVoiceCommand(transcript);  
  };  
  
  recognition.onerror = (event) => {  
    statusEl.textContent = `**音声認識エラー**: ${event.error}**（もう一度お試しください）**`;  
  };  
  
  recognition.onend = () => {  
    micBtn.classList.remove("listening");  
    micBtn.textContent = "🎤 **音声で選ぶ**";  
  };  
  
  recognition.start();  
}  
  
function handleVoiceCommand(text) {  
  const scene = scenes**[**currentSceneId**]**;  
  const choices = scene.choices;  
  
  // **数字・漢数字でのマッチング**  
  if (/1|**１**|**一**|**いち**|**最初**/.test(text) && choices**[**0**]**) {  
    selectChoice(0);  
    return;  
  }  
  if (/2|**２**|**二**|**に**|**次**/.test(text) && choices**[**1**]**) {  
    selectChoice(1);  
    return;  
  }  
  if (/3|**３**|**三**|**さん**|**最後**/.test(text) && choices**[**2**]**) {  
    selectChoice(2);  
    return;  
  }  
  if (/**もう一度**|**リピート**|**聞き直す**/.test(text)) {  
    speakCurrentScene();  
    return;  
  }  
  
  // **選択肢テキストの部分一致判定**  
  for (let i = 0; i < choices.length; i++) {  
    // 4**文字以上のキーワードが一致すれば選択**  
    const cleanChoice = choices**[**i**]**.text.replace(/**[、。・「」]**/g, "");  
    for (let j = 0; j < cleanChoice.length - 3; j++) {  
      const sub = cleanChoice.substring(j, j + 4);  
      if (text.includes(sub)) {  
        selectChoice(i);  
        return;  
      }  
    }  
  }  
  
  document.getElementById("voice-status").textContent = `**「**${text}**」に一致する選択肢が見つかりませんでした。「**1**番」のように話してみてください。**`;  
}  
  
// **初期起動**  
window.onload = () => {  
  renderScene("start");  
};  
</script>  
</body>  
</html>  
