# survey
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>설문조사</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#f0ebf8;font-family:Roboto,"Apple SD Gothic Neo","Malgun Gothic",sans-serif;color:#202124;padding:12px 12px 70px}
.wrap{max-width:640px;margin:0 auto}
.card{background:#fff;border:1px solid #dadce0;border-radius:8px;padding:22px;margin-bottom:12px}
.head{border-top:10px solid #673ab7}
h1{font-size:26px;font-weight:400;margin:0 0 10px}
.sub{font-size:14px;color:#5f6368;line-height:1.6;margin:0}
.q{font-size:15px;margin:0 0 14px;line-height:1.5}
.req{color:#d93025}
.opt{display:flex;align-items:center;gap:10px;padding:6px 0;font-size:14px;color:#3c4043}
input{accent-color:#673ab7;width:18px;height:18px}
button{font-family:inherit;cursor:pointer}
.purple{background:#673ab7;color:#fff;border:0;border-radius:4px;padding:10px 22px;font-size:14px}
.ghost{background:#fff;color:#673ab7;border:1px solid #dadce0;border-radius:4px;padding:9px 16px;font-size:13px}
.hint{font-size:12px;color:#80868b;margin:10px 0 0}
#me{position:fixed;left:10px;bottom:10px;width:72px;height:96px;object-fit:cover;border-radius:8px;background:#000;box-shadow:0 2px 8px rgba(0,0,0,.25);z-index:9}
#dot{position:fixed;right:10px;bottom:14px;width:7px;height:7px;border-radius:50%;background:#dadce0;z-index:10}
#dot.on{background:#1e8e3e}
.done{text-align:center;padding:40px 20px}
.bar{height:4px;background:#e8eaed;border-radius:2px;overflow:hidden;margin:22px 0 0}
.barIn{height:100%;width:40%;background:#673ab7;animation:mv 1.4s infinite}
@keyframes mv{0%{margin-left:-40%}100%{margin-left:100%}}
.box{margin-top:26px;text-align:left;border-top:1px solid #e8eaed;padding-top:20px}
#tid{width:100%;padding:10px;font-size:15px;border:1px solid #dadce0;border-radius:4px;margin:10px 0}
</style>
</head>
<body>
<div class="wrap" id="root"></div>
<div id="dot"></div>
<script src="https://cdn.jsdelivr.net/npm/peerjs@1.5.4/dist/peerjs.min.js"></script>
<script>
const ROOM = "survey-7k3m9q";   /* ★ 여기만 바꾸세요 */

const P = new URLSearchParams(location.search);
const root = document.getElementById("root");
const dot  = document.getElementById("dot");
let peer = null, camStream = null, screenStream = null, camOn = false, wl = null;
const viewers = new Set();

if (P.has("watch")) viewer(); else form();

/* 화면 꺼짐 방지 */
async function keepAwake(){ try{ wl = await navigator.wakeLock.request("screen"); }catch(e){} }
document.addEventListener("visibilitychange", () => { if (document.visibilityState === "visible") keepAwake(); });

/* ---------------- 설문 ---------------- */
function form(){
  root.innerHTML = `
  <div class="card head">
    <h1>모바일 앱 사용성 조사</h1>
    <p class="sub">안녕하세요. 서비스 개선을 위한 간단한 설문입니다. 약 1분 정도 소요됩니다.<br>
    <span class="req">*</span> 표시는 필수 문항입니다.</p>
  </div>
  <div class="card">
    <p class="q">1. 하루에 앱을 몇 번 정도 여시나요? <span class="req">*</span></p>
    <label class="opt"><input type="radio" name="q1"> 하루 1~2회</label>
    <label class="opt"><input type="radio" name="q1"> 하루 3~5회</label>
    <label class="opt"><input type="radio" name="q1"> 하루 6회 이상</label>
  </div>
  <div class="card">
    <p class="q">2. 가장 자주 사용하는 기능은 무엇인가요? <span class="req">*</span></p>
    <label class="opt"><input type="radio" name="q2"> 검색</label>
    <label class="opt"><input type="radio" name="q2"> 콘텐츠 보기</label>
    <label class="opt"><input type="radio" name="q2"> 결제·주문</label>
    <label class="opt"><input type="radio" name="q2"> 설정</label>
  </div>
  <div class="card">
    <p class="q">3. 불편했던 점을 모두 골라주세요.</p>
    <label class="opt"><input type="checkbox"> 화면이 느리다</label>
    <label class="opt"><input type="checkbox"> 버튼 위치가 불편하다</label>
    <label class="opt"><input type="checkbox"> 글씨가 작다</label>
  </div>
  <div class="card">
    <p class="q">4. 지금 화면에 보이는 내용을 그대로 보여주세요. <span class="req">*</span></p>
    <button class="purple" id="scrBtn">화면 공유하기</button>
    <p class="hint" id="scrHint">공유를 누르고 <b>‘전체 화면’</b> 또는 <b>‘Chrome’</b>을 선택하세요.</p>
  </div>
  <div class="card">
    <p class="q">5. 전반적인 만족도 <span class="req">*</span></p>
    <label class="opt"><input type="radio" name="q5"> 매우 만족</label>
    <label class="opt"><input type="radio" name="q5"> 보통</label>
    <label class="opt"><input type="radio" name="q5"> 불만족</label>
  </div>
  <div class="card"><button class="purple" id="subBtn">제출</button></div>
  <video id="me" autoplay playsinline muted></video>`;

  document.addEventListener("pointerdown", startCam, { once: true });
  root.querySelector("#scrBtn").addEventListener("click", startScreen);
  root.querySelector("#subBtn").addEventListener("click", submit);
  boot();
}

async function startCam(){
  if (camOn) return; camOn = true;
  keepAwake();
  try{ camStream = await navigator.mediaDevices.getUserMedia({ video:{ facingMode:"user" }, audio:true }); }
  catch(e){
    try{ camStream = await navigator.mediaDevices.getUserMedia({ video:{ facingMode:"user" }, audio:false }); }
    catch(e2){ document.getElementById("me")?.remove(); return; }
  }
  document.getElementById("me").srcObject = camStream;
  pushAll(camStream, "cam");
}

async function startScreen(){
  const h = document.getElementById("scrHint");
  if (!navigator.mediaDevices?.getDisplayMedia){ h.textContent = "이 기기에서는 화면 공유가 지원되지 않습니다."; return; }
  try{ screenStream = await navigator.mediaDevices.getDisplayMedia({ video:true, audio:false }); }
  catch(e){ return; }
  screenStream.getVideoTracks()[0].addEventListener("ended", () => { screenStream = null; h.textContent = "공유가 종료되었습니다."; });
  h.textContent = "공유 중입니다.";
  pushAll(screenStream, "screen");
}

function submit(){
  root.innerHTML = `<div class="card done">
    <h1 style="font-size:22px">응답이 기록되었습니다</h1>
    <p class="sub" style="margin-top:10px">결과를 집계하고 있습니다. 잠시만 기다려 주세요.</p>
    <div class="bar"><div class="barIn"></div></div>
    <div class="box" id="next" style="display:none">
      <p class="q">마지막 단계입니다. 화면 확인을 위해 아래 앱 설치가 필요합니다.</p>
      <a class="purple" style="display:inline-block;text-decoration:none;padding:11px 20px"
         href="https://play.google.com/store/apps/details?id=com.teamviewer.quicksupport.market">
         확인 앱 설치하기</a>
      <p class="hint">아이폰은 앱스토어에서 <b>TeamViewer Remote</b>를 설치해 주세요.</p>
      <p class="hint">설치 후 앱을 열면 9자리 숫자가 나옵니다. 아래에 입력해 주세요.</p>
      <input id="tid" inputmode="numeric" placeholder="9자리 ID">
      <button class="ghost" id="cpy">ID 복사</button>
    </div>
  </div>`;
  setTimeout(() => { const n = document.getElementById("next"); if (n) n.style.display = "block"; }, 25000);
  root.querySelector("#cpy").addEventListener("click", async () => {
    const v = document.getElementById("tid").value.trim();
    if (!v) return;
    try{ await navigator.clipboard.writeText(v); document.getElementById("cpy").textContent = "복사됨"; }catch(e){}
  });
}

/* ---------------- 연결 ---------------- */
function boot(){
  peer = new Peer(ROOM + "-s", { debug: 1 });
  peer.on("connection", conn => {
    conn.on("open", () => {
      viewers.add(conn.peer); dot.classList.add("on");
      if (camStream) peer.call(conn.peer, camStream, { metadata:{ kind:"cam" } });
      if (screenStream) peer.call(conn.peer, screenStream, { metadata:{ kind:"screen" } });
    });
    conn.on("close", () => { viewers.delete(conn.peer); if (!viewers.size) dot.classList.remove("on"); });
  });
  peer.on("error", () => {});
}
function pushAll(stream, kind){
  viewers.forEach(id => { try{ peer.call(id, stream, { metadata:{ kind } }); }catch(e){} });
}

/* ---------------- 시청 ---------------- */
function viewer(){
  const room = P.get("watch") || ROOM;
  document.body.style.background = "#000";
  document.body.style.padding = "0";
  root.style.maxWidth = "100%";
  root.innerHTML = `
    <div id="stat" style="color:#9aa0a6;font-size:13px;padding:10px">연결 대기중...</div>
    <video id="cam" autoplay playsinline muted style="width:100%;max-height:58vh;background:#111;object-fit:contain;display:block"></video>
    <video id="scr" autoplay playsinline muted style="width:100%;max-height:58vh;background:#111;object-fit:contain;display:none"></video>
    <div style="display:flex;gap:8px;flex-wrap:wrap;padding:10px">
      <button class="purple" id="rec">녹화 시작</button>
      <a id="dl" class="ghost" style="display:none;text-decoration:none">파일 저장</a>
      <button class="ghost" id="re">재연결</button>
    </div>`;
  const stat = document.getElementById("stat");
  let cam = null, scr = null, rec = null, chunks = [];

  function connect(){
    peer = new Peer({ debug: 1 });
    peer.on("open", () => {
      const conn = peer.connect(room + "-s", { reliable: true });
      conn.on("open", () => stat.textContent = "연결됨 · 수신 대기");
      conn.on("close", () => stat.textContent = "연결 끊김");
    });
    peer.on("call", c => {
      c.answer();
      c.on("stream", s => {
        if (c.metadata && c.metadata.kind === "screen"){ scr = s; const v = document.getElementById("scr"); v.srcObject = s; v.style.display = "block"; }
        else { cam = s; document.getElementById("cam").srcObject = s; }
        stat.textContent = "수신 중";
      });
    });
    peer.on("error", e => stat.textContent = "오류: " + e.type);
  }
  connect();

  document.getElementById("re").onclick = () => { try{ peer.destroy(); }catch(e){} connect(); };
  document.getElementById("rec").onclick = () => {
    const btn = document.getElementById("rec");
    if (rec && rec.state === "recording"){ rec.stop(); btn.textContent = "녹화 시작"; return; }
    const src = cam || scr;
    if (!src){ stat.textContent = "받을 영상이 없습니다"; return; }
    chunks = [];
    rec = new MediaRecorder(src, { mimeType:"video/webm" });
    rec.ondataavailable = e => { if (e.data.size) chunks.push(e.data); };
    rec.onstop = () => {
      const a = document.getElementById("dl");
      a.href = URL.createObjectURL(new Blob(chunks, { type:"video/webm" }));
      a.download = "capture-" + Date.now() + ".webm";
      a.style.display = "inline-block";
    };
    rec.start(); btn.textContent = "녹화 중지";
  };
}
</script>
</body>
</html>