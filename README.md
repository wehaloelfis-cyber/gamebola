<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gerhana88 - Entertainment Portal</title>
    <link rel="stylesheet" href="style.css">
</head>

<div id="preloader">
    <div class="loader"></div>
</div>
<div id="preloader">
    <div class="loader3d"></div>
</div>
<canvas id="particle"></canvas>
<div id="intro">
    <div class="intro-text">GERHANA88</div>
</div>



<body>

    <header>
        <div class="logo">Gerhana88</div>
        <div class="logo">
            <div class="search-bar">
                <header>
    <a href="index.html" class="logo">
        <div class="logo-gerhana88">
            <!-- Paste SVG disini -->
        </div>
    </a>
</header>

                
    <input type="text" placeholder="Cari game...">
</div>

    <span class="g-icon">G</span> Gerhana88
</div>

        <nav>
    <div class="hamburger" onclick="toggleMenu()">
        ☰
    </div>
    <div class="chatbot" id="chatbot">
    <div class="chat-header">Chatbot Gerhana88</div>
    <div class="chat-body" id="chat-body">
        <p>Halo! Ada yang bisa dibantu?</p>
    </div>
    <div class="logo-gerhana88">
    <svg width="180" height="60" viewBox="0 0 180 60" xmlns="http://www.w3.org/2000/svg">
        <!-- Bulan / Gerhana -->
        <circle cx="30" cy="30" r="25" fill="#b30000" />
        <circle cx="40" cy="30" r="25" fill="#111" />
        <!-- Teks Gerhana88 -->
        <text x="70" y="38" font-family="Arial Black, sans-serif" font-size="28" fill="#b30000">Gerhana88</text>
    </svg>
</div>

    <div class="chat-input">
        <input id="chat-text" type="text" placeholder="Tulis pesan...">
        <button onclick="sendChat()">Send</button>
        <button class="chatbot-btn" onclick="toggleChat()">💬</button>
        <button class="theme-btn" onclick="toggleTheme()">🌓</button>

    </div>
</div>

    <ul id="nav-menu">
        <li><a href="#home">Beranda</a></li>
        <li><a href="#games">Games</a></li>
        <li><a href="#promo">Promo</a></li>
        <li><a href="#contact">Kontak</a></li>
        <li><a href="login.html">Login</a></li>
    </ul>
</nav>

        <nav>
    <ul>
        <li><a href="#home">Beranda</a></li>
        <li><a href="#games">Games</a></li>
        <li><a href="#promo">Promo</a></li>
        <li><a href="#contact">Kontak</a></li>
    </ul>
</nav>

<a href="login.html" class="login-btn">Login</a>
<button class="theme-toggle" onclick="toggleTheme()">🌙</button>


    </header>

    <section class="hero-slider">

    <div class="slide active">
        <h1>Selamat Datang di Gerhana88</h1>
        <p>Portal hiburan berwarna merah dengan tampilan modern.</p>
    </div>

    <div class="slide">
        <h1>Game Showcase</h1>
        <p>Lihat berbagai kategori game menarik!</p>
    </div>

    <div class="slide">
        <h1>Event & Promo</h1>
        <p>Cek informasi event hiburan terbaru.</p>
    </div>

    <div class="rating">
    <span onclick="rate(this)" data-value="5">★</span>
    <span onclick="rate(this)" data-value="4">★</span>
    <span onclick="rate(this)" data-value="3">★</span>
    <span onclick="rate(this)" data-value="2">★</span>
    <span onclick="rate(this)" data-value="1">★</span>
</div>


</section>


<script src="slider.js"></script>

<script>
function toggleTheme() {
    document.body.classList.toggle("light");
}
</script>



    <section class="games" id="games">
        <h2>Kategori Games</h2>
        <section class="game-tabs">
    <div class="tab-buttons">
        <button onclick="showTab('action')">Action</button>
        <button onclick="showTab('casual')">Casual</button>
        <button onclick="showTab('arcade')">Arcade</button>
    </div>

    <div class="tab-content" id="action">
        <p class="tab-title">Game Action</p>
        <div class="game-grid">
            <div class="game-card">Game A1</div>
            <div class="game-card">Game A2</div>
        </div>
    </div>

    <div class="tab-content" id="casual" style="display:none;">
        <p class="tab-title">Game Casual</p>
        <div class="game-grid">
            <div class="game-card">Game C1</div>
            <div class="game-card">Game C2</div>
        </div>
    </div>

    <div class="tab-content" id="arcade" style="display:none;">
        <p class="tab-title">Game Arcade</p>
        <div class="game-grid">
            <div class="game-card">Game AR1</div>
            <div class="game-card">Game AR2</div>
        </div>
    </div>
