# chat-room
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>경또서또현또로또의 즐거운 채팅</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#090910;color:white;font-family:Arial,sans-serif;padding:20px}
.container{max-width:500px;margin:25px auto;background:#171522;border:1px solid #503477;border-radius:20px;padding:22px}
h1{text-align:center;color:#d5b8ff;font-size:24px}
h2{color:#d5b8ff}
p{color:#aaa}
input,button{width:100%;padding:13px;margin:7px 0;border-radius:9px;border:1px solid #49365f;background:#0d0d16;color:white}
button{background:#7542b5;border:0;font-weight:bold}
button:disabled{opacity:.5}
.panel{background:#211b2c;padding:14px;border-radius:12px;margin-top:15px}
#chat,#admin{display:none}
#messages{height:280px;overflow:auto;background:#0d0d16;padding:10px;border-radius:10px}
.msg{padding:8px;border-bottom:1px solid #292334;overflow-wrap:anywhere}
.small{font-size:12px;color:#aaa}
</style>
</head>
<body>
<div class="container">
<h1>경또서또현또로또의<br>즐거운 채팅</h1>
<p style="text-align:center">PRIVATE COMMUNITY</p>

<section id="auth">
<h2>로그인</h2>
<input id="username" placeholder="아이디 또는 이메일">
<input id="password" type="password" placeholder="비밀번호">
<button id="loginBtn">로그인</button>
<div class="panel">
<h2>가입 신청</h2>
<input id="newId" placeholder="원하는 아이디">
<input id="nickname" placeholder="채팅 닉네임">
<input id="newPassword" type="password" placeholder="비밀번호 (6자 이상)">
<button id="joinBtn">가입 신청하기</button>
</div>
</section>

<section id="admin">
<h2>관리자 페이지</h2>
<div id="requests"></div>
</section>

<section id="chat">
<h2 id="welcome"></h2>
<div id="messages"></div>
<input id="messageInput" placeholder="메시지를 입력해">
<button id="sendBtn">보내기</button>
<button id="logoutBtn">로그아웃</button>
</section>
<p id="status" class="small"></p>
</div>

<script src="https://www.gstatic.com/firebasejs/10.14.1/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.14.1/firebase-auth-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.14.1/firebase-database-compat.js"></script>

<script>
// Firebase 설정을 여기에 넣을 거야.
// Import the functions you need from the SDKs you need
import { initializeApp } from "firebase/app";
import { getAnalytics } from "firebase/analytics";
// TODO: Add SDKs for Firebase products that you want to use
// https://firebase.google.com/docs/web/setup#available-libraries

// Your web app's Firebase configuration
// For Firebase JS SDK v7.20.0 and later, measurementId is optional
const firebaseConfig = {
  apiKey: "AIzaSyAZ8YoCFNzSQCJnX0knTQnwn5RNCRz-rlI",
  authDomain: "chat-room-f775b.firebaseapp.com",
  databaseURL: "https://chat-room-f775b-default-rtdb.asia-southeast1.firebasedatabase.app",
  projectId: "chat-room-f775b",
  storageBucket: "chat-room-f775b.firebasestorage.app",
  messagingSenderId: "706637667736",
  appId: "1:706637667736:web:d7661f008c0d692a059fed",
  measurementId: "G-FSHRWGT3SR"
};

// Initialize Firebase
const app = initializeApp(firebaseConfig);
const analytics = getAnalytics(app);
firebase.initializeApp(firebaseConfig);
const auth = firebase.auth();
const db = firebase.database();

// 관리자 UID
const ADMIN_UID = "x2L2fw6R4hUhtFPacie6EKHomvD2";

const $ = id => document.getElementById(id);
let currentName = "";
let messageListener = null;

function say(text){ $("status").textContent = text; }

function emailFor(id){
  id = id.trim().toLowerCase();
  return id.includes("@") ? id : id + "@chat-room.local";
}

$("joinBtn").onclick = async () => {
  const id = $("newId").value.trim();
  const nick = $("nickname").value.trim();
  const pw = $("newPassword").value;

  if(!/^[a-zA-Z0-9_]{3,20}$/.test(id)){
    say("아이디는 영문, 숫자, 밑줄로 3~20자 입력해 줘.");
    return;
  }
  if(!nick || nick.length > 20 || pw.length < 6){
    say("닉네임을 입력하고 비밀번호는 6자 이상 설정해 줘.");
    return;
  }

  try{
    const result = await auth.createUserWithEmailAndPassword(emailFor(id),pw);
    await db.ref("requests/"+result.user.uid).set({
      username:id,nickname:nick,status:"pending"
    });
    await auth.signOut();
    say("가입 신청 완료! 관리자의 승인을 기다려 줘.");
  }catch(e){say("가입 실패: "+e.message);}
};

$("loginBtn").onclick = async () => {
  try{
    await auth.signInWithEmailAndPassword(
      emailFor($("username").value),
      $("password").value
    );
  }catch(e){say("로그인 실패: 아이디와 비밀번호를 확인해 줘.");}
};

auth.onAuthStateChanged(async user => {
  $("auth").style.display = "none";
  $("chat").style.display = "none";
  $("admin").style.display = "none";

  if(!user){
    $("auth").style.display = "block";
    if(messageListener) db.ref("messages/main").off("child_added",messageListener);
    return;
  }

  if(user.uid === ADMIN_UID){
    $("admin").style.display = "block";
    loadRequests();
    say("관리자로 로그인했어!");
    return;
  }

  try{
    const snap = await db.ref("members/"+user.uid).get();
    if(!snap.exists() || snap.val().approved !== true){
      say("아직 승인되지 않았어. 관리자 승인을 기다려 줘.");
      await auth.signOut();
      return;
    }
    currentName = snap.val().nickname;
    openChat();
  }catch(e){say("회원 정보를 불러오지 못했어.");}
});

async function loadRequests(){
  const snap = await db.ref("requests").get();
  $("requests").innerHTML = "";
  snap.forEach(child => {
    const r = child.val();
    if(r.status !== "pending") return;
    const div = document.createElement("div");
    div.className = "panel";
    const title = document.createElement("p");
    title.textContent = r.username+" / "+r.nickname;
    const btn = document.createElement("button");
    btn.textContent = "가입 승인";
    btn.onclick = () => approve(child.key,r.nickname);
    div.append(title,btn);
    $("requests").append(div);
  });
}

async function approve(uid,nickname){
  try{
    await db.ref("members/"+uid).set({
      nickname:nickname,approved:true
    });
    await db.ref("requests/"+uid+"/status").set("approved");
    say("가입을 승인했어!");
    loadRequests();
  }catch(e){say("승인 실패: "+e.message);}
}

function openChat(){
  $("chat").style.display = "block";
  $("welcome").textContent = "환영해, "+currentName+"!";
  const ref = db.ref("messages/main");
  messageListener = snap => {
    const m = snap.val();
    const div = document.createElement("div");
    div.className = "msg";
    div.textContent = m.nickname+": "+m.text;
    $("messages").append(div);
    $("messages").scrollTop = $("messages").scrollHeight;
  };
  ref.limitToLast(100).on("child_added",messageListener);
}

$("sendBtn").onclick = async () => {
  const text = $("messageInput").value.trim();
  if(!text || text.length > 500) return;
  try{
    await db.ref("messages/main").push({
      uid:auth.currentUser.uid,
      nickname:currentName,
      text:text,
      time:Date.now()
    });
    $("messageInput").value = "";
  }catch(e){say("메시지 전송 실패. 데이터베이스 규칙을 확인해 줘.");}
};

$("messageInput").addEventListener("keydown",e=>{
  if(e.key==="Enter") $("sendBtn").click();
});

$("logoutBtn").onclick = () => auth.signOut();
</script>
</body>
</html>
