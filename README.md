<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>عدّاد الصوابع</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;800&display=swap" rel="stylesheet">
<style>
  :root{--bg:#f6eddc;--card:#fffaf0;--line:#e2cfae;--text:#3e2718;--muted:#7d6450;--a:#6f4528;--b:#b07a48;--ok:#6f4528;--soft:#efe1c6}
  *{box-sizing:border-box;margin:0;padding:0}
  body{font-family:Cairo,Tahoma,sans-serif;color:var(--text);min-height:100vh;padding:20px;
    background:radial-gradient(900px 500px at 90% -10%,#e3c9a0 0,transparent 60%),radial-gradient(700px 500px at 0 100%,#d9b98f 0,transparent 60%),var(--bg);background-size:140% 140%;animation:drift 14s ease-in-out infinite alternate}
  .wrap{max-width:1100px;margin:auto}
  header{text-align:center;margin-bottom:20px}
  h1{font-size:clamp(1.8rem,5vw,2.8rem);font-weight:800;background:linear-gradient(90deg,var(--a),var(--b));-webkit-background-clip:text;background-clip:text;color:transparent}
  header p{color:var(--muted)}
  .grid{display:grid;grid-template-columns:minmax(0,2fr) minmax(0,1fr);gap:18px}
  @media(max-width:820px){.grid{grid-template-columns:minmax(0,1fr)}}
  .card{background:var(--card);border:1px solid var(--line);border-radius:22px;padding:16px;box-shadow:0 18px 45px #6f452826;animation:rise .7s both}
  aside.card{animation-delay:.15s}
  .stage{position:relative;background:var(--soft);border-radius:16px;overflow:hidden;min-height:320px;display:grid;place-items:center;border:2px dashed transparent}
  .stage.drag{border-color:var(--b)}
  canvas{max-width:100%;max-height:68vh;display:block}
  video{position:absolute;width:1px;height:1px;opacity:0;pointer-events:none}
  .empty{position:absolute;text-align:center;color:var(--muted);padding:20px}
  .empty b{display:block;font-size:3.5rem;transform-origin:50% 90%;animation:wave 2.2s ease-in-out infinite}
  .stage.live{border:2px solid var(--b);animation:pulse 2s infinite}
  .meter{height:10px;background:var(--soft);border-radius:99px;overflow:hidden;margin:10px 0}
  .meter i{display:block;height:100%;width:0;background:linear-gradient(90deg,var(--a),var(--b));transition:width .4s}
  h1{animation:rise .6s both}
  @keyframes drift{to{background-position:100% 100%}}
  @keyframes rise{from{opacity:0;transform:translateY(24px)}}
  @keyframes shine{to{background-position:200%}}
  @keyframes wave{25%{transform:rotate(15deg)}75%{transform:rotate(-15deg)}}
  @keyframes pulse{50%{box-shadow:0 0 0 7px #b07a4840}}
  @media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
  .status{margin:12px 4px;color:var(--muted);min-height:1.6em}
  .status.err{color:#a8321f}
  .bar{display:flex;flex-wrap:wrap;gap:10px}
  button,.btn,select{font:600 .95rem Cairo,Tahoma,sans-serif;color:var(--text);background:var(--soft);border:1px solid var(--line);border-radius:12px;padding:10px 16px;cursor:pointer;transition:.2s}
  button:hover:not(:disabled),.btn:hover{transform:translateY(-2px);border-color:var(--a)}
  button:disabled,.btn.off{opacity:.4;cursor:not-allowed;pointer-events:none}
  .primary{background:linear-gradient(90deg,var(--a),var(--b),var(--a));background-size:200%;color:#fff8ea;border:0;animation:shine 4s linear infinite}
  button:active:not(:disabled),.btn:active{transform:scale(.95)}
  input[type=file]{display:none}
  .total{text-align:center;padding:10px 0 18px}
  .num{font-size:8rem;font-weight:800;line-height:1.15;background:linear-gradient(180deg,var(--b),var(--text));-webkit-background-clip:text;background-clip:text;color:transparent}
  .num.pop{animation:pop .3s}
  @keyframes pop{50%{transform:scale(1.15)}}
  .hand{border:1px solid var(--line);border-radius:14px;padding:12px;margin-top:10px}
  .hand h3{display:flex;justify-content:space-between;font-size:1rem;margin-bottom:8px}
  .chips{display:flex;flex-wrap:wrap;gap:6px}
  .chip{font-size:.8rem;padding:3px 10px;border-radius:99px;background:var(--soft);color:var(--muted);transition:.3s}
  .chip.on{background:var(--ok);color:#fff8ea;font-weight:800;transform:scale(1.06)}
  .tips{color:var(--muted);font-size:.85rem;margin-top:16px;padding-inline-start:18px}
  footer{text-align:center;color:var(--muted);font-size:.8rem;margin-top:18px}
</style>
</head>
<body>
<div class="wrap">
  <header>
    <h1>✋ عدّاد الصوابع</h1>
    <p>افتح الكاميرا أو ارفع صورة أو فيديو، وهيعدّ الصوابع المفرودة</p>
  </header>

  <div class="grid">
    <main class="card">
      <div class="stage" id="stage">
        <canvas id="canvas" width="0" height="0"></canvas>
        <div class="empty" id="empty"><b>🖐️</b>دوس «افتح الكاميرا» أو اسحب صورة / فيديو هنا</div>
        <video id="video" playsinline muted></video>
      </div>
      <div class="status" id="status" role="status">جاري تحميل نموذج التعرّف…</div>
      <div class="bar">
        <button class="primary" id="camBtn" disabled>📷 افتح الكاميرا</button>
        <button id="flipBtn" disabled>🔄 بدّل الكاميرا</button>
        <label class="btn off" id="fileLabel">📁 ارفع صورة أو فيديو<input type="file" id="file" accept="image/*,video/*" disabled></label>
        <button id="stopBtn" disabled>⏹️ إيقاف</button>
        <button id="shotBtn" disabled>💾 حفظ اللقطة</button>
        <select id="hands" disabled aria-label="أقصى عدد إيدين">
          <option value="2">لحد إيدين</option>
          <option value="4">لحد 4 إيدين</option>
        </select>
      </div>
    </main>

    <aside class="card">
      <div class="total">
        <div>عدد الصوابع المفرودة</div>
        <div class="num" id="num">0</div>
        <div class="meter"><i id="meter"></i></div>
        <div id="handCount" style="color:var(--muted)">مفيش إيد ظاهرة</div>
      </div>
      <div id="details"></div>
      <ul class="tips">
        <li>خلّي الإضاءة كويسة</li>
        <li>ورّي كف إيدك للكاميرا</li>
        <li>خلّي الإيد كلها جوه الصورة</li>
      </ul>
    </aside>
  </div>
  <footer>🔒 الصور والفيديو بيتحللوا على جهازك ومش بيترفعوا على أي سيرفر</footer>
  <footer>انشاء/ المهندس عبد الله عمر الشايب </footer>
</div>

<script>
/* ===== منطق العدّ ===== */
const FingerLogic = (() => {
  const sub = (a,b) => [a.x-b.x, a.y-b.y, (a.z||0)-(b.z||0)];
  const len = v => Math.hypot(...v);
  const dist = (a,b) => len(sub(a,b));
  // زاوية الانحناء بين عظمتين ورا بعض (0 = مفرودة)
  const bend = (a,b,c) => {
    const u = sub(b,a), v = sub(c,b);
    const cos = (u[0]*v[0]+u[1]*v[1]+u[2]*v[2]) / (len(u)*len(v) || 1);
    return Math.acos(Math.max(-1, Math.min(1, cos))) * 180 / Math.PI;
  };
  // يرجّع [إبهام, سبابة, وسطى, بنصر, خنصر]
  function fingers(p) {
    const thumb = bend(p[1],p[2],p[3]) + bend(p[2],p[3],p[4]) < 65 &&
                  dist(p[4],p[17]) > dist(p[2],p[17]) * 1.1;
    const others = [5,9,13,17].map(m =>
      bend(p[m],p[m+1],p[m+2]) + bend(p[m+1],p[m+2],p[m+3]) < 80 &&
      dist(p[0],p[m+3]) > dist(p[0],p[m+1]));
    return [thumb, ...others];
  }
  return { fingers };
})();
</script>

<script type="module">
const CDN = 'https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.14';
const MODEL = 'https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task';
const NAMES = ['الإبهام','السبابة','الوسطى','البنصر','الخنصر'];
const BONES = [[0,1],[1,2],[2,3],[3,4],[0,5],[5,6],[6,7],[7,8],[5,9],[9,10],[10,11],[11,12],[9,13],[13,14],[14,15],[15,16],[13,17],[0,17],[17,18],[18,19],[19,20]];
const $ = id => document.getElementById(id);
const canvas = $('canvas'), ctx = canvas.getContext('2d'), video = $('video');

let landmarker, mode = 'IMAGE', raf = 0, session = 0, stream = null;
let facing = 'user', source = null, history = [], fileURL = null;

const say = (text, err=false) => { $('status').textContent = text; $('status').classList.toggle('err', err); };

async function init() {
  try {
    const { HandLandmarker, FilesetResolver } = await import(CDN + '/vision_bundle.mjs');
    const files = await FilesetResolver.forVisionTasks(CDN + '/wasm');
    const options = delegate => ({ baseOptions:{ modelAssetPath: MODEL, delegate }, numHands: 2, runningMode: 'IMAGE' });
    try { landmarker = await HandLandmarker.createFromOptions(files, options('GPU')); }
    catch { landmarker = await HandLandmarker.createFromOptions(files, options('CPU')); }
    for (const id of ['camBtn','file','hands']) $(id).disabled = false;
    $('fileLabel').classList.remove('off');
    say('جاهز ✅');
  } catch (e) {
    console.error(e);
    say('تعذّر تحميل نموذج التعرّف. اتأكد من الإنترنت وأعد تحميل الصفحة.', true);
  }
}

async function setMode(m) {
  if (m !== mode) { await landmarker.setOptions({ runningMode: m }); mode = m; }
}

function stop() {
  session++;
  cancelAnimationFrame(raf);
  stream?.getTracks().forEach(t => t.stop());
  stream = null;
  video.pause(); video.removeAttribute('src'); video.srcObject = null; video.load();
  if (fileURL) { URL.revokeObjectURL(fileURL); fileURL = null; }
  source = null; history = [];
  $('stage').classList.remove('live');
  $('stopBtn').disabled = $('flipBtn').disabled = true;
}

function reset() {
  stop();
  canvas.width = canvas.height = 0;
  $('empty').hidden = false;
  $('shotBtn').disabled = true;
  showResult([]);
}

/* ===== الرسم والنتيجة ===== */
function draw(img, w, h, result, mirror) {
  if (canvas.width !== w || canvas.height !== h) { canvas.width = w; canvas.height = h; }
  ctx.save();
  if (mirror) { ctx.translate(w,0); ctx.scale(-1,1); }
  ctx.drawImage(img, 0, 0, w, h);
  ctx.restore();

  const unit = Math.max(w,h) / 300;
  return result.landmarks.map((lm, i) => {
    const up = FingerLogic.fingers(result.worldLandmarks[i]);
    const pts = lm.map(p => [(mirror ? 1-p.x : p.x) * w, p.y * h]);
    ctx.strokeStyle = '#8b5a34'; ctx.lineWidth = unit;
    for (const [a,b] of BONES) { ctx.beginPath(); ctx.moveTo(...pts[a]); ctx.lineTo(...pts[b]); ctx.stroke(); }
    ctx.fillStyle = '#f6e7c8';
    for (const [x,y] of pts) { ctx.beginPath(); ctx.arc(x,y,unit,0,7); ctx.fill(); }
    // رقم فوق كل صباع مفرود
    let n = 0;
    ctx.font = `800 ${unit*6}px Cairo, sans-serif`;
    ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
    up.forEach((isUp, f) => {
      if (!isUp) return;
      const [x,y] = pts[4 + f*4];
      ctx.fillStyle = '#6f4528'; ctx.beginPath(); ctx.arc(x,y,unit*4.5,0,7); ctx.fill();
      ctx.fillStyle = '#fff8ea'; ctx.fillText(++n, x, y);
    });
    return up;
  });
}

function showResult(hands) {
  const total = hands.flat().filter(Boolean).length;
  const num = $('num');
  if (num.textContent !== String(total)) {
    num.textContent = total;
    num.classList.remove('pop'); void num.offsetWidth; num.classList.add('pop');
  }
  $('meter').style.width = (hands.length ? total / (hands.length * 5) * 100 : 0) + '%';
  $('handCount').textContent = hands.length ? `عدد الإيدين: ${hands.length}` : 'مفيش إيد ظاهرة';
  const html = hands.map((up,i) => `<div class="hand"><h3><span>اليد ${i+1}</span><span>${up.filter(Boolean).length}</span></h3>
    <div class="chips">${up.map((u,f) => `<span class="chip ${u?'on':''}">${NAMES[f]}</span>`).join('')}</div></div>`).join('');
  if ($('details').innerHTML !== html) $('details').innerHTML = html;
}

// تثبيت الرقم: ناخد أكتر قراءة اتكررت في آخر 7 فريمات
function smooth(hands) {
  history.push({ key: JSON.stringify(hands), hands });
  if (history.length > 7) history.shift();
  const count = k => history.filter(x => x.key === k).length;
  return history.reduce((best,x) => count(x.key) >= count(best.key) ? x : best).hands;
}

function loop(id, mirror) {
  if (id !== session) return;
  let last = -1;
  const tick = () => {
    if (id !== session) return;
    if (video.readyState >= 2 && video.currentTime !== last) {
      last = video.currentTime;
      const result = landmarker.detectForVideo(video, performance.now());
      const hands = draw(video, video.videoWidth, video.videoHeight, result, mirror);
      showResult(smooth(hands));
      $('empty').hidden = true;
      $('shotBtn').disabled = false;
    }
    raf = requestAnimationFrame(tick);
  };
  tick();
}

/* ===== الكاميرا ===== */
async function openCamera() {
  reset();
  const id = session;
  if (!navigator.mediaDevices?.getUserMedia) return say('المتصفح مانع الكاميرا هنا. افتح الموقع من رابط https أو localhost.', true);
  say('جاري فتح الكاميرا… وافق على الإذن');
  try {
    const s = await navigator.mediaDevices.getUserMedia({ video:{ facingMode: facing, width:{ideal:1280}, height:{ideal:720} }, audio:false });
    if (id !== session) return s.getTracks().forEach(t => t.stop());
    stream = s; source = 'camera';
    video.srcObject = s; video.loop = false;
    $('stopBtn').disabled = $('flipBtn').disabled = false;
    await setMode('VIDEO');
    await video.play();
    say('الكاميرا شغالة 🎥');
    $('stage').classList.add('live');
    loop(id, facing === 'user');
  } catch (e) {
    if (id !== session) return;
    reset();
    const msg = { NotAllowedError:'إذن الكاميرا مرفوض. اسمح بيه من إعدادات المتصفح وجرّب تاني.',
                  NotFoundError:'مفيش كاميرا على الجهاز.',
                  NotReadableError:'الكاميرا مستخدمة في برنامج تاني.' };
    say(msg[e.name] || 'تعذّر فتح الكاميرا.', true);
  }
}

/* ===== الملفات ===== */
async function openFile(file) {
  if (!file || !landmarker) return;
  reset();
  const id = session;
  try {
    if (file.type.startsWith('image/')) {
      const img = await createImageBitmap(file);
      await setMode('IMAGE');
      if (id !== session) return;
      const k = Math.min(1, 1600 / Math.max(img.width, img.height));
      const w = Math.round(img.width*k), h = Math.round(img.height*k);
      showResult(draw(img, w, h, landmarker.detect(img), false));
      source = 'image';
      $('empty').hidden = true; $('shotBtn').disabled = false; $('stopBtn').disabled = false;
      lastImage = file;
      say('تم تحليل الصورة ✅');
    } else if (file.type.startsWith('video/')) {
      fileURL = URL.createObjectURL(file);
      video.src = fileURL; video.loop = true; source = 'video';
      $('stopBtn').disabled = false;
      await setMode('VIDEO');
      await video.play();
      say('جاري تحليل الفيديو ▶️');
      loop(id, false);
    } else say('اختار ملف صورة أو فيديو.', true);
  } catch (e) {
    if (id !== session) return;
    console.error(e); reset();
    say('الملف ده مش قادر يتفتح. جرّب JPG أو PNG أو MP4.', true);
  }
}
let lastImage = null;

$('camBtn').onclick = openCamera;
$('flipBtn').onclick = () => { facing = facing === 'user' ? 'environment' : 'user'; openCamera(); };
$('stopBtn').onclick = () => { reset(); say('تم الإيقاف'); };
$('file').onchange = e => { openFile(e.target.files[0]); e.target.value = ''; };
$('hands').onchange = async e => {
  await landmarker.setOptions({ numHands: +e.target.value });
  history = [];
  if (source === 'image') openFile(lastImage);
};
$('shotBtn').onclick = () => {
  const a = document.createElement('a');
  a.download = `fingers-${$('num').textContent}.png`;
  a.href = canvas.toDataURL('image/png');
  a.click();
};
const stage = $('stage');
for (const ev of ['dragover','dragleave','drop']) stage.addEventListener(ev, e => {
  e.preventDefault();
  stage.classList.toggle('drag', ev === 'dragover');
  if (ev === 'drop') openFile(e.dataTransfer.files[0]);
});

init();
</script>
</body>
</html>
