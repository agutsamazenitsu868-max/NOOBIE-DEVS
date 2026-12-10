<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NOOBIE DEVS</title>
<link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 32'%3E%3Crect width='32' height='32' rx='8' fill='%2312141c'/%3E%3Cpath d='M12 10.5L7.5 16L12 21.5' stroke='%23ffffff' stroke-width='2.2' stroke-linecap='round' stroke-linejoin='round' fill='none'/%3E%3Cpath d='M20 10.5L24.5 16L20 21.5' stroke='%238b6eff' stroke-width='2.2' stroke-linecap='round' stroke-linejoin='round' fill='none'/%3E%3Ccircle cx='16' cy='16' r='2.2' fill='%23ffffff'/%3E%3C/svg%3E">

<style>
:root{
 --bg:#0b0c10;
 --surface:#12141c;
 --surface-2:#181b26;
 --surface-hover:#1f2332;
 --border:#252938;
 --border-strong:#32374b;
 --text:#f1f3f8;
 --muted:#8f96ab;
 --subtle:#676e85;
 --accent:#8b6eff;
 --accent-hover:#7656f5;
 --accent-soft:rgba(139,110,255,0.14);
 --danger:#ef4444;
 --danger-soft:rgba(239,68,68,0.12)
}
*{box-sizing:border-box}
body{
 margin:0;
 background:var(--bg);
 color:var(--text);
 font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Inter,Arial,sans-serif;
 line-height:1.5;
 -webkit-font-smoothing:antialiased
}
button,input,textarea,select{font:inherit}
button{
 cursor:pointer;
 border:1px solid transparent;
 border-radius:8px;
 padding:9px 14px;
 background:var(--accent);
 color:#fff;
 font-size:14px;
 font-weight:500;
 transition:background-color 0.15s ease,border-color 0.15s ease,opacity 0.15s ease
}
button:hover:not(:disabled){background:var(--accent-hover)}
button:disabled{opacity:0.5;cursor:not-allowed}
input,textarea,select{
 width:100%;
 padding:10px 12px;
 margin:6px 0 10px 0;
 background:var(--surface-2);
 border:1px solid var(--border);
 border-radius:8px;
 color:var(--text);
 font-size:14px;
 outline:none;
 transition:border-color 0.15s ease
}
input:focus,textarea:focus,select:focus{border-color:var(--accent)}
h1{font-size:22px;font-weight:600;letter-spacing:-0.02em;margin:0 0 4px 0}
h2{font-size:16px;font-weight:600;letter-spacing:-0.01em;margin:0 0 8px 0}
h3{font-size:15px;font-weight:600;margin:0}
p{margin:6px 0}
.muted{color:var(--muted)}
.small{font-size:13px;color:var(--muted)}

header{
 height:56px;
 padding:0 24px;
 border-bottom:1px solid var(--border);
 background:var(--surface);
 display:flex;
 justify-content:space-between;
 align-items:center
}
.brandLockup{
 display:inline-flex;
 align-items:center;
 gap:10px
}
.brandIcon{
 width:28px;
 height:28px;
 flex-shrink:0
}
.logo{
 font-size:15px;
 font-weight:700;
 letter-spacing:0.06em;
 color:var(--text)
}
.headerTag{
 font-size:12px;
 color:var(--muted);
 letter-spacing:0.04em;
 text-transform:uppercase
}

#auth{
 max-width:400px;
 margin:8vh auto;
 padding:24px
}
#auth button{width:100%;margin-top:8px;padding:10px 14px}

#app{display:none}
.layout{display:flex;min-height:calc(100vh - 56px)}
nav{
 width:220px;
 flex-shrink:0;
 padding:16px 12px;
 border-right:1px solid var(--border);
 background:var(--surface);
 display:flex;
 flex-direction:column;
 gap:4px
}
nav button{
 width:100%;
 text-align:left;
 background:transparent;
 color:var(--muted);
 padding:9px 12px;
 border-radius:8px;
 font-size:14px;
 font-weight:500;
 display:flex;
 align-items:center;
 gap:10px
}
nav button:hover{
 background:var(--surface-2);
 color:var(--text)
}
nav button.active{
 background:var(--accent-soft);
 color:#dcd2ff;
 border:1px solid rgba(139,110,255,0.3)
}
.navIcon{
 width:18px;
 height:18px;
 flex-shrink:0
}
.navSpacer{flex:1}

main{
 flex:1;
 padding:24px 28px;
 max-width:1040px;
 width:100%
}
.pageHeader{
 margin-bottom:18px;
 padding-bottom:12px;
 border-bottom:1px solid var(--border)
}

.panel{
 background:var(--surface);
 border:1px solid var(--border);
 padding:18px 20px;
 border-radius:10px;
 margin:14px 0
}
.card{
 background:var(--surface-2);
 border:1px solid var(--border);
 padding:14px 16px;
 border-radius:10px;
 margin:10px 0;
 display:flex;
 align-items:center;
 gap:14px
}
.avatar{
 width:48px;
 height:48px;
 border-radius:50%;
 background:var(--surface-hover);
 border:1px solid var(--border-strong);
 display:flex;
 align-items:center;
 justify-content:center;
 font-size:22px;
 flex-shrink:0
}
.avatarChoice{
 font-size:20px;
 width:44px;
 height:44px;
 padding:0;
 display:inline-flex;
 align-items:center;
 justify-content:center;
 background:var(--surface-2);
 border:1px solid var(--border);
 margin:3px
}
.avatarChoice.selected{
 border-color:var(--accent);
 background:var(--accent-soft)
}
.emojiChoice{
 font-size:18px;
 width:40px;
 height:40px;
 padding:0;
 display:inline-flex;
 align-items:center;
 justify-content:center;
 background:var(--surface-2);
 border:1px solid var(--border);
 margin:3px
}
.status{color:var(--muted);font-size:13px;margin-top:3px}
.profileTop{display:flex;align-items:center;gap:14px}

/* OPEN TEAM CHAT */
.chatStreamWrap{
 padding:4px 0 12px 0
}
#messages{
 display:flex;
 flex-direction:column;
 gap:2px
}
.message{
 padding:12px 4px;
 border-bottom:1px solid var(--border);
 overflow-wrap:anywhere
}
.message:last-child{border-bottom:0}
.msgHeader{
 display:flex;
 justify-content:space-between;
 align-items:baseline;
 gap:10px
}
.msgAuthor{font-size:13px;font-weight:600;color:var(--text)}
.msgTime{font-size:11px;color:var(--subtle);white-space:nowrap}
.msgBody{
 margin:5px 0 8px 0;
 font-size:14px;
 color:#e2e6f0;
 line-height:1.5
}
.msgActions{
 display:flex;
 flex-wrap:wrap;
 align-items:center;
 gap:6px
}
.reactBtn{
 padding:3px 8px;
 font-size:12px;
 border-radius:6px;
 background:var(--surface-2);
 border:1px solid var(--border);
 color:var(--muted)
}
.reactBtn:hover{
 background:var(--surface-hover);
 color:var(--text)
}
.reactBtn.reacted{
 background:var(--accent-soft);
 border-color:rgba(139,110,255,0.45);
 color:#dcd2ff
}
.delMsgBtn{
 padding:3px 8px;
 font-size:11px;
 border-radius:6px;
 background:transparent;
 border:1px solid transparent;
 color:var(--subtle);
 margin-left:auto
}
.delMsgBtn:hover{
 background:var(--danger-soft);
 border-color:rgba(239,68,68,0.3);
 color:#fca5a5
}
#typingIndicator{
 min-height:20px;
 font-size:12px;
 color:var(--muted);
 margin:10px 2px 8px 2px
}
.composerBar{
 padding-top:10px;
 border-top:1px solid var(--border)
}

/* GAMES */
.gameCard{
 background:var(--surface-2);
 border:1px solid var(--border);
 padding:16px;
 border-radius:10px;
 margin:10px 0;
 display:flex;
 justify-content:space-between;
 align-items:flex-start;
 gap:16px
}
.gameInfo{flex:1;min-width:0}
.gameTitleRow{
 display:flex;
 flex-wrap:wrap;
 align-items:center;
 gap:8px;
 margin-bottom:6px
}
.genreBadge{
 font-size:11px;
 font-weight:500;
 padding:2px 8px;
 border-radius:6px;
 background:var(--surface);
 color:var(--muted);
 border:1px solid var(--border-strong)
}
.gameMeta{font-size:12px;color:var(--subtle);margin-top:8px}
.gameLinks{margin-top:10px}
.playLink{
 display:inline-block;
 text-decoration:none;
 padding:6px 12px;
 border-radius:7px;
 font-size:13px;
 font-weight:500;
 background:var(--accent);
 color:#fff
}
.playLink:hover{background:var(--accent-hover)}
.upvoteBtn{
 display:flex;
 flex-direction:column;
 align-items:center;
 justify-content:center;
 gap:2px;
 min-width:58px;
 padding:8px 10px;
 border-radius:8px;
 background:var(--surface);
 border:1px solid var(--border);
 color:var(--muted);
 flex-shrink:0
}
.upvoteBtn:hover{
 background:var(--surface-hover);
 color:var(--text)
}
.upvoteBtn.liked{
 background:var(--accent-soft);
 border-color:rgba(139,110,255,0.45);
 color:#dcd2ff
}

.row{display:flex;gap:8px;align-items:center}
.row input{flex:1;margin:0}

/* OPEN NOOBIE AI THREAD */
.aiLayout{
 display:grid;
 grid-template-columns:210px 1fr;
 gap:28px;
 align-items:start
}
.aiSidebar{
 padding-right:16px;
 border-right:1px solid var(--border)
}
.aiSidebar h3{
 font-size:12px;
 text-transform:uppercase;
 letter-spacing:0.04em;
 color:var(--muted);
 margin:14px 0 8px 2px
}
.aiChatList button{
 display:block;
 width:100%;
 text-align:left;
 margin:5px 0;
 padding:8px 10px;
 font-size:13px;
 background:transparent;
 color:var(--muted);
 border:1px solid transparent;
 overflow:hidden;
 text-overflow:ellipsis;
 white-space:nowrap
}
.aiChatList button:hover{
 background:var(--surface-2);
 color:var(--text)
}
.aiChatList button.selected{
 background:var(--accent-soft);
 border-color:rgba(139,110,255,0.35);
 color:#dcd2ff
}
.aiMain{
 min-width:0
}
#aiMessages{
 display:flex;
 flex-direction:column;
 gap:12px;
 padding:4px 0 18px 0
}
.aiBubble{
 padding:12px 16px;
 border-radius:10px;
 max-width:92%;
 font-size:14px;
 line-height:1.5;
 white-space:pre-wrap;
 overflow-wrap:anywhere
}
.aiUser{
 background:var(--accent-soft);
 border:1px solid rgba(139,110,255,0.32);
 color:var(--text);
 margin-left:auto
}
.aiAssistant{
 background:var(--surface-2);
 border:1px solid var(--border);
 color:#e2e6f0;
 margin-right:auto
}


