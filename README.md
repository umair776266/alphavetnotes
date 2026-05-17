<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>AlphaVet Nova | LUAWMS DVM Learning Hub</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
  <script src="https://www.gstatic.com/firebasejs/10.8.0/firebase-app-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/10.8.0/firebase-database-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/10.8.0/firebase-auth-compat.js"></script>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      font-family: 'Inter', sans-serif;
      background: #f0f2f5;
      color: #1a1a2e;
      transition: all 0.3s;
    }
    body.dark-mode {
      background: #18191a;
      color: #e4e6eb;
    }
    .container { max-width: 1200px; margin: 0 auto; padding: 0 20px; }
    .navbar {
      background: white;
      position: sticky;
      top: 0;
      z-index: 100;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
      padding: 12px 0;
    }
    body.dark-mode .navbar { background: #242526; }
    .nav-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 15px;
    }
    .logo h1 { font-size: 1.4rem; background: linear-gradient(135deg, #0B5E3A, #1B8C4A); -webkit-background-clip: text; background-clip: text; color: transparent; }
    .logo p { font-size: 0.7rem; color: #65676b; }
    .search-bar { flex: 1; max-width: 300px; position: relative; }
    .search-bar input {
      width: 100%;
      padding: 10px 15px 10px 40px;
      border-radius: 40px;
      border: none;
      background: #f0f2f5;
    }
    .search-bar i { position: absolute; left: 15px; top: 12px; color: #65676b; }
    .nav-icons { display: flex; gap: 20px; align-items: center; }
    .nav-icons i, .nav-icons .nav-btn { font-size: 1.3rem; cursor: pointer; color: #65676b; }
    .nav-icons i:hover { color: #1B8C4A; }
    .avatar {
      width: 40px;
      height: 40px;
      background: #1B8C4A;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      color: white;
    }
    .create-post {
      background: white;
      border-radius: 12px;
      padding: 16px;
      margin-bottom: 20px;
    }
    body.dark-mode .create-post { background: #242526; }
    .post-input { display: flex; gap: 12px; align-items: center; }
    .post-input input {
      flex: 1;
      padding: 12px 16px;
      border-radius: 40px;
      border: none;
      background: #f0f2f5;
    }
    .post-actions {
      display: flex;
      gap: 12px;
      margin-top: 12px;
      padding-top: 12px;
      border-top: 1px solid #e4e6eb;
    }
    .post-action-btn {
      flex: 1;
      padding: 8px;
      border-radius: 8px;
      background: none;
      border: none;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      color: #65676b;
    }
    .post-card {
      background: white;
      border-radius: 12px;
      margin-bottom: 16px;
      overflow: hidden;
    }
    body.dark-mode .post-card { background: #242526; }
    .post-header { display: flex; gap: 12px; padding: 12px 16px; }
    .post-media { width: 100%; max-height: 400px; object-fit: contain; cursor: pointer; }
    .post-stats {
      display: flex;
      padding: 8px 16px;
      border-top: 1px solid #e4e6eb;
      gap: 16px;
      font-size: 0.8rem;
    }
    .post-buttons { display: flex; padding: 4px 0; }
    .post-btn {
      flex: 1;
      padding: 8px;
      background: none;
      border: none;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      border-radius: 8px;
    }
    .post-btn:hover { background: #f0f2f5; }
    .post-btn.liked { color: #1B8C4A; }
    .dashboard-stats {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 20px;
      margin-bottom: 30px;
    }
    .stat-card {
      background: white;
      border-radius: 16px;
      padding: 20px;
      text-align: center;
    }
    body.dark-mode .stat-card { background: #242526; }
    .stat-number { font-size: 2rem; font-weight: 800; color: #1B8C4A; }
    .badges-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
      gap: 15px;
      margin-top: 15px;
    }
    .badge-card {
      background: white;
      border-radius: 12px;
      padding: 15px;
      text-align: center;
    }
    body.dark-mode .badge-card { background: #242526; }
    .groups-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
      gap: 20px;
      margin-top: 20px;
    }
    .group-card {
      background: white;
      border-radius: 16px;
      padding: 20px;
      cursor: pointer;
    }
    body.dark-mode .group-card { background: #242526; }
    .modal {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(0,0,0,0.8);
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 1000;
      visibility: hidden;
      opacity: 0;
      transition: 0.2s;
    }
    .modal.active { visibility: visible; opacity: 1; }
    .modal-content {
      background: white;
      border-radius: 16px;
      width: 90%;
      max-width: 500px;
      padding: 24px;
    }
    body.dark-mode .modal-content { background: #242526; }
    .btn-primary {
      background: #1B8C4A;
      color: white;
      border: none;
      padding: 10px 20px;
      border-radius: 8px;
      cursor: pointer;
      font-weight: 600;
    }
    .btn-outline {
      background: transparent;
      border: 1px solid #1B8C4A;
      padding: 8px 16px;
      border-radius: 8px;
      cursor: pointer;
    }
    .toast {
      position: fixed;
      bottom: 20px;
      right: 20px;
      background: #1B8C4A;
      color: white;
      padding: 12px 20px;
      border-radius: 40px;
      z-index: 1002;
      display: none;
    }
    .progress-bar-container {
      background: #e4e6eb;
      border-radius: 10px;
      height: 10px;
      overflow: hidden;
      margin: 10px 0;
    }
    .progress-fill {
      background: linear-gradient(90deg, #0B5E3A, #1B8C4A);
      height: 100%;
      border-radius: 10px;
      transition: width 0.5s;
    }
    footer { text-align: center; padding: 30px; background: white; margin-top: 40px; }
    body.dark-mode footer { background: #242526; }
    @media (max-width: 768px) {
      .nav-inner { flex-direction: column; }
      .search-bar { max-width: 100%; }
    }
  </style>
</head>
<body>

<div id="toast" class="toast"></div>

<!-- Auth Modal -->
<div id="authModal" class="modal">
  <div class="modal-content">
    <h3><i class="fas fa-graduation-cap"></i> LUAWMS Student Login</h3>
    <input type="email" id="authEmail" placeholder="University Email" style="width:100%; margin:12px 0; padding:12px; border-radius:8px;">
    <input type="password" id="authPass" placeholder="Password" style="width:100%; margin:12px 0; padding:12px; border-radius:8px;">
    <button id="doLoginBtn" class="btn-primary" style="width:100%;">Login / Register</button>
    <p style="margin-top:12px; font-size:0.8rem;">Use any email to demo</p>
  </div>
</div>

<!-- Create Post Modal -->
<div id="createPostModal" class="modal">
  <div class="modal-content">
    <h3>Create Post</h3>
    <textarea id="postCaption" rows="3" placeholder="Share your study notes..." style="width:100%; margin:12px 0; padding:12px; border-radius:8px;"></textarea>
    <select id="postSemester" style="width:100%; margin:12px 0; padding:12px; border-radius:8px;">
      <option value="">Select Semester</option>
      <option>Semester 1</option><option>Semester 2</option><option>Semester 3</option>
      <option>Semester 4</option><option>Semester 5</option><option>Semester 6</option>
      <option>Semester 7</option><option>Semester 8</option><option>Semester 9</option>
      <option>Semester 10</option>
    </select>
    <select id="postSubject" style="width:100%; margin:12px 0; padding:12px; border-radius:8px;">
      <option value="">Select Subject</option>
    </select>
    <div id="fileDropArea" style="border:2px dashed #1B8C4A; border-radius:12px; padding:30px; text-align:center; cursor:pointer; margin:12px 0;">
      <i class="fas fa-cloud-upload-alt" style="font-size:2rem;"></i>
      <p>Click or drag image/PDF</p>
      <small>📦 Stored on GitHub (Free & Unlimited)</small>
    </div>
    <input type="file" id="postFile" accept="image/*,application/pdf" style="display:none;">
    <div id="filePreview"></div>
    <div id="uploadProgress" class="progress-bar-container" style="display:none;">
      <div class="progress-fill" id="uploadProgressFill" style="width:0%"></div>
    </div>
    <button id="submitPostBtn" class="btn-primary" style="width:100%; margin-top:12px;">Post to GitHub</button>
  </div>
</div>

<!-- Group Modal -->
<div id="groupModal" class="modal">
  <div class="modal-content">
    <h3 id="groupModalTitle">Study Group</h3>
    <div id="groupMessages" style="height:300px; overflow-y:auto; margin:16px 0; padding:12px; background:#f0f2f5; border-radius:12px;"></div>
    <div style="display:flex; gap:8px;">
      <input type="text" id="groupMessageInput" placeholder="Type a message..." style="flex:1; padding:10px; border-radius:20px;">
      <button id="sendGroupMessage" class="btn-primary">Send</button>
    </div>
  </div>
</div>

<!-- Navbar -->
<header class="navbar">
  <div class="nav-inner">
    <div class="logo">
      <h1>🐾 AlphaVet Nova</h1>
      <p>GitHub Storage | LUAWMS DVM</p>
    </div>
    <div class="search-bar">
      <i class="fas fa-search"></i>
      <input type="text" id="globalSearch" placeholder="Search notes...">
    </div>
    <div class="nav-icons">
      <i class="fas fa-home" data-nav="feed"></i>
      <i class="fas fa-chart-line" data-nav="dashboard"></i>
      <i class="fas fa-trophy" data-nav="badges"></i>
      <i class="fas fa-users" data-nav="groups"></i>
      <i class="fas fa-book" data-nav="curriculum"></i>
      <i class="fas fa-robot" data-nav="ai"></i>
      <i class="fas fa-moon" id="darkModeToggle"></i>
      <button id="userBtn" class="nav-btn" style="background:none; border:none;"><i class="fas fa-user-circle"></i></button>
    </div>
  </div>
</header>

<main>
  <div id="feedSection">
    <div class="container" style="padding: 20px 0;">
      <div class="create-post">
        <div class="post-input">
          <div class="avatar"><i class="fas fa-user"></i></div>
          <input type="text" id="openPostModal" placeholder="Share your study notes...">
        </div>
        <div class="post-actions">
          <button class="post-action-btn" id="photoPostBtn"><i class="fas fa-image" style="color:#45bd62;"></i> Photo</button>
          <button class="post-action-btn" id="pdfPostBtn"><i class="fas fa-file-pdf" style="color:#e42645;"></i> PDF</button>
        </div>
      </div>
      <div id="feedPosts"></div>
    </div>
  </div>

  <div id="dashboardSection" style="display:none;">
    <div class="container" style="padding: 20px 0;">
      <h2>📊 Your Dashboard</h2>
      <div class="dashboard-stats" id="dashboardStats"></div>
      <div class="stat-card"><h3>📚 Semester Progress</h3><div class="progress-bar-container"><div class="progress-fill" id="semesterProgressFill" style="width:0%"></div></div><p id="semesterProgressText">0% Complete</p></div>
      <div class="stat-card"><h3>📖 Recent Activity</h3><div id="recentActivity"></div></div>
    </div>
  </div>

  <div id="badgesSection" style="display:none;">
    <div class="container" style="padding: 20px 0;">
      <h2>🏅 Your Achievements</h2>
      <div class="badges-grid" id="badgesGrid"></div>
    </div>
  </div>

  <div id="groupsSection" style="display:none;">
    <div class="container" style="padding: 20px 0;">
      <div style="display:flex; justify-content:space-between; margin-bottom:20px;">
        <h2>👥 Study Groups</h2>
        <button class="btn-primary" id="createGroupBtn"><i class="fas fa-plus"></i> Create Group</button>
      </div>
      <div class="groups-grid" id="groupsGrid"></div>
    </div>
  </div>

  <div id="curriculumSection" style="display:none;">
    <div class="container" style="padding: 20px 0;">
      <h2>📚 HEC DVM Curriculum</h2>
      <div id="semesterGrid"></div>
    </div>
  </div>

  <div id="aiSection" style="display:none;">
    <div class="container" style="padding: 20px 0;">
      <div style="background:white; border-radius:16px; padding:20px;">
        <h3><i class="fas fa-robot"></i> VetMind AI</h3>
        <div id="chatMessages" style="height:400px; overflow-y:auto; margin:16px 0; padding:16px; background:#f0f2f5; border-radius:12px;"></div>
        <div style="display:flex; gap:12px;">
          <input type="text" id="chatInput" placeholder="Ask about veterinary medicine..." style="flex:1; padding:12px; border-radius:24px;">
          <button id="sendChat" class="btn-primary">Send</button>
        </div>
      </div>
    </div>
  </div>
</main>

<footer>
  <p>Lasbela University of Agriculture, Water & Marine Sciences | HEC DVM Curriculum</p>
  <p>📦 All notes stored securely on GitHub | Free for students</p>
</footer>

<script>
  // ========== FIREBASE CONFIG ==========
  const firebaseConfig = {
    apiKey: "AIzaSyDxNTHeAM_I0Hq6uO5VzAgMyoEuzz9cKoE",
    authDomain: "alphavet-nova-international.firebaseapp.com",
    projectId: "alphavet-nova-international",
    databaseURL: "https://alphavet-nova-international-default-rtdb.asia-southeast1.firebasedatabase.app",
    storageBucket: "alphavet-nova-international.firebasestorage.app",
    messagingSenderId: "216053413525",
    appId: "1:216053413525:web:ccd48a958dd345414a0d9c"
  };
  
  firebase.initializeApp(firebaseConfig);
  const database = firebase.database();
  const auth = firebase.auth();
  
  // ========== GITHUB CONFIG (YOUR DETAILS - ALREADY FILLED) ==========
  const GITHUB_USERNAME = "umair776266";
  const GITHUB_REPO = "alphavetnotes";
  const GITHUB_TOKEN = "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";
  
  // ========== CURRICULUM DATA ==========
  const curriculum = {
    "Semester 1": ["Veterinary Anatomy - I", "General Veterinary Histology", "Veterinary Physiology - I", "Biochemistry", "Mathematics", "English - I"],
    "Semester 2": ["Veterinary Anatomy - II", "Systemic Histology & Embryology", "Veterinary Physiology - II", "English - II", "General Veterinary Microbiology", "Introduction to Poultry Production", "Fundamentals of Livestock Production", "Pakistan Studies"],
    "Semester 3": ["Principles of Animal Nutrition", "General & Systemic Pharmacology", "General Veterinary Pathology", "General Parasitology & Protozoology", "Veterinary Immunology", "Anthropology", "Molecular Biology", "Lab & Zoo Animal Management"],
    "Semester 4": ["Livestock Feed Resources", "Veterinary Chemotherapy & Toxicology", "Veterinary Bacteriology & Mycology", "Systemic Veterinary Pathology", "Veterinary Helminthology", "Livestock Extension Education", "Animal Breeding & Genetics - I"],
    "Semester 5": ["Poultry Nutrition & Feed Technology", "Animal Breeding & Genetics - II", "Veterinary Clinical Pathology", "Veterinary Entomology & Acarology", "Veterinary Virology", "Veterinary Reproductive Physiology", "General & Systemic Veterinary Medicine", "Islamic Studies/Ethics"],
    "Semester 6": ["Zoonoses & Food Safety", "Principles of Dairy Production", "Reproductive Biotechnology", "Veterinary Preventive Medicine - I", "Meat Inspection & Necropsy", "Diagnostic Imaging", "Medicine Clinic - I", "Surgery Clinic - I", "Theriogenology Clinic - I"],
    "Semester 7": ["Beef & Mutton Production", "Veterinary Preventive Medicine - II", "Anaesthesiology & Intensive Care", "Obstetrics & Genital Diseases", "Commercial Poultry Production", "Bio-statistics", "Medicine Clinic - II", "Surgery Clinic - II", "Theriogenology Clinic - II"],
    "Semester 8": ["Breeder & Hatchery Management", "Veterinary Epidemiology & Public Health", "Small Animal Surgery", "Fisheries & Aquaculture", "Medicine Clinic - III", "Surgery Clinic - III", "Theriogenology Clinic - III"],
    "Semester 9": ["Animal Welfare & Ethics", "Dairy Technology", "Poultry Pathology", "Large Animal Surgery & Shoeing", "Medicine Clinic - IV", "Surgery Clinic - IV", "Theriogenology Clinic - IV"],
    "Semester 10": ["English - III (Technical Writing)", "Livestock Economics & Business Management", "INTERNSHIP"]
  };
  
  const badges = [
    { id: "contributor", name: "Top Contributor", icon: "📤", requirement: "Upload 5 notes" },
    { id: "active", name: "Active Member", icon: "🔥", requirement: "7 days active" },
    { id: "helper", name: "Helping Hand", icon: "🤝", requirement: "10 comments" }
  ];
  
  let posts = [];
  let groups = [];
  let currentUser = null;
  let currentFile = null;
  let userProgress = { posts: 0, comments: 0, activity: [], badges: [] };
  
  function showToast(msg) {
    const toast = document.getElementById('toast');
    toast.textContent = msg;
    toast.style.display = 'block';
    setTimeout(() => toast.style.display = 'none', 3000);
  }
  
  // Upload to GitHub
  async function uploadToGitHub(file) {
    return new Promise((resolve, reject) => {
      const reader = new FileReader();
      reader.onload = async function(e) {
        const base64Content = e.target.result.split(',')[1];
        const fileName = `${Date.now()}_${file.name}`;
        const path = `uploads/${fileName}`;
        
        const url = `https://api.github.com/repos/${GITHUB_USERNAME}/${GITHUB_REPO}/contents/${path}`;
        
        try {
          const response = await fetch(url, {
            method: 'PUT',
            headers: {
              'Authorization': `token ${GITHUB_TOKEN}`,
              'Content-Type': 'application/json'
            },
            body: JSON.stringify({
              message: `Upload ${fileName}`,
              content: base64Content,
              branch: 'main'
            })
          });
          
          if (response.ok) {
            const data = await response.json();
            const rawUrl = `https://raw.githubusercontent.com/${GITHUB_USERNAME}/${GITHUB_REPO}/main/${path}`;
            resolve(rawUrl);
          } else {
            const error = await response.json();
            reject(new Error(error.message || 'GitHub upload failed'));
          }
        } catch (error) {
          reject(error);
        }
      };
      reader.readAsDataURL(file);
    });
  }
  
  function updateSubjects(semester) {
    const select = document.getElementById('postSubject');
    if (curriculum[semester]) {
      select.innerHTML = '<option value="">Select Subject</option>' + curriculum[semester].map(s => `<option value="${s}">${s}</option>`).join('');
    }
  }
  
  function renderDashboard() {
    if (!currentUser) return;
    const postsCount = posts.filter(p => p.authorEmail === currentUser.email).length;
    const commentsCount = posts.reduce((sum, p) => sum + (p.comments?.filter(c => c.userEmail === currentUser.email).length || 0), 0);
    
    document.getElementById('dashboardStats').innerHTML = `
      <div class="stat-card"><div class="stat-number">${postsCount}</div><div class="stat-label">Your Posts</div></div>
      <div class="stat-card"><div class="stat-number">${commentsCount}</div><div class="stat-label">Comments</div></div>
      <div class="stat-card"><div class="stat-number">${userProgress.badges.length}</div><div class="stat-label">Badges</div></div>
    `;
    
    let totalSubjects = 0, completed = 0;
    Object.keys(curriculum).forEach(sem => {
      curriculum[sem].forEach(() => {
        totalSubjects++;
        if (posts.some(p => p.semester === sem && p.authorEmail === currentUser.email)) completed++;
      });
    });
    const percent = totalSubjects > 0 ? (completed / totalSubjects * 100).toFixed(0) : 0;
    document.getElementById('semesterProgressFill').style.width = percent + '%';
    document.getElementById('semesterProgressText').textContent = percent + '% Complete';
    
    document.getElementById('recentActivity').innerHTML = userProgress.activity.slice(-5).reverse().map(a => `<div style="padding:8px 0; border-bottom:1px solid #e4e6eb;">📖 ${a}</div>`).join('');
  }
  
  function renderBadges() {
    const grid = document.getElementById('badgesGrid');
    grid.innerHTML = badges.map(b => {
      const earned = userProgress.badges.includes(b.id);
      return `<div class="badge-card"><div style="font-size:2rem;">${b.icon}</div><h4>${b.name}</h4><p>${earned ? '✓ Earned' : b.requirement}</p></div>`;
    }).join('');
  }
  
  function checkBadges() {
    const postsCount = posts.filter(p => p.authorEmail === currentUser?.email).length;
    if (postsCount >= 5 && !userProgress.badges.includes('contributor')) {
      userProgress.badges.push('contributor');
      showToast('🏅 New Badge: Top Contributor!');
    }
    localStorage.setItem(`progress_${currentUser?.email}`, JSON.stringify(userProgress));
  }
  
  function renderGroups() {
    const grid = document.getElementById('groupsGrid');
    grid.innerHTML = groups.map(g => `<div class="group-card" onclick="openGroup('${g.id}')"><div class="avatar" style="margin-bottom:12px;"><i class="fas fa-users"></i></div><h4>${g.name}</h4><p>${g.members?.length || 0} members</p></div>`).join('');
  }
  
  window.openGroup = (groupId) => {
    const group = groups.find(g => g.id === groupId);
    if (group) {
      currentGroup = group;
      document.getElementById('groupModalTitle').textContent = `💬 ${group.name}`;
      const container = document.getElementById('groupMessages');
      container.innerHTML = (group.messages || []).map(m => `<div><strong>${m.user}</strong>: ${m.text}</div>`).join('');
      document.getElementById('groupModal').classList.add('active');
    }
  };
  
  document.getElementById('sendGroupMessage')?.addEventListener('click', async () => {
    const input = document.getElementById('groupMessageInput');
    const text = input.value.trim();
    if (text && currentGroup && currentUser) {
      currentGroup.messages = currentGroup.messages || [];
      currentGroup.messages.push({ user: currentUser.email.split('@')[0], text, time: Date.now() });
      await database.ref(`groups/${currentGroup.id}`).update({ messages: currentGroup.messages });
      document.getElementById('groupMessages').innerHTML = currentGroup.messages.map(m => `<div><strong>${m.user}</strong>: ${m.text}</div>`).join('');
      input.value = '';
    }
  });
  
  document.getElementById('createGroupBtn')?.addEventListener('click', () => {
    const name = prompt("Enter group name:");
    if (name && currentUser) {
      const newGroup = { id: Date.now().toString(), name, members: [currentUser.email], messages: [] };
      groups.push(newGroup);
      database.ref(`groups/${newGroup.id}`).set(newGroup);
      renderGroups();
      showToast(`Group "${name}" created!`);
    }
  });
  
  document.getElementById('submitPostBtn')?.addEventListener('click', async () => {
    const caption = document.getElementById('postCaption').value.trim();
    const semester = document.getElementById('postSemester').value;
    const subject = document.getElementById('postSubject').value;
    const file = currentFile;
    
    if (!caption && !file) { showToast("Add text or a file"); return; }
    if (!semester) { showToast("Select semester"); return; }
    if (!subject) { showToast("Select subject"); return; }
    if (!currentUser) { showToast("Please login first"); return; }
    
    const progressDiv = document.getElementById('uploadProgress');
    let fileUrl = null;
    let fileType = null;
    
    if (file) {
      progressDiv.style.display = 'block';
      try {
        showToast("Uploading to GitHub...");
        fileUrl = await uploadToGitHub(file);
        fileType = file.type.startsWith('image/') ? 'image' : 'pdf';
        progressDiv.style.display = 'none';
        showToast("Uploaded to GitHub successfully!");
      } catch (error) {
        showToast("Upload failed: " + error.message);
        progressDiv.style.display = 'none';
        return;
      }
    }
    
    const newPost = {
      id: Date.now().toString(),
      caption, semester, subject, fileUrl, fileType,
      author: currentUser.email.split('@')[0],
      authorEmail: currentUser.email,
      likes: [], comments: [], bookmarks: 0,
      createdAt: new Date().toISOString()
    };
    
    posts.unshift(newPost);
    await database.ref(`posts/${newPost.id}`).set(newPost);
    
    userProgress.activity.push(`Posted: ${caption.substring(0,50)}`);
    userProgress.posts = (userProgress.posts || 0) + 1;
    localStorage.setItem(`progress_${currentUser.email}`, JSON.stringify(userProgress));
    
    document.getElementById('postCaption').value = '';
    document.getElementById('postSemester').value = '';
    document.getElementById('postSubject').innerHTML = '<option value="">Select Subject</option>';
    document.getElementById('filePreview').innerHTML = '';
    currentFile = null;
    document.getElementById('createPostModal').classList.remove('active');
    renderFeed();
    checkBadges();
    showToast("Post published to GitHub!");
  });
  
  window.likePost = (postId) => {
    if (!currentUser) { showToast("Login to like"); return; }
    const post = posts.find(p => p.id === postId);
    if (post) {
      if (post.likes.includes(currentUser.email)) {
        post.likes = post.likes.filter(e => e !== currentUser.email);
      } else {
        post.likes.push(currentUser.email);
      }
      database.ref(`posts/${postId}`).update({ likes: post.likes });
      renderFeed();
    }
  };
  
  window.addComment = (postId) => {
    const input = document.getElementById(`comment-input-${postId}`);
    const text = input.value.trim();
    if (!text || !currentUser) return;
    const post = posts.find(p => p.id === postId);
    if (post) {
      post.comments.push({ user: currentUser.email.split('@')[0], userEmail: currentUser.email, text, time: Date.now() });
      database.ref(`posts/${postId}`).update({ comments: post.comments });
      input.value = '';
      userProgress.comments++;
      localStorage.setItem(`progress_${currentUser.email}`, JSON.stringify(userProgress));
      renderFeed();
    }
  };
  
  function renderFeed() {
    const container = document.getElementById('feedPosts');
    const searchTerm = document.getElementById('globalSearch')?.value.toLowerCase() || '';
    let filtered = posts;
    if (searchTerm) {
      filtered = posts.filter(p => p.caption?.toLowerCase().includes(searchTerm) || p.subject?.toLowerCase().includes(searchTerm));
    }
    if (filtered.length === 0) { 
      container.innerHTML = '<div style="text-align:center; padding:40px;">📚 No posts yet. Be the first to share your study notes!</div>'; 
      return; 
    }
    
    container.innerHTML = filtered.map(post => `
      <div class="post-card">
        <div class="post-header">
          <div class="avatar"><i class="fas fa-user-graduate"></i></div>
          <div>
            <div class="post-author">${post.author}</div>
            <div class="post-meta">${new Date(post.createdAt).toLocaleDateString()} • ${post.semester} • ${post.subject}</div>
          </div>
        </div>
        ${post.caption ? `<div style="padding:0 16px 12px 16px;">${post.caption}</div>` : ''}
        ${post.fileUrl && post.fileType === 'image' ? `<img src="${post.fileUrl}" class="post-media" onclick="window.open('${post.fileUrl}','_blank')">` : ''}
        ${post.fileUrl && post.fileType === 'pdf' ? `<div style="padding:16px; text-align:center;"><i class="fas fa-file-pdf" style="font-size:2rem; color:#e42645;"></i><p>📄 PDF Document</p><button class="btn-outline" onclick="window.open('${post.fileUrl}','_blank')">Open PDF</button></div>` : ''}
        <div class="post-stats">
          <span><i class="fas fa-thumbs-up"></i> ${post.likes.length}</span>
          <span><i class="fas fa-comment"></i> ${post.comments.length}</span>
        </div>
        <div class="post-buttons">
          <button class="post-btn ${post.likes.includes(currentUser?.email) ? 'liked' : ''}" onclick="likePost('${post.id}')"><i class="fas fa-thumbs-up"></i> Like</button>
          <button class="post-btn" onclick="document.getElementById('comment-input-${post.id}').focus()"><i class="fas fa-comment"></i> Comment</button>
          <button class="post-btn" onclick="window.open('https://wa.me/?text=Check this study note: ${encodeURIComponent(post.caption || 'Study Material')} on AlphaVet Nova!','_blank')"><i class="fab fa-whatsapp"></i> Share</button>
        </div>
        <div style="padding:12px 16px; border-top:1px solid #e4e6eb;">
          <div style="display:flex; gap:8px;">
            <input type="text" id="comment-input-${post.id}" placeholder="Write a comment..." style="flex:1; padding:8px; border-radius:20px; border:1px solid #ddd;">
            <button class="btn-primary" style="padding:8px 16px;" onclick="addComment('${post.id}')">Post</button>
          </div>
          ${post.comments.slice(-3).map(c => `<div style="margin-top:8px; font-size:0.8rem;"><strong>${c.user}</strong>: ${c.text}</div>`).join('')}
        </div>
      </div>
    `).join('');
  }
  
  function renderSemesterGrid() {
    const grid = document.getElementById('semesterGrid');
    grid.innerHTML = Object.keys(curriculum).map(sem => `
      <div style="background:white; border-radius:12px; margin-bottom:16px; overflow:hidden;">
        <div style="background:#1B8C4A; color:white; padding:12px 16px; font-weight:bold;">📚 ${sem}</div>
        <div style="padding:12px;">
          ${curriculum[sem].map(sub => `<div style="padding:8px; border-bottom:1px solid #eee;">${sub}</div>`).join('')}
        </div>
      </div>
    `).join('');
  }
  
  function getAIResponse(q) {
    const lq = q.toLowerCase();
    if (lq.includes("parvo")) return "🐕 Canine Parvovirus: Highly contagious viral disease. Symptoms: bloody diarrhea, vomiting, lethargy. Vaccination at 6-8 weeks is essential. Treatment: supportive care, fluids, antiemetics.";
    if (lq.includes("mastitis")) return "🐄 Bovine Mastitis: Inflammation of the udder. Causes: bacteria (E.coli, Staphylococcus, Streptococcus). Treatment: antibiotics, anti-inflammatory drugs, frequent milking, proper hygiene.";
    if (lq.includes("fmd") || lq.includes("foot and mouth")) return "🐄 Foot and Mouth Disease (FMD): Highly contagious viral disease of cloven-hoofed animals. Symptoms: fever, blisters on mouth and feet. Vaccination and quarantine are key control measures.";
    if (lq.includes("anthrax")) return "⚠️ Anthrax: Caused by Bacillus anthracis. Zoonotic! Symptoms: sudden death, bloody discharge from orifices. DO NOT open carcass. Report immediately to veterinary authorities.";
    if (lq.includes("brucellosis")) return "🦠 Brucellosis: Bacterial disease causing abortion in animals. Zoonotic (undulant fever in humans). Test and cull programs. Vaccination with Strain 19 in calves.";
    if (lq.includes("ketosis")) return "🐄 Ketosis (Acetonemia): Common in high-producing dairy cows. Symptoms: decreased appetite, weight loss, sweet breath odor. Treatment: propylene glycol, dextrose IV, glucocorticoids.";
    return "🩺 Welcome to VetMind AI! I can help you with:\n• Canine Parvovirus\n• Bovine Mastitis\n• Foot and Mouth Disease (FMD)\n• Anthrax\n• Brucellosis\n• Ketosis\n• Bloat\n• And any other DVM topic!\n\nWhat would you like to learn about?";
  }
  
  function addMessage(role, text) {
    const container = document.getElementById('chatMessages');
    const div = document.createElement('div');
    div.innerHTML = `<div style="background:${role === 'user' ? '#1B8C4A' : '#e8f5e9'}; color:${role === 'user' ? 'white' : '#1a1a2e'}; border-radius:16px; padding:10px 14px; margin:8px 0; max-width:85%;">${text}</div>`;
    container.appendChild(div);
    container.scrollTop = container.scrollHeight;
  }
  
  document.getElementById('sendChat')?.addEventListener('click', () => {
    const input = document.getElementById('chatInput');
    const q = input.value.trim();
    if (!q) return;
    addMessage('user', q);
    setTimeout(() => addMessage('assistant', getAIResponse(q)), 300);
    input.value = '';
  });
  
  async function loadPosts() {
    try {
      const snapshot = await database.ref('posts').once('value');
      const data = snapshot.val();
      if (data) {
        posts = Object.values(data).sort((a,b) => new Date(b.createdAt) - new Date(a.createdAt));
      }
    } catch(e) { console.log("Loading posts"); }
    renderFeed();
  }
  
  async function loadGroups() {
    try {
      const snapshot = await database.ref('groups').once('value');
      const data = snapshot.val();
      if (data) groups = Object.values(data);
    } catch(e) { console.log("Loading groups"); }
    renderGroups();
  }
  
  function showSection(section) {
    const sections = ['feed', 'dashboard', 'badges', 'groups', 'curriculum', 'ai'];
    sections.forEach(s => {
      const el = document.getElementById(s + 'Section');
      if (el) el.style.display = 'none';
    });
    const sectionEl = document.getElementById(section + 'Section');
    if (sectionEl) sectionEl.style.display = 'block';
    if (section === 'curriculum') renderSemesterGrid();
    if (section === 'feed') renderFeed();
    if (section === 'dashboard' && currentUser) renderDashboard();
    if (section === 'badges') renderBadges();
    if (section === 'groups') renderGroups();
  }
  
  document.querySelectorAll('[data-nav]').forEach(el => {
    el.addEventListener('click', () => showSection(el.getAttribute('data-nav')));
  });
  
  document.getElementById('globalSearch')?.addEventListener('input', () => renderFeed());
  document.getElementById('openPostModal')?.addEventListener('click', () => {
    if (!currentUser) { showToast("Please login first"); return; }
    document.getElementById('createPostModal').classList.add('active');
  });
  document.getElementById('photoPostBtn')?.addEventListener('click', () => {
    if (!currentUser) { showToast("Please login first"); return; }
    document.getElementById('createPostModal').classList.add('active');
  });
  document.getElementById('pdfPostBtn')?.addEventListener('click', () => {
    if (!currentUser) { showToast("Please login first"); return; }
    document.getElementById('createPostModal').classList.add('active');
  });
  
  document.getElementById('postSemester')?.addEventListener('change', (e) => updateSubjects(e.target.value));
  
  const dropArea = document.getElementById('fileDropArea');
  const fileInput = document.getElementById('postFile');
  const filePreview = document.getElementById('filePreview');
  
  dropArea?.addEventListener('click', () => fileInput.click());
  dropArea?.addEventListener('dragover', (e) => { e.preventDefault(); dropArea.style.borderColor = '#0B5E3A'; });
  dropArea?.addEventListener('dragleave', () => dropArea.style.borderColor = '#1B8C4A');
  dropArea?.addEventListener('drop', (e) => {
    e.preventDefault();
    const file = e.dataTransfer.files[0];
    if (file && (file.type.startsWith('image/') || file.type === 'application/pdf') && file.size <= 10 * 1024 * 1024) {
      currentFile = file;
      if (file.type.startsWith('image/')) {
        const reader = new FileReader();
        reader.onload = (e) => { filePreview.innerHTML = `<img src="${e.target.result}" style="max-width:100%; max-height:150px; border-radius:8px;">`; };
        reader.readAsDataURL(file);
      } else { filePreview.innerHTML = `<i class="fas fa-file-pdf" style="font-size:2rem;"></i><p>${file.name}</p>`; }
    } else { showToast("Max 10MB. Supported: Images, PDF"); }
  });
  
  fileInput?.addEventListener('change', (e) => {
    const file = e.target.files[0];
    if (file && (file.type.startsWith('image/') || file.type === 'application/pdf') && file.size <= 10 * 1024 * 1024) {
      currentFile = file;
      if (file.type.startsWith('image/')) {
        const reader = new FileReader();
        reader.onload = (e) => { filePreview.innerHTML = `<img src="${e.target.result}" style="max-width:100%; max-height:150px; border-radius:8px;">`; };
        reader.readAsDataURL(file);
      } else { filePreview.innerHTML = `<i class="fas fa-file-pdf" style="font-size:2rem;"></i><p>${file.name}</p>`; }
    }
  });
  
  const authModal = document.getElementById('authModal');
  document.getElementById('userBtn').onclick = () => {
    if (currentUser) { 
      currentUser = null; 
      showToast("Logged out"); 
      renderFeed();
    } else { 
      authModal.classList.add('active'); 
    }
  };
  
  document.getElementById('doLoginBtn').onclick = () => {
    const email = document.getElementById('authEmail').value;
    const password = document.getElementById('authPass').value;
    if (email) {
      currentUser = { email };
      authModal.classList.remove('active');
      const saved = localStorage.getItem(`progress_${email}`);
      if (saved) userProgress = JSON.parse(saved);
      showToast(`Welcome ${email.split('@')[0]}!`);
      renderDashboard();
      renderBadges();
      renderFeed();
    }
  };
  
  document.getElementById('darkModeToggle').onclick = () => {
    document.body.classList.toggle('dark-mode');
    localStorage.setItem('darkMode', document.body.classList.contains('dark-mode'));
  };
  if (localStorage.getItem('darkMode') === 'true') document.body.classList.add('dark-mode');
  
  if (document.getElementById('chatMessages')) {
    document.getElementById('chatMessages').innerHTML = '<div><div style="background:#e8f5e9; border-radius:16px; padding:12px;">🐾 Welcome to VetMind AI! Ask me about: Parvovirus, Mastitis, FMD, Anthrax, Brucellosis, Ketosis, or any DVM topic!</div></div>';
  }
  
  loadPosts();
  loadGroups();
  showSection('feed');
</script>
</body>
</html>
