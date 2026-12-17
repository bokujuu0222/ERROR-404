
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ERROR 404: BRAIN NOT FOUND</title>
<style>
:root {
  --bg:#1a2420;
  --sage:#2b3a34;
  --green:#39ff14;
  --pale:#e8f0ec;
  --gray:#c0c0c0;
  --dark:#080f0c;
  --blue:#000080;
  --font:'Courier New',Consolas,monospace;
}
*{box-sizing:border-box;user-select:none;-webkit-tap-highlight-color:transparent}
body{
  margin:0;min-height:100vh;padding-bottom:48px;
  background:radial-gradient(#34483d 1px,transparent 1px),linear-gradient(135deg,#14211b,#2b3a34,#14211b);
  background-size:16px 16px,100% 100%;
  font-family:var(--font);color:#000;overflow-x:hidden
}
.crt-scanlines{
  position:fixed;inset:0;pointer-events:none;z-index:9000;
  background:linear-gradient(transparent 50%,rgba(0,0,0,.18) 50%);
  background-size:100% 4px
}
.crt-vignette{
  position:fixed;inset:0;pointer-events:none;z-index:9001;
  box-shadow:inset 0 0 65px #000b
}
#screenNoise{
  position:fixed;inset:0;pointer-events:none;z-index:9002;
  opacity:0;background:repeating-linear-gradient(0deg,#ffffff22 0 2px,#0005 4px);
  transition:opacity .08s
}
#screenNoise.active{opacity:1}
.win-box{
  background:var(--gray);border-top:2px solid white;border-left:2px solid white;
  border-right:2px solid black;border-bottom:2px solid black;
  box-shadow:4px 4px #0008;display:flex;flex-direction:column
}
.win-title{
  background:linear-gradient(90deg,#000080,#1084d0);color:white;
  padding:5px 7px;font-size:12px;font-weight:bold;
  display:flex;justify-content:space-between;align-items:center
}
.sage-bar{background:linear-gradient(90deg,#1a2420,#3b5349)}
.alert-bar{background:linear-gradient(90deg,#5c0000,#991b1b)}
.win-btns{display:flex;gap:2px}
.win-mini-btn{
  width:16px;height:14px;background:var(--gray);color:black;
  border:1px outset white;text-align:center;font-size:10px;line-height:12px
}
.retro-btn{
  background:var(--gray);border-top:2px solid white;border-left:2px solid white;
  border-right:2px solid black;border-bottom:2px solid black;
  box-shadow:inset -1px -1px #808080,inset 1px 1px #dfdfdf;
  color:black;font-family:var(--font);font-weight:bold;cursor:pointer
}
.retro-btn:active:not(:disabled){
  border:2px inset white;transform:translate(1px,1px)
}
.retro-btn:disabled{color:#777;cursor:not-allowed}
.desktop{
  max-width:1120px;margin:auto;padding:12px;
  display:grid;grid-template-columns:1.35fr 1fr;gap:14px;align-items:start
}
.right{display:flex;flex-direction:column;gap:12px}
.main-body{padding:10px;display:flex;flex-direction:column;gap:10px}
.terminal{
  background:#121a17;border:2px inset #888;padding:10px;color:var(--pale)
}
h1{
  margin:0;color:var(--green);font-size:clamp(17px,4vw,23px);
  text-shadow:0 0 8px #39ff1499
}
.status{
  margin-top:7px;padding:5px;background:#241012;border:1px solid #9e3333;
  color:#ffb3b3;font-size:11px;display:flex;justify-content:space-between;gap:5px;flex-wrap:wrap
}
.ticker{
  background:#1a2420;color:var(--green);border:2px inset #aaa;
  padding:7px;font-size:12px;display:flex;gap:8px;min-height:34px;align-items:center
}
.ticker-tag{background:var(--green);color:black;font-weight:bold;padding:2px 5px}
.ticker-msg{flex:1;line-height:1.4;overflow-wrap:anywhere}
.metrics{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.metric{background:var(--pale);border:2px inset #aaa;padding:8px}
.metric-label{font-size:11px;color:#2b3a34}
.metric-number{font-size:clamp(16px,4vw,22px);font-weight:bold;color:#0b2418;margin:3px 0}
.metric-sub{font-size:10px;color:#3b5349}
.crt{
  background:radial-gradient(#15261f,#080f0c);
  border:3px inset #aaa;padding:14px 10px;min-height:165px;
  display:flex;flex-direction:column;justify-content:space-between;align-items:center
}
.crt-info{width:100%;display:flex;justify-content:space-between;font-size:11px;color:#6b9480}
.sequence{
  display:flex;flex-wrap:wrap;justify-content:center;gap:4px 6px;
  margin:15px 0;font-size:clamp(24px,6vw,38px);font-weight:bold
}
.digit{padding:2px 4px}
.unentered{color:#4a6b59;opacity:.65}
.current{color:#88b89f;border-bottom:3px solid var(--green);animation:blink .85s steps(2) infinite}
.entered{color:var(--green);text-shadow:0 0 8px #39ff14}
@keyframes blink{50%{border-color:transparent}}
.crt-status{text-align:center;color:#8fc4aa;font-size:12px;min-height:18px}
.shake{animation:shake .2s}
@keyframes shake{25%{transform:translateX(-5px)}75%{transform:translateX(5px)}}
.clear-flash{animation:flash .3s}
@keyframes flash{from{background:#214d38}to{background:#080f0c}}
.controls{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.key{
  height:76px;font-size:34px;display:flex;flex-direction:column;
  justify-content:center;align-items:center;background:#c7cfcb
}
.key small{font-size:10px;color:#3b5349;font-weight:normal}
.upgrades{padding:8px;display:flex;flex-direction:column;gap:7px;max-height:360px;overflow:auto}
.upgrade{
  background:#dfdfdf;border:1px solid #888;padding:8px;
  display:flex;justify-content:space-between;align-items:center;gap:8px
}
.up-info{flex:1;min-width:0}
.up-name{font-size:12px;font-weight:bold}
.lv{background:var(--blue);color:white;font-size:10px;padding:2px 5px;margin-left:4px}
.up-desc{font-size:11px;margin-top:4px;line-height:1.4}
.buy{min-width:90px;padding:8px 5px;font-size:11px}
.log-panel{padding:8px}
.logs{
  height:190px;overflow:auto;background:#101915;color:var(--pale);
  font-size:11px;line-height:1.5;padding:8px;border:2px inset #aaa
}
.log-entry{padding-bottom:5px;margin-bottom:5px;border-bottom:1px dashed #2b3a34;overflow-wrap:anywhere}
.log-time{color:#6f9c86;margin-right:5px}
.log-wrong{color:#ff9c9c}.log-choice{color:#ffe58f}.log-milestone{color:#d3bfff;font-weight:bold}
.toast-area{
  position:fixed;right:10px;bottom:45px;z-index:400;
  display:flex;flex-direction:column;gap:7px;max-width:min(320px,calc(100vw - 20px));
  pointer-events:none
}
.toast{
  background:var(--gray);border:2px outset white;box-shadow:4px 4px #0008;
  animation:toast-in .16s;pointer-events:auto
}
@keyframes toast-in{from{transform:translateY(10px);opacity:0}to{transform:none;opacity:1}}
.toast-body{padding:8px;font-size:12px;display:flex;gap:8px}
.toast-icon{background:#1a2420;color:var(--green);padding:3px 5px;font-weight:bold}
.backdrop{
  position:fixed;inset:0;background:#0a100eaa;z-index:700;
  display:none;align-items:center;justify-content:center;padding:14px
}
.backdrop.visible{display:flex}
.dialog{width:100%;max-width:410px}
.dialog-content{padding:14px;display:flex;gap:12px;align-items:flex-start}
.symbol{
  width:34px;height:34px;border-radius:50%;background:#fff394;
  border:2px solid black;display:grid;place-items:center;font-size:18px;font-weight:bold;flex-shrink:0
}
.question{font-size:14px;font-weight:bold;line-height:1.5;white-space:pre-line}
.note{font-size:11px;color:#444;margin-top:6px}
.actions{padding:0 14px 14px;display:flex;gap:8px;justify-content:center;flex-wrap:wrap}
.choice-btn{min-width:105px;padding:8px 10px;font-size:12px}
.taskbar{
  position:fixed;bottom:0;left:0;right:0;height:38px;background:var(--gray);
  border-top:2px solid white;z-index:500;display:flex;justify-content:space-between;
  align-items:center;padding:3px 6px;gap:5px
}
.task-tools{display:flex;gap:5px;align-items:center}
.bar-btn{padding:4px 8px;font-size:11px}
.tray{background:#b2b8b5;border:1px inset white;padding:4px 7px;font-size:11px;display:flex;gap:8px}
.led{width:8px;height:8px;background:var(--green);border:1px solid black;display:inline-block}
.eye-wrap{
  position:fixed;left:0;top:0;width:38px;height:38px;z-index:350;
  pointer-events:none;filter:drop-shadow(0 2px 3px #0009);will-change:transform
}
.eye-inner{width:100%;height:100%;transform-origin:center;transition:transform .16s}
.eye-inner.squish{transform:scale(1.24,.76)}
@media(max-width:879px){
  .desktop{grid-template-columns:1fr;padding:9px}
  .right{gap:10px}
}
@media(max-width:420px){
  .taskbar{height:40px}
  .bar-btn{padding:4px 5px;font-size:10px}
  .tray{font-size:10px;padding:4px}
}
</style>
</head>
<body>
<div class="crt-scanlines"></div>
<div class="crt-vignette"></div>
<div id="screenNoise"></div>

<div class="eye-wrap" id="eyeWrap" aria-hidden="true">
  <div class="eye-inner" id="eyeInner">
    <svg viewBox="0 0 100 100" width="38" height="38">
      <defs><clipPath id="eyeClip"><circle cx="50" cy="50" r="43"/></clipPath></defs>
      <circle cx="50" cy="50" r="44" fill="white" stroke="black" stroke-width="4"/>
      <g id="pupil" clip-path="url(#eyeClip)">
        <circle cx="60" cy="55" r="21" fill="black"/>
        <circle cx="67" cy="47" r="6" fill="white"/>
        <circle cx="54" cy="62" r="2.6" fill="white"/>
      </g>
      <g id="eyelid" clip-path="url(#eyeClip)" style="display:none">
        <rect width="100" height="100" fill="white"/>
        <path d="M10 52 Q50 64 90 52" fill="none" stroke="black" stroke-width="4.5" stroke-linecap="round"/>
      </g>
    </svg>
  </div>
</div>

<main class="desktop">
  <section class="win-box">
    <div class="win-title">
      <span id="windowPath">C:\SYSTEM\ERROR_404_BRAIN.EXE</span>
      <div class="win-btns"><span class="win-mini-btn">_</span><span class="win-mini-btn">□</span><span class="win-mini-btn">×</span></div>
    </div>
    <div class="main-body">
      <div class="terminal">
        <h1 id="mainTitle">ERROR 404: BRAIN NOT FOUND</h1>
        <div class="status">
          <span>SYSTEM STATUS: INFECTED [VIRUS.EYE]</span>
          <span id="elapsed">PLAYTIME: 00:00</span>
        </div>
      </div>
      <div class="ticker">
        <span class="ticker-tag">NOTICE</span>
        <span class="ticker-msg" id="ticker">このパソコンはコンピュータウイルスに感染しています。</span>
      </div>
      <div class="metrics">
        <div class="metric">
          <div class="metric-label">所持ポイント</div>
          <div class="metric-number"><span id="points">0</span> PT</div>
          <div class="metric-sub">1正解: +<span id="perDigit">1</span> PT</div>
        </div>
        <div class="metric">
          <div class="metric-label">現在の進行状況</div>
          <div class="metric-number">完了 <span id="completed">0</span> 本</div>
          <div class="metric-sub"><span id="progress">0/15</span> ・ 累計 <span id="totalDigits">0</span> 桁</div>
        </div>
      </div>
      <div class="crt" id="crt">
        <div class="crt-info"><span id="mem">MEM: 0x00404</span><span>ORDER: LEFT → RIGHT</span></div>
        <div class="sequence" id="sequence"></div>
        <div class="crt-status" id="status">下の「0」または「1」ボタンを押して順番に入力してください。</div>
      </div>
      <div class="controls">
        <button class="retro-btn key" id="key0">0<small>[ KEY: 0 ]</small></button>
        <button class="retro-btn key" id="key1">1<small>[ KEY: 1 ]</small></button>
      </div>
    </div>
  </section>

  <div class="right">
    <section class="win-box">
      <div class="win-title sage-bar"><span>UPGRADE_PATCH.EXE - 手動入力強化</span><span>?</span></div>
      <div class="upgrades" id="upgrades"></div>
    </section>
    <section class="win-box">
      <div class="win-title"><span>EVENT_MONITOR.LOG - 異常観測記録</span><span>!</span></div>
      <div class="log-panel"><div class="logs" id="logs"></div></div>
    </section>
  </div>
</main>

<div class="toast-area" id="toasts"></div>

<div class="backdrop" id="choiceBackdrop">
  <div class="win-box dialog">
    <div class="win-title alert-bar"><span id="dialogTitle">夢見の通知</span><span>×</span></div>
    <div class="dialog-content">
      <div class="symbol" id="symbol">?</div>
      <div><div class="question" id="question"></div><div class="note">※いずれかの選択肢をクリックすると続行します。</div></div>
    </div>
    <div class="actions" id="choices"></div>
  </div>
</div>

<div class="backdrop" id="resetBackdrop">
  <div class="win-box dialog">
    <div class="win-title alert-bar">SYSTEM RESET</div>
    <div class="dialog-content">
      <div class="symbol">!</div>
      <div><div class="question">セーブデータを初期化しますか？</div><div class="note">ポイント、進行状況、購入済みアップグレードがリセットされます。</div></div>
    </div>
    <div class="actions">
      <button class="retro-btn choice-btn" id="resetYes">初期化する</button>
      <button class="retro-btn choice-btn" id="resetNo">キャンセル</button>
    </div>
  </div>
</div>

<footer class="taskbar">
  <div class="task-tools">
    <button class="retro-btn bar-btn" id="start"><span class="led"></span> スタート</button>
    <button class="retro-btn bar-btn" id="sound">音: ON</button>
    <button class="retro-btn bar-btn" id="reset">データ初期化</button>
  </div>
  <div class="tray"><span id="save">SAVE: OK</span><span id="clock">25:61</span></div>
</footer>

<script>
document.addEventListener('DOMContentLoaded',()=>{
'use strict';

const $=id=>document.getElementById(id);
const SAVE_KEY='error404_brain_not_found_save_v7';

const AudioFX={
  ctx:null,enabled:true,
  play(freq,type='square',dur=.06,vol=.04){
    if(!this.enabled)return;
    try{
      const C=window.AudioContext||window.webkitAudioContext;
      if(!C)return;
      if(!this.ctx)this.ctx=new C();
      if(this.ctx.state==='suspended')this.ctx.resume();
      const t=this.ctx.currentTime,o=this.ctx.createOscillator(),g=this.ctx.createGain();
      o.type=type;o.frequency.setValueAtTime(freq,t);
      g.gain.setValueAtTime(vol,t);g.gain.exponentialRampToValueAtTime(.0008,t+dur);
      o.connect(g);g.connect(this.ctx.destination);o.start(t);o.stop(t+dur);
    }catch(e){}
  },
  hit(d){this.play(d==='0'?520:660)},
  miss(){this.play(145,'sawtooth',.09)},
  notice(){this.play(740,'sine');setTimeout(()=>this.play(980,'sine',.11),70)},
  buy(){this.play(440,'triangle');setTimeout(()=>this.play(660,'triangle',.11),55)},
  clear(){this.play(587);setTimeout(()=>this.play(880,'square',.12),70)},
  milestone(){this.play(392,'sine',.16);setTimeout(()=>this.play(523,'sine',.18),140);setTimeout(()=>this.play(659,'sine',.25),280)}
};

const UPGRADES=[
  {id:'finger',name:'指先プロトコル強化',cost:15,scale:1.55,max:50,desc:'1正解ごとの獲得ポイント +1 PT'},
  {id:'clock',name:'クロック周波数オーバーライド',cost:60,scale:1.7,max:40,desc:'1正解ごとの獲得ポイント +3 PT'},
  {id:'compress',name:'ビット列圧縮アルゴリズム',cost:45,scale:1.65,max:10,desc:'数字列が少しずつ短くなり、完了ボーナス +5 PT'},
  {id:'cache',name:'夢見のキャッシュ拡張',cost:80,scale:1.75,max:10,desc:'正解時にポイント2倍の確率 +10%'},
  {id:'crt',name:'CRT走査線安定化パッチ',cost:120,scale:1.85,max:10,desc:'夢見グリッド演出と獲得ポイント +5 PT'}
];

const notices=[
  ['脊髄さんがあなたをフォローしました',4],
  ['【重要】職員室における山羊の飼育について',5],
  ['山県E̷R̸R̴O̵R̷ 4̸0̴4̵推進課がスタンプを送信しました',6],
  ['{fuehsjdkif}があなたを待ってるよ！',3],
  ['脳髄が接触しようとしています…',5],
  ['牛乳が退職しました',3],
  ['バナナが管理者権限を取得しました',5],
  ['昨日をアンインストールしますか？',2],
  ['あなたの脳は現在メンテナンス中です',4],
  ['知らないフォルダがあなたを見ています',3],
  ['時刻があなたを拒否しました',4],
  ['エラー：存在しない曜日が検出されました',6],
  ['プリン、揺れる',3],
  ['本日の空気は通常です',2],
  ['靴下の片方が発見されました',4],
  ['何も起きていません',3],
  ['目玉焼きさんが太陽さんにフレンド申請しました',5],
  ['月曜日さんが火曜日さんを削除しました',4]
];
const wrongNotices=[
  ['ラグが発生しています',1],
  ['エラー：指が0と1の区別を放棄しました',1],
  ['入力信号が夢の隙間に落ちました',2],
  ['警告：その数字は現在使用されていません',1],
  ['キーボードがあなたの意図を誤解しました',2]
];

const events=[
  {title:'夢見の通知',symbol:'?',question:'羊柄の羽毛で寝ましたか',choices:[
    ['許諾する',s=>{let n=Math.min(5,s.points);s.points-=n;return '角を失ったと言われた（-'+n+' PT）'}],
    ['享受しない',s=>{s.points+=12;return '贄の効果が切れました（+12 PT）'}]
  ]},
  {title:'時間軸訴訟ウィンドウ',symbol:'!',question:'今日が昨日を訴えています。',choices:[
    ['今日を支持する',s=>{s.points+=15;return 'あなたは勝利した（+15 PT）'}],
    ['昨日を支持する',s=>{s.points+=15;return 'あなたは勝利した（+15 PT）'}]
  ]},
  {title:'変身申請ダイアログ',symbol:'?',question:'プリンがウニに変身したいと言っています。',choices:[
    ['許可する',s=>{s.points+=5;return '足で潰す必要はあっただろうか（+5 PT）'}],
    ['許可しない',s=>{s.points+=10;return 'むくみがとれた（+10 PT）'}],
    ['醤油をかける',s=>{let n=Math.min(3,s.points);s.points-=n;return 'あなたはわかってない（-'+n+' PT）'}]
  ]},
  {title:'ファイアウォール警告',symbol:'!',question:'黒歴史からのアクセスを制限しますか',choices:[
    ['はい',s=>{s.points+=8;return '疎外感の味（+8 PT）'}],
    ['いいえ',s=>{let n=Math.min(5,s.points);s.points-=n;return '一年間のアクセス数が上限に達しました（-'+n+' PT）'}]
  ]},
  {title:'不明なプロセス',symbol:'?',question:'謎のファイルが開こうとしています',choices:[
    ['開く',s=>{s.points+=10;return 'ファイルの中身は昨日のあなたの瞬きでした。（+10 PT）'}],
    ['無視する',s=>{s.points+=3;return 'ファイルは静かに窓の外へ歩いていきました。（+3 PT）'}]
  ]},
  {title:'友達申請',symbol:'☻',question:'「もうひとりのあなた」が友達になりたがっています。',choices:[
    ['承認する',s=>{s.points+=12;return 'あなたが二人になりました。（+12 PT）'}],
    ['保留する',s=>{s.points+=5;return '申請は昨日まで保留されました。（+5 PT）'}]
  ]},
  {title:'曜日管理局',symbol:'!',question:'火曜日が水曜日に訴訟を起こしました。',choices:[
    ['火曜日側につく',s=>{s.points+=9;return '曜日の並びが少しだけ納得しました。（+9 PT）'}],
    ['水曜日側につく',s=>{s.points+=9;return '水曜日は無言でうなずきました。（+9 PT）'}]
  ]}
];

const fakePaths=[
 'C:\\SYSTEM\\ERROR_404_BRAIN.EXE',
 'C:\\VIRUS\\VIRUS.EYE - INFECTED',
 'D:\\DREAM\\LOST_YESTERDAY.dll',
 'Z:\\NULL\\0101_MEMORY_LEAK.sys',
 'A:\\VOID\\WEDNESDAY_25_61.dat'
];

function randomSeq(len){return Array.from({length:len},()=>Math.random()<.5?'0':'1').join('')}
function seqLength(){return Math.max(8,15-Math.floor(state.upgrades.compress*.6))+Math.floor(Math.random()*4)}
function weirdTime(){return String(Math.floor(Math.random()*29)).padStart(2,'0')+':'+String(Math.floor(Math.random()*79)).padStart(2,'0')}

const fresh=()=>({
  points:0,totalDigits:0,completed:0,sequence:randomSeq(15),cursor:0,
  elapsed:0,milestone:false,
  upgrades:{finger:0,clock:0,compress:0,cache:0,crt:0},
  logs:[]
});
let state=fresh(),lastDialog=0;

function load(){
  try{
    const d=JSON.parse(localStorage.getItem(SAVE_KEY)||'null');
    if(!d)return;
    if(Number.isFinite(d.points))state.points=Math.max(0,Math.floor(d.points));
    if(Number.isFinite(d.totalDigits))state.totalDigits=Math.max(0,Math.floor(d.totalDigits));
    if(Number.isFinite(d.completed))state.completed=Math.max(0,Math.floor(d.completed));
    if(Number.isFinite(d.elapsed))state.elapsed=Math.max(0,Math.floor(d.elapsed));
    state.milestone=!!d.milestone||state.elapsed>=600;
    if(typeof d.sequence==='string'&&/^[01]{6,25}$/.test(d.sequence))state.sequence=d.sequence;
    if(Number.isInteger(d.cursor)&&d.cursor>=0&&d.cursor<state.sequence.length)state.cursor=d.cursor;
    UPGRADES.forEach(u=>{
      const v=d.upgrades?.[u.id];
      state.upgrades[u.id]=Number.isInteger(v)?Math.max(0,Math.min(v,u.max)):0;
    });
    if(Array.isArray(d.logs))state.logs=d.logs.slice(0,45);
  }catch(e){state=fresh()}
}
function save(){
  try{localStorage.setItem(SAVE_KEY,JSON.stringify(state));$('save').textContent='SAVE: OK'}
  catch(e){$('save').textContent='SAVE: ERR'}
}
function perDigit(){return 1+state.upgrades.finger+state.upgrades.clock*3+state.upgrades.crt*5}
function bonus(){return state.upgrades.compress*5}
function doubleChance(){return Math.min(1,state.upgrades.cache*.1)}
function price(u){return Math.floor(u.cost*Math.pow(u.scale,state.upgrades[u.id]))}

function log(msg,category='normal'){
  state.logs.unshift({time:weirdTime(),msg,category});
  state.logs=state.logs.slice(0,45);renderLogs();
}
function renderLogs(){
  const box=$('logs');box.innerHTML='';
  if(!state.logs.length){
    const p=document.createElement('div');p.textContent='[00:00] SYSTEM STATUS: INFECTED [VIRUS.EYE]';box.appendChild(p);return;
  }
  state.logs.forEach(item=>{
    const row=document.createElement('div');row.className='log-entry';
    const time=document.createElement('span');time.className='log-time';time.textContent='['+item.time+']';
    const msg=document.createElement('span');
    msg.className=item.category==='wrong'?'log-wrong':item.category==='choice'?'log-choice':item.category==='milestone'?'log-milestone':'';
    msg.textContent=item.msg;row.append(time,msg);box.appendChild(row);
  });
}
function toast(title,msg){
  const box=document.createElement('div');box.className='toast';
  const head=document.createElement('div');head.className='win-title sage-bar';head.textContent=title;
  const body=document.createElement('div');body.className='toast-body';
  const icon=document.createElement('span');icon.className='toast-icon';icon.textContent='404';
  const text=document.createElement('span');text.textContent=msg;
  body.append(icon,text);box.append(head,body);$('toasts').appendChild(box);
  while($('toasts').children.length>3)$('toasts').firstChild.remove();
  setTimeout(()=>box.remove(),4400);
}
function glitch(milestone=false){
  $('screenNoise').classList.add('active');
  document.body.style.filter=milestone?'invert(.92) hue-rotate(180deg)':'hue-rotate(75deg) contrast(1.2)';
  $('mainTitle').textContent='EЯR0R 4Ø4: BR@IN N0T FØUND▓▒░';
  setTimeout(()=>{
    $('screenNoise').classList.remove('active');
    document.body.style.filter='';
    $('mainTitle').textContent='ERROR 404: BRAIN NOT FOUND';
  },milestone?340:160);
}
function renderMetrics(){
  $('points').textContent=state.points.toLocaleString();
  $('perDigit').textContent=perDigit();
  $('completed').textContent=state.completed.toLocaleString();
  $('progress').textContent=state.cursor+'/'+state.sequence.length;
  $('totalDigits').textContent=state.totalDigits.toLocaleString();
  $('elapsed').textContent='PLAYTIME: '+String(Math.floor(state.elapsed/60)).padStart(2,'0')+':'+String(state.elapsed%60).padStart(2,'0');
}
function renderSequence(){
  const box=$('sequence');box.innerHTML='';
  [...state.sequence].forEach((digit,i)=>{
    const span=document.createElement('span');span.className='digit';
    span.textContent=digit;
    span.classList.add(i<state.cursor?'entered':i===state.cursor?'current':'unentered');
    box.appendChild(span);
  });
}
function renderUpgrades(){
  const box=$('upgrades');box.innerHTML='';
  UPGRADES.forEach(u=>{
    const lv=state.upgrades[u.id],cost=price(u),max=lv>=u.max;
    const row=document.createElement('div');row.className='upgrade';
    const info=document.createElement('div');info.className='up-info';
    const name=document.createElement('div');name.className='up-name';
    name.textContent=u.name+' ';
    const badge=document.createElement('span');badge.className='lv';badge.textContent='Lv.'+lv+'/'+u.max;name.appendChild(badge);
    const desc=document.createElement('div');desc.className='up-desc';desc.textContent=u.desc;
    info.append(name,desc);
    const btn=document.createElement('button');btn.className='retro-btn buy';
    btn.disabled=max||state.points<cost;btn.textContent=max?'MAX':cost+' PT';
    btn.addEventListener('click',()=>purchase(u.id));
    row.append(info,btn);box.appendChild(row);
  });
  document.body.classList.toggle('phosphor',state.upgrades.crt>0);
}
function notice(isWrong=false){
  const pool=isWrong?wrongNotices:notices;
  const item=pool[Math.floor(Math.random()*pool.length)];
  state.points+=item[1];
  const msg=item[0]+' (+'+item[1]+' PT)';
  AudioFX.notice();$('ticker').textContent=msg;log(msg,isWrong?'wrong':'normal');
  toast(isWrong?'誤入力通知':'システム通知',msg);glitch();
  renderMetrics();renderUpgrades();save();
}
function modalActive(){return $('choiceBackdrop').classList.contains('visible')||$('resetBackdrop').classList.contains('visible')}
function openEvent(ev,enforce=true){
  if(modalActive())return;
  if(enforce&&Date.now()-lastDialog<16000)return;
  lastDialog=Date.now();
  $('dialogTitle').textContent=ev.title;$('symbol').textContent=ev.symbol;
  $('question').textContent=ev.question;$('choices').innerHTML='';
  ev.choices.forEach(([label,apply])=>{
    const btn=document.createElement('button');btn.className='retro-btn choice-btn';btn.textContent=label;
    btn.addEventListener('click',()=>{
      const result=apply(state);$('choiceBackdrop').classList.remove('visible');
      AudioFX.notice();$('ticker').textContent=result;log('【選択結果】'+result,'choice');
      toast('選択結果',result);glitch();renderMetrics();renderUpgrades();save();
    });
    $('choices').appendChild(btn);
  });
  AudioFX.notice();glitch();$('choiceBackdrop').classList.add('visible');
}
function randomEvent(){
  if(modalActive()||Date.now()-lastDialog<16000)return;
  openEvent(events[Math.floor(Math.random()*events.length)]);
}
function tenMinuteEvent(){
  if(state.milestone)return;
  state.milestone=true;state.points+=100;
  const text='夜が昼寝した。王の幕は落ち、朝餉の時間だ。';
  AudioFX.milestone();glitch(true);
  $('ticker').textContent=text;
  log(text+'（10分到達ボーナス +100 PT）','milestone');
  toast('10分経過観測',text+' (+100 PT)');
  if(!modalActive()){
    openEvent({
      title:'10分経過の観測記録',symbol:'★',question:text+'\n\n（10分到達ボーナス +100 PT）',
      choices:[['朝餉を受け取る',()=>text+' — 記録を保存しました。']]
    },false);
  }
  renderMetrics();renderUpgrades();save();
}
function input(digit){
  if(modalActive())return;
  const target=state.sequence[state.cursor];
  if(digit!==target){
    AudioFX.miss();
    $('sequence').classList.remove('shake');void $('sequence').offsetWidth;$('sequence').classList.add('shake');
    $('status').textContent='不一致: 「'+target+'」を待機中（ペナルティなし）';
    $('status').style.color='#ff9c9c';
    const r=Math.random();
    if(r<.055)randomEvent();else if(r<.315)notice(true);
    return;
  }
  let earned=perDigit(),critical=false;
  if(Math.random()<doubleChance()){earned*=2;critical=true}
  state.points+=earned;state.totalDigits++;state.cursor++;
  AudioFX.hit(digit);
  $('status').textContent=critical?'一致 → 夢見キャッシュ発動！ +'+earned+' PT':'一致 ['+digit+'] → +'+earned+' PT 獲得';
  $('status').style.color='#39ff14';
  if(state.cursor>=state.sequence.length){
    state.completed++;const b=bonus();state.points+=b;
    state.sequence=randomSeq(seqLength());state.cursor=0;
    $('mem').textContent='MEM: 0x'+Math.floor(Math.random()*0xfffff).toString(16).toUpperCase().padStart(5,'0');
    $('crt').classList.remove('clear-flash');void $('crt').offsetWidth;$('crt').classList.add('clear-flash');
    AudioFX.clear();
    $('status').textContent='列完了！'+(b?'完了ボーナス +'+b+' PT！':'')+' 新しい数字列を生成しました。';
  }
  const r=Math.random();
  if(r<.025)randomEvent();else if(r<.125)notice(false);
  renderSequence();renderMetrics();renderUpgrades();save();
}
function purchase(id){
  const u=UPGRADES.find(x=>x.id===id);if(!u)return;
  const lv=state.upgrades[id],cost=price(u);
  if(lv>=u.max||state.points<cost)return;
  state.points-=cost;state.upgrades[id]++;
  AudioFX.buy();log('パッチ適用: 「'+u.name+'」Lv.'+state.upgrades[id]);
  renderMetrics();renderUpgrades();save();
}

$('key0').addEventListener('click',()=>input('0'));
$('key1').addEventListener('click',()=>input('1'));
document.addEventListener('keydown',e=>{
  if(e.repeat)return;
  if(e.key==='0')input('0');
  if(e.key==='1')input('1');
});
$('sound').addEventListener('click',()=>{
  AudioFX.enabled=!AudioFX.enabled;$('sound').textContent=AudioFX.enabled?'音: ON':'音: OFF';
  if(AudioFX.enabled)AudioFX.notice();
});
$('start').addEventListener('click',()=>{
  const lines=[
    'このパソコンはコンピュータウイルスに感染したまま稼働しています。',
    '脊髄さんがスタートメニューを見守っています。',
    '目玉ウイルスが画面の端をぷにっと跳ね返りました。',
    '本日の空気は通常です。',
    '管理者さんがあなたの脳にログインしました。'
  ];
  const msg=lines[Math.floor(Math.random()*lines.length)];
  AudioFX.notice();$('ticker').textContent=msg;log(msg);toast('スタート',msg);
});
$('reset').addEventListener('click',()=>{
  if(!modalActive())$('resetBackdrop').classList.add('visible');
});
$('resetNo').addEventListener('click',()=>$('resetBackdrop').classList.remove('visible'));
$('resetYes').addEventListener('click',()=>{
  state=fresh();lastDialog=0;save();
  $('resetBackdrop').classList.remove('visible');
  renderSequence();renderMetrics();renderUpgrades();renderLogs();
  log('システムデータを初期化しました。ウイルス感染状態は継続しています。','choice');
  toast('初期化完了','セーブデータをリセットしました。');
});

/* 目玉ウイルス：ゆっくり移動・反射・瞬き */
const eye={x:60,y:60,vx:.012,vy:.009,angle:0,spin:0,spinTime:0,nextSpin:5000,
  blink:0,nextBlink:2800,bobbing:0,last:null};
function initEye(){
  eye.x=Math.random()*Math.max(20,innerWidth-38);
  eye.y=Math.random()*Math.max(20,innerHeight-80);
  const a=Math.random()*Math.PI*2,s=.012;
  eye.vx=Math.cos(a)*s;eye.vy=Math.sin(a)*s;
}
function bounce(){
  $('eyeInner').classList.remove('squish');void $('eyeInner').offsetWidth;
  $('eyeInner').classList.add('squish');
  setTimeout(()=>$('eyeInner').classList.remove('squish'),180);
}
function animateEye(now){
  if(eye.last===null)eye.last=now;
  const dt=Math.min(50,now-eye.last);eye.last=now;
  const maxX=Math.max(0,innerWidth-38),maxY=Math.max(0,innerHeight-78);
  eye.x+=eye.vx*dt;eye.y+=eye.vy*dt;
  let hit=false;
  if(eye.x<=0||eye.x>=maxX){
    eye.x=Math.max(0,Math.min(maxX,eye.x));eye.vx=-eye.vx;
    eye.vy+=((Math.random()-.5)*.004);hit=true;
  }
  if(eye.y<=0||eye.y>=maxY){
    eye.y=Math.max(0,Math.min(maxY,eye.y));eye.vy=-eye.vy;
    eye.vx+=((Math.random()-.5)*.004);hit=true;
  }
  if(hit)bounce();
  if(eye.spinTime>0){eye.angle+=eye.spin*dt;eye.spinTime-=dt}
  else if((eye.nextSpin-=dt)<=0){
    eye.nextSpin=5000+Math.random()*6000;
    if(Math.random()<.5){eye.spin=(Math.random()<.5?-1:1)*.00008;eye.spinTime=1800}
  }
  if(eye.blink>0){
    eye.blink-=dt;
    if(eye.blink<=0){$('eyelid').style.display='none';$('pupil').style.display='inline'}
  }else if((eye.nextBlink-=dt)<=0){
    eye.blink=135;$('eyelid').style.display='inline';$('pupil').style.display='none';
    eye.nextBlink=2500+Math.random()*3000;
  }
  eye.bobbing+=dt*.003;
  const bob=Math.sin(eye.bobbing)*2.5;
  $('eyeWrap').style.transform=`translate3d(${eye.x}px,${eye.y+bob}px,0) rotate(${eye.angle}deg)`;
  requestAnimationFrame(animateEye);
}
window.addEventListener('resize',()=>{
  eye.x=Math.min(eye.x,innerWidth-38);eye.y=Math.min(eye.y,innerHeight-78);
});

setInterval(()=>{
  state.elapsed++;renderMetrics();
  if(!state.milestone&&state.elapsed>=600)tenMinuteEvent();
  if(state.elapsed%5===0)save();
},1000);
setInterval(()=>{
  $('clock').textContent=weirdTime();
  if(Math.random()<.35)$('windowPath').textContent=fakePaths[Math.floor(Math.random()*fakePaths.length)];
},7000);
setInterval(()=>{
  if(modalActive())return;
  const r=Math.random();
  if(r<.25)randomEvent();else if(r<.55)notice(false);
},40000);

load();
renderSequence();renderMetrics();renderUpgrades();renderLogs();initEye();
requestAnimationFrame(animateEye);
});
</script>
</body>
</html>