.aiSectionLabel{display:flex;align-items:center;justify-content:space-between;margin:14px 0 7px;color:var(--muted);font-size:12px;text-transform:uppercase;letter-spacing:.05em}
.aiChatRow{display:flex;align-items:center;gap:5px;margin:5px 0}
.aiChatRow .aiOpenChat{flex:1;min-width:0;margin:0;text-align:left;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.aiPinBtn{padding:6px 8px;font-size:12px;background:var(--surface-2);color:var(--muted);border:1px solid var(--border)}
.aiPinBtn.isPinned{color:#f5d77b;border-color:#806a35;background:rgba(245,215,123,.08)}
.aiUtilityBtn{width:100%;margin-top:8px;background:var(--surface-2);color:var(--text);border:1px solid var(--border)}
.aiAllProjects{display:none;margin-top:8px;padding:10px;border:1px solid var(--border);border-radius:9px;background:var(--surface)}
.aiAllProjects.open{display:block}
#aiMessages{max-height:58vh;overflow-y:auto;scroll-behavior:smooth;padding:8px 8px 18px;border:1px solid var(--border);border-radius:10px;background:rgba(0,0,0,.12)}
.youtubeGate,.youtubeWorkspace{max-width:760px;margin:0 auto}
.ideaForm{margin:16px 0}
.ideaCard{padding:14px 16px;margin:10px 0;background:var(--surface);border:1px solid var(--border);border-radius:10px}
.ideaCard h3{margin-bottom:5px}
.ideaMeta{font-size:12px;color:var(--muted);margin-top:8px}

@media(max-width:740px){
 .aiLayout{
  grid-template-columns:1fr;
  gap:18px
 }
 .aiSidebar{
  padding-right:0;
  padding-bottom:14px;
  border-right:0;
  border-bottom:1px solid var(--border)
 }
 .layout{display:block}
 nav{
  width:100%;
  flex-direction:row;
  overflow-x:auto;
  border-right:0;
  border-bottom:1px solid var(--border);
  padding:8px 10px
 }
 nav button{width:auto;white-space:nowrap}
 .navSpacer{display:none}
 main{padding:18px 14px}
 header{padding:0 16px}
 .gameCard{flex-direction:column}
}

/* MAP MAKER */
.mapToolbar{display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap;margin:12px 0}.mapToolGroup{display:flex;align-items:center;gap:7px;flex-wrap:wrap}.mapToolLabel{font-size:12px;color:var(--muted);font-weight:600}.mapToolbar select{width:auto;min-width:150px;margin:0}.mapToolbar button{white-space:nowrap}.mapSecondary{background:var(--surface-2);color:var(--text);border:1px solid var(--border)}.mapEditorLayout{display:grid;grid-template-columns:minmax(520px,1fr) 180px 205px;gap:10px;align-items:start;width:100%;max-width:100%}.mapCanvasWrap{min-width:0;width:100%;border:1px solid #cbd5e1;border-radius:10px;background:#fff;overflow:auto}.mapCanvasHint{padding:9px 12px;border-bottom:1px solid var(--border);font-size:12px;color:var(--muted)}#mapCanvas{display:block;width:100%;max-width:100%;min-width:0;height:auto;min-height:0;aspect-ratio:1/1;touch-action:none;cursor:crosshair;background:#fff}.mapRightPanel,.mapLegendPanel{background:var(--surface);border:1px solid var(--border);border-radius:10px;padding:14px;position:sticky;top:12px}.mapLabel{display:block;color:var(--muted);font-size:12px;margin-top:12px}.mapRightPanel input{margin-bottom:10px}.mapPropertyRow{display:flex;align-items:center;justify-content:space-between;gap:8px;margin:8px 0 12px}.mapColorPreview{display:flex;align-items:center;gap:7px;background:var(--surface-2);border:1px solid var(--border);color:var(--text);padding:6px 9px;font-size:12px}.mapColorPreview span{width:16px;height:16px;border-radius:4px;border:1px solid #ffffff55;background:#9ca3af}.mapWide{width:100%;margin:5px 0}.mapPalette{display:grid;grid-template-columns:repeat(5,1fr);gap:5px;padding:9px;background:var(--surface-2);border:1px solid var(--border);border-radius:8px;margin:8px 0}.mapSwatch{height:25px;padding:0;border:1px solid #ffffff35;border-radius:5px}.mapDivider{border:0;border-top:1px solid var(--border);margin:14px 0}.mapObject{cursor:move}.mapObject.selected{filter:drop-shadow(0 0 4px #a78bfa)}.mapResizeHandle{fill:#fff;stroke:#8b6eff;stroke-width:3;cursor:nwse-resize}.mapSelectionBox{fill:none;stroke:#a78bfa;stroke-width:2;stroke-dasharray:7 5;pointer-events:none}.mapLegendText{font:16px Arial,sans-serif;fill:#fff;pointer-events:none}.mapLegendRect{stroke:#fff;stroke-width:1.5;rx:5}.mapRightPanel .small{line-height:1.45}@media(max-width:1500px){.mapEditorLayout{grid-template-columns:minmax(520px,1fr) 180px 205px}}@media(max-width:1100px){.mapEditorLayout{grid-template-columns:minmax(0,1fr)}.mapCanvasWrap{grid-column:1}.mapRightPanel,.mapLegendPanel{position:static}}@media(max-width:900px){.mapEditorLayout{grid-template-columns:minmax(0,1fr)}.mapCanvasWrap{width:100%;min-width:0}.mapRightPanel,.mapLegendPanel{position:static;width:100%;box-sizing:border-box}.mapToolbar{align-items:stretch;flex-direction:column}.mapToolGroup{width:100%;gap:8px}.mapToolGroup button{min-height:44px;flex:1 1 auto}.mapToolbar select{width:100%;min-height:44px;flex:1 1 100%}.mapCanvasHint{font-size:11px;line-height:1.4}#mapCanvas{width:100%;min-width:0;min-height:0}}
.mapCanvasOnlyBtn{margin:8px 0 0;min-height:44px;width:100%;background:#334155;color:#fff;border:1px solid #64748b;border-radius:8px}.mapCanvasExit{display:none;position:sticky;top:6px;z-index:5;margin:6px;padding:10px 14px;background:#111827;color:#fff;border:1px solid #64748b;border-radius:8px}.mapmaker-canvas-only .mapToolbar,.mapmaker-canvas-only .mapLegendPanel,.mapmaker-canvas-only .mapRightPanel,.mapmaker-canvas-only .pageHeader{display:none!important}.mapmaker-canvas-only .mapEditorLayout{display:block}.mapmaker-canvas-only .mapCanvasWrap{width:100%;max-height:calc(100vh - 24px);overflow:auto;border-radius:0}.mapmaker-canvas-only #mapCanvas{width:min(100%, calc(100vh - 24px));height:auto;margin:0 auto}.mapmaker-canvas-only .mapCanvasExit{display:block}

</style>
</head>

<body>

<header>
 <div class="brandLockup">
  <svg class="brandIcon" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
   <rect x="1.5" y="1.5" width="29" height="29" rx="8" fill="#181b26" stroke="#32374b" />
   <path d="M12.5 10.5L8 16L12.5 21.5" stroke="#ffffff" stroke-width="2.1" stroke-linecap="round" stroke-linejoin="round" />
   <path d="M19.5 10.5L24 16L19.5 21.5" stroke="#8b6eff" stroke-width="2.1" stroke-linecap="round" stroke-linejoin="round" />
   <circle cx="16" cy="16" r="2.2" fill="#ffffff" />
  </svg>
  <span class="logo">NOOBIE DEVS</span>
 </div>
 <div class="headerTag">Developer Workspace</div>
</header>

<section id="auth" class="panel">
 <h1 id="authTitle">Sign In</h1>
 <p class="small">Access the NOOBIE DEVS workspace.</p>

 <input id="email" type="email" placeholder="Email address">
 <input id="password" type="password" placeholder="Password">
 <input id="registerName" placeholder="Display name" style="display:none">

 <button id="authButton" onclick="authenticate()">Log In</button>

 <p class="small" style="margin-top:14px">
  <span id="switchText">Need an account?</span>
  <a href="#" onclick="toggleMode();return false" style="color:#a78bfa;text-decoration:none;margin-left:4px">
   Create account
  </a>
 </p>

 <p id="authError" class="small" style="color:#fca5a5"></p>
</section>

<div id="app">
<div id="publicAdminBanner" style="display:none;background:#3b2d12;color:#ffe6a3;padding:10px 16px;text-align:center;font-weight:600">📢 ADMIN BANNER</div>
<div class="layout">

<nav>
 <button class="active" onclick="showPage('home',this)">
  <svg class="navIcon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
   <path d="M3 10.5L12 3l9 7.5" stroke="#ffffff" />
   <path d="M5.5 9.5V20h13V9.5" stroke="#ffffff" />
   <path d="M10 20v-6h4v6" stroke="#8b6eff" />
  </svg>
  <span>Home</span>
 </button>

 <button onclick="showPage('profile',this)">
  <svg class="navIcon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
   <circle cx="12" cy="8.5" r="3.5" stroke="#ffffff" />
   <path d="M5 19.5c1.6-3 4.1-4.5 7-4.5s5.4 1.5 7 4.5" stroke="#ffffff" />
   <circle cx="18.5" cy="6" r="2" stroke="#8b6eff" />
  </svg>
  <span>Profile</span>
 </button>

 <button onclick="showPage('chat',this)">
  <svg class="navIcon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
   <path d="M4 6.5h11a2 2 0 0 1 2 2v6.5a2 2 0 0 1-2 2H8l-4 3V8.5a2 2 0 0 1 2-2Z" stroke="#ffffff" />
   <path d="M10 4.5h9a2 2 0 0 1 2 2v6.5" stroke="#8b6eff" />
  </svg>
  <span>Team Chat</span>
 </button>

 <button onclick="showPage('members',this)">
  <svg class="navIcon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
   <circle cx="9" cy="8.5" r="3" stroke="#ffffff" />
   <path d="M3.5 19c1.3-2.6 3.3-4 5.5-4s4.2 1.4 5.5 4" stroke="#ffffff" />
   <circle cx="16.5" cy="9.5" r="2.3" stroke="#8b6eff" />
   <path d="M15.5 15.2c1.8.3 3.4 1.6 4.5 3.8" stroke="#8b6eff" />
  </svg>
  <span>Members</span>
 </button>

 <button onclick="showPage('games',this)">
  <svg class="navIcon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
   <rect x="3" y="7" width="18" height="11" rx="4" stroke="#ffffff" />
   <path d="M8 12.5h4M10 10.5v4" stroke="#ffffff" />
   <circle cx="15.5" cy="11.5" r="1" fill="#8b6eff" stroke="none" />
   <circle cx="17.5" cy="13.5" r="1" fill="#8b6eff" stroke="none" />
  </svg>
  <span>Games</span>
 </button>

 <button onclick="showPage('noobieai',this);loadAIChats()">
  <svg class="navIcon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
   <rect x="4" y="4" width="16" height="16" rx="4" stroke="#ffffff" />
   <path d="M8.5 15V9l7 6V9" stroke="#8b6eff" />
   <circle cx="12" cy="12" r="1.3" fill="#ffffff" stroke="none" />
  </svg>
  <span>NOOBIE AI</span>
 </button>

 <button onclick="showPage('youtube',this);resetYoutubeGate()">
  <svg class="navIcon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="5" width="18" height="14" rx="4" stroke="#ffffff"/><path d="m10 9 5 3-5 3z" fill="#8b6eff" stroke="#8b6eff"/></svg>
  <span>YouTube</span>
 </button>


 <button onclick="showPage('maps',this);loadSharedMaps()"><span class="navIcon">🗺️</span><span>Maps</span></button>
 <button id="adminNavButton" style="display:none" onclick="openAdminPanel(this)"><span class="navIcon">🛡️</span><span>Control Panel</span></button>

 <button onclick="showPage('mapmaker',this);initMapMaker()">
  <svg class="navIcon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 6 9 3l6 3 6-3v15l-6 3-6-3-6 3z"/><path d="M9 3v15m6-12v15" stroke="#8b6eff"/></svg>
  <span>Map Maker</span>
 </button>

 <div class="navSpacer"></div>

 <button onclick="logout()">
  <svg class="navIcon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
   <path d="M14 4H6a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h8" stroke="#ffffff" />
   <path d="M11 12h9M17 9l3 3-3 3" stroke="#8b6eff" />
  </svg>
  <span>Log Out</span>
 </button>
</nav>

<main>

<section id="home" class="page">
 <div class="pageHeader">
  <h1>NOOBIE DEVS</h1>
  <p class="muted">Team hub for builds, notes, and collaboration.</p>
 </div>

 <div class="panel">
  <h2>Workspace Overview</h2>
  <p class="muted">Coordinate in Team Chat, share playable builds under Games, and draft ideas with NOOBIE AI.</p>
 </div>
</section>

<section id="profile" class="page" style="display:none">
 <div class="pageHeader">
  <h1>Profile</h1>
  <p class="muted">Manage your display name, avatar, and status.</p>
 </div>

 <div class="panel">
  <div class="profileTop">
   <div class="avatar" id="myAvatar">👨‍💻</div>
   <div>
    <h2 id="myName" style="margin:0">Loading...</h2>
    <p class="small" id="myEmail" style="margin:2px 0 0 0"></p>
   </div>
  </div>
 </div>

 <div class="panel">
  <h2>Display Name</h2>
  <input id="newName" placeholder="Enter display name">
  <button onclick="saveName()">Save Name</button>
 </div>

 <div class="panel">
  <h2>Avatar</h2>
  <div id="avatarChoices"></div>
  <button style="margin-top:10px" onclick="saveAvatar()">Save Avatar</button>
 </div>

 <div class="panel">
  <h2>Status</h2>
  <input id="newStatus" maxlength="60" placeholder="Current focus or availability">
  <div id="statusChoices"></div>
  <button style="margin-top:10px" onclick="saveStatus()">Save Status</button>
 </div>

 <p id="profileMessage" class="small"></p>
</section>

<section id="chat" class="page" style="display:none">
 <div class="pageHeader">
  <h1>Team Chat</h1>
  <p class="muted">Live channel for team updates and discussion.</p>
 </div>

 <div class="chatStreamWrap">
  <div id="messages">Loading messages...</div>
  <div id="typingIndicator"></div>
 </div>

 <div class="composerBar">
  <div class="row">
   <input id="chatInput" placeholder="Write a message..."
    oninput="handleChatTyping()"
    onkeydown="if(event.key==='Enter')sendMessage()">
   <button onclick="sendMessage()">Send</button>
  </div>
 </div>
</section>

<section id="members" class="page" style="display:none">
 <div class="pageHeader">
  <h1>Members</h1>
  <p class="muted">Active team accounts and statuses.</p>
 </div>
 <div class="panel" id="memberList">Loading members...</div>
</section>

<section id="games" class="page" style="display:none">
 <div class="pageHeader">
  <h1>Games</h1>
  <p class="muted">Submit projects, add links, and upvote builds.</p>
 </div>

 <div class="panel">
  <h2>Publish Build</h2>
  <input id="gameName" maxlength="60" placeholder="Project title">
  <select id="gameGenre">
   <option value="Action">Action</option>
   <option value="Adventure">Adventure</option>
   <option value="Obby / Platformer">Obby / Platformer</option>
   <option value="RPG">RPG</option>
   <option value="Simulator">Simulator</option>
   <option value="Horror">Horror</option>
   <option value="Puzzle">Puzzle</option>
   <option value="Other">Other</option>
  </select>
  <input id="gameLink" type="url" placeholder="Project URL (Roblox, itch.io, GitHub — optional)">
  <input id="gameDescription" maxlength="300" placeholder="Short description">
  <button onclick="addGame()">Add Game</button>
 </div>

 <div class="panel" id="gameList">Loading games...</div>
</section>

<section id="noobieai" class="page" style="display:none">
 <div class="pageHeader">
  <h1>NOOBIE AI</h1>
  <p class="muted">Private assistant threads saved to your account.</p>
 </div>

 <div class="aiLayout">
  <aside class="aiSidebar">
   <button style="width:100%" onclick="newAIChat()">＋ New Chat</button>
   <div class="aiSectionLabel"><span>📌 Pinned</span></div>
   <div id="aiPinnedList" class="aiChatList"><span class="small">No pinned chats</span></div>
   <div class="aiSectionLabel"><span>Recent chats</span></div>
   <div id="aiChatList" class="aiChatList">Loading chats...</div>
   <button id="allProjectsBtn" class="aiUtilityBtn" style="display:none" onclick="toggleAllAIProjects()">All Projects</button>
   <div id="aiAllProjects" class="aiAllProjects"><div class="small" style="margin-bottom:8px">All your conversations</div><div id="aiAllProjectsList" class="aiChatList"></div></div>
  </aside>
  <div class="aiMain">
   <div id="aiMessages"><p class="muted">Start a new chat or select a thread.</p></div>
   <div class="composerBar">
    <div class="row">
     <input id="aiInput" placeholder="Ask NOOBIE AI..." onkeydown="if(event.key==='Enter')sendAIMessage()">
     <button id="aiSendButton" onclick="sendAIMessage()">Send</button>
    </div>
    <p id="aiNotice" class="small" style="margin-top:8px">Conversations are stored under your account.</p>
   </div>
  </div>
 </div>
</section>

<section id="youtube" class="page" style="display:none">
 <div class="pageHeader"><h1>YouTube</h1><p class="muted">Organise video ideas and plan your next uploads.</p></div>
 <div id="youtubeGate" class="panel youtubeGate">
  <h2>Private YouTube workspace</h2><p class="muted">Enter the team pass to continue.</p>
  <input id="youtubePassInput" type="password" placeholder="Enter workspace pass" autocomplete="off" onkeydown="if(event.key==='Enter')unlockYoutube()">
  <button onclick="unlockYoutube()">Unlock workspace</button><p id="youtubeGateError" class="small" style="color:#fca5a5"></p>
 </div>
 <div id="youtubeWorkspace" class="youtubeWorkspace" style="display:none">
  <div class="row" style="justify-content:space-between;flex-wrap:wrap"><div><h2>Video organiser</h2><p class="muted">Collect ideas, titles and descriptions in one place.</p></div><button onclick="showIdeaForm()">＋ Create New Idea</button></div>
  <div id="ideaForm" class="panel ideaForm" style="display:none">
   <h2>New video idea</h2><input id="ideaTitle" maxlength="100" placeholder="Video name / title">
   <textarea id="ideaDescription" rows="4" maxlength="1500" placeholder="Describe your video idea, scenes, notes or plans..."></textarea>
   <div class="row"><button onclick="saveVideoIdea()">Save Idea</button><button style="background:var(--surface-2);color:var(--text);border:1px solid var(--border)" onclick="hideIdeaForm()">Cancel</button></div>
  </div>
  <h2 style="margin-top:22px">Your video ideas</h2><div id="videoIdeasList"><p class="muted">Loading ideas...</p></div>
 </div>
</section>


<section id="controlpanel" class="page" style="display:none">
 <div class="pageHeader"><h1>🛡️ Control Panel</h1><p class="muted">Admin-only moderation and workspace controls.</p></div>
 <div id="adminLocked" class="panel">
  <h2>Admin verification</h2><p class="muted">This page is available only to accounts with the Firebase admin custom claim. Re-enter your account password each time you open it.</p>
  <label class="small" for="adminReauthPassword">Account password</label>
  <input id="adminReauthPassword" type="password" autocomplete="current-password" placeholder="Re-enter your account password">
  <button type="button" onclick="verifyAdminEntry()">Verify and open Control Panel</button>
  <p id="adminGateStatus" class="small" aria-live="polite"></p>
 </div>
 <div id="adminWorkspace" style="display:none">
  <div class="panel" style="margin-bottom:14px">
   <div class="row" style="justify-content:space-between;align-items:center;flex-wrap:wrap"><div><h2>ADMIN BANNER</h2><p class="muted small">Show or hide a visible notice for all signed-in members.</p></div><label style="display:flex;align-items:center;gap:10px"><input id="adminBannerToggle" type="checkbox" style="width:22px;height:22px;margin:0" onchange="setAdminBanner(this.checked)"><strong id="adminBannerState">OFF</strong></label></div>
   <p id="adminBannerStatus" class="small" aria-live="polite"></p>
  </div>
  <div class="panel" style="margin-bottom:14px"><h2>AI usage overview</h2><p class="muted small">Aggregate usage records only; private AI conversation contents are not accessible here.</p><div id="adminAIUsage">Loading usage totals...</div></div>
  <div class="panel"><h2>Member profile moderation</h2><p class="muted small">Edit public display names, avatars and statuses. Changes are visible in the Members section.</p><div id="adminMemberEditor">Loading members...</div></div>
 </div>
</section>

<section id="mapmaker" class="page" style="display:none">
 <div class="pageHeader"><h1>Map Maker</h1><p class="muted">Create, label and arrange map shapes on a freeform canvas.</p></div>
 <div class="mapToolbar">
  <div class="mapToolGroup"><span class="mapToolLabel">Shapes</span><select id="mapShapeType"><option value="circle">Circle</option><option value="square">Square</option><option value="rectangle">Rectangle</option><option value="line">Line</option><option value="curve">Curve</option><option value="triangle">Triangle</option><option value="rightTriangle">Right triangle</option><option value="diamond">Diamond</option><option value="pentagon">Pentagon</option><option value="hexagon">Hexagon</option><option value="octagon">Octagon</option><option value="star">Star</option><option value="cross">Cross</option><option value="plus">Plus</option><option value="arrow">Arrow</option><option value="doubleArrow">Double arrow</option><option value="parallelogram">Parallelogram</option><option value="trapezoid">Trapezoid</option><option value="oval">Oval</option><option value="arc">Arc</option><option value="wave">Wave</option><option value="cloud">Cloud</option><option value="house">House</option><option value="road">Road</option><option value="river">River</option></select><button onclick="addMapShape()">＋ Add Shape</button></div>
  <div class="mapToolGroup"><button class="mapSecondary" onclick="toggleMapResize()" id="mapResizeBtn">↔ Resize: Off</button><button class="mapSecondary" onclick="rotateMapShape(-1)" title="Rotate left 1 degree">↶ 1°</button><button class="mapSecondary" onclick="rotateMapShape(1)" title="Rotate right 1 degree">↷ 1°</button><button class="mapSecondary" onclick="rotateMapShape(-5)" title="Rotate left 5 degrees">↶ 5°</button><button class="mapSecondary" onclick="rotateMapShape(5)" title="Rotate right 5 degrees">↷ 5°</button><button class="mapSecondary" onclick="rotateMapShape(-15)" title="Rotate left 15 degrees">↶ 15°</button><button class="mapSecondary" onclick="rotateMapShape(15)" title="Rotate right 15 degrees">↷ 15°</button><button class="mapSecondary" onclick="deleteMapSelection()">Delete</button><button class="mapSecondary" onclick="clearMapCanvas()">Clear</button></div>
 </div>
 <button type="button" class="mapCanvasOnlyBtn" onclick="toggleMapCanvasOnly()" id="mapCanvasOnlyBtn">⛶ Full canvas view</button>
 <div class="mapEditorLayout">
  <div class="mapCanvasWrap"><button type="button" class="mapCanvasExit" onclick="toggleMapCanvasOnly()">✕ Exit canvas-only view</button><div class="mapCanvasHint">White coordinate canvas · Rows are numbers · Columns are letters · Find an intersection such as C12.</div><svg id="mapCanvas" viewBox="0 0 1600 1600" role="img" aria-label="Coordinate map design canvas"><defs><pattern id="mapGrid" width="32" height="32" patternUnits="userSpaceOnUse"><path d="M 32 0 L 0 0 0 32" fill="none" stroke="#dbe3ed" stroke-width="1"/></pattern></defs><rect x="0" y="0" width="1600" height="1600" fill="#ffffff"/><rect x="0" y="0" width="1600" height="1600" fill="url(#mapGrid)"/><g id="mapAxisLabels"></g><g id="mapObjects"></g><g id="mapSelectionOverlay" pointer-events="none"></g></svg></div>
  <aside class="mapLegendPanel"><h2>Map Legend</h2><p class="small">Every colour box and its name appears here.</p><div id="mapLegendList" class="small">No legend boxes yet.</div></aside>
  <aside class="mapRightPanel"><h2>Properties</h2><p class="small">Select a shape or legend box to edit it.</p><label class="mapLabel">Selected item name</label><input id="mapItemName" placeholder="e.g. Main road" oninput="updateMapItemName()"><div class="mapPropertyRow"><span class="small">Fill / legend colour</span><button class="mapColorPreview" id="mapColorPreview" onclick="toggleMapPalette()" title="Choose colour"><span id="mapColorDot"></span> Choose</button></div><div id="mapPalette" class="mapPalette" style="display:none"></div><button class="mapSecondary mapWide" onclick="addMapLegend()">＋ Add Colour Box</button><p class="small">Legend boxes can be dragged anywhere on the map. Select one to change its colour and label.</p><hr class="mapDivider"><label class="mapLabel">Map title</label><input id="mapTitle" maxlength="70" placeholder="My city map"><button class="mapSecondary mapWide" onclick="saveMapLocally()">Save on this device</button><button class="mapWide" onclick="publishSharedMap()">Save to Team Maps</button><button class="mapSecondary mapWide" onclick="exportMapPNG()">Export PNG</button><p id="mapStatus" class="small" aria-live="polite">Map is saved in this browser automatically.</p></aside>
 </div>
</section>
<section id="maps" class="page" style="display:none"><div class="pageHeader"><h1>Team Maps</h1><p class="muted">Maps saved by NOOBIE DEVS members appear here.</p><div id="sharedMapsList"><p class="muted">Loading team maps...</p></div></div></section>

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
 signOut,EmailAuthProvider,reauthenticateWithCredential,getIdTokenResult
} from "https://www.gstatic.com/firebasejs/10.12.5/firebase-auth.js";

import {
 getDatabase,ref,push,set,update,remove,onValue,get,
 serverTimestamp,onDisconnect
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
let currentAIChatId=null;
let allAIChatsCache=[];
let youtubeUnlocked=false;
let typingTimeout=null;
const AI_WORKER_URL="https://noobie-ai.agutsamazenitsu868.workers.dev";
let adminEntryUnlocked=false;
let adminMembersCache={};
let adminBannerListenerStarted=false;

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

const chatReactionChoices=["👍","🔥","😂","❤️","🚀"];


// AUTHENTICATION

window.toggleMode=()=>{
 registerMode=!registerMode;

 document.getElementById("authTitle").textContent=
 registerMode?"Create Account":"Sign In";

 document.getElementById("authButton").textContent=
 registerMode?"Create Account":"Log In";

 document.getElementById("registerName").style.display=
 registerMode?"block":"none";

 document.getElementById("switchText").textContent=
 registerMode?"Already have an account?":"Need an account?";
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


window.logout=async()=>{
 if(currentUser){
  await remove(ref(db,"typing/"+currentUser.uid)).catch(()=>{});
 }
 signOut(auth);
};


// ADMIN CONTROL PANEL — requires Firebase custom claim: { admin: true }
async function isFirebaseAdmin(forceRefresh=false){
 if(!auth.currentUser)return false;
 const token=await getIdTokenResult(auth.currentUser,forceRefresh);
 return token.claims.admin===true;
}
window.openAdminPanel=async(button)=>{
 document.querySelectorAll(".page").forEach(x=>x.style.display="none");
 document.getElementById("controlpanel").style.display="block";
 document.querySelectorAll("nav button").forEach(x=>x.classList.remove("active"));
 button.classList.add("active");
 adminEntryUnlocked=false;
 document.getElementById("adminWorkspace").style.display="none";
 document.getElementById("adminLocked").style.display="block";
 document.getElementById("adminReauthPassword").value="";
 document.getElementById("adminGateStatus").textContent="Verify your admin account to continue.";
};
window.verifyAdminEntry=async()=>{
 const status=document.getElementById("adminGateStatus");
 const password=document.getElementById("adminReauthPassword").value;
 status.textContent="Checking admin access...";
 try{
  if(!currentUser||!currentUser.email)throw new Error("Sign in again first.");
  const admin=await isFirebaseAdmin(true);
  if(!admin)throw new Error("This account does not have the Firebase admin permission.");
  if(!password)throw new Error("Enter your account password each time you open the panel.");
  const credential=EmailAuthProvider.credential(currentUser.email,password);
  await reauthenticateWithCredential(currentUser,credential);
  adminEntryUnlocked=true;
  document.getElementById("adminLocked").style.display="none";
  document.getElementById("adminWorkspace").style.display="block";
  status.textContent="Verified.";
  loadAdminWorkspace();
 }catch(e){status.textContent=e.message;}
};
async function requireAdmin(){
 if(!adminEntryUnlocked||!await isFirebaseAdmin())throw new Error("Admin verification expired. Reopen the Control Panel and verify again.");
}
window.loadAdminWorkspace=async()=>{
 try{await requireAdmin();}catch(e){return;}
 if(!adminBannerListenerStarted){
  adminBannerListenerStarted=true;
  onValue(ref(db,"adminBanner"),snap=>{
   const v=snap.val()||{};const on=v.enabled===true;
   const toggle=document.getElementById("adminBannerToggle");
   if(toggle)toggle.checked=on;
   const label=document.getElementById("adminBannerState");if(label)label.textContent=on?"ON":"OFF";
  });
 }
 loadAdminMembers();loadAdminUsage();
};
window.setAdminBanner=async(enabled)=>{
 try{await requireAdmin();await set(ref(db,"adminBanner"),{enabled,updatedAt:Date.now(),updatedBy:currentUser.uid});document.getElementById("adminBannerStatus").textContent=enabled?"Admin banner is ON for members.":"Admin banner is OFF.";}
 catch(e){document.getElementById("adminBannerStatus").textContent=e.message;document.getElementById("adminBannerToggle").checked=!enabled;}
};
async function loadAdminMembers(){
 const box=document.getElementById("adminMemberEditor");box.textContent="Loading members...";
 try{await requireAdmin();const snap=await get(ref(db,"members"));adminMembersCache=snap.val()||{};box.innerHTML="";
  Object.entries(adminMembersCache).forEach(([uid,m])=>{
   const card=document.createElement("div");card.className="card";card.style.cssText="display:block;margin:12px 0;padding:14px;border:1px solid var(--border);border-radius:10px";
   const title=document.createElement("h3");title.textContent=(m.avatar||"👤")+" "+(m.name||"Member");card.appendChild(title);
   const name=document.createElement("input");name.value=m.name||"";name.maxLength=50;name.placeholder="Display name";
   const avatar=document.createElement("select");["👨‍💻","👩‍💻","😎","🤖","👾","🐱","🐼","🦊","🐸","🚀","🎮","👑"].forEach(a=>{const o=document.createElement("option");o.value=a;o.textContent=a;if(a===(m.avatar||"👨‍💻"))o.selected=true;avatar.appendChild(o);});
   const status=document.createElement("input");status.value=m.status||"";status.maxLength=80;status.placeholder="Public status";
   const emoji=document.createElement("input");emoji.value=m.statusEmoji||"🟢";emoji.maxLength=8;emoji.placeholder="Status emoji";
   const save=document.createElement("button");save.textContent="Save public profile";save.onclick=async()=>{try{await requireAdmin();await update(ref(db,"members/"+uid),{name:name.value.trim().slice(0,50)||"Member",avatar:avatar.value,status:status.value.trim().slice(0,80),statusEmoji:emoji.value.trim().slice(0,8)||"🟢"});save.textContent="Saved ✓";setTimeout(()=>save.textContent="Save public profile",1400);}catch(e){alert(e.message);}};
   [name,avatar,status,emoji,save].forEach(el=>card.appendChild(el));box.appendChild(card);
  });if(!box.children.length)box.textContent="No members found.";
 }catch(e){box.textContent=e.message;}
}
async function loadAdminUsage(){
 const box=document.getElementById("adminAIUsage");box.textContent="Loading usage totals...";
 try{await requireAdmin();const snap=await get(ref(db,"aiUsage"));const data=snap.val()||{};let total=0;let users=0;
  Object.values(data).forEach(v=>{const n=Number(v.totalTokens??v.tokens??0);if(Number.isFinite(n)&&n>=0){total+=n;users++;}});
  box.innerHTML="";const summary=document.createElement("p");summary.innerHTML="<strong>Recorded tokens:</strong> "+total.toLocaleString()+"<br><strong>Accounts with usage records:</strong> "+users.toLocaleString();box.appendChild(summary);
  const note=document.createElement("p");note.className="small muted";note.textContent=users?"Totals are based on /aiUsage records written by your AI backend.":"No usage records found yet. Your AI Worker must write aggregate totals to /aiUsage/<uid>/totalTokens for this report to populate.";box.appendChild(note);
 }catch(e){box.textContent=e.message;}
}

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
  button.type="button";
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
  button.type="button";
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
  document.getElementById("profileMessage").textContent="Display name updated.";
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

  document.getElementById("profileMessage").textContent="Avatar updated.";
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

  document.getElementById("profileMessage").textContent="Status updated.";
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

function formatTimestamp(ts){
 if(!ts||typeof ts!=="number")return "";
 const date=new Date(ts);
 const now=new Date();
 const sameDay=date.toDateString()===now.toDateString();
 const timeStr=date.toLocaleTimeString([],{hour:"2-digit",minute:"2-digit"});
 if(sameDay)return timeStr;
 return date.toLocaleDateString([],{month:"short",day:"numeric"})+" · "+timeStr;
}

window.handleChatTyping=()=>{
 if(!currentUser)return;
 const input=document.getElementById("chatInput");
 const myTypingRef=ref(db,"typing/"+currentUser.uid);

 if(!input.value.trim()){
  remove(myTypingRef).catch(()=>{});
  return;
 }

 set(myTypingRef,{
  name:myProfile.name||"Member",
  updatedAt:Date.now()
 }).catch(()=>{});

 onDisconnect(myTypingRef).remove().catch(()=>{});

 clearTimeout(typingTimeout);
 typingTimeout=setTimeout(()=>{
  remove(myTypingRef).catch(()=>{});
 },3000);
};

function listenToTyping(){
 onValue(ref(db,"typing"),snapshot=>{
  const box=document.getElementById("typingIndicator");
  const data=snapshot.val()||{};
  const now=Date.now();
  const activeTypers=Object.entries(data)
   .filter(([uid,info])=>uid!==currentUser?.uid && info && (now-(info.updatedAt||0))<6000)
   .map(([,info])=>info.name||"Someone");

  if(!activeTypers.length){
   box.textContent="";
  }else if(activeTypers.length===1){
   box.textContent=activeTypers[0]+" is typing...";
  }else if(activeTypers.length===2){
   box.textContent=activeTypers[0]+" and "+activeTypers[1]+" are typing...";
  }else{
   box.textContent=activeTypers.length+" people are typing...";
  }
 });
}

window.toggleReaction=async(messageId,emoji)=>{
 if(!currentUser)return;
 const reactRef=ref(db,"messages/"+messageId+"/reactions/"+emoji+"/"+currentUser.uid);
 try{
  const snap=await get(reactRef);
  if(snap.exists()){
   await remove(reactRef);
  }else{
   await set(reactRef,true);
  }
 }catch(e){
  alert(e.message);
 }
};

window.deleteChatMessage=async(messageId)=>{
 if(!currentUser)return;
 try{
  const messageRef=ref(db,"messages/"+messageId);
  const snap=await get(messageRef);
  if(!snap.exists())return;
  if(snap.val().uid!==currentUser.uid){
   alert("You can only delete messages you sent.");
   return;
  }
  if(!confirm("Delete your message?"))return;
  await remove(messageRef);
 }catch(e){
  alert(e.message);
 }
};

function enableDelayedDelete(messageElement,deleteButton){
 let timer=null;
 messageElement.addEventListener("click",(event)=>{
  if(event.target.closest("button"))return;
  deleteButton.classList.remove("delVisible");
  clearTimeout(timer);
  timer=setTimeout(()=>deleteButton.classList.add("delVisible"),5000);
 });
}

function listenToMessages(){
 onValue(ref(db,"messages"),snapshot=>{
  const box=document.getElementById("messages");
  const wasNearBottom=(window.innerHeight+window.scrollY)>=(document.body.scrollHeight-140);
  box.innerHTML="";

  const messages=snapshot.val()||{};
  const entries=Object.entries(messages).slice(-100);

  entries.forEach(([id,message])=>{
   const div=document.createElement("div");
   div.className="message";

   const header=document.createElement("div");
   header.className="msgHeader";

   const name=document.createElement("span");
   name.className="msgAuthor";
   name.textContent=message.name||"Member";

   const time=document.createElement("span");
   time.className="msgTime";
   time.textContent=formatTimestamp(message.createdAt);

   header.append(name,time);

   const body=document.createElement("div");
   body.className="msgBody";
   body.textContent=message.text||"";

   const actions=document.createElement("div");
   actions.className="msgActions";

   const reactions=message.reactions||{};
   chatReactionChoices.forEach(emoji=>{
    const usersMap=reactions[emoji]||{};
    const count=Object.keys(usersMap).length;
    const iReacted=Boolean(currentUser && usersMap[currentUser.uid]);

    const btn=document.createElement("button");
    btn.type="button";
    btn.className="reactBtn"+(iReacted?" reacted":"");
    btn.textContent=count>0?`${emoji} ${count}`:emoji;
    btn.title="React with "+emoji;
    btn.onclick=()=>toggleReaction(id,emoji);
    actions.appendChild(btn);
   });

   if(currentUser && message.uid===currentUser.uid){
    div.classList.add("ownMessage");
    const delBtn=document.createElement("button");
    delBtn.type="button";
    delBtn.className="delMsgBtn";
    delBtn.textContent="Delete message";
    delBtn.onclick=(event)=>{event.stopPropagation();deleteChatMessage(id);};
    actions.appendChild(delBtn);
    enableDelayedDelete(div,delBtn);
   }

   div.append(header,body,actions);
   box.appendChild(div);
  });

  if(!entries.length){
   box.innerHTML="<p class='muted'>No messages yet.</p>";
  }else if(wasNearBottom){
   window.scrollTo({top:document.body.scrollHeight,behavior:"auto"});
  }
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
  clearTimeout(typingTimeout);
  await remove(ref(db,"typing/"+currentUser.uid)).catch(()=>{});
 }catch(e){
  alert(e.message);
 }
};


// NOOBIE AI

function aiRoot(){return ref(db,"aiConversations/"+currentUser.uid);}

window.loadAIChats=async()=>{
 if(!currentUser)return;
 const list=document.getElementById("aiChatList"),pinnedList=document.getElementById("aiPinnedList"),allList=document.getElementById("aiAllProjectsList");
 list.textContent="Loading chats...";
 try{
  const snap=await get(aiRoot());const data=snap.val()||{};
  allAIChatsCache=Object.entries(data).filter(([id,item])=>item&&item.title).sort((a,b)=>(b[1].updatedAt||0)-(a[1].updatedAt||0));
  list.innerHTML="";pinnedList.innerHTML="";allList.innerHTML="";
  const pinned=allAIChatsCache.filter(([id,item])=>item.pinned===true);
  if(!pinned.length)pinnedList.innerHTML='<span class="small">No pinned chats yet</span>';
  pinned.forEach(([id,item])=>renderAIChatRow(pinnedList,id,item,true));
  allAIChatsCache.slice(0,3).forEach(([id,item])=>renderAIChatRow(list,id,item,false));
  allAIChatsCache.forEach(([id,item])=>renderAIChatRow(allList,id,item,item.pinned===true));
  document.getElementById("allProjectsBtn").style.display=allAIChatsCache.length>3?"block":"none";
  if(!allAIChatsCache.length){list.textContent="No conversations yet.";allList.textContent="No projects yet.";}
 }catch(e){list.textContent="Could not load chats: "+e.message;}
};

function renderAIChatRow(container,id,item,pinState){
 const row=document.createElement("div");row.className="aiChatRow";
 const open=document.createElement("button");open.type="button";open.className="aiOpenChat";open.textContent=item.title||"New chat";open.classList.toggle("selected",id===currentAIChatId);open.onclick=()=>openAIChat(id);
 const pin=document.createElement("button");pin.type="button";pin.className="aiPinBtn"+(item.pinned?" isPinned":"");pin.textContent=item.pinned?"📌":"＋ Pin";pin.title=item.pinned?"Unpin chat":"Pin for quick access";pin.onclick=()=>toggleAIChatPin(id,!!item.pinned);
 row.append(open,pin);container.appendChild(row);
}

window.toggleAIChatPin=async(id,isPinned)=>{
 if(!currentUser)return;
 try{await set(ref(db,"aiConversations/"+currentUser.uid+"/"+id+"/pinned"),!isPinned);await loadAIChats();}
 catch(e){alert("Could not update pin: "+e.message);}
};
window.toggleAllAIProjects=()=>document.getElementById("aiAllProjects").classList.toggle("open");

window.newAIChat=async()=>{
 if(!currentUser)return;
 try{
  const chatRef=push(ref(db,"aiConversations/"+currentUser.uid));
  await set(chatRef,{title:"New chat",createdAt:Date.now(),updatedAt:Date.now(),messages:{}});
  currentAIChatId=chatRef.key;
  document.getElementById("aiMessages").innerHTML="<p class='muted'>New conversation started.</p>";
  document.getElementById("aiNotice").textContent="New private conversation.";
  await loadAIChats();
 }catch(e){alert("Could not create chat: "+e.message);}
};

window.openAIChat=async(id)=>{
 if(!currentUser)return;
 currentAIChatId=id;
 const box=document.getElementById("aiMessages");
 box.innerHTML="";
 try{
  const snap=await get(ref(db,"aiConversations/"+currentUser.uid+"/"+id+"/messages"));
  const messages=snap.val()||{};
  Object.entries(messages).forEach(([messageId,m])=>addAIBubble(m.role,m.text,messageId));
  if(!Object.keys(messages).length)box.innerHTML="<p class='muted'>Send a message to begin.</p>";
  box.scrollTop=box.scrollHeight;
  await loadAIChats();
 }catch(e){box.textContent="Could not open conversation: "+e.message;}
};

function addAIBubble(role,text,messageId=null){
 const box=document.getElementById("aiMessages");
 const empty=box.querySelector(".muted");if(empty)empty.remove();
 const bubble=document.createElement("div");
 bubble.className="aiBubble "+(role==="user"?"aiUser":"aiAssistant");
 const messageText=document.createElement("div");
 messageText.textContent=(role==="user"?"You: ":"NOOBIE AI: ")+text;
 bubble.appendChild(messageText);

 // Only the member's own prompts can be deleted; AI replies cannot.
 if(role==="user" && messageId){
  const delBtn=document.createElement("button");
  delBtn.type="button";
  delBtn.className="delMsgBtn";
  delBtn.textContent="Delete message";
  delBtn.onclick=(event)=>{event.stopPropagation();deleteAIMessage(messageId);};
  bubble.appendChild(delBtn);
  enableDelayedDelete(bubble,delBtn);
 }
 box.appendChild(bubble);
 requestAnimationFrame(()=>{box.scrollTop=box.scrollHeight;});
}

window.deleteAIMessage=async(messageId)=>{
 if(!currentUser || !currentAIChatId)return;
 try{
  const messageRef=ref(db,"aiConversations/"+currentUser.uid+"/"+currentAIChatId+"/messages/"+messageId);
  const snap=await get(messageRef);
  if(!snap.exists())return;
  if(snap.val().role!=="user"){
   alert("You can only delete messages you sent.");
   return;
  }
  if(!confirm("Delete your AI message?"))return;
  await remove(messageRef);
  await openAIChat(currentAIChatId);
 }catch(e){alert("Could not delete message: "+e.message);}
};

window.sendAIMessage=async()=>{
 if(!currentUser)return;
 const input=document.getElementById("aiInput");
 const text=input.value.trim();
 if(!text)return;
 if(text.length>2000){alert("Please keep each message under 2,000 characters.");return;}
 if(!currentAIChatId)await newAIChat();
 if(!currentAIChatId)return;
 const button=document.getElementById("aiSendButton");
 input.value="";button.disabled=true;
 const base="aiConversations/"+currentUser.uid+"/"+currentAIChatId;
 try{
  const prevSnap=await get(ref(db,base+"/messages"));
  const prevMsgs=Object.values(prevSnap.val()||{});
  const history=prevMsgs.slice(-8).map(m=>({
   role:m.role==="user"?"user":"assistant",
   content:m.text||""
  }));

  const userMessageRef=push(ref(db,base+"/messages"));
  await set(userMessageRef,{role:"user",text,createdAt:Date.now()});
  const title=text.length>32?text.slice(0,32)+"…":text;
  const chatSnap=await get(ref(db,base+"/title"));
  if(!chatSnap.exists()||chatSnap.val()==="New chat")await set(ref(db,base+"/title"),title);
  await set(ref(db,base+"/updatedAt"),Date.now());
  addAIBubble("user",text,userMessageRef.key);
  const response=await fetch(AI_WORKER_URL,{
   method:"POST",
   headers:{"Content-Type":"application/json"},
   body:JSON.stringify({message:text,history,conversationId:currentAIChatId})
  });
  const result=await response.json();
  const reply=result.reply||result.error||"The AI service did not return a response.";
  await set(push(ref(db,base+"/messages")),{role:"assistant",text:reply,createdAt:Date.now()});
  addAIBubble("assistant",reply);
  document.getElementById("aiNotice").textContent="Saved to your account · Powered by NOOBIE AI.";
  await loadAIChats();
 }catch(e){
  addAIBubble("assistant","Connection error: "+e.message);
  document.getElementById("aiNotice").textContent="Message could not be completed.";
 }finally{button.disabled=false;}
};


// YOUTUBE VIDEO IDEA ORGANISER
window.resetYoutubeGate=()=>{
 document.getElementById("youtubeGate").style.display=youtubeUnlocked?"none":"block";
 document.getElementById("youtubeWorkspace").style.display=youtubeUnlocked?"block":"none";
 if(youtubeUnlocked)loadVideoIdeas();
};
window.unlockYoutube=()=>{
 const pass=document.getElementById("youtubePassInput").value;
 if(pass==="NDOG1"){
  youtubeUnlocked=true;document.getElementById("youtubeGateError").textContent="";document.getElementById("youtubeGate").style.display="none";document.getElementById("youtubeWorkspace").style.display="block";document.getElementById("youtubePassInput").value="";loadVideoIdeas();
 }else{document.getElementById("youtubeGateError").textContent="Incorrect pass. Try again.";}
};
window.showIdeaForm=()=>{document.getElementById("ideaForm").style.display="block";document.getElementById("ideaTitle").focus();};
window.hideIdeaForm=()=>{document.getElementById("ideaForm").style.display="none";};
function videoIdeasRef(){return ref(db,"youtubeIdeas/"+currentUser.uid);}
window.saveVideoIdea=async()=>{
 if(!currentUser)return;
 const title=document.getElementById("ideaTitle").value.trim(),description=document.getElementById("ideaDescription").value.trim();
 if(!title||!description){alert("Add a video name and description first.");return;}
 try{const item=push(videoIdeasRef());await set(item,{title,description,createdAt:Date.now(),updatedAt:Date.now()});document.getElementById("ideaTitle").value="";document.getElementById("ideaDescription").value="";hideIdeaForm();await loadVideoIdeas();}
 catch(e){alert("Could not save idea: "+e.message);}
};
window.loadVideoIdeas=async()=>{
 if(!currentUser||!youtubeUnlocked)return;
 const box=document.getElementById("videoIdeasList");box.textContent="Loading ideas...";
 try{const snap=await get(videoIdeasRef()),data=snap.val()||{},items=Object.entries(data).sort((a,b)=>(b[1].createdAt||0)-(a[1].createdAt||0));box.innerHTML="";
  if(!items.length){box.innerHTML='<p class="muted">No ideas yet. Create your first video idea!</p>';return;}
  items.forEach(([id,item])=>{const card=document.createElement("article");card.className="ideaCard";const h=document.createElement("h3");h.textContent=item.title||"Untitled idea";const d=document.createElement("p");d.textContent=item.description||"";const meta=document.createElement("div");meta.className="ideaMeta";meta.textContent="Created "+new Date(item.createdAt||Date.now()).toLocaleString();const del=document.createElement("button");del.textContent="Delete idea";del.style.cssText="margin-top:10px;background:var(--surface-2);color:var(--muted);border:1px solid var(--border)";del.onclick=async()=>{if(confirm("Delete this video idea?")){await remove(ref(db,"youtubeIdeas/"+currentUser.uid+"/"+id));loadVideoIdeas();}};card.append(h,d,meta,del);box.appendChild(card);});
 }catch(e){box.textContent="Could not load ideas: "+e.message;}
};



// MAP MAKER - SVG editor with draggable, resizable and rotatable objects
const mapSvgNS="http://www.w3.org/2000/svg";
let mapSelected=null,mapResizeMode=false,mapDrag=null,mapPaletteReady=false;
const mapColors=["#ef4444","#f97316","#f59e0b","#eab308","#84cc16","#22c55e","#10b981","#14b8a6","#06b6d4","#0ea5e9","#3b82f6","#6366f1","#8b5cf6","#a855f7","#d946ef","#ec4899","#f43f5e","#ffffff","#d1d5db","#9ca3af","#6b7280","#4b5563","#374151","#1f2937","#111827","#7f1d1d","#9a3412","#854d0e","#713f12","#365314","#14532d","#064e3b","#134e4a","#164e63","#1e3a8a","#312e81","#4c1d95","#581c87","#701a75","#831843","#fca5a5","#fdba74","#fde68a","#bef264","#86efac","#99f6e4","#7dd3fc","#a5b4fc","#d8b4fe","#f5d0fe"];
function mapEl(tag,attrs={}){const e=document.createElementNS(mapSvgNS,tag);Object.entries(attrs).forEach(([k,v])=>e.setAttribute(k,v));return e;}
function mapStoreKey(){return "noobieMapMaker_"+(currentUser?.uid||"guest");}
window.initMapMaker=()=>{if(!document.getElementById("mapObjects").children.length){try{document.getElementById("mapObjects").innerHTML=localStorage.getItem(mapStoreKey())||"";}catch(e){}}buildMapPalette();drawMapAxes();renderMapLegend();};
window.toggleMapCanvasOnly=()=>{const page=document.getElementById("mapmaker");const on=page.classList.toggle("mapmaker-canvas-only");const btn=document.getElementById("mapCanvasOnlyBtn");if(btn)btn.textContent=on?"⛶ Exit canvas-only view":"⛶ Full canvas view";};
function drawMapAxes(){const g=document.getElementById("mapAxisLabels");if(!g||g.childElementCount)return;const letters="ABCDEFGHIJKLMNOPQRSTUVWXYZ";for(let x=32,i=0;x<=1536;x+=32,i++){const t=mapEl("text",{x:x+2,y:18,fill:"#334155","font-size":13,"font-weight":700});t.textContent=letters[i%26]+(i>=26?Math.floor(i/26):"");g.appendChild(t);}for(let y=32,n=1;y<=1568;y+=32,n++){const t=mapEl("text",{x:4,y:y-3,fill:"#334155","font-size":12,"font-weight":700});t.textContent=n;g.appendChild(t);}}
function renderMapLegend(){const box=document.getElementById("mapLegendList");if(!box)return;box.innerHTML="";const items=[...document.querySelectorAll("#mapObjects .mapLegend")];if(!items.length){box.textContent="No legend boxes yet.";return;}items.forEach(g=>{const row=document.createElement("div");row.style.cssText="display:flex;align-items:center;gap:8px;padding:8px;margin:6px 0;border:1px solid var(--border);border-radius:7px;background:var(--surface-2)";const sw=document.createElement("span");sw.style.cssText=`width:22px;height:22px;flex:none;border-radius:4px;background:${g.dataset.color||"#9ca3af"};border:1px solid #888`;const label=document.createElement("span");label.textContent=g.dataset.name||"Legend item";row.append(sw,label);box.appendChild(row);});}
function buildMapPalette(){if(mapPaletteReady)return;const box=document.getElementById("mapPalette");mapColors.forEach(color=>{const b=document.createElement("button");b.className="mapSwatch";b.style.background=color;b.title=color;b.setAttribute("aria-label",color);b.onclick=()=>setMapSelectedColor(color);box.appendChild(b);});mapPaletteReady=true;}
window.toggleMapPalette=()=>{buildMapPalette();const p=document.getElementById("mapPalette");p.style.display=p.style.display==="none"?"grid":"none";};
function mapShapeMarkup(type){const common={fill:"#9ca3af",stroke:"#e5e7eb","stroke-width":3,"stroke-linejoin":"round","stroke-linecap":"round"};let e;switch(type){
case"circle":e=mapEl("circle",{...common,cx:0,cy:0,r:48});break;case"square":e=mapEl("rect",{...common,x:-45,y:-45,width:90,height:90});break;case"rectangle":e=mapEl("rect",{...common,x:-65,y:-38,width:130,height:76});break;case"line":e=mapEl("path",{...common,d:"M -65 0 L 65 0",fill:"none"});break;case"curve":e=mapEl("path",{...common,d:"M -70 25 Q 0 -65 70 25",fill:"none","stroke-width":7});break;case"triangle":e=mapEl("polygon",{...common,points:"0,-55 55,45 -55,45"});break;case"rightTriangle":e=mapEl("polygon",{...common,points:"-55,-45 -55,45 55,45"});break;case"diamond":e=mapEl("polygon",{...common,points:"0,-58 55,0 0,58 -55,0"});break;case"pentagon":case"hexagon":case"octagon":{let n=type==="pentagon"?5:type==="hexagon"?6:8;let pts=Array.from({length:n},(_,i)=>{let a=-Math.PI/2+i*2*Math.PI/n;return `${Math.cos(a)*55},${Math.sin(a)*55}`}).join(" ");e=mapEl("polygon",{...common,points:pts});break;}case"star":e=mapEl("polygon",{...common,points:Array.from({length:10},(_,i)=>{let a=-Math.PI/2+i*Math.PI/5,r=i%2?25:60;return `${Math.cos(a)*r},${Math.sin(a)*r}`}).join(" ")});break;case"cross":case"plus":e=mapEl("path",{...common,d:"M -18 -58 H 18 V -18 H 58 V 18 H 18 V 58 H -18 V 18 H -58 V -18 H -18 Z"});break;case"arrow":e=mapEl("path",{...common,d:"M -65 -18 H 25 V -45 L 70 0 L 25 45 V 18 H -65 Z"});break;case"doubleArrow":e=mapEl("path",{...common,d:"M -70 0 L -30 -38 V -18 H 30 V -38 L 70 0 L 30 38 V 18 H -30 V 38 Z"});break;case"parallelogram":e=mapEl("polygon",{...common,points:"-35,-45 65,-45 35,45 -65,45"});break;case"trapezoid":e=mapEl("polygon",{...common,points:"-35,-45 35,-45 65,45 -65,45"});break;case"oval":e=mapEl("ellipse",{...common,cx:0,cy:0,rx:68,ry:38});break;case"arc":e=mapEl("path",{...common,d:"M -60 35 A 70 70 0 0 1 60 35",fill:"none","stroke-width":7});break;case"wave":e=mapEl("path",{...common,d:"M -75 0 C -45 -55 -15 55 15 0 S 60 -55 75 0",fill:"none","stroke-width":7});break;case"cloud":e=mapEl("path",{...common,d:"M -55 28 C -80 20 -72 -15 -45 -17 C -38 -55 15 -62 32 -28 C 70 -35 82 15 55 28 Z"});break;case"house":e=mapEl("path",{...common,d:"M -55 -5 L 0 -55 L 55 -5 V 52 H 18 V 12 H -18 V 52 H -55 Z"});break;case"road":e=mapEl("path",{...common,d:"M -38 -65 H 38 L 55 65 H -55 Z",fill:"#4b5563",stroke:"#d1d5db"});e.appendChild(mapEl("path",{d:"M 0 -50 V 50",stroke:"#facc15","stroke-width":4,"stroke-dasharray":"12 10",fill:"none"}));break;case"river":e=mapEl("path",{...common,d:"M -65 -60 C 55 -30 -55 20 65 60",fill:"none",stroke:"#38bdf8","stroke-width":18});break;default:e=mapEl("rect",{...common,x:-45,y:-45,width:90,height:90});}
return e;}
window.addMapShape=()=>{const type=document.getElementById("mapShapeType").value;const g=mapEl("g",{class:"mapObject",transform:`translate(800 800) rotate(0) scale(1 1)`,"data-name":type[0].toUpperCase()+type.slice(1),"data-color":"#9ca3af","data-rotation":"0","data-sx":"1","data-sy":"1"});g.appendChild(mapShapeMarkup(type));g.addEventListener("pointerdown",mapPointerDown);document.getElementById("mapObjects").appendChild(g);selectMapObject(g);saveMapLocally();};
window.addMapLegend=()=>{const g=mapEl("g",{class:"mapObject mapLegend",transform:"translate(140 120) rotate(0)","data-name":"Legend item","data-color":"#9ca3af","data-rotation":"0"});g.appendChild(mapEl("rect",{class:"mapLegendRect",x:0,y:0,width:38,height:28,fill:"#9ca3af"}));const t=mapEl("text",{class:"mapLegendText",x:48,y:20});t.textContent="Legend item";g.appendChild(t);g.addEventListener("pointerdown",mapPointerDown);document.getElementById("mapObjects").appendChild(g);selectMapObject(g);renderMapLegend();saveMapLocally();};
function svgPoint(evt){const svg=document.getElementById("mapCanvas"),pt=svg.createSVGPoint();pt.x=evt.clientX;pt.y=evt.clientY;return pt.matrixTransform(svg.getScreenCTM().inverse());}
function mapPointerDown(evt){if(evt.target.classList.contains("mapResizeHandle"))return;evt.stopPropagation();selectMapObject(evt.currentTarget);const p=svgPoint(evt),tr=mapSelected.transform.baseVal.consolidate()?.matrix;mapDrag={x:p.x,y:p.y,tx:tr?.e||0,ty:tr?.f||0};mapSelected.setPointerCapture?.(evt.pointerId);}
document.addEventListener("pointermove",evt=>{if(!mapDrag||!mapSelected||mapDrag.resize)return;const p=svgPoint(evt);const dx=p.x-mapDrag.x,dy=p.y-mapDrag.y;mapSelected.setAttribute("transform",`translate(${mapDrag.tx+dx} ${mapDrag.ty+dy}) rotate(${mapSelected.dataset.rotation||0}) scale(${mapSelected.dataset.sx||1} ${mapSelected.dataset.sy||1})`);drawMapSelection();});
document.addEventListener("pointerup",()=>{if(mapDrag){mapDrag=null;saveMapLocally();}});
document.getElementById("mapCanvas")?.addEventListener("pointerdown",evt=>{if(evt.target.id==="mapCanvas"||evt.target.parentNode.id==="mapCanvas")selectMapObject(null);});
function selectMapObject(g){if(mapSelected)mapSelected.classList.remove("selected");mapSelected=g;if(g)g.classList.add("selected");const name=document.getElementById("mapItemName");name.value=g?.dataset.name||"";const color=g?.dataset.color||"#9ca3af";document.getElementById("mapColorDot").style.background=color;drawMapSelection();}
function drawMapSelection(){const layer=document.getElementById("mapSelectionOverlay");layer.innerHTML="";if(!mapSelected)return;try{const b=mapSelected.getBBox(),m=mapSelected.transform.baseVal.consolidate()?.matrix;const x=m?.e||0,y=m?.f||0;layer.appendChild(mapEl("rect",{class:"mapSelectionBox",x:x+b.x-8,y:y+b.y-8,width:b.width+16,height:b.height+16}));if(mapResizeMode){const h=mapEl("circle",{class:"mapResizeHandle",cx:x+b.x+b.width+8,cy:y+b.y+b.height+8,r:9});h.style.pointerEvents="all";h.addEventListener("pointerdown",startMapResize);layer.appendChild(h);}}catch(e){}}
function startMapResize(evt){evt.stopPropagation();if(!mapSelected)return;const p=svgPoint(evt),b=mapSelected.getBBox(),tr=mapSelected.transform.baseVal.consolidate()?.matrix;mapDrag={resize:true,x:p.x,y:p.y,baseW:b.width,baseH:b.height,sx:Number(mapSelected.dataset.sx||1),sy:Number(mapSelected.dataset.sy||1),tx:tr?.e||0,ty:tr?.f||0};}
const oldMoveMarker=0;
// Resize pointer movement is handled separately from normal dragging.
const mapCanvas=document.getElementById("mapCanvas");
mapCanvas.addEventListener("pointermove",evt=>{if(!mapDrag?.resize||!mapSelected)return;const p=svgPoint(evt),sx=Math.max(.15,Math.min(8,mapDrag.sx+(p.x-mapDrag.x)/Math.max(40,mapDrag.baseW))),sy=Math.max(.15,Math.min(8,mapDrag.sy+(p.y-mapDrag.y)/Math.max(40,mapDrag.baseH)));mapSelected.dataset.sx=sx;mapSelected.dataset.sy=sy;mapSelected.setAttribute("transform",`translate(${mapDrag.tx} ${mapDrag.ty}) rotate(${mapSelected.dataset.rotation||0}) scale(${sx} ${sy})`);drawMapSelection();});
window.toggleMapResize=()=>{mapResizeMode=!mapResizeMode;document.getElementById("mapResizeBtn").textContent=mapResizeMode?"↔ Resize: On":"↔ Resize: Off";drawMapSelection();};
window.rotateMapShape=deg=>{if(!mapSelected){alert("Select a shape first.");return;}const r=(Number(mapSelected.dataset.rotation||0)+deg)%360;mapSelected.dataset.rotation=r;const m=mapSelected.transform.baseVal.consolidate()?.matrix;mapSelected.setAttribute("transform",`translate(${m?.e||0} ${m?.f||0}) rotate(${r}) scale(${mapSelected.dataset.sx||1} ${mapSelected.dataset.sy||1})`);drawMapSelection();saveMapLocally();};
window.updateMapItemName=()=>{if(!mapSelected)return;mapSelected.dataset.name=document.getElementById("mapItemName").value;if(mapSelected.classList.contains("mapLegend")){const t=mapSelected.querySelector("text");if(t)t.textContent=mapSelected.dataset.name||"Legend item";}renderMapLegend();saveMapLocally();};
window.setMapSelectedColor=color=>{if(!mapSelected){alert("Select a shape or colour box first.");return;}mapSelected.dataset.color=color;const rect=mapSelected.querySelector(".mapLegendRect");if(rect)rect.setAttribute("fill",color);else mapSelected.querySelector(":scope > *")?.setAttribute("fill",color);document.getElementById("mapColorDot").style.background=color;document.getElementById("mapPalette").style.display="none";renderMapLegend();saveMapLocally();};
window.deleteMapSelection=()=>{if(!mapSelected)return;mapSelected.remove();selectMapObject(null);saveMapLocally();};window.clearMapCanvas=()=>{if(confirm("Clear every item from this map?")){document.getElementById("mapObjects").innerHTML="";selectMapObject(null);saveMapLocally();}};
window.saveMapLocally=()=>{try{localStorage.setItem(mapStoreKey(),document.getElementById("mapObjects").innerHTML);document.getElementById("mapStatus").textContent="Saved in this browser.";renderMapLegend();}catch(e){document.getElementById("mapStatus").textContent="Could not save in this browser.";}};
window.publishSharedMap=async()=>{if(!currentUser){alert("Sign in first.");return;}const title=(document.getElementById("mapTitle").value||"Untitled map").trim();const content=document.getElementById("mapObjects").innerHTML;try{const node=push(ref(db,"teamMaps"));await set(node,{title,content,uid:currentUser.uid,author:myProfile?.name||currentUser.email||"Member",createdAt:Date.now(),updatedAt:Date.now()});document.getElementById("mapStatus").textContent="Published to Team Maps!";alert("Your map is now shared with the team.");}catch(e){alert("Could not publish map: "+e.message+". Check the teamMaps Firebase rule.");}};
window.loadSharedMaps=async()=>{const box=document.getElementById("sharedMapsList");if(!box)return;box.textContent="Loading team maps...";try{const snap=await get(ref(db,"teamMaps")),data=snap.val()||{},items=Object.entries(data).sort((a,b)=>(b[1].createdAt||0)-(a[1].createdAt||0));box.innerHTML="";if(!items.length){box.textContent="No team maps saved yet.";return;}items.forEach(([id,m])=>{const card=document.createElement("article");card.className="panel";card.style.margin="12px 0";const h=document.createElement("h3");h.textContent=m.title||"Untitled map";const meta=document.createElement("p");meta.className="muted small";meta.textContent="By "+(m.author||"Member")+" · "+new Date(m.createdAt||Date.now()).toLocaleString();const load=document.createElement("button");load.textContent="Open in Map Maker";load.onclick=()=>{document.getElementById("mapObjects").innerHTML=m.content||"";document.getElementById("mapTitle").value=m.title||"";saveMapLocally();showPage("mapmaker",document.querySelector('button[onclick*="mapmaker"]'));initMapMaker();};card.append(h,meta,load);if(currentUser&&m.uid===currentUser.uid){const del=document.createElement("button");del.className="mapSecondary";del.style.marginLeft="8px";del.textContent="Delete";del.onclick=async()=>{if(confirm("Delete this shared map?")){await remove(ref(db,"teamMaps/"+id));loadSharedMaps();}};card.appendChild(del);}box.appendChild(card);});}catch(e){box.textContent="Could not load team maps: "+e.message;}};
window.exportMapPNG=()=>{const svg=document.getElementById("mapCanvas").cloneNode(true);svg.querySelector("#mapSelectionOverlay")?.remove();svg.setAttribute("xmlns",mapSvgNS);const blob=new Blob([new XMLSerializer().serializeToString(svg)],{type:"image/svg+xml;charset=utf-8"}),url=URL.createObjectURL(blob),img=new Image();img.onload=()=>{const c=document.createElement("canvas");c.width=2400;c.height=2400;c.getContext("2d").drawImage(img,0,0,c.width,c.height);URL.revokeObjectURL(url);c.toBlob(b=>{const a=document.createElement("a");a.href=URL.createObjectURL(b);a.download="noobie-map.png";a.click();URL.revokeObjectURL(a.href);});};img.src=url;};

// GAMES

function isSafeHttpUrl(raw){
 if(!raw)return false;
 try{
  const parsed=new URL(raw);
  return parsed.protocol==="https:"||parsed.protocol==="http:";
 }catch{
  return false;
 }
}

window.toggleGameUpvote=async(gameId)=>{
 if(!currentUser)return;
 const voteRef=ref(db,"games/"+gameId+"/upvotes/"+currentUser.uid);
 try{
  const snap=await get(voteRef);
  if(snap.exists()){
   await remove(voteRef);
  }else{
   await set(voteRef,true);
  }
 }catch(e){
  alert(e.message);
 }
};

function listenToGames(){
 onValue(ref(db,"games"),snapshot=>{
  const box=document.getElementById("gameList");
  box.innerHTML="";

  const games=snapshot.val()||{};
  const entries=Object.entries(games).sort((a,b)=>{
   const votesA=Object.keys(a[1]?.upvotes||{}).length;
   const votesB=Object.keys(b[1]?.upvotes||{}).length;
   return votesB-votesA;
  });

  entries.forEach(([id,game])=>{
   const card=document.createElement("div");
   card.className="gameCard";

   const info=document.createElement("div");
   info.className="gameInfo";

   const titleRow=document.createElement("div");
   titleRow.className="gameTitleRow";

   const title=document.createElement("h3");
   title.textContent=game.name;
   titleRow.appendChild(title);

   if(game.genre){
    const badge=document.createElement("span");
    badge.className="genreBadge";
    badge.textContent=game.genre;
    titleRow.appendChild(badge);
   }

   const description=document.createElement("p");
   description.className="muted";
   description.textContent=game.description||"";

   const meta=document.createElement("div");
   meta.className="gameMeta";
   meta.textContent="By "+(game.creatorName||"Team Member");

   info.append(titleRow,description);

   if(game.link && isSafeHttpUrl(game.link)){
    const linksRow=document.createElement("div");
    linksRow.className="gameLinks";

    const a=document.createElement("a");
    a.className="playLink";
    a.href=game.link;
    a.target="_blank";
    a.rel="noopener noreferrer";
    a.textContent="Open Project";

    linksRow.appendChild(a);
    info.appendChild(linksRow);
   }

   info.appendChild(meta);

   const upvotesMap=game.upvotes||{};
   const voteCount=Object.keys(upvotesMap).length;
   const hasLiked=Boolean(currentUser && upvotesMap[currentUser.uid]);

   const upvoteBtn=document.createElement("button");
   upvoteBtn.type="button";
   upvoteBtn.className="upvoteBtn"+(hasLiked?" liked":"");
   upvoteBtn.innerHTML=`<span>▲</span><strong>${voteCount}</strong><span class="small">Vote</span>`;
   upvoteBtn.title=hasLiked?"Remove vote":"Upvote build";
   upvoteBtn.onclick=()=>toggleGameUpvote(id);

   card.append(info,upvoteBtn);
   box.appendChild(card);
  });

  if(!entries.length){
   box.innerHTML="<p class='muted'>No games published yet.</p>";
  }
 });
}


window.addGame=async()=>{
 if(!currentUser)return;

 const name=document.getElementById("gameName").value.trim();
 const genre=document.getElementById("gameGenre").value;
 const rawLink=document.getElementById("gameLink").value.trim();
 const description=document.getElementById("gameDescription").value.trim();

 if(!name){
  alert("Enter a project title.");
  return;
 }

 let link="";
 if(rawLink){
  const normalized=rawLink.startsWith("http://")||rawLink.startsWith("https://")
   ?rawLink
   :"https://"+rawLink;
  if(!isSafeHttpUrl(normalized)){
   alert("Enter a valid URL starting with http:// or https://.");
   return;
  }
  link=normalized;
 }

 try{
  await push(ref(db,"games"),{
   name:name,
   genre:genre,
   link:link,
   description:description,
   creatorName:myProfile.name||"Member",
   createdBy:currentUser.uid,
   createdAt:serverTimestamp()
  });

  document.getElementById("gameName").value="";
  document.getElementById("gameLink").value="";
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

 if(!user){adminEntryUnlocked=false;document.getElementById("adminNavButton").style.display="none";return;}

 try{
  onValue(ref(db,"adminBanner"),snap=>{
   const active=(snap.val()||{}).enabled===true;
   const banner=document.getElementById("publicAdminBanner");
   if(banner)banner.style.display=active?"block":"none";
  });
  const adminClaim=await isFirebaseAdmin(true);
  document.getElementById("adminNavButton").style.display=adminClaim?"flex":"none";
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
  listenToTyping();
  listenToGames();

 }catch(e){
  alert("Firebase error: "+e.message);
 }
});

</script>
</body>
</html>
