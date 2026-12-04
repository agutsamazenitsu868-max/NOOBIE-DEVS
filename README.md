<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#100d18">
  <title>NOOBIE DEVS</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="glow glow-one"></div><div class="glow glow-two"></div>
  <main class="shell">
    <section id="authView" class="auth-layout">
      <div class="brand-panel">
        <div class="brand-mark">ND</div>
        <p class="eyebrow">ONE TEAM. INFINITE BUILDS.</p>
        <h1>NOOBIE<br><span>DEVS</span></h1>
        <p class="muted">Your team's home for building, sharing and creating.</p>
      </div>
      <div class="auth-card">
        <div class="tabs">
          <button id="loginTab" class="tab active" type="button">Log in</button>
          <button id="registerTab" class="tab" type="button">Create account</button>
        </div>
        <h2 id="authTitle">Welcome back</h2>
        <p id="authSubtitle" class="muted">Log in to continue to your team.</p>
        <form id="authForm">
          <label id="nameLabel" class="hidden" for="displayName">Display name</label>
          <input id="displayName" class="hidden" type="text" maxlength="24" placeholder="Your display name">
          <label for="email">Email</label>
          <input id="email" type="email" autocomplete="email" placeholder="you@example.com" required>
          <label for="password">Password</label>
          <input id="password" type="password" autocomplete="current-password" minlength="6" placeholder="At least 6 characters" required>
          <button id="submitAuth" class="primary full" type="submit">Log in</button>
        </form>
        <p id="authMessage" class="message" aria-live="polite"></p>
        <p class="tiny muted">Use an account you create here. Never share your password.</p>
      </div>
    </section>

    <section id="appView" class="app-layout hidden">
      <aside class="sidebar">
        <div class="side-brand"><div class="brand-mark small">ND</div><div><strong>NOOBIE DEVS</strong><small>TEAM SPACE</small></div></div>
        <div class="side-label">WORKSPACE</div>
        <button class="nav-item active" data-page="chat">▣ <span>Team chat</span></button>
        <button class="nav-item" data-page="members">♙ <span>Members</span></button>
        <button class="nav-item" data-page="games">▦ <span>Games</span></button>
        <div class="sidebar-bottom">
          <div class="user-chip"><div id="avatar" class="avatar">N</div><div class="user-info"><strong id="sideName">Member</strong><small id="sideEmail">online</small></div></div>
          <button id="logoutBtn" class="logout">↪ Log out</button>
        </div>
      </aside>

      <section class="content">
        <header class="topbar">
          <div><p class="eyebrow">YOUR WORKSPACE</p><h2 id="pageTitle">Team chat</h2></div>
          <div class="status-pill"><i></i> Connected</div>
        </header>

        <section id="chatPage" class="page">
          <div class="section-heading"><div><h3>Team conversation</h3><p class="muted">Messages appear here for signed-in team members.</p></div></div>
          <div id="chatMessages" class="chat-messages"><div class="empty">Loading messages…</div></div>
          <form id="chatForm" class="chat-form">
            <input id="chatInput" maxlength="1000" placeholder="Write a message…" autocomplete="off" required>
            <button class="primary" type="submit">Send ↗</button>
          </form>
        </section>

        <section id="membersPage" class="page hidden">
          <div class="section-heading"><div><h3>Team members</h3><p class="muted">People who have created an account.</p></div></div>
          <div id="membersGrid" class="card-grid"><div class="empty">Loading members…</div></div>
        </section>

        <section id="gamesPage" class="page hidden">
          <div class="section-heading"><div><h3>Team games</h3><p class="muted">A shared place to list your projects.</p></div></div>
          <form id="gameForm" class="game-form">
            <input id="gameName" maxlength="50" placeholder="Game name" required>
            <input id="gameDescription" maxlength="180" placeholder="Short description" required>
            <button class="primary" type="submit">Add game +</button>
          </form>
          <div id="gamesGrid" class="card-grid"><div class="empty">No games added yet.</div></div>
        </section>
        <footer>NOOBIE DEVS <span>•</span> ONE TEAM. INFINITE BUILDS.</footer>
      </section>
    </section>
  </main>
  <script type="module" src="script.js"></script>
</body>
</html>
