<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NOOBIE DEVS</title>

<style>
*{box-sizing:border-box}
body{
 margin:0;background:#09090f;color:#eee;
 font-family:Arial,sans-serif
}
button,input,textarea{font:inherit}
button{
 cursor:pointer;border:0;border-radius:9px;
 padding:11px 16px;background:#8b5cf6;color:white
}
button:hover{background:#7544df}
input,textarea{
 width:100%;padding:12px;margin:7px 0;
 background:#171722;border:1px solid #343044;
 border-radius:9px;color:white
}
header{
 padding:18px 5%;border-bottom:1px solid #252333;
 display:flex;justify-content:space-between;align-items:center
}
.logo{font-size:22px;font-weight:bold;color:#a78bfa}
#auth{max-width:420px;margin:9vh auto;padding:25px}
#auth button{width:100%;margin-top:10px}
#app{display:none}
.layout{display:flex;min-height:90vh}
nav{
 width:210px;padding:20px;
 border-right:1px solid #252333
}
nav button{
 width:100%;margin:5px 0;text-align:left;
 background:#171722
}
nav button.active{background:#7544df}
main{padding:28px;width:100%;max-width:1000px}
.panel{
 background:#12121c;border:1px solid #292638;
 padding:20px;border-radius:14px;margin:15px 0
}
.card{
 background:#1b1928;padding:15px;
 border-radius:12px;margin:10px 0;
 display:flex;align-items:center;gap:14px
}
.avatar{
 width:65px;height:65px;border-radius:50%;
 background:#30234b;display:flex;
 align-items:center;justify-content:center;
 font-size:35px;flex-shrink:0
}
.avatarChoice{
 font-size:28px;padding:12px;
 background:#211b32;border:2px solid transparent;
 margin:4px
}
.avatarChoice.selected{border-color:#a78bfa}
.status{color:#b9a7e9;font-size:13px}
.muted{color:#aaa}
.small{font-size:13px;color:#aaa}
#messages{
 height:300px;overflow:auto;background:#09090f;
 padding:12px;border-radius:10px
}
.message{
 padding:9px;border-bottom:1px solid #282536;
 overflow-wrap:anywhere
}
.row{display:flex;gap:8px}
.row input{flex:1}
.emojiChoice{font-size:24px;margin:4px;background:#211b32}
.profileTop{display:flex;align-items:center;gap:15px}
@media(max-width:650px){
 .layout{display:block}
 nav{
  width:100%;display:flex;overflow:auto;
  border-right:0;border-bottom:1px solid #252333;padding:10px
 }
 nav button{min-width:100px;text-align:center}
 main{padding:15px}
 header{padding:15px}
}
</style>
</head>

<body>

<header>
 <div class="logo">NOOBIE DEVS</div>
 <div class="small">ONE TEAM. INFINITE BUILDS.</div>
</header>

<section id="auth" class="panel">
 <h1 id="authTitle">Welcome Back</h1>
 <p class="muted">Your developer community.</p>

 <input id="email" type="email" placeholder="Email address">
 <input id="password" type="password" placeholder="Password">

 <input id="registerName" placeholder="Display name" style="display:none">

 <button id="authButton" onclick="authenticate()">Log In</button>

 <p class="small">
  <span id="switchText">New here?</span>
  <a href="#" onclick="toggleMode();return false" style="color:#a78bfa">
   Switch mode
  </a>
 </p>

 <p id="authError" class="small"></p>
</section>

<div id="app">

<div class="layout">

<nav>
 <button class="active" onclick="showPage('home',this)">🏠 Home</button>
 <button onclick="showPage('profile',this)">👤 My Profile</button>
 <button onclick="showPage('chat',this)">💬 Team Chat</button>
 <button onclick="showPage('members',this)">👥 Members</button>
 <button onclick="showPage('games',this)">🎮 Games</button>
 <button onclick="logout()">↪ Log Out</button>
</nav>

<main>

<section id="home" class="page">
 <h1>Welcome to NOOBIE DEVS!</h1>
 <p class="muted">ONE TEAM. INFINITE BUILDS.</p>

 <div class="panel">
  <h2>Your Developer Hub 🚀</h2>
  <p>Build games, share ideas and work together.</p>
  <p class="muted">Your team workspace starts here.</p>
 </div>
</section>

<section id="profile" class="page" style="display:none">

 <h1>My Profile 👤</h1>

 <div class="panel">
  <div class="profileTop">
   <div class="avatar" id="myAvatar">👨‍💻</div>
   <div>
    <h2 id="myName">Loading...</h2>
    <p class="muted" id="myEmail"></p>
   </div>
  </div>
 </div>

 <div class="panel">
  <h2>Change Display Name</h2>
  <input id="newName" placeholder="New display name">
  <button onclick="saveName()">Save Name</button>
 </div>

 <div class="panel">
  <h2>Choose Profile Picture</h2>
  <p class="muted">Select your avatar.</p>
  <div id="avatarChoices"></div>
  <button onclick="saveAvatar()">Save Avatar</button>
 </div>

 <div class="panel">
  <h2>My Status 🟢</h2>
  <input id="newStatus" maxlength="60" placeholder="What are you doing?">

  <h3>Choose Status Emoji</h3>
  <div id="statusChoices"></div>

  <button onclick="saveStatus()">Save Status</button>
 </div>

 <p id="profileMessage" class="small"></p>

</section>

<section id="chat" class="page" style="display:none">
 <h1>Team Chat 💬</h1>

 <div class="panel">
  <div id="messages">Loading messages...</div>

  <div class="row">
   <input id="chatInput" placeholder="Write a message..."
    onkeydown="if(event.key==='Enter')sendMessage()">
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
  <input id="gameDescription" placeholder="Game description">
  <button onclick="addGame()">Add Game</button>
 </div>

 <div class="panel" id="gameList">Loading games...</div>
</section>

</main>
</div>
</div>

<script type="module">

import {initializeApp}
from "https://www.gstatic.com/firebasejs/10.12.5/firebase-app.js";

import {
 getAuth,onAuthStateChanged,
 createUserWithEmailAndPassword,
 signInWithEmailAndPassword,
 signOut
} from "https://www.gstatic.com/firebasejs/10.12.5/firebase-auth.js";

import {
 getDatabase,ref,push,set,update,onValue,
 serverTimestamp
} from "https://www.gstatic.com/firebasejs/10.12.5/firebase-database.js";


const firebaseConfig={
 apiKey:"AIzaSyBDQOzJhcYhIvvsFp2M9Q-adIPUArs3_WY",
 authDomain:"noobie-devs-e184f.firebaseapp.com",
 databaseURL:"https://noobie-devs-e184f-default-rtdb.firebaseio.com/",
 projectId:"noobie-devs-e184f",
 storageBucket:"noobie-devs-e184f.firebasestorage.app",
 messagingSenderId:"468065227892",
 appId:"1:468065227892:web:342cfe260b508b52eead21",
 measurementId:"G-VGDQEP18EM"
};

const app=initializeApp(firebaseConfig);
const auth=getAuth(app);
const db=getDatabase(app);

let currentUser=null;
let myProfile={};
let registerMode=false;
let selectedAvatar="👨‍💻";
let selectedEmoji="🟢";

const avatars=[
 "👨‍💻","👩‍💻","😎","🤖",
 "👾","🐱","🐼","🦊",
 "🐸","🚀","🎮","👑"
];

const emojis=[
 "🟢","🔴","🟡","💻",
 "🎮","🚀","🔥","💤",
 "🎧","⚡","👑","🤖"
];


// AUTHENTICATION

window.toggleMode=()=>{
 registerMode=!registerMode;

 document.getElementById("authTitle").textContent=
 registerMode?"Create Account":"Welcome Back";

 document.getElementById("authButton").textContent=
 registerMode?"Register":"Log In";

 document.getElementById("registerName").style.display=
 registerMode?"block":"none";

 document.getElementById("switchText").textContent=
 registerMode?"Already registered?":"New here?";
};


window.authenticate=async()=>{
 const email=document.getElementById("email").value.trim();
 const password=document.getElementById("password").value;
 const name=document.getElementById("registerName").value.trim();

 const error=document.getElementById("authError");
 error.textContent="";

 if(!email||!password){
  error.textContent="Enter your email and password.";
  return;
 }

 if(registerMode&&!name){
  error.textContent="Enter a display name.";
  return;
 }

 try{
  if(registerMode){
   const result=await createUserWithEmailAndPassword(
    auth,email,password
   );

   await set(ref(db,"members/"+result.user.uid),{
    name:name,
    email:email,
    uid:result.user.uid,
    avatar:"👨‍💻",
    status:"",
    statusEmoji:"🟢",
    joinedAt:serverTimestamp()
   });

  }else{
   await signInWithEmailAndPassword(auth,email,password);
  }

 }catch(e){
  error.textContent=e.message;
 }
};


window.logout=()=>signOut(auth);


// NAVIGATION

window.showPage=(page,button)=>{
 document.querySelectorAll(".page").forEach(p=>{
  p.style.display="none";
 });

 document.getElementById(page).style.display="block";

 document.querySelectorAll("nav button").forEach(b=>{
  b.classList.remove("active");
 });

 button.classList.add("active");
};


// PROFILE

function loadAvatarChoices(){
 const box=document.getElementById("avatarChoices");
 box.innerHTML="";

 avatars.forEach(avatar=>{
  const button=document.createElement("button");
  button.className="avatarChoice";
  button.textContent=avatar;

  button.onclick=()=>{
   selectedAvatar=avatar;

   document.querySelectorAll(".avatarChoice").forEach(b=>{
    b.classList.remove("selected");
   });

   button.classList.add("selected");
  };

  box.appendChild(button);
 });
}


function loadEmojiChoices(){
 const box=document.getElementById("statusChoices");
 box.innerHTML="";

 emojis.forEach(emoji=>{
  const button=document.createElement("button");
  button.className="emojiChoice";
  button.textContent=emoji;

  button.onclick=()=>{
   selectedEmoji=emoji;
  };

  box.appendChild(button);
 });
}


window.saveName=async()=>{
 if(!currentUser)return;

 const name=document.getElementById("newName").value.trim();

 if(!name||name.length>25){
  alert("Enter a name between 1 and 25 characters.");
  return;
 }

 try{
  await update(ref(db,"members/"+currentUser.uid),{
   name:name
  });

  document.getElementById("newName").value="";
  document.getElementById("profileMessage").textContent="Name updated!";
 }catch(e){
  alert(e.message);
 }
};


window.saveAvatar=async()=>{
 if(!currentUser)return;

 try{
  await update(ref(db,"members/"+currentUser.uid),{
   avatar:selectedAvatar
  });

  document.getElementById("profileMessage").textContent=
  "Profile picture updated!";
 }catch(e){
  alert(e.message);
 }
};


window.saveStatus=async()=>{
 if(!currentUser)return;

 const status=document.getElementById("newStatus").value.trim();

 try{
  await update(ref(db,"members/"+currentUser.uid),{
   status:status,
   statusEmoji:selectedEmoji
  });

  document.getElementById("profileMessage").textContent=
  "Status updated!";
 }catch(e){
  alert(e.message);
 }
};


function updateMyProfile(profile){
 myProfile=profile||{};

 document.getElementById("myName").textContent=
 myProfile.name||"Member";

 document.getElementById("myEmail").textContent=
 currentUser.email;

 document.getElementById("myAvatar").textContent=
 myProfile.avatar||"👨‍💻";

 document.getElementById("newName").value=
 myProfile.name||"";

 document.getElementById("newStatus").value=
 myProfile.status||"";

 selectedAvatar=myProfile.avatar||"👨‍💻";
 selectedEmoji=myProfile.statusEmoji||"🟢";
}


// MEMBERS

function listenToMembers(){
 onValue(ref(db,"members"),snapshot=>{
  const box=document.getElementById("memberList");
  box.innerHTML="";

  const members=snapshot.val()||{};

  Object.values(members).forEach(member=>{
   const card=document.createElement("div");
   card.className="card";

   const avatar=document.createElement("div");
   avatar.className="avatar";
   avatar.textContent=member.avatar||"👨‍💻";

   const details=document.createElement("div");

   const name=document.createElement("h3");
   name.textContent=member.name||"Member";

   const status=document.createElement("p");
   status.className="status";
   status.textContent=
    (member.statusEmoji||"🟢")+" "+
    (member.status||"No status set");

   details.append(name,status);
   card.append(avatar,details);
   box.appendChild(card);
  });

  if(!box.children.length){
   box.textContent="No members yet.";
  }
 });
}


// CHAT

function listenToMessages(){
 onValue(ref(db,"messages"),snapshot=>{
  const box=document.getElementById("messages");
  box.innerHTML="";

  const messages=snapshot.val()||{};

  Object.values(messages).slice(-100).forEach(message=>{
   const div=document.createElement("div");
   div.className="message";

   const name=document.createElement("strong");
   name.textContent=(message.name||"Member")+": ";

   const text=document.createElement("span");
   text.textContent=message.text||"";

   div.append(name,text);
   box.appendChild(div);
  });

  box.scrollTop=box.scrollHeight;
 });
}


window.sendMessage=async()=>{
 if(!currentUser)return;

 const input=document.getElementById("chatInput");
 const text=input.value.trim();

 if(!text)return;

 if(text.length>500){
  alert("Messages must be under 500 characters.");
  return;
 }

 try{
  await push(ref(db,"messages"),{
   text:text,
   name:myProfile.name||"Member",
   uid:currentUser.uid,
   createdAt:serverTimestamp()
  });

  input.value="";
 }catch(e){
  alert(e.message);
 }
};


// GAMES

function listenToGames(){
 onValue(ref(db,"games"),snapshot=>{
  const box=document.getElementById("gameList");
  box.innerHTML="";

  const games=snapshot.val()||{};

  Object.values(games).forEach(game=>{
   const card=document.createElement("div");
   card.className="card";

   const details=document.createElement("div");

   const title=document.createElement("h3");
   title.textContent="🎮 "+game.name;

   const description=document.createElement("p");
   description.textContent=game.description||"";

   details.append(title,description);
   card.appendChild(details);
   box.appendChild(card);
  });

  if(!box.children.length){
   box.textContent="No games added yet.";
  }
 });
}


window.addGame=async()=>{
 if(!currentUser)return;

 const name=document.getElementById("gameName").value.trim();
 const description=document.getElementById("gameDescription").value.trim();

 if(!name){
  alert("Enter a game name.");
  return;
 }

 try{
  await push(ref(db,"games"),{
   name:name,
   description:description,
   createdBy:currentUser.uid,
   createdAt:serverTimestamp()
  });

  document.getElementById("gameName").value="";
  document.getElementById("gameDescription").value="";

 }catch(e){
  alert(e.message);
 }
};


// LOGIN STATE

onAuthStateChanged(auth,async user=>{
 currentUser=user;

 document.getElementById("auth").style.display=
 user?"none":"block";

 document.getElementById("app").style.display=
 user?"block":"none";

 if(!user)return;

 try{
  const memberRef=ref(db,"members/"+user.uid);

  onValue(memberRef,snapshot=>{
   if(snapshot.exists()){
    updateMyProfile(snapshot.val());
   }else{
    set(memberRef,{
     name:user.email.split("@")[0],
     email:user.email,
     uid:user.uid,
     avatar:"👨‍💻",
     status:"",
     statusEmoji:"🟢",
     joinedAt:serverTimestamp()
    }).catch(e=>alert(e.message));
   }
  });

  loadAvatarChoices();
  loadEmojiChoices();

  listenToMembers();
  listenToMessages();
  listenToGames();

 }catch(e){
  alert("Firebase error: "+e.message);
 }
});

</script>
</body>
</html>
