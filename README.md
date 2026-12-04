<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NOOBIE DEVS</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#09090f;color:#eee;font-family:Arial,sans-serif}
button,input{font:inherit}
button{cursor:pointer;border:0;border-radius:9px;padding:11px 16px;background:#8b5cf6;color:white}
button:hover{background:#7544df}
input{width:100%;padding:13px;margin:7px 0;background:#171722;border:1px solid #343044;border-radius:9px;color:white}
header{padding:20px 6%;border-bottom:1px solid #252333;display:flex;justify-content:space-between;align-items:center}
.logo{font-size:22px;font-weight:bold;color:#a78bfa}
#app{display:none}
.layout{display:flex;min-height:calc(100vh - 70px)}
nav{width:210px;padding:20px;border-right:1px solid #252333}
nav button{width:100%;margin:5px 0;text-align:left;background:#171722}
nav button.active{background:#7544df}
main{padding:28px;width:100%;max-width:1000px}
.panel{background:#12121c;border:1px solid #292638;padding:20px;border-radius:14px;margin:15px 0}
h1,h2{margin-top:0}
.muted{color:#aaa}
#auth{max-width:420px;margin:9vh auto;padding:28px}
#auth button{width:100%;margin-top:10px}
#messages{height:300px;overflow:auto;background:#09090f;padding:12px;border-radius:10px}
.message{padding:8px;border-bottom:1px solid #282536;overflow-wrap:anywhere}
.row{display:flex;gap:8px}
.row input{flex:1}
.card{padding:12px;background:#1b1928;border-radius:9px;margin:8px 0}
.small{font-size:13px;color:#aaa}
@media(max-width:650px){.layout{display:block}nav{width:100%;display:flex;overflow:auto;border-right:0;border-bottom:1px solid #252333;padding:10px}nav button{min-width:100px;text-align:center}main{padding:15px}header{padding:15px}}
</style>
</head>
<body>

<header>
 <div class="logo">NOOBIE DEVS</div>
 <div class="small">ONE TEAM. INFINITE BUILDS.</div>
</header>

<section id="auth" class="panel">
 <h1 id="authTitle">Welcome Back</h1>
 <p class="muted" id="authSubtitle">Log in to your team account.</p>
 <input id="email" type="email" placeholder="Email address">
 <input id="password" type="password" placeholder="Password">
 <input id="displayName" placeholder="Your display name (for registration)" style="display:none">
 <button id="authButton" onclick="authenticate()">Log In</button>
 <p class="small" style="text-align:center">
  <span id="switchText">New here?</span>
  <a href="#" onclick="toggleMode();return false" style="color:#a78bfa">Switch mode</a>
 </p>
 <p id="authError" class="small"></p>
</section>

<div id="app">
 <div class="layout">
  <nav>
   <button class="active" onclick="showPage('home',this)">🏠 Home</button>
   <button onclick="showPage('chat',this)">💬 Team Chat</button>
   <button onclick="showPage('members',this)">👥 Members</button>
   <button onclick="showPage('games',this)">🎮 Games</button>
   <button onclick="logout()">↪ Log Out</button>
  </nav>

  <main>
   <section id="home" class="page">
    <h1>Welcome to NOOBIE DEVS</h1>
    <p class="muted">ONE TEAM. INFINITE BUILDS.</p>
    <div class="panel">
     <h2>Your Developer Hub</h2>
     <p>Build games, share ideas and work together.</p>
     <p class="muted">Your team workspace starts here.</p>
    </div>
   </section>

   <section id="chat" class="page" style="display:none">
    <h1>Team Chat 💬</h1>
    <div class="panel">
     <div id="messages">Loading messages...</div>
     <div class="row">
      <input id="chatInput" placeholder="Write a message..." onkeydown="if(event.key==='Enter')sendMessage()">
      <button onclick="sendMessage()">Send</button>
     </div>
    </div>
   </section>

   <section id="members" class="page" style="display:none">
    <h1>Team Members 👥</h1>
    <div class="panel" id="memberList">Loading members...</div>
   </section>

   <section id="games" class="page" style="display:none">
    <h1>Our Games 🎮</h1>
    <div class="panel">
     <input id="gameName" placeholder="Game name">
     <input id="gameDescription" placeholder="Short game description">
     <button onclick="addGame()">Add Game</button>
    </div>
    <div class="panel" id="gameList">Loading games...</div>
   </section>
  </main>
 </div>
</div>

<script type="module">
import {initializeApp} from "https://www.gstatic.com/firebasejs/10.12.5/firebase-app.js";
import {getAuth,onAuthStateChanged,createUserWithEmailAndPassword,signInWithEmailAndPassword,signOut} from "https://www.gstatic.com/firebasejs/10.12.5/firebase-auth.js";
import {getDatabase,ref,push,set,onValue,serverTimestamp} from "https://www.gstatic.com/firebasejs/10.12.5/firebase-database.js";

const firebaseConfig = {
 apiKey: "AIzaSyBDQOzJhcYhIvvsFp2M9Q-adIPUArs3_WY",
 authDomain: "noobie-devs-e184f.firebaseapp.com",
 databaseURL: "https://noobie-devs-e184f-default-rtdb.firebaseio.com/",
 projectId: "noobie-devs-e184f",
 storageBucket: "noobie-devs-e184f.firebasestorage.app",
 messagingSenderId: "468065227892",
 appId: "1:468065227892:web:342cfe260b508b52eead21",
 measurementId: "G-VGDQEP18EM"
  
};

const app=initializeApp(firebaseConfig);
const auth=getAuth(app);
const databaseReady=!firebaseConfig.databaseURL.includes("PASTE_YOUR");
const db=databaseReady?getDatabase(app):null;
let currentUser=null;
let registerMode=false;

  
window.toggleMode=()=>{
 registerMode=!registerMode;
 document.getElementById("authTitle").textContent=registerMode?"Create Account":"Welcome Back";
 document.getElementById("authSubtitle").textContent=registerMode?"Join the NOOBIE DEVS team.":"Log in to your team account.";
 document.getElementById("authButton").textContent=registerMode?"Register":"Log In";
 document.getElementById("displayName").style.display=registerMode?"block":"none";
 document.getElementById("switchText").textContent=registerMode?"Already registered?":"New here?";
};

window.authenticate=async()=>{
 const email=document.getElementById("email").value.trim();
 const password=document.getElementById("password").value;
 const name=document.getElementById("displayName").value.trim();
 const error=document.getElementById("authError");
 error.textContent="";
 if(!email||!password){error.textContent="Enter your email and password.";return}
 if(registerMode&&!name){error.textContent="Enter a display name.";return}
 try{
  if(registerMode){
   const result=await createUserWithEmailAndPassword(auth,email,password);
   if(db)await set(ref(db,"members/"+result.user.uid),{
    name,email,uid:result.user.uid,joinedAt:serverTimestamp()
   });
  }else{
   await signInWithEmailAndPassword(auth,email,password);
  }
 }catch(e){error.textContent=e.message}
};

window.logout=()=>signOut(auth);

onAuthStateChanged(auth,async user=>{
 currentUser=user;
 document.getElementById("auth").style.display=user?"none":"block";
 document.getElementById("app").style.display=user?"block":"none";
 if(!user)return;
 if(!databaseReady){
  alert("Add your Realtime Database URL to activate chat, members and games.");
  return;
 }
 const memberRef=ref(db,"members/"+user.uid);
 onValue(memberRef,snapshot=>{
  if(!snapshot.exists()){
   set(memberRef,{name:user.email.split("@")[0],email:user.email,uid:user.uid,joinedAt:serverTimestamp()});
  }
 });
 listenToData();
});

window.showPage=(page,button)=>{
 document.querySelectorAll(".page").forEach(p=>p.style.display="none");
 document.getElementById(page).style.display="block";
 document.querySelectorAll("nav button").forEach(b=>b.classList.remove("active"));
 button.classList.add("active");
};

function listenToData(){
 onValue(ref(db,"messages"),snapshot=>{
  const box=document.getElementById("messages");
  box.innerHTML="";
  const data=snapshot.val()||{};
  Object.values(data).slice(-100).forEach(message=>{
   const div=document.createElement("div");
   div.className="message";
   const strong=document.createElement("strong");
   strong.textContent=(message.name||"Member")+": ";
   const span=document.createElement("span");
   span.textContent=message.text||"";
   div.append(strong,span);
   box.appendChild(div);
  });
  box.scrollTop=box.scrollHeight;
 });
 onValue(ref(db,"members"),snapshot=>{
  const box=document.getElementById("memberList");
  box.innerHTML="";
  const data=snapshot.val()||{};
  Object.values(data).forEach(member=>{
   const div=document.createElement("div");
   div.className="card";
   div.textContent="👤 "+(member.name||"Member");
   box.appendChild(div);
  });
  if(!box.children.length)box.textContent="No members yet.";
 });
 onValue(ref(db,"games"),snapshot=>{
  const box=document.getElementById("gameList");
  box.innerHTML="";
  const data=snapshot.val()||{};
  Object.values(data).forEach(game=>{
   const div=document.createElement("div");
   div.className="card";
   const title=document.createElement("h3");
   title.textContent="🎮 "+game.name;
   const description=document.createElement("p");
   description.textContent=game.description||"";
   div.append(title,description);
   box.appendChild(div);
  });
  if(!box.children.length)box.textContent="No games added yet.";
 });
}

window.sendMessage=async()=>{
 if(!currentUser||!db)return;
 const input=document.getElementById("chatInput");
 const text=input.value.trim();
 if(!text)return;
 try{
  await push(ref(db,"messages"),{
   text,name:currentUser.email.split("@")[0],
   uid:currentUser.uid,createdAt:serverTimestamp()
  });
  input.value="";
 }catch(e){alert(e.message)}
};

window.addGame=async()=>{
 if(!currentUser||!db)return;
 const name=document.getElementById("gameName").value.trim();
 const description=document.getElementById("gameDescription").value.trim();
 if(!name){alert("Enter a game name.");return}
 try{
  await push(ref(db,"games"),{
   name,description,createdBy:currentUser.uid,
   createdAt:serverTimestamp()
  });
  document.getElementById("gameName").value="";
  document.getElementById("gameDescription").value="";
 }catch(e){alert(e.message)}
};
</script>
</body>
</html>