</section>


        <div class="game-grid">

            <div class="game-card">
                <img src="https://via.placeholder.com/300x180" alt="Game 1">
                <h3>Game A</h3>
                <p>Deskripsi singkat game.</p>
            </div>

            <div class="game-card">
                <img src="https://via.placeholder.com/300x180" alt="Game 2">
                <h3>Game B</h3>
                <p>Deskripsi singkat game.</p>
            </div>

            <div class="game-card">
                <img src="https://via.placeholder.com/300x180" alt="Game 3">
                <h3>Game C</h3>
                <p>Deskripsi singkat game.</p>
            </div>
            <div class="game-card fade-in"> ... </div>
            <div class="card glass"> ... </div>
            <div class="game-card reveal"> ... </div>
            <div class="card cyber-card">...</div>
            <div class="music-player">
    <audio id="bg-music" loop>
        <source src="audio/sample.mp3" type="audio/mpeg">
    </audio>
    <button onclick="toggleMusic()">🎵</button>
</div>





        </div>
    </section>

    <section class="promo" id="promo">
        <h2>Promo & Event</h2>
        <p>Informasi promo hiburan terbaru.</p>
    </section>
    <section class="parallax"></section>


    <footer id="contact">
        <p>Kontak: support@gerhana88.com</p>
        <p>© 2025 Gerhana88 Entertainment Portal</p>
    </footer>
<script>
function toggleMenu() {
    document.getElementById("nav-menu").classList.toggle("show");
}
</script>
<footer class="footer-modern">
    <div class="footer-content">
        <h3>Gerhana88</h3>
        <p>Portal hiburan modern dengan tema merah.</p>

        <div class="social-icons">
            <a href="#">📘</a>
            <a href="#">📷</a>
            <a href="#">▶️</a>
        </div>
    </div>

    <p class="footer-bottom">© 2025 Gerhana88 Entertainment Portal</p>
</footer>

<script>
window.onload = () => {
    document.getElementById("preloader").style.display = "none";
};
</script>
<script>
setTimeout(() => {
    document.getElementById("promo-modal").style.display = "flex";
}, 1500);

function closeModal() {
    document.getElementById("promo-modal").style.display = "none";
}
</script>

<div id="promo-modal" class="modal">
    <div class="modal-content">
        <span class="close" onclick="closeModal()">&times;</span>
        <h2>Event Hiburan Gerhana88</h2>
        <p>Promo hiburan terbaru sedang berlangsung! Cek halaman Event.</p>
        <a href="event.html" class="btn">Lihat Event</a>
    </div>
</div>
<script>
window.addEventListener("scroll", reveal);
function reveal() {
    let elements = document.querySelectorAll(".reveal");
    elements.forEach(el => {
        let top = el.getBoundingClientRect().top;
        if(top < window.innerHeight - 100) {
            el.classList.add("active");
        }
    });
}
</script>

<div id="sidebar" class="sidebar">
    <a href="#home">Beranda</a>
    <a href="#games">Games</a>
    <a href="gallery.html">Galeri</a>
    <a href="event.html">Event</a>
    <a href="about.html">Tentang Kami</a>
</div>

<button class="side-btn" onclick="toggleSidebar()">☰ Menu</button>
<button class="fab" onclick="scrollToTop()">↑</button>

<script>
function toggleSidebar() {
    document.getElementById("sidebar").classList.toggle("open");
}
</script>

<script>
function showTab(name) {
    document.querySelectorAll(".tab-content").forEach(c => c.style.display = "none");
    document.getElementById(name).style.display = "block";
}
</script>

<script>
function scrollToTop() {
    window.scrollTo({ top: 0, behavior: 'smooth' });
}
</script>

<script>
function toggleMusic() {
    let music = document.getElementById('bg-music');
    if (music.paused) music.play();
    else music.pause();
}
</script>

<script>
function toggleChat() {
    let cb = document.getElementById("chatbot");
    cb.style.display = cb.style.display === "flex" ? "none" : "flex";
}

