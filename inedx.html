# metroall
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>우리 가족 지하철 완주</title>
<style>
body{font-family:Arial,sans-serif;background:#f3f6fb;margin:0;padding:18px;color:#222}
main{max-width:600px;margin:auto}
h1{text-align:center}
.card{background:white;padding:18px;border-radius:16px;margin:12px 0;box-shadow:0 2px 8px #ddd}
button,input,select{padding:12px;border-radius:9px;border:1px solid #ccc;font-size:16px}
button{background:#1769aa;color:white;border:0;margin:4px}
input{max-width:90%;margin:4px}
.item{padding:12px;border-bottom:1px solid #eee}
.item label{display:flex;gap:10px;align-items:center}
.item input{width:22px;height:22px}
.small{color:#777;font-size:13px}
</style>
</head>
<body>
<main>
<h1>🚇 우리 가족 지하철 완주!</h1>

<div class="card" id="login">
<h3>함께 도전하기</h3>
<input id="nickname" placeholder="아빠 또는 아들">
<input id="room" placeholder="초대 코드">
<button onclick="joinRoom()">입장하기</button>
<button onclick="createRoom()">새 방 만들기</button>
<p class="small">같은 초대 코드를 입력하면 함께 참여할 수 있어요.</p>
</div>

<div id="app" hidden>
<div class="card">
<h3 id="welcome"></h3>
<h2 id="progress">0 / 28</h2>
<div id="percent">0%</div>
<button onclick="leaveRoom()">나가기</button>
</div>
<div class="card">
<h3>완주 체크리스트</h3>
<div id="list"></div>
</div>
</div>
</main>

<script type="module">
import {initializeApp} from
"https://www.gstatic.com/firebasejs/13.5.1/firebase-app.js";
import {getAuth,signInAnonymously} from
"https://www.gstatic.com/firebasejs/13.5.1/firebase-auth.js";
import {getDatabase,ref,set,onValue,update} from
"https://www.gstatic.com/firebasejs/13.5.1/firebase-database.js";

const config={
apiKey:"AIzaSyDRb1MI91Dco-WLvTAtINg75QpEcLni3SQ",
authDomain:"metro-all.firebaseapp.com",
databaseURL:"https://metro-all-default-rtdb.asia-southeast1.firebasedatabase.app",
projectId:"metro-all",
storageBucket:"metro-all.firebasestorage.app",
messagingSenderId:"1069348149544",
appId:"1:1069348149544:web:acb8ff327170f621d2581d"
};

const appFirebase=initializeApp(config);
const auth=getAuth(appFirebase);
const db=getDatabase(appFirebase);

const routes=[
"인천1호선 · 아라 → 계양",
"공항철도 · 계양 → 디지털미디어시티",
"6호선 · 디지털미디어시티 → 보문",
"우이신설선 · 보문 → 성신여대입구",
"4호선 · 성신여대입구 → 동대문역사문화공원",
"5호선 · 동대문역사문화공원 → 천호",
"8호선 · 천호 → 가락시장",
"3호선 · 가락시장 → 양재",
"신분당선 · 양재 → 판교",
"경강선 · 판교 → 성남",
"GTX-A · 성남 → 수서",
"수인분당선 · 수서 → 왕십리",
"경의중앙선 · 왕십리 → 망우",
"경춘선 · 망우 → 상봉",
"7호선 · 상봉 → 노원",
"4호선 · 노원 → 창동",
"1호선 · 창동 → 회룡",
"의정부경전철 · 회룡 → 의정부 → 회룡",
"1호선 · 회룡 → 시청",
"2호선 · 시청 → 건대입구",
"7호선 · 건대입구 → 보라매",
"신림선 · 보라매 → 샛강",
"9호선 · 샛강 → 김포공항",
"김포골드라인 · 김포공항 → 고촌 → 김포공항",
"서해선 · 김포공항 → 부천종합운동장",
"7호선 · 부천종합운동장 → 석남",
"인천2호선 · 석남 → 인천시청",
"인천1호선 · 인천시청 → 아라"
];

let roomCode="",nickname="",uid="";

await signInAnonymously(auth);
uid=auth.currentUser.uid;

window.createRoom=async()=>{
 const code=Array.from(crypto.getRandomValues(new Uint8Array(8)))
 .map(x=>"ABCDEFGHJKLMNPQRSTUVWXYZ23456789"[x%32]).join("");
 document.getElementById("room").value=code;
 await enter(code);
};

window.joinRoom=async()=>{
 const code=document.getElementById("room").value.trim().toUpperCase();
 if(!code)return alert("초대 코드를 입력해 주세요.");
 await enter(code);
};

async function enter(code){
 nickname=document.getElementById("nickname").value.trim();
 if(!["아빠","아들"].includes(nickname))
 return alert("별명은 아빠 또는 아들로 입력해 주세요.");
 roomCode=code;
 const roomRef=ref(db,"rooms/"+roomCode);
 await set(ref(db,"rooms/"+roomCode+"/members/"+uid),nickname);
 document.getElementById("login").hidden=true;
 document.getElementById("app").hidden=false;
 document.getElementById("welcome").textContent=nickname+" 참여 중";
 onValue(roomRef,snap=>render(snap.val()||{}));
}

function render(data){
 const checks=data.checks||{};
 let count=0;
 document.getElementById("list").innerHTML="";
 routes.forEach((name,i)=>{
 const check=checks[i]||{};
 if(check.done)count++;
 const div=document.createElement("div");
 div.className="item";
 const label=document.createElement("label");
 const input=document.createElement("input");
 input.type="checkbox";
 input.checked=!!check.done;
 input.onchange=()=>update(ref(db,"rooms/"+roomCode+"/checks/"+i),
 {done:input.checked,by:nickname});
 const span=document.createElement("span");
 span.textContent=(i+1)+". "+name+
 (check.done?" ✓ "+(check.by||""):"");
 label.append(input,span);
 div.append(label);
 document.getElementById("list").append(div);
 });
 document.getElementById("progress").textContent=count+" / 28";
 document.getElementById("percent").textContent=
 Math.round(count/28*100)+"% 완료";
}

window.leaveRoom=()=>{
 location.reload();
};
</script>
</body>
</html>
