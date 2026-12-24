<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>PrimeStream — Exclusive HD Streams &amp; Photos</title>
  <style>
    :root {
      --bg-main: #060609;
      --bg-card: #101016;
      --bg-glass: rgba(16, 16, 24, 0.88);
      --text-main: #ffffff;
      --text-muted: #9ca3af;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      background-color: var(--bg-main);
      background-image:
        radial-gradient(circle at 15% 10%, rgba(255, 0, 60, 0.08), transparent 35%),
        radial-gradient(circle at 85% 30%, rgba(0, 102, 255, 0.08), transparent 35%),
        radial-gradient(circle at 50% 85%, rgba(0, 255, 102, 0.06), transparent 40%);
      color: var(--text-main);
      min-height: 100vh;
      padding-bottom: 60px;
      overflow-x: hidden;
    }

    @keyframes rgbFlow {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    .rgb-top-bar {
      height: 3px;
      width: 100%;
      background: linear-gradient(90deg, #ff003c, #00ff66, #0066ff, #ff003c);
      background-size: 300% 300%;
      animation: rgbFlow 3.5s linear infinite;
    }

    header {
      background: var(--bg-glass);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border-bottom: 1px solid rgba(255, 255, 255, 0.08);
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .header-inner {
      max-width: 1320px;
      margin: 0 auto;
      padding: 12px 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 19px;
      font-weight: 900;
      letter-spacing: 0.6px;
      color: #fff;
      text-decoration: none;
      flex-shrink: 0;
    }

    .brand-icon {
      width: 28px;
      height: 28px;
      border-radius: 8px;
      background: linear-gradient(135deg, #ff003c, #0066ff);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 13px;
      box-shadow: 0 0 14px rgba(255, 0, 60, 0.5);
    }

    .brand span {
      background: linear-gradient(90deg, #ff2a5f, #00e5ff);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .header-right {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .search-input {
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid rgba(255, 255, 255, 0.12);
      color: #fff;
      padding: 8px 12px;
      border-radius: 22px;
      width: 125px;
      font-size: 13px;
      outline: none;
    }

    .lock-btn {
      width: 38px;
      height: 38px;
      border-radius: 50%;
      background: rgba(255, 255, 255, 0.07);
      border: 1px solid rgba(255, 255, 255, 0.14);
      color: #fff;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      font-size: 15px;
      flex-shrink: 0;
    }

    /* Main Mode Tabs (Videos vs Photos) */
    .nav-tabs {
      max-width: 1320px;
      margin: 14px auto 4px;
      padding: 0 12px;
      display: flex;
      gap: 8px;
      overflow-x: auto;
      scrollbar-width: none;
    }
    .nav-tabs::-webkit-scrollbar { display: none; }

    .tab-pill {
      padding: 8px 16px;
      border-radius: 22px;
      font-size: 12px;
      font-weight: 700;
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid rgba(255, 255, 255, 0.1);
      color: #d1d5db;
      cursor: pointer;
      white-space: nowrap;
      transition: 0.2s;
    }

    .tab-pill.active {
      background: linear-gradient(90deg, #ff003c, #0066ff);
      border-color: transparent;
      color: #fff;
      box-shadow: 0 2px 14px rgba(255, 0, 60, 0.4);
    }

    .tab-pill.photo-tab.active {
      background: linear-gradient(90deg, #e11d48, #9333ea);
    }

    .container {
      max-width: 1320px;
      margin: 12px auto;
      padding: 0 10px;
    }

    .section-heading {
      font-size: 13px;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 1.3px;
      color: #e5e7eb;
      margin: 10px 0 12px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .section-heading::before {
      content: "";
      width: 4px;
      height: 16px;
      border-radius: 4px;
      background: linear-gradient(180deg, #ff003c, #00ff66, #0066ff);
    }

    .video-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 11px;
    }

    @media (min-width: 768px) {
      .video-grid {
        grid-template-columns: repeat(4, 1fr);
        gap: 18px;
      }
      .search-input { width: 240px; }
    }

    /* RGB Neon Card */
    .rgb-card {
      position: relative;
      padding: 2px;
      border-radius: 13px;
      background: linear-gradient(125deg, #ff003c, #00ff66, #0066ff, #ff003c);
      background-size: 300% 300%;
      animation: rgbFlow 3.5s linear infinite;
      cursor: pointer;
      transition: transform 0.2s;
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.7);
    }

    .rgb-card:hover { transform: translateY(-3px); }

    .card-inner {
      background: var(--bg-card);
      border-radius: 11px;
      overflow: hidden;
      height: 100%;
      display: flex;
      flex-direction: column;
    }

    .thumb-box {
      position: relative;
      width: 100%;
      padding-top: 64%;
      background: #000;
      overflow: hidden;
    }

    .thumb-box img,
    .thumb-box video {
      position: absolute;
      top: 0; left: 0; width: 100%; height: 100%;
      object-fit: cover;
    }

    .hd-badge {
      position: absolute;
      top: 7px; left: 7px;
      background: rgba(255, 0, 60, 0.92);
      color: #fff; font-size: 9px; font-weight: 800;
      padding: 2px 6px; border-radius: 4px; z-index: 2;
    }

    .dur-badge {
      position: absolute;
      bottom: 7px; right: 7px;
      background: rgba(0, 0, 0, 0.85);
      color: #fff; font-size: 11px; font-weight: 700;
      padding: 2px 6px; border-radius: 4px; z-index: 2;
    }

    .play-circle {
      position: absolute;
      top: 50%; left: 50%; transform: translate(-50%, -50%);
      width: 40px; height: 40px; border-radius: 50%;
      background: rgba(255, 0, 43, 0.9);
      box-shadow: 0 0 18px rgba(255, 0, 60, 0.8);
      display: flex; align-items: center; justify-content: center; z-index: 2;
    }
    .play-circle::after {
      content: ""; border-style: solid; border-width: 7px 0 7px 13px;
      border-color: transparent transparent transparent #fff; margin-left: 3px;
    }

    .card-content {
      padding: 9px 10px 11px;
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .card-title {
      font-size: 13px; font-weight: 600; color: #f9fafb; line-height: 1.35;
      display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden;
    }

    .card-meta {
      margin-top: 7px;
      font-size: 11px;
      color: var(--text-muted);
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .view-pill { color: #00e5ff; font-weight: 700; }
    .like-pill { color: #ff4d6d; font-weight: 700; }

    /* 300x250 Banner */
    .ad-section {
      margin: 22px auto;
      padding: 12px 8px;
      background: rgba(255, 255, 255, 0.03);
      border: 1px solid rgba(255, 255, 255, 0.08);
      border-radius: 14px;
      text-align: center;
    }
    .ad-caption { display: block; font-size: 10px; color: #6b7280; letter-spacing: 1.6px; margin-bottom: 8px; }
    .ad-slot-300x250 {
      display: block; width: 300px; height: 250px; margin: 0 auto; overflow: hidden;
      background: #0a0a0e; border-radius: 6px;
    }

    /* Modals */
    .modal-backdrop {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(4, 4, 8, 0.96);
      backdrop-filter: blur(8px);
      z-index: 9999;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      overflow-y: auto;
      padding: 16px 0;
    }

    .admin-modal-box {
      background: #13131b;
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 16px;
      width: 92%;
      max-width: 460px;
      padding: 20px;
      max-height: 90vh;
      overflow-y: auto;
    }

    .modal-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 16px; }
    .btn-ghost {
      background: rgba(255, 255, 255, 0.08);
      border: 1px solid rgba(255, 255, 255, 0.16);
      color: #fff; padding: 6px 12px; border-radius: 8px; font-size: 13px; font-weight: 600; cursor: pointer;
    }

    .admin-switch {
      display: flex; gap: 8px; margin-bottom: 14px;
    }
    .admin-switch button {
      flex: 1; padding: 9px; border-radius: 8px; border: 1px solid #2b2b38;
      background: #0a0a0e; color: #9ca3af; font-weight: 700; cursor: pointer;
    }
    .admin-switch button.active {
      background: linear-gradient(90deg, #ff003c, #0066ff); color: #fff; border-color: transparent;
    }

    .form-group { margin-bottom: 12px; }
    .form-group label { display: block; font-size: 12px; color: var(--text-muted); margin-bottom: 5px; }
    .form-control {
      width: 100%; background: #09090d; border: 1px solid #2b2b38; color: #fff;
      padding: 10px 12px; border-radius: 9px; font-size: 14px; outline: none;
    }
    .btn-gradient {
      width: 100%; background: linear-gradient(90deg, #ff003c, #0066ff);
      border: none; color: #fff; padding: 12px; border-radius: 9px; font-size: 15px; font-weight: 700; cursor: pointer;
    }
    .btn-gradient:disabled { opacity: 0.5; cursor: not-allowed; }
    .progress-bg { width: 100%; height: 8px; background: #22222e; border-radius: 4px; margin-top: 10px; overflow: hidden; display: none; }
    .progress-fill { height: 100%; width: 0%; background: #00ff66; transition: width 0.2s; }

    .admin-item {
      display: flex; justify-content: space-between; align-items: center;
      background: #09090d; padding: 8px 10px; border-radius: 8px; margin-top: 8px; font-size: 12px; gap: 8px;
    }
    .btn-del { background: #dc2626; color: #fff; border: none; padding: 5px 9px; border-radius: 5px; cursor: pointer; }

    /* Player & Photo Viewer */
    .player-top-bar {
      width: 96%; max-width: 980px; padding: 8px 4px 12px;
      display: flex; justify-content: space-between; align-items: center;
    }

    .player-rgb-box {
      width: 96%; max-width: 980px; padding: 3px; border-radius: 14px;
      background: linear-gradient(120deg, #ff003c, #00ff66, #0066ff, #ff003c);
      background-size: 300% 300%;
      animation: rgbFlow 3s linear infinite;
    }

    .player-inner {
      position: relative; width: 100%; aspect-ratio: 16 / 9; background: #000; border-radius: 11px; overflow: hidden;
    }
    video { width: 100%; height: 100%; display: block; background: #000; }

    /* Player Action Bar (Views + Share + WhatsApp) */
    .player-actions-bar {
      width: 96%; max-width: 980px; margin-top: 12px;
      background: #12121a; border: 1px solid rgba(255,255,255,0.1);
      border-radius: 12px; padding: 12px 14px;
      display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 10px;
    }

    .action-btn {
      display: inline-flex; align-items: center; gap: 6px;
      background: rgba(255,255,255,0.08); border: 1px solid rgba(255,255,255,0.15);
      color: #fff; padding: 8px 14px; border-radius: 22px; font-size: 13px; font-weight: 600;
      cursor: pointer; text-decoration: none;
    }
    .share-btn { background: linear-gradient(90deg, #0066ff, #00c6ff); border: none; }
    .wa-btn { background: #25D366; color: #000; border: none; font-weight: 800; }

    /* Photo Viewer & Message Box */
    .photo-viewer-box {
      width: 94%; max-width: 520px; background: #12121a;
      border: 1px solid rgba(255,255,255,0.12); border-radius: 16px; overflow: hidden;
    }
    .photo-view-media { position: relative; width: 100%; max-height: 360px; background: #000; overflow: hidden; }
    .photo-view-media img { width: 100%; max-height: 360px; object-fit: contain; display: block; }
    .photo-details { padding: 14px; }
    .photo-stats {
      display: flex; justify-content: space-between; align-items: center;
      margin-bottom: 10px; padding-bottom: 10px; border-bottom: 1px solid rgba(255,255,255,0.08);
    }

    .msg-list {
      max-height: 130px; overflow-y: auto; margin: 10px 0;
      display: flex; flex-direction: column; gap: 6px;
    }
    .msg-bubble {
      background: #1b1b26; padding: 8px 11px; border-radius: 8px; font-size: 12px; color: #e5e7eb;
    }
    .msg-input-row {
      display: flex; gap: 8px; align-items: center; margin-top: 8px;
    }
    .msg-input-row input { flex: 1; }

    /* Overlays */
    .player-overlay {
      position: absolute; inset: 0; background: rgba(6, 6, 12, 0.9);
      display: flex; flex-direction: column; justify-content: center; align-items: center;
      text-align: center; padding: 18px; z-index: 20;
    }
    .yt-play-btn {
      width: 84px; height: 58px; background: #ff002b; border: none; border-radius: 14px;
      cursor: pointer; display: flex; align-items: center; justify-content: center;
      box-shadow: 0 0 28px rgba(255, 0, 43, 0.75);
    }
    .yt-play-btn::after {
      content: ""; border-style: solid; border-width: 13px 0 13px 24px;
      border-color: transparent transparent transparent #fff; margin-left: 4px;
    }
    .rgb-spinner {
      width: 54px; height: 54px; border: 4px solid rgba(255,255,255,0.12);
      border-top-color: #00ff66; border-right-color: #0066ff; border-bottom-color: #ff003c;
      border-radius: 50%; animation: spin 0.9s linear infinite; margin-bottom: 14px;
    }
    @keyframes spin { to { transform: rotate(360deg); } }
    .btn-action {
      background: linear-gradient(90deg, #ff003c, #0066ff); color: #fff; border: none;
      padding: 12px 24px; border-radius: 30px; font-size: 14px; font-weight: 700; cursor: pointer; margin-top: 12px;
    }
    .btn-unlock-play {
      background: linear-gradient(90deg, #00c853, #00e676); color: #000; border: none;
      padding: 13px 26px; border-radius: 30px; font-size: 15px; font-weight: 800; cursor: pointer; margin-top: 12px;
    }
    .ov-title { font-size: 17px; font-weight: 700; color: #fff; margin-bottom: 6px; }
    .ov-desc { font-size: 13px; color: #d1d5db; max-width: 320px; line-height: 1.5; }
    .hidden { display: none !important; }
  </style>
</head>
<body>

  <header>
    <div class="rgb-top-bar"></div>
    <div class="header-inner">
      <a class="brand" href="?" onclick="resetToAll(event)">
        <div class="brand-icon">▶</div>
        PRIME<span>STREAM</span>
      </a>
      <div class="header-right">
        <input class="search-input" id="searchInput" onkeyup="renderCurrentSection()" placeholder="Search..." type="text" />
        <button class="lock-btn" onclick="openAdminModal()" title="Admin">🔒</button>
      </div>
    </div>
  </header>

  <!-- Navigation Tabs (Videos + Separate Photos Button) -->
  <div class="nav-tabs">
    <button class="tab-pill active" id="tabVideosBtn" onclick="switchMainTab('videos')">🎬 All Videos</button>
    <button class="tab-pill photo-tab" id="tabPhotosBtn" onclick="switchMainTab('photos')">📸 Photos &amp; Community</button>
    <button class="tab-pill hidden" id="showAllSharedBtn" onclick="resetToAll(event)">← Show All Videos</button>
  </div>

  <div class="container">
    <!-- VIDEOS SECTION -->
    <div id="videosSection">
      <div class="section-heading" id="videoTopHeading">Featured Streams</div>
      <div class="video-grid" id="topGrid"></div>

      <!-- 300x250 Banner Ad -->
      <div class="ad-section">
        <span class="ad-caption">SPONSORED ADVERTISEMENT</span>
        <div class="ad-slot-300x250">
          <script type="text/javascript">
            atOptions = {
              'key' : 'c4ea6a433632b18363e9cc5417a4697f',
              'format' : 'iframe',
              'height' : 250,
              'width' : 300,
              'params' : {}
            };
          </script>
          <script data-cfasync="false" src="https://bicea.org/22/c4ea6a433632b18363e9cc5417a4697f" type="text/javascript"></script>
        </div>
      </div>

      <div class="section-heading hidden" id="moreHeading">More Videos</div>
      <div class="video-grid" id="moreGrid"></div>
    </div>

    <!-- PHOTOS SECTION -->
    <div class="hidden" id="photosSection">
      <div class="section-heading">Photos &amp; Posts</div>
      <div class="video-grid" id="photosGrid"></div>
    </div>
  </div>

  <!-- Admin Modal (পাসওয়ার্ড হিন্ট ছাড়া) -->
  <div class="modal-backdrop" id="adminModal">
    <div class="admin-modal-box">
      <div class="modal-head">
        <h3>Admin Access</h3>
        <button class="btn-ghost" onclick="closeAdminModal()">Close</button>
      </div>

      <div id="authScreen">
        <div class="form-group">
          <label>Password</label>
          <input class="form-control" id="adminPassInput" placeholder="Enter Password" type="password" />
        </div>
        <button class="btn-gradient" onclick="verifyAdminPass()">Unlock</button>
      </div>

      <div class="hidden" id="uploadScreen">
        <div class="admin-switch">
          <button class="active" id="swVidBtn" onclick="switchAdminForm('video')">+ Upload Video</button>
          <button id="swPhoBtn" onclick="switchAdminForm('photo')">+ Post Photo</button>
        </div>

        <!-- Upload Video Form -->
        <div id="adminVideoForm">
          <div class="form-group">
            <label>Video Title (English)</label>
            <input class="form-control" id="vidTitleInput" placeholder="Enter video title..." type="text" />
          </div>
          <div class="form-group">
            <label>Select Video from Gallery</label>
            <input accept="video/*" class="form-control" id="vidFileInput" onchange="onSelectGalleryVideo()" type="file" />
          </div>
          <div class="form-group">
            <label>Optional: Custom Thumbnail Image</label>
            <input accept="image/*" class="form-control" id="thumbFileInput" type="file" />
          </div>
          <div class="form-group">
            <label>OR Direct Video URL (.mp4)</label>
            <input class="form-control" id="vidUrlInput" placeholder="https://.../video.mp4" type="text" />
          </div>
          <div class="form-group">
            <label>Starting Views (Demo e.g. 100000 or 1000000)</label>
            <input class="form-control" id="vidViewsInput" type="number" value="100000" />
          </div>
          <div class="form-group">
            <label>Duration</label>
            <input class="form-control" id="vidDurInput" type="text" value="10:00" />
          </div>
          <button class="btn-gradient" id="publishVidBtn" onclick="publishVideo()">Publish Video</button>
        </div>

        <!-- Upload Photo Form -->
        <div class="hidden" id="adminPhotoForm">
          <div class="form-group">
            <label>Select Photo from Gallery</label>
            <input accept="image/*" class="form-control" id="photoFileInput" type="file" />
          </div>
          <div class="form-group">
            <label>Caption / Description</label>
            <textarea class="form-control" id="photoCaptionInput" placeholder="Write caption..." rows="3"></textarea>
          </div>
          <div class="form-group">
            <label>Starting Views</label>
            <input class="form-control" id="photoViewsInput" type="number" value="125000" />
          </div>
          <div class="form-group">
            <label>Starting Likes</label>
            <input class="form-control" id="photoLikesInput" type="number" value="14500" />
          </div>
          <button class="btn-gradient" id="publishPhotoBtn" onclick="publishPhoto()">Publish Photo Post</button>
        </div>

        <div class="progress-bg" id="uploadProgressBg">
          <div class="progress-fill" id="uploadProgressFill"></div>
        </div>
        <p id="uploadStatusMsg" style="font-size:12px; color:#00e5ff; margin-top:8px;"></p>

        <hr style="border-color: rgba(255,255,255,0.1); margin: 16px 0;" />
        <div class="section-heading">Manage Items</div>
        <div id="adminManageList"></div>
      </div>
    </div>
  </div>

  <!-- Video Player Modal -->
  <div class="modal-backdrop" id="playerModal">
    <div class="player-top-bar">
      <span id="playerTitle" style="font-size:14px; font-weight:700; color:#fff; max-width:60%; overflow:hidden; text-overflow:ellipsis; white-space:nowrap;">Streaming</span>
      <div style="display:flex; gap:8px;">
        <button class="btn-ghost" onclick="toggleFullscreen()">Fullscreen</button>
        <button class="btn-ghost" onclick="closePlayer()">✕ Close</button>
      </div>
    </div>

    <div class="player-rgb-box">
      <div class="player-inner" id="playerContainer">
        <video controls controlsList="nodownload" id="mainVideo" playsinline preload="metadata"></video>

        <div class="player-overlay" id="startOverlay">
          <button class="yt-play-btn" onclick="triggerAdGate('video')"></button>
          <p style="margin-top:14px; font-size:14px; font-weight:600;">Tap Play to Watch Stream</p>
        </div>

        <div class="player-overlay hidden" id="midrollOverlay">
          <div class="ov-title">Sponsor Break</div>
          <div class="ov-desc">Visit our sponsor page for 10 seconds to resume the video.</div>
          <button class="btn-action" onclick="triggerAdGate('video')">▶ Continue Watching</button>
        </div>

        <div class="player-overlay hidden" id="verifyOverlay">
          <div class="rgb-spinner" id="verifySpinner"></div>
          <div class="ov-title" id="verifyTitle">Verifying Sponsor Visit...</div>
          <div class="ov-desc" id="verifyDesc">Stay on the sponsor page for 10 full seconds, then return here.</div>
          <button class="btn-action hidden" id="retryAdBtn" onclick="triggerAdGate('video')">↻ Open Sponsor Page (10s Required)</button>
          <button class="btn-unlock-play hidden" id="manualPlayBtn" onclick="manualStartVideo()">✓ Unlocked! Tap to Start Video</button>
        </div>
      </div>
    </div>

    <!-- Video Bottom Action Bar: Exact Views + Share Button + WhatsApp Group -->
    <div class="player-actions-bar">
      <div style="font-size:13px; color:#d1d5db;">
        👁️ <strong id="playerExactViews" style="color:#00e5ff;">0</strong> views
      </div>
      <div style="display:flex; gap:8px; flex-wrap:wrap;">
        <button class="action-btn share-btn" onclick="shareCurrentVideo()">🔗 Share Video</button>
        <a class="action-btn wa-btn" href="https://chat.whatsapp.com/Bng8n7ms8iz6RPHSp7koTs?s=cl&p=a&iam=2" rel="noopener noreferrer" target="_blank">
          <svg fill="currentColor" height="16" viewBox="0 0 24 24" width="16"><path d="M12.031 2c-5.516 0-9.969 4.453-9.969 9.969 0 1.766.469 3.484 1.344 5l-1.406 5.156 5.281-1.375c1.469.797 3.109 1.219 4.75 1.219 5.516 0 9.969-4.453 9.969-9.969s-4.453-10-9.969-10zm5.813 14.125c-.25.703-1.438 1.344-2 1.422-.516.078-1.188.109-1.922-.125-.453-.141-1.031-.344-1.766-.656-3.094-1.328-5.109-4.469-5.266-4.672-.156-.203-1.266-1.688-1.266-3.219s.797-2.281 1.078-2.594c.281-.312.609-.391.813-.391.203 0 .406 0 .594.016.188.016.438-.078.688.531.25.609.859 2.094.938 2.25.078.156.125.344.031.547-.094.203-.141.328-.281.5-.141.172-.297.391-.422.516-.141.141-.281.297-.125.578.156.281.703 1.156 1.516 1.875 1.047.938 1.922 1.234 2.203 1.375.281.141.438.109.609-.078.172-.188.719-.844.906-1.125.188-.281.391-.234.656-.141.266.094 1.688.797 1.969.938.281.141.469.219.547.344.078.125.078.734-.172 1.438z"/></svg>
          WhatsApp Group
        </a>
      </div>
    </div>
  </div>

  <!-- Photo Viewer + Message Modal (10s Ad Unlock -> Photo + Likes + Views + Message + WhatsApp) -->
  <div class="modal-backdrop" id="photoModal">
    <div class="player-top-bar" style="max-width:520px;">
      <span style="font-size:14px; font-weight:700;">Photo Post</span>
      <button class="btn-ghost" onclick="closePhotoModal()">✕ Close</button>
    </div>

    <div class="photo-viewer-box">
      <div class="photo-view-media">
        <img id="pvImage" src="" alt="Photo" />
        <!-- 10s Lock Overlay for Photo -->
        <div class="player-overlay" id="photoAdOverlay">
          <div class="rgb-spinner hidden" id="photoSpinner"></div>
          <div class="ov-title" id="photoOvTitle">Photo Locked</div>
          <div class="ov-desc" id="photoOvDesc">Visit our sponsor page for 10 seconds to view this photo &amp; post messages.</div>
          <button class="btn-action" id="photoUnlockBtn" onclick="triggerAdGate('photo')">🔓 Unlock Photo (10s)</button>
        </div>
      </div>

      <div class="photo-details">
        <div class="photo-stats">
          <span style="font-size:13px; color:#00e5ff; font-weight:700;">👁️ <span id="pvViews">0</span> views</span>
          <button class="action-btn" onclick="likeCurrentPhoto()">❤️ <span id="pvLikes">0</span> Likes</button>
        </div>
        <p id="pvCaption" style="font-size:14px; color:#f3f4f6; line-height:1.45; margin-bottom:10px;"></p>

        <!-- Comments / Messages -->
        <div class="msg-list" id="pvMessages"></div>

        <!-- Message Input + WhatsApp Button Right Beside It -->
        <div class="msg-input-row">
          <input class="form-control" id="pvMsgInput" placeholder="Write a message..." type="text" />
          <button class="btn-ghost" onclick="sendPhotoMessage()" style="background:#ff003c; border:none;">Send</button>
          <a class="action-btn wa-btn" href="https://chat.whatsapp.com/Bng8n7ms8iz6RPHSp7koTs?s=cl&p=a&iam=2" rel="noopener noreferrer" target="_blank" title="Join WhatsApp Group">
            <svg fill="currentColor" height="18" viewBox="0 0 24 24" width="18"><path d="M12.031 2c-5.516 0-9.969 4.453-9.969 9.969 0 1.766.469 3.484 1.344 5l-1.406 5.156 5.281-1.375c1.469.797 3.109 1.219 4.75 1.219 5.516 0 9.969-4.453 9.969-9.969s-4.453-10-9.969-10zm5.813 14.125c-.25.703-1.438 1.344-2 1.422-.516.078-1.188.109-1.922-.125-.453-.141-1.031-.344-1.766-.656-3.094-1.328-5.109-4.469-5.266-4.672-.156-.203-1.266-1.688-1.266-3.219s.797-2.281 1.078-2.594c.281-.312.609-.391.813-.391.203 0 .406 0 .594.016.188.016.438-.078.688.531.25.609.859 2.094.938 2.25.078.156.125.344.031.547-.094.203-.141.328-.281.5-.141.172-.297.391-.422.516-.141.141-.281.297-.125.578.156.281.703 1.156 1.516 1.875 1.047.938 1.922 1.234 2.203 1.375.281.141.438.109.609-.078.172-.188.719-.844.906-1.125.188-.281.391-.234.656-.141.266.094 1.688.797 1.969.938.281.141.469.219.547.344.078.125.078.734-.172 1.438z"/></svg>
          </a>
        </div>
      </div>
    </div>
  </div>

  <script>
    // ======================== কনফিগারেশন ========================
    const ADMIN_PASSWORD = "12345";
    const WHATSAPP_LINK = "https://chat.whatsapp.com/Bng8n7ms8iz6RPHSp7koTs?s=cl&p=a&iam=2";

    const DIRECT_AD_LINKS = [
      "https://full-measure.org/4/a7396f00fed096da8272bf5ce8fa216e",
      "https://full-measure.org/4/034ccc46406bf96b711b07b9112ad8ef",
      "https://full-measure.org/4/9435f693b188894d8df978c98c4f1840",
      "https://full-measure.org/4/a318402f93fd359617a4697f2f3d2d50"
    ];

    const REQUIRED_AD_SECONDS = 10;
    const CLOUDINARY_CLOUD_NAME = "";
    const CLOUDINARY_UPLOAD_PRESET = "";
    const FIREBASE_DB_URL = "";
    // =============================================================

    const DEFAULT_VIDEOS = [
      { id: "v1", title: "Exclusive Ultra HD Stream - Part 1", views: 100240, thumb: "https://images.unsplash.com/photo-1536240478700-b869070f9279?w=500&q=80", src: "https://www.w3schools.com/html/mov_bbb.mp4", duration: "10:00" },
      { id: "v2", title: "Trending Midnight Release - Part 2", views: 254100, thumb: "https://images.unsplash.com/photo-1574267432553-4b4628081c31?w=500&q=80", src: "https://www.w3schools.com/html/mov_bbb.mp4", duration: "05:45" },
      { id: "v3", title: "VIP Premium Collection - Episode 3", views: 340800, thumb: "https://images.unsplash.com/photo-1485846234645-a62644f84728?w=500&q=80", src: "https://www.w3schools.com/html/mov_bbb.mp4", duration: "08:20" },
      { id: "v4", title: "Viral Full Length Stream - Episode 4", views: 1020500, thumb: "https://images.unsplash.com/photo-1518676590629-3dcbd9c5a5c9?w=500&q=80", src: "https://www.w3schools.com/html/mov_bbb.mp4", duration: "09:50" }
    ];

    const DEFAULT_PHOTOS = [
      { id: "p1", caption: "Welcome to our official community gallery! Join WhatsApp for updates.", views: 112400, likes: 15200, image: "https://images.unsplash.com/photo-1517841905240-472988babdf9?w=500&q=80", messages: ["Nice post!", "Joined the group"] },
      { id: "p2", caption: "New HD updates dropping daily. Stay tuned!", views: 245000, likes: 32400, image: "https://images.unsplash.com/photo-1524504388940-b1c1722653e1?w=500&q=80", messages: ["Awesome!"] }
    ];

    let videos = [];
    let photos = [];
    let activeTab = "videos";
    let sharedVideoId = new URLSearchParams(window.location.search).get("v");

    let currentVideo = null;
    let currentPhoto = null;
    let adLinkIndex = 0;
    let midrollMarks = [];
    let triggeredMarks = new Set();
    let capturedThumb = "";

    let adGateMode = "video"; // 'video' or 'photo'
    let adGateActive = false;
    let adClickedAt = 0;
    let adLeftAt = 0;
    let hasLeftTab = false;

    const videoEl = document.getElementById("mainVideo");

    function formatCompact(n) {
      n = Number(n) || 0;
      if (n >= 1000000) return (n / 1000000).toFixed(1).replace(/\.0$/, "") + "M";
      if (n >= 1000) return (n / 1000).toFixed(1).replace(/\.0$/, "") + "K";
      return String(n);
    }

    function openDB() {
      return new Promise((resolve, reject) => {
        const req = indexedDB.open("PrimeStreamV3DB", 1);
        req.onupgradeneeded = (e) => {
          const db = e.target.result;
          if (!db.objectStoreNames.contains("videos")) db.createObjectStore("videos", { keyPath: "id" });
          if (!db.objectStoreNames.contains("photos")) db.createObjectStore("photos", { keyPath: "id" });
        };
        req.onsuccess = (e) => resolve(e.target.result);
        req.onerror = (e) => reject(e);
      });
    }

    async function dbPut(store, item) {
      const db = await openDB();
      return new Promise((resolve) => {
        const tx = db.transaction(store, "readwrite");
        tx.objectStore(store).put(item);
        tx.oncomplete = () => resolve();
      });
    }

    async function dbGetAll(store) {
      const db = await openDB();
      return new Promise((resolve) => {
        const tx = db.transaction(store, "readonly");
        const req = tx.objectStore(store).getAll();
        req.onsuccess = () => resolve((req.result || []).reverse());
      });
    }

    async function dbDelete(store, id) {
      const db = await openDB();
      const tx = db.transaction(store, "readwrite");
      tx.objectStore(store).delete(id);
    }

    async function loadAllData() {
      if (FIREBASE_DB_URL) {
        const base = FIREBASE_DB_URL.replace(/\/$/, "");
        try {
          const [vRes, pRes] = await Promise.all([fetch(`${base}/videos.json`), fetch(`${base}/photos.json`)]);
          const vData = await vRes.json();
          const pData = await pRes.json();
          videos = vData ? Object.keys(vData).map(k => ({ id: k, ...vData[k] })).reverse() : [...DEFAULT_VIDEOS];
          photos = pData ? Object.keys(pData).map(k => ({ id: k, ...pData[k] })).reverse() : [...DEFAULT_PHOTOS];
        } catch (e) {
          videos = [...DEFAULT_VIDEOS];
          photos = [...DEFAULT_PHOTOS];
        }
      } else {
        const locV = (await dbGetAll("videos")).map(v => {
          if (v.blobFile) v.src = URL.createObjectURL(v.blobFile);
          return v;
        });
        const locP = await dbGetAll("photos");
        videos = locV.length ? locV : [...DEFAULT_VIDEOS];
        photos = locP.length ? locP : [...DEFAULT_PHOTOS];
      }

      if (sharedVideoId) {
        const target = videos.find(v => v.id === sharedVideoId);
        if (target) {
          document.getElementById("showAllSharedBtn").classList.remove("hidden");
          document.getElementById("videoTopHeading").innerText = "Shared Video";
        }
      }
      renderCurrentSection();
    }

    function resetToAll(e) {
      if (e) e.preventDefault();
      sharedVideoId = null;
      window.history.replaceState({}, document.title, window.location.pathname);
      document.getElementById("showAllSharedBtn").classList.add("hidden");
      document.getElementById("videoTopHeading").innerText = "Featured Streams";
      switchMainTab("videos");
    }

    function switchMainTab(tab) {
      activeTab = tab;
      document.getElementById("tabVideosBtn").classList.toggle("active", tab === "videos");
      document.getElementById("tabPhotosBtn").classList.toggle("active", tab === "photos");
      document.getElementById("videosSection").classList.toggle("hidden", tab !== "videos");
      document.getElementById("photosSection").classList.toggle("hidden", tab !== "photos");
      renderCurrentSection();
    }

    function renderCurrentSection() {
      const q = document.getElementById("searchInput").value.toLowerCase();
      if (activeTab === "videos") {
        let list = videos.filter(v => v.title.toLowerCase().includes(q));
        if (sharedVideoId) {
          const single = videos.filter(v => v.id === sharedVideoId);
          if (single.length) list = single;
        }
        renderVideos(list);
      } else {
        const list = photos.filter(p => (p.caption || "").toLowerCase().includes(q));
        renderPhotos(list);
      }
    }

    function renderVideos(list) {
      const topGrid = document.getElementById("topGrid");
      const moreGrid = document.getElementById("moreGrid");
      const moreHeading = document.getElementById("moreHeading");
      topGrid.innerHTML = "";
      moreGrid.innerHTML = "";

      list.forEach((vid, i) => {
        const card = document.createElement("div");
        card.className = "rgb-card";
        card.onclick = () => openPlayer(vid);
        const thumbHtml = vid.thumb
          ? `<img src="${vid.thumb}" alt="${vid.title}" onerror="this.style.display='none'" />`
          : `<video muted playsinline preload="metadata" src="${vid.src}#t=1"></video>`;

        card.innerHTML = `
          <div class="card-inner">
            <div class="thumb-box">
              ${thumbHtml}
              <span class="hd-badge">HD</span>
              <div class="play-circle"></div>
              <span class="dur-badge">${vid.duration || "10:00"}</span>
            </div>
            <div class="card-content">
              <div class="card-title">${vid.title}</div>
              <div class="card-meta">
                <span class="view-pill">👁️ ${formatCompact(vid.views)}</span>
                <span>Tap to Play</span>
              </div>
            </div>
          </div>
        `;
        if (i < 4) topGrid.appendChild(card);
        else moreGrid.appendChild(card);
      });

      moreHeading.classList.toggle("hidden", list.length <= 4);
    }

    function renderPhotos(list) {
      const grid = document.getElementById("photosGrid");
      grid.innerHTML = "";
      list.forEach(p => {
        const card = document.createElement("div");
        card.className = "rgb-card";
        card.onclick = () => openPhotoModal(p);
        card.innerHTML = `
          <div class="card-inner">
            <div class="thumb-box">
              <img src="${p.image}" alt="Photo" />
              <span class="hd-badge">PHOTO</span>
            </div>
            <div class="card-content">
              <div class="card-title">${p.caption || "Photo Post"}</div>
              <div class="card-meta">
                <span class="view-pill">👁️ ${formatCompact(p.views)}</span>
                <span class="like-pill">❤️ ${formatCompact(p.likes)}</span>
              </div>
            </div>
          </div>
        `;
        grid.appendChild(card);
      });
    }

    // ======================== ভিডিও প্লেয়ার ও ভিউ বৃদ্ধি ========================
    async function incrementViews(type, item) {
      item.views = (Number(item.views) || 0) + 1;
      if (FIREBASE_DB_URL && !item.id.startsWith("v") && !item.id.startsWith("p")) {
        const folder = type === "video" ? "videos" : "photos";
        fetch(`${FIREBASE_DB_URL.replace(/\/$/, "")}/${folder}/${item.id}/views.json`, {
          method: "PUT", body: JSON.stringify(item.views)
        });
      } else {
        await dbPut(type === "video" ? "videos" : "photos", item);
      }
      renderCurrentSection();
    }

    function openPlayer(vid) {
      currentVideo = vid;
      incrementViews("video", vid);
      document.getElementById("playerTitle").innerText = vid.title;
      document.getElementById("playerExactViews").innerText = Number(vid.views).toLocaleString();

      videoEl.src = vid.src;
      videoEl.load();
      videoEl.currentTime = 0;
      midrollMarks = [];
      triggeredMarks.clear();
      adGateActive = false;

      document.getElementById("startOverlay").classList.remove("hidden");
      document.getElementById("midrollOverlay").classList.add("hidden");
      document.getElementById("verifyOverlay").classList.add("hidden");
      document.getElementById("playerModal").style.display = "flex";
    }

    function shareCurrentVideo() {
      if (!currentVideo) return;
      const shareUrl = `${window.location.origin}${window.location.pathname}?v=${encodeURIComponent(currentVideo.id)}`;
      if (navigator.share) {
        navigator.share({ title: currentVideo.title, url: shareUrl }).catch(() => {});
      } else {
        navigator.clipboard.writeText(shareUrl).then(() => alert("Video Share Link Copied!\n" + shareUrl));
      }
    }

    videoEl.addEventListener("loadedmetadata", () => {
      const d = videoEl.duration;
      midrollMarks = [];
      if (!d || isNaN(d) || d < 30) return;
      if (d <= 180) midrollMarks = [d * 0.5];
      else if (d <= 420) midrollMarks = [d * 0.33, d * 0.66];
      else midrollMarks = [d * 0.25, d * 0.50, d * 0.75];
    });

    videoEl.addEventListener("timeupdate", () => {
      if (adGateActive) return;
      for (let i = 0; i < midrollMarks.length; i++) {
        if (!triggeredMarks.has(i) && videoEl.currentTime >= midrollMarks[i]) {
          triggeredMarks.add(i);
          videoEl.pause();
          document.getElementById("midrollOverlay").classList.remove("hidden");
          break;
        }
      }
    });

    // ======================== ফটো ভিউয়ার ও লাইক/মেসেজ ========================
    function openPhotoModal(p) {
      currentPhoto = p;
      incrementViews("photo", p);
      document.getElementById("pvImage").src = p.image;
      document.getElementById("pvCaption").innerText = p.caption || "";
      document.getElementById("pvViews").innerText = Number(p.views).toLocaleString();
      document.getElementById("pvLikes").innerText = formatCompact(p.likes);

      // আনলক ওভারলে দেখানো
      document.getElementById("photoAdOverlay").classList.remove("hidden");
      document.getElementById("photoSpinner").classList.add("hidden");
      document.getElementById("photoOvTitle").innerText = "Photo Locked";
      document.getElementById("photoOvDesc").innerText = "Visit our sponsor page for 10 seconds to view this photo & post messages.";
      document.getElementById("photoUnlockBtn").classList.remove("hidden");

      renderPhotoMessages();
      document.getElementById("photoModal").style.display = "flex";
    }

    function closePhotoModal() {
      adGateActive = false;
      document.getElementById("photoModal").style.display = "none";
    }

    async function likeCurrentPhoto() {
      if (!currentPhoto) return;
      currentPhoto.likes = (Number(currentPhoto.likes) || 0) + 1;
      document.getElementById("pvLikes").innerText = formatCompact(currentPhoto.likes);
      if (FIREBASE_DB_URL && !currentPhoto.id.startsWith("p")) {
        fetch(`${FIREBASE_DB_URL.replace(/\/$/, "")}/photos/${currentPhoto.id}/likes.json`, {
          method: "PUT", body: JSON.stringify(currentPhoto.likes)
        });
      } else {
        await dbPut("photos", currentPhoto);
      }
      renderCurrentSection();
    }

    function renderPhotoMessages() {
      const box = document.getElementById("pvMessages");
      box.innerHTML = "";
      (currentPhoto.messages || []).forEach(m => {
        const div = document.createElement("div");
        div.className = "msg-bubble";
        div.innerText = m;
        box.appendChild(div);
      });
      box.scrollTop = box.scrollHeight;
    }

    async function sendPhotoMessage() {
      const input = document.getElementById("pvMsgInput");
      const text = input.value.trim();
      if (!text || !currentPhoto) return;
      if (!currentPhoto.messages) currentPhoto.messages = [];
      currentPhoto.messages.push(text);
      input.value = "";
      renderPhotoMessages();
      if (FIREBASE_DB_URL && !currentPhoto.id.startsWith("p")) {
        fetch(`${FIREBASE_DB_URL.replace(/\/$/, "")}/photos/${currentPhoto.id}/messages.json`, {
          method: "PUT", body: JSON.stringify(currentPhoto.messages)
        });
      } else {
        await dbPut("photos", currentPhoto);
      }
    }

    // ======================== ১০ সেকেন্ড স্পন্সর অ্যাড গেট ========================
    function triggerAdGate(mode) {
      adGateMode = mode;
      const link = DIRECT_AD_LINKS[adLinkIndex];
      adLinkIndex = (adLinkIndex + 1) % DIRECT_AD_LINKS.length;

      if (mode === "video") {
        if (videoEl.readyState === 0) videoEl.load();
        document.getElementById("startOverlay").classList.add("hidden");
        document.getElementById("midrollOverlay").classList.add("hidden");
        document.getElementById("verifyOverlay").classList.remove("hidden");
        document.getElementById("verifySpinner").classList.remove("hidden");
        document.getElementById("retryAdBtn").classList.add("hidden");
        document.getElementById("manualPlayBtn").classList.add("hidden");
        document.getElementById("verifyTitle").innerText = "Verifying Sponsor Visit...";
        document.getElementById("verifyDesc").innerText = "Stay on the sponsor page for 10 full seconds, then return here.";
      } else {
        document.getElementById("photoSpinner").classList.remove("hidden");
        document.getElementById("photoUnlockBtn").classList.add("hidden");
        document.getElementById("photoOvTitle").innerText = "Verifying Sponsor Visit...";
        document.getElementById("photoOvDesc").innerText = "Stay on the sponsor page for 10 seconds, then return to unlock photo.";
      }

      adClickedAt = Date.now();
      adLeftAt = Date.now();
      hasLeftTab = false;
      adGateActive = true;

      const win = window.open(link, "_blank");
      if (!win) {
        adGateActive = false;
        if (mode === "video") {
          document.getElementById("verifySpinner").classList.add("hidden");
          document.getElementById("verifyTitle").innerText = "Popup Blocked!";
          document.getElementById("retryAdBtn").classList.remove("hidden");
        } else {
          document.getElementById("photoSpinner").classList.add("hidden");
          document.getElementById("photoOvTitle").innerText = "Popup Blocked!";
          document.getElementById("photoUnlockBtn").classList.remove("hidden");
        }
      }
    }

    function markLeft() {
      if (adGateActive && !hasLeftTab) {
        hasLeftTab = true;
        adLeftAt = Date.now();
      }
    }

    function markReturn() {
      if (!adGateActive) return;
      if (!hasLeftTab && (Date.now() - adClickedAt) < 1200) return;
      const stayed = (Date.now() - adLeftAt) / 1000;
      adGateActive = false;

      if (stayed >= REQUIRED_AD_SECONDS) {
        if (adGateMode === "video") {
          const p = videoEl.play();
          if (p !== undefined) {
            p.then(() => {
              document.getElementById("verifyOverlay").classList.add("hidden");
            }).catch(() => {
              document.getElementById("verifySpinner").classList.add("hidden");
              document.getElementById("verifyTitle").innerText = "Stream Unlocked!";
              document.getElementById("verifyDesc").innerText = "Tap below to start playback.";
              document.getElementById("manualPlayBtn").classList.remove("hidden");
            });
          } else {
            document.getElementById("verifyOverlay").classList.add("hidden");
          }
        } else {
          document.getElementById("photoAdOverlay").classList.add("hidden");
        }
      } else {
        if (adGateMode === "video") {
          document.getElementById("verifySpinner").classList.add("hidden");
          document.getElementById("verifyTitle").innerText = `Returned Early (${Math.floor(stayed)}s / 10s)`;
          document.getElementById("verifyDesc").innerText = "Please stay at least 10 seconds before returning.";
          document.getElementById("retryAdBtn").classList.remove("hidden");
        } else {
          document.getElementById("photoSpinner").classList.add("hidden");
          document.getElementById("photoOvTitle").innerText = `Returned Early (${Math.floor(stayed)}s / 10s)`;
          document.getElementById("photoOvDesc").innerText = "Stay 10 full seconds on the sponsor page to unlock.";
          document.getElementById("photoUnlockBtn").classList.remove("hidden");
        }
      }
    }

    function manualStartVideo() {
      document.getElementById("verifyOverlay").classList.add("hidden");
      videoEl.play();
    }

    document.addEventListener("visibilitychange", () => {
      if (document.hidden) markLeft();
      else markReturn();
    });
    window.addEventListener("blur", markLeft);
    window.addEventListener("focus", markReturn);

    function closePlayer() {
      videoEl.pause();
      videoEl.removeAttribute("src");
      videoEl.load();
      adGateActive = false;
      document.getElementById("playerModal").style.display = "none";
      if (document.fullscreenElement) document.exitFullscreen();
    }

    function toggleFullscreen() {
      const box = document.getElementById("playerContainer");
      if (!document.fullscreenElement) {
        if (box.requestFullscreen) box.requestFullscreen();
        else if (box.webkitRequestFullscreen) box.webkitRequestFullscreen();
      } else {
        document.exitFullscreen();
      }
    }

    // ======================== অ্যাডমিন প্যানেল ========================
    function openAdminModal() { document.getElementById("adminModal").style.display = "flex"; }
    function closeAdminModal() { document.getElementById("adminModal").style.display = "none"; }

    function verifyAdminPass() {
      const input = document.getElementById("adminPassInput");
      if (input.value === ADMIN_PASSWORD) {
        input.value = "";
        document.getElementById("authScreen").classList.add("hidden");
        document.getElementById("uploadScreen").classList.remove("hidden");
        renderAdminManage();
      } else {
        alert("Incorrect Password!");
      }
    }

    function switchAdminForm(type) {
      document.getElementById("swVidBtn").classList.toggle("active", type === "video");
      document.getElementById("swPhoBtn").classList.toggle("active", type === "photo");
      document.getElementById("adminVideoForm").classList.toggle("hidden", type !== "video");
      document.getElementById("adminPhotoForm").classList.toggle("hidden", type !== "photo");
    }

    function onSelectGalleryVideo() {
      const file = document.getElementById("vidFileInput").files[0];
      if (!file) return;
      capturedThumb = "";
      const v = document.createElement("video");
      v.preload = "metadata"; v.muted = true; v.playsInline = true;
      const url = URL.createObjectURL(file);
      v.src = url;
      v.onloadeddata = () => {
        if (v.duration && !isNaN(v.duration)) {
          document.getElementById("vidDurInput").value =
            String(Math.floor(v.duration / 60)).padStart(2, "0") + ":" + String(Math.floor(v.duration % 60)).padStart(2, "0");
        }
        v.currentTime = Math.min(1.5, v.duration / 2 || 0.5);
      };
      v.onseeked = () => {
        try {
          const canvas = document.createElement("canvas");
          canvas.width = 480; canvas.height = 270;
          canvas.getContext("2d").drawImage(v, 0, 0, 480, 270);
          capturedThumb = canvas.toDataURL("image/jpeg", 0.72);
          document.getElementById("uploadStatusMsg").innerText = "Thumbnail captured automatically!";
        } catch (e) {}
        URL.revokeObjectURL(url);
      };
    }

    function readImage(file) {
      return new Promise((resolve) => {
        const r = new FileReader();
        r.onload = () => resolve(r.result);
        r.readAsDataURL(file);
      });
    }

    async function publishVideo() {
      const title = document.getElementById("vidTitleInput").value.trim();
      const file = document.getElementById("vidFileInput").files[0];
      const thumbFile = document.getElementById("thumbFileInput").files[0];
      const directUrl = document.getElementById("vidUrlInput").value.trim();
      const views = Number(document.getElementById("vidViewsInput").value) || 100000;
      const dur = document.getElementById("vidDurInput").value.trim() || "10:00";
      const msg = document.getElementById("uploadStatusMsg");
      const btn = document.getElementById("publishVidBtn");

      if (!title) return alert("Enter video title!");
      if (!file && !directUrl) return alert("Select a video or paste URL!");

      btn.disabled = true;
      let finalSrc = directUrl;
      let finalThumb = capturedThumb || "";
      if (thumbFile) finalThumb = await readImage(thumbFile);

      if (file && CLOUDINARY_CLOUD_NAME && CLOUDINARY_UPLOAD_PRESET) {
        msg.innerText = "Uploading video...";
        document.getElementById("uploadProgressBg").style.display = "block";
        try {
          finalSrc = await uploadCloudinary(file, "video", (pct) => {
            document.getElementById("uploadProgressFill").style.width = pct + "%";
            msg.innerText = `Uploading... ${pct}%`;
          });
          if (!finalThumb) finalThumb = finalSrc.replace(/\.[^/.]+$/, ".jpg");
        } catch (e) {
          btn.disabled = false;
          return alert("Cloud upload failed!");
        }
      }

      if (FIREBASE_DB_URL) {
        await fetch(`${FIREBASE_DB_URL.replace(/\/$/, "")}/videos.json`, {
          method: "POST", headers: { "Content-Type": "application/json" },
          body: JSON.stringify({ title, views, src: finalSrc, thumb: finalThumb, duration: dur })
        });
      } else {
        await dbPut("videos", {
          id: "locv_" + Date.now(), title, views, src: finalSrc,
          blobFile: (!CLOUDINARY_CLOUD_NAME && file) ? file : null, thumb: finalThumb, duration: dur
        });
      }

      msg.innerText = "Video Published!";
      document.getElementById("vidTitleInput").value = "";
      document.getElementById("vidFileInput").value = "";
      document.getElementById("thumbFileInput").value = "";
      document.getElementById("vidUrlInput").value = "";
      capturedThumb = "";
      btn.disabled = false;
      await loadAllData();
      renderAdminManage();
    }

    async function publishPhoto() {
      const file = document.getElementById("photoFileInput").files[0];
      const caption = document.getElementById("photoCaptionInput").value.trim();
      const views = Number(document.getElementById("photoViewsInput").value) || 100000;
      const likes = Number(document.getElementById("photoLikesInput").value) || 12000;
      const btn = document.getElementById("publishPhotoBtn");
      if (!file) return alert("Select a photo from gallery!");

      btn.disabled = true;
      let imageUrl = await readImage(file);
      if (CLOUDINARY_CLOUD_NAME && CLOUDINARY_UPLOAD_PRESET) {
        try {
          imageUrl = await uploadCloudinary(file, "image", () => {});
        } catch (e) {}
      }

      if (FIREBASE_DB_URL) {
        await fetch(`${FIREBASE_DB_URL.replace(/\/$/, "")}/photos.json`, {
          method: "POST", headers: { "Content-Type": "application/json" },
          body: JSON.stringify({ caption, views, likes, image: imageUrl, messages: [] })
        });
      } else {
        await dbPut("photos", { id: "locp_" + Date.now(), caption, views, likes, image: imageUrl, messages: [] });
      }

      document.getElementById("uploadStatusMsg").innerText = "Photo Published!";
      document.getElementById("photoFileInput").value = "";
      document.getElementById("photoCaptionInput").value = "";
      btn.disabled = false;
      await loadAllData();
      renderAdminManage();
    }

    function uploadCloudinary(file, resourceType, onProgress) {
      return new Promise((resolve, reject) => {
        const xhr = new XMLHttpRequest();
        const fd = new FormData();
        fd.append("file", file);
        fd.append("upload_preset", CLOUDINARY_UPLOAD_PRESET);
        xhr.open("POST", `https://api.cloudinary.com/v1_1/${CLOUDINARY_CLOUD_NAME}/${resourceType}/upload`, true);
        xhr.upload.onprogress = (e) => {
          if (e.lengthComputable) onProgress(Math.round((e.loaded / e.total) * 100));
        };
        xhr.onload = () => {
          if (xhr.status === 200) resolve(JSON.parse(xhr.responseText).secure_url);
          else reject(xhr.responseText);
        };
        xhr.onerror = () => reject("Error");
        xhr.send(fd);
      });
    }

    function renderAdminManage() {
      const box = document.getElementById("adminManageList");
      box.innerHTML = "";
      videos.forEach(v => {
        const d = document.createElement("div");
        d.className = "admin-item";
        d.innerHTML = `<span style="overflow:hidden;text-overflow:ellipsis;white-space:nowrap;max-width:75%;">🎬 ${v.title}</span><button class="btn-del" onclick="deleteItem('videos','${v.id}')">Del</button>`;
        box.appendChild(d);
      });
      photos.forEach(p => {
        const d = document.createElement("div");
        d.className = "admin-item";
        d.innerHTML = `<span style="overflow:hidden;text-overflow:ellipsis;white-space:nowrap;max-width:75%;">📸 ${p.caption || "Photo"}</span><button class="btn-del" onclick="deleteItem('photos','${p.id}')">Del</button>`;
        box.appendChild(d);
      });
    }

    async function deleteItem(type, id) {
      if (!confirm("Delete this item?")) return;
      if (FIREBASE_DB_URL && !id.startsWith("v") && !id.startsWith("p")) {
        await fetch(`${FIREBASE_DB_URL.replace(/\/$/, "")}/${type}/${id}.json`, { method: "DELETE" });
      } else {
        await dbDelete(type, id);
      }
      await loadAllData();
      renderAdminManage();
    }

    loadAllData();
  </script>

  <!-- Social Bar Ad Script -->
  <script data-cfasync="false" src="https://bicea.org/14/f79fef48793b37199bc0fe9fac612ff8"></script>
</body>
</html>