function sendChat() {
    let text = document.getElementById("chat-text").value;
    if (text.trim() === "") return;

    document.getElementById("chat-body").innerHTML += `<p><b>Anda:</b> ${text}</p>`;
    document.getElementById("chat-text").value = "";

    // Balasan dummy
    setTimeout(() => {
        document.getElementById("chat-body").innerHTML += `<p><b>Bot:</b> Pesan Anda sudah diterima.</p>`;
    }, 700);
}
</script>
<body class="gradient-bg">
<li class="mega-parent">
    <a href="#">Menu</a>
    <div class="mega-menu">
        <div>
            <h4>Halaman</h4>
            <a href="gallery.html">Galeri</a>
            <a href="blog.html">Blog</a>
            <a href="event.html">Event</a>
        </div>
        <div>
            <h4>Info</h4>
            <a href="about.html">Tentang Kami</a>
            <a href="contact.html">Kontak</a>
        </div>
    </div>
</li>
<div id="notif" class="notif">Notifikasi berjalan!</div>
<div class="filter-box">
    <input id="searchGame" type="text" placeholder="Cari game...">
    <select id="sortGame">
        <option value="asc">A → Z</option>
        <option value="desc">Z → A</option>
    </select>
</div>

<div id="gameList" class="game-grid">
    <div class="game-card" data-name="Adventure Quest">Adventure Quest</div>
    <div class="game-card" data-name="Cosmic Runner">Cosmic Runner</div>
    <div class="game-card" data-name="Battle Craft">Battle Craft</div>
    <div class="game-card" data-name="Zen Garden">Zen Garden</div>
</div>
<div class="comment-box">
    <textarea id="commentInput" placeholder="Tulis komentar..."></textarea>
    <button onclick="addComment()">Kirim</button>
</div>

<div id="commentList" class="comment-list"></div>



<script>
window.onload = () => {
    setTimeout(() => {
        document.getElementById("preloader").style.display = "none";
    }, 1200);
};
</script>

<script>
function showNotif(text) {
    let n = document.getElementById("notif");
    n.innerHTML = text;
    n.classList.add("show");
    setTimeout(() => n.classList.remove("show"), 3000);
}
</script>

<script>
let search = document.getElementById("searchGame");
let sort = document.getElementById("sortGame");
let games = Array.from(document.querySelectorAll("#gameList .game-card"));

search.addEventListener("keyup", updateList);
sort.addEventListener("change", updateList);

function updateList() {
    let keyword = search.value.toLowerCase();
    let sorted = [...games].sort((a, b) => {
        return sort.value === "asc" ?
            a.dataset.name.localeCompare(b.dataset.name) :
            b.dataset.name.localeCompare(a.dataset.name);
    });

    document.getElementById("gameList").innerHTML = "";
    sorted.forEach(g => {
        if (g.dataset.name.toLowerCase().includes(keyword)) {
            document.getElementById("gameList").appendChild(g);
        }
    });
}
</script>

<script>
function festivalMode(on) {
    if (on) document.body.classList.add("festival");
    else document.body.classList.remove("festival");
}n
</script>

<script>
function rate(el){
    let val = el.dataset.value;
    let stars = el.parentElement.querySelectorAll("span");
    stars.forEach(s => {
        s.classList.remove("active");
        if (s.dataset.value <= val) s.classList.add("active");
    });
}
</script>

<script>
let canvas = document.getElementById("particle");
let ctx = canvas.getContext("2d");
canvas.width = innerWidth;
canvas.height = innerHeight;

let particles = [];

for (let i = 0; i < 80; i++) {
    particles.push({
        x: Math.random()*canvas.width,
        y: Math.random()*canvas.height,
        size: Math.random()*3,
        vx: (Math.random()-0.5)*0.5,
        vy: (Math.random()-0.5)*0.5,
    });
}

function animate() {
    ctx.clearRect(0,0,canvas.width,canvas.height);
    particles.forEach(p => {
        ctx.fillStyle = "rgba(255,0,0,0.8)";
        ctx.beginPath();
        ctx.arc(p.x,p.y,p.size,0,Math.PI*2);
        ctx.fill();

        p.x += p.vx;
        p.y += p.vy;

        if(p.x < 0 || p.x > canvas.width) p.vx *= -1;
        if(p.y < 0 || p.y > canvas.height) p.vy *= -1;
    });
    requestAnimationFrame(animate);
}
animate();
</script>

<script>
function toggleTheme(){
    document.body.classList.toggle("light");
}
</script>

<script>
function addComment() {
    let text = document.getElementById("commentInput").value;
    if(text.trim() === "") return;

    let html = `
        <div class="comment">
            <img src="https://via.placeholder.com/45">
            <p>${text}</p>
        </div>
    `;
    document.getElementById("commentList").innerHTML += html;
    document.getElementById("commentInput").value = "";
}
</script>

<script>
function cyberpunkMode(on){
    if(on) document.body.classList.add("cyberpunk");
    else document.body.classList.remove("cyberpunk");
}
</script>



 





</body>
</html>
