# SSRT

<!DOCTYPE html>

<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Schulich Space Rover Team (SSRT) - University of Calgary engineering students building Mars rovers for international competition. Join our innovative aerospace and mechatronics team.">
    <meta name="keywords" content="Mars Rover, University of Calgary, Schulich Engineering, Space Rover Team, CIRC, Canadian International Rover Challenge, Robotics, Aerospace Engineering">
    <meta name="author" content="Schulich Space Rover Team">
    <meta property="og:title" content="Schulich Space Rover Team - University of Calgary">
    <meta property="og:description" content="Innovation in Aerospace and Mechatronics Engineering - Building Mars rovers from the ground up">
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://yourusername.github.io/ssrt">
    <title>Schulich Space Rover Team | University of Calgary Engineering</title>


<style>
    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
    }

    :root {
        --primary-color: #c41230;
        --secondary-color: #0a0e27;
        --accent-color: #ff6b35;
        --accent-blue: #00d9ff;
        --mars-orange: #cd5c5c;
        --space-purple: #7b2cbf;
        --text-light: #ffffff;
        --text-dark: #e0e0e0;
        --bg-dark: #050814;
        --transition: all 0.3s ease;
    }

    body {
        font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        line-height: 1.6;
        color: var(--text-dark);
        overflow-x: hidden;
        background: var(--bg-dark);
    }

    /* Animated Starfield Background */
    .stars {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        pointer-events: none;
        z-index: 0;
    }

    .star {
        position: absolute;
        background: white;
        border-radius: 50%;
        animation: twinkle 3s infinite;
    }

    @keyframes twinkle {
        0%, 100% { opacity: 0.3; transform: scale(1); }
        50% { opacity: 1; transform: scale(1.2); }
    }

    @keyframes float {
        0%, 100% { transform: translateY(0px); }
        50% { transform: translateY(-20px); }
    }

    @keyframes orbit {
        from { transform: rotate(0deg) translateX(300px) rotate(0deg); }
        to { transform: rotate(360deg) translateX(300px) rotate(-360deg); }
    }

    /* Navigation */
    nav {
        background: rgba(10, 14, 39, 0.95);
        padding: 1rem 0;
        position: sticky;
        top: 0;
        z-index: 1000;
        box-shadow: 0 2px 20px rgba(0, 217, 255, 0.3);
        border-bottom: 2px solid rgba(0, 217, 255, 0.2);
        backdrop-filter: blur(10px);
    }

    .nav-container {
        max-width: 1200px;
        margin: 0 auto;
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 0 2rem;
        position: relative;
        z-index: 10;
    }

    .logo {
        font-size: 1.5rem;
        font-weight: bold;
        color: var(--text-light);
        text-decoration: none;
        text-shadow: 0 0 10px rgba(0, 217, 255, 0.8);
        letter-spacing: 2px;
    }

    .nav-menu {
        display: flex;
        list-style: none;
        gap: 2rem;
    }

    .nav-menu a {
        color: var(--text-light);
        text-decoration: none;
        transition: var(--transition);
        padding: 0.5rem 1rem;
        border-radius: 5px;
        position: relative;
    }

    .nav-menu a::before {
        content: '';
        position: absolute;
        bottom: 0;
        left: 0;
        width: 0;
        height: 2px;
        background: var(--accent-blue);
        transition: width 0.3s ease;
    }

    .nav-menu a:hover::before {
        width: 100%;
    }

    .nav-menu a:hover {
        color: var(--accent-blue);
        text-shadow: 0 0 10px rgba(0, 217, 255, 0.8);
    }

    .mobile-menu-toggle {
        display: none;
        background: none;
        border: none;
        color: var(--text-light);
        font-size: 1.5rem;
        cursor: pointer;
    }

    /* Hero Section */
    .hero {
        background: radial-gradient(ellipse at bottom, #1b2735 0%, #090a0f 100%);
        color: var(--text-light);
        padding: 10rem 2rem 8rem;
        text-align: center;
        position: relative;
        overflow: hidden;
    }

    .hero::before {
        content: '';
        position: absolute;
        bottom: 0;
        left: 0;
        right: 0;
        height: 200px;
        background: linear-gradient(to top, var(--bg-dark), transparent);
    }

    /* Floating Planets */
    .planet {
        position: absolute;
        border-radius: 50%;
        animation: float 6s ease-in-out infinite;
        opacity: 0.6;
    }

    .planet-1 {
        width: 100px;
        height: 100px;
        background: radial-gradient(circle at 30% 30%, #ff6b35, #c41230);
        top: 10%;
        right: 10%;
        box-shadow: 0 0 60px rgba(196, 18, 48, 0.6);
        animation-delay: 0s;
    }

    .planet-2 {
        width: 60px;
        height: 60px;
        background: radial-gradient(circle at 30% 30%, #00d9ff, #7b2cbf);
        bottom: 20%;
        left: 15%;
        box-shadow: 0 0 40px rgba(0, 217, 255, 0.6);
        animation-delay: 1s;
    }

    .planet-3 {
        width: 80px;
        height: 80px;
        background: radial-gradient(circle at 30% 30%, #ffd700, #ff6b35);
        top: 50%;
        left: 5%;
        box-shadow: 0 0 50px rgba(255, 107, 53, 0.6);
        animation-delay: 2s;
    }

    .hero-content {
        position: relative;
        z-index: 10;
    }

    .hero h1 {
        font-size: 4rem;
        margin-bottom: 1rem;
        animation: fadeInUp 1s ease;
        text-shadow: 0 0 20px rgba(0, 217, 255, 0.5);
        background: linear-gradient(45deg, #00d9ff, #ff6b35);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
    }

    .hero h2 {
        font-size: 2rem;
        margin-bottom: 2rem;
        color: var(--accent-blue);
        animation: fadeInUp 1.2s ease;
        text-shadow: 0 0 10px rgba(0, 217, 255, 0.5);
    }

    .hero p {
        font-size: 1.2rem;
        max-width: 800px;
        margin: 0 auto 2rem;
        animation: fadeInUp 1.4s ease;
        line-height: 1.8;
    }

    .cta-button {
        display: inline-block;
        padding: 1rem 2.5rem;
        background: linear-gradient(135deg, var(--primary-color), var(--accent-color));
        color: var(--text-light);
        text-decoration: none;
        border-radius: 50px;
        font-weight: bold;
        transition: var(--transition);
        animation: fadeInUp 1.6s ease;
        box-shadow: 0 4px 30px rgba(196, 18, 48, 0.6), 0 0 20px rgba(255, 107, 53, 0.4);
        position: relative;
        overflow: hidden;
    }

    .cta-button::before {
        content: '';
        position: absolute;
        top: 50%;
        left: 50%;
        width: 0;
        height: 0;
        border-radius: 50%;
        background: rgba(255, 255, 255, 0.3);
        transform: translate(-50%, -50%);
        transition: width 0.6s, height 0.6s;
    }

    .cta-button:hover::before {
        width: 300px;
        height: 300px;
    }

    .cta-button:hover {
        transform: translateY(-3px);
        box-shadow: 0 6px 40px rgba(196, 18, 48, 0.8), 0 0 30px rgba(255, 107, 53, 0.6);
    }

    /* Sections */
    .section {
        padding: 5rem 2rem;
        max-width: 1200px;
        margin: 0 auto;
        position: relative;
        z-index: 10;
    }

    .section-alt {
        background: rgba(10, 14, 39, 0.5);
        border-radius: 20px;
        margin: 2rem;
        backdrop-filter: blur(10px);
        border: 1px solid rgba(0, 217, 255, 0.1);
    }

    .section h2 {
        font-size: 2.5rem;
        margin-bottom: 3rem;
        text-align: center;
        background: linear-gradient(45deg, var(--accent-blue), var(--accent-color));
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
        text-shadow: 0 0 30px rgba(0, 217, 255, 0.3);
    }

    /* Team Sections Grid */
    .team-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
        gap: 2rem;
        margin-top: 2rem;
    }

    .team-card {
        background: linear-gradient(135deg, rgba(10, 14, 39, 0.8), rgba(123, 44, 191, 0.2));
        padding: 2rem;
        border-radius: 15px;
        box-shadow: 0 5px 30px rgba(0, 217, 255, 0.2);
        transition: var(--transition);
        text-align: center;
        border: 1px solid rgba(0, 217, 255, 0.3);
        position: relative;
        overflow: hidden;
    }

    .team-card::before {
        content: '';
        position: absolute;
        top: -50%;
        left: -50%;
        width: 200%;
        height: 200%;
        background: radial-gradient(circle, rgba(0, 217, 255, 0.1) 0%, transparent 70%);
        animation: rotate 10s linear infinite;
    }

    @keyframes rotate {
        from { transform: rotate(0deg); }
        to { transform: rotate(360deg); }
    }

    .team-card:hover {
        transform: translateY(-10px) scale(1.02);
        box-shadow: 0 10px 50px rgba(0, 217, 255, 0.4), 0 0 30px rgba(255, 107, 53, 0.3);
        border-color: var(--accent-blue);
    }

    .team-card h3 {
        color: var(--accent-blue);
        margin-bottom: 1rem;
        position: relative;
        z-index: 1;
        text-shadow: 0 0 10px rgba(0, 217, 255, 0.5);
    }

    .team-card p {
        position: relative;
        z-index: 1;
    }

    /* Sponsors Section */
    .sponsors-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
        gap: 2rem;
        align-items: center;
        margin-top: 2rem;
    }

    .sponsor-tier {
        margin-bottom: 3rem;
    }

    .sponsor-tier h3 {
        text-align: center;
        margin-bottom: 1.5rem;
        font-size: 1.8rem;
        text-transform: uppercase;
        letter-spacing: 3px;
    }

    .sponsor-tier.platinum h3 { 
        color: #e5e4e2; 
        text-shadow: 0 0 20px rgba(229, 228, 226, 0.8);
    }
    .sponsor-tier.gold h3 { 
        color: #ffd700; 
        text-shadow: 0 0 20px rgba(255, 215, 0, 0.8);
    }
    .sponsor-tier.silver h3 { 
        color: #c0c0c0; 
        text-shadow: 0 0 20px rgba(192, 192, 192, 0.8);
    }
    .sponsor-tier.bronze h3 { 
        color: #cd7f32; 
        text-shadow: 0 0 20px rgba(205, 127, 50, 0.8);
    }

    .sponsor-card {
        background: linear-gradient(135deg, rgba(10, 14, 39, 0.8), rgba(0, 217, 255, 0.1));
        padding: 2rem;
        border-radius: 15px;
        text-align: center;
        box-shadow: 0 3px 20px rgba(0, 217, 255, 0.3);
        transition: var(--transition);
        border: 1px solid rgba(0, 217, 255, 0.2);
    }

    .sponsor-card:hover {
        transform: scale(1.05);
        box-shadow: 0 5px 30px rgba(0, 217, 255, 0.5);
    }

    /* Video Section */
    .video-container {
        max-width: 800px;
        margin: 2rem auto;
        border-radius: 15px;
        overflow: hidden;
        box-shadow: 0 10px 50px rgba(0, 217, 255, 0.4);
        border: 2px solid rgba(0, 217, 255, 0.3);
    }

    /* Footer */
    footer {
        background: linear-gradient(135deg, rgba(10, 14, 39, 0.95), rgba(5, 8, 20, 1));
        color: var(--text-light);
        padding: 3rem 2rem;
        text-align: center;
        border-top: 2px solid rgba(0, 217, 255, 0.3);
        position: relative;
        z-index: 10;
    }

    .footer-content {
        max-width: 1200px;
        margin: 0 auto;
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
        gap: 2rem;
        text-align: left;
    }

    .footer-section h3 {
        margin-bottom: 1rem;
        color: var(--accent-blue);
        text-shadow: 0 0 10px rgba(0, 217, 255, 0.5);
    }

    .footer-section a {
        color: var(--text-dark);
        text-decoration: none;
        display: block;
        margin: 0.5rem 0;
        transition: var(--transition);
    }

    .footer-section a:hover {
        color: var(--accent-blue);
        padding-left: 5px;
        text-shadow: 0 0 10px rgba(0, 217, 255, 0.5);
    }

    .footer-bottom {
        margin-top: 2rem;
        padding-top: 2rem;
        border-top: 1px solid rgba(0, 217, 255, 0.2);
        text-align: center;
    }

    /* Animations */
    @keyframes fadeInUp {
        from {
            opacity: 0;
            transform: translateY(30px);
        }
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }

    /* Meteor Effect */
    .meteor {
        position: absolute;
        width: 2px;
        height: 2px;
        background: white;
        box-shadow: 0 0 4px white;
    }

    @keyframes meteor {
        0% {
            transform: translate(0, 0);
            opacity: 1;
        }
        100% {
            transform: translate(-300px, 300px);
            opacity: 0;
        }
    }

    /* Responsive */
    @media (max-width: 768px) {
        .mobile-menu-toggle {
            display: block;
        }

        .nav-menu {
            display: none;
            position: absolute;
            top: 100%;
            left: 0;
            right: 0;
            background: rgba(10, 14, 39, 0.98);
            flex-direction: column;
            padding: 1rem;
            gap: 0;
            border-top: 2px solid rgba(0, 217, 255, 0.3);
        }

        .nav-menu.active {
            display: flex;
        }

        .hero h1 {
            font-size: 2.5rem;
        }

        .hero h2 {
            font-size: 1.5rem;
        }

        .hero p {
            font-size: 1rem;
        }

        .section h2 {
            font-size: 2rem;
        }

        .planet {
            display: none;
        }
    }
</style>


</head>
<body>
    <!-- Animated Starfield -->
    <div class="stars" id="stars"></div>

<!-- Navigation -->
<nav>
    <div class="nav-container">
        <a href="#" class="logo">⭐ SSRT</a>
        <button class="mobile-menu-toggle" onclick="toggleMenu()">☰</button>
        <ul class="nav-menu" id="navMenu">
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#teams">Teams</a></li>
            <li><a href="#sponsors">Sponsors</a></li>
            <li><a href="#contact">Contact</a></li>
            <li><a href="#apply" class="cta-nav">Apply Now</a></li>
        </ul>
    </div>
</nav>

<!-- Hero Section -->
<section class="hero" id="home">
    <div class="planet planet-1"></div>
    <div class="planet planet-2"></div>
    <div class="planet planet-3"></div>
    
    <div class="hero-content">
        <h1>Schulich Space Rover Team</h1>
        <h2>🚀 Innovation in Aerospace and Mechatronics Engineering</h2>
        <p>The Schulich Space Rover Team is looking forward to competing this summer at the Canadian International Rover Challenge! Created on September 9, 2019, the SSRT provides an exciting opportunity for University of Calgary students to participate in creating a Mars Rover from the ground up. We've created a sustainable rover with various components that can be re-used for multiple years, continuously improving our design to achieve excellence in space exploration technology.</p>
        <a href="#apply" class="cta-button">Join Our Mission</a>
    </div>
</section>

<!-- About Section -->
<section class="section" id="about">
    <h2>🌌 About SSRT</h2>
    <p style="text-align: center; max-width: 800px; margin: 0 auto; font-size: 1.1rem;">
        We are a student engineering team at the University of Calgary dedicated to designing, building, and testing Mars rovers for international competition. Our multidisciplinary team brings together students from various engineering disciplines to solve complex challenges in robotics, software, and aerospace engineering. Together, we're pushing the boundaries of what's possible in planetary exploration technology.
    </p>
</section>

<!-- Teams Section -->
<section class="section section-alt" id="teams">
    <h2>🛸 Our Mission Teams</h2>
    <div class="team-grid">
        <div class="team-card">
            <h3>🎯 Leadership</h3>
            <p>Strategic planning and team coordination for mission success</p>
        </div>
        <div class="team-card">
            <h3>💼 Business</h3>
            <p>Sponsorships, outreach, and mission operations</p>
        </div>
        <div class="team-card">
            <h3>🔧 Mechanical - Rover</h3>
            <p>Chassis, suspension, and planetary mobility systems</p>
        </div>
        <div class="team-card">
            <h3>🦾 Mechanical - Arm</h3>
            <p>Robotic arm design and sample manipulation</p>
        </div>
        <div class="team-card">
            <h3>⚡ Controls - Electrical</h3>
            <p>Circuit design and power distribution systems</p>
        </div>
        <div class="team-card">
            <h3>🎮 Controls - Software</h3>
            <p>Control algorithms and embedded systems</p>
        </div>
        <div class="team-card">
            <h3>💻 Software</h3>
            <p>Autonomous navigation and user interfaces</p>
        </div>
        <div class="team-card">
            <h3>🔋 Power</h3>
            <p>Battery systems and energy management</p>
        </div>
        <div class="team-card">
            <h3>🔬 Science</h3>
            <p>Sample analysis and scientific experiments</p>
        </div>
    </div>
</section>

<!-- Sponsors Section -->
<section class="section" id="sponsors">
    <h2>🤝 Our Mission Partners</h2>
    
    <div class="sponsor-tier platinum">
        <h3>✦ Platinum Sponsors</h3>
        <div class="sponsors-grid">
            <div class="sponsor-card">
                <p>Hexagon</p>
            </div>
        </div>
    </div>

    <div class="sponsor-tier gold">
        <h3>★ Gold Sponsors</h3>
        <div class="sponsors-grid">
            <div class="sponsor-card">
                <p>Schulich School of Engineering</p>
            </div>
        </div>
    </div>

    <div class="sponsor-tier silver">
        <h3>☆ Silver Sponsors</h3>
        <div class="sponsors-grid">
            <div class="sponsor-card">
                <p>Your Company Here</p>
            </div>
        </div>
    </div>

    <div class="sponsor-tier bronze">
        <h3>• Bronze Sponsors</h3>
        <div class="sponsors-grid">
            <div class="sponsor-card">
                <p>Your Company Here</p>
            </div>
        </div>
    </div>
</section>

<!-- CIRC Section -->
<section class="section section-alt">
    <h2>🏆 Canadian International Rover Challenge</h2>
    <p style="text-align: center; max-width: 800px; margin: 0 auto 2rem; font-size: 1.1rem;">
        Watch our team compete in the Canadian International Rover Challenge, where we test our rover's capabilities in various mission scenarios designed to simulate Mars exploration and planetary science operations.
    </p>
    <div class="video-container">
        <iframe width="100%" height="450" src="https://www.youtube.com/embed/YOUR_VIDEO_ID" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
    </div>
</section>

<!-- Apply Section -->
<section class="section" id="apply">
    <h2>🌟 Join Our Crew</h2>
    <div style="text-align: center;">
        <p style="max-width: 600px; margin: 0 auto 2rem; font-size: 1.1rem;">
            We're always looking for passionate students to join our mission! Whether you're interested in mechanical design, software development, electrical engineering, or business operations, we have a place for you on our team. Help us push the boundaries of space exploration technology!
        </p>
        <a href="https://forms.gle/y6zzAhHikW69WNuN7" target="_blank" class="cta-button">Launch Your Journey</a>
    </div>
</section>

<!-- Footer -->
<footer id="contact">
    <div class="footer-content">
        <div class="footer-section">
            <h3>🚀 Schulich Space Rover Team</h3>
            <p>University of Calgary<br>
            2500 University Dr NW<br>
            Calgary, AB T2N 1N4</p>
        </div>
        <div class="footer-section">
            <h3>Navigation</h3>
            <a href="#home">Home</a>
            <a href="#about">About Us</a>
            <a href="#teams">Teams</a>
            <a href="#sponsors">Sponsors</a>
            <a href="#apply">Apply Now</a>
        </div>
        <div class="footer-section">
            <h3>Connect</h3>
            <a href="#">Instagram</a>
            <a href="#">LinkedIn</a>
            <a href="#">Facebook</a>
            <a href="#">Email Us</a>
        </div>
    </div>
    <div class="footer-bottom">
        <p>&copy; 2025 Schulich Space Rover Team - University of Calgary. All rights reserved.</p>
        <p style="margin-top: 0.5rem; opacity: 0.7;">Exploring the cosmos, one rover at a time ✨</p>
    </div>
</footer>

<script>
    // Create animated starfield
    function createStars() {
        const starsContainer = document.getElementById('stars');
        const numStars = 200;
        
        for (let i = 0; i < numStars; i++) {
            const star = document.createElement('div');
            star.className = 'star';
            star.style.width = Math.random() * 3 + 'px';
            star.style.height = star.style.width;
            star.style.left = Math.random() * 100 + '%';
            star.style.top = Math.random() * 100 + '%';
            star.style.animationDelay = Math.random() * 3 + 's';
            star.style.animationDuration = (Math.random() * 3 + 2) + 's';
            starsContainer.appendChild(star);
        }
    }

    // Create occasional meteors
    function createMeteor() {
        const meteor = document.createElement('div');
        meteor.className = 'meteor';
        meteor.style.left = Math.random() * 100 + '%';
        meteor.style.top = Math.random() * 50 + '%';
        meteor.style.animation = 'meteor 1s linear';
        document.body.appendChild(meteor);
        
        setTimeout(() => meteor.remove(), 1000);
    }

    createStars();
    setInterval(createMeteor, 3000);

    function toggleMenu() {
        const menu = document.getElementById('navMenu');
        menu.classList.toggle('active');
    }

    // Smooth scrolling for anchor links
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
        anchor.addEventListener('click', function (e) {
            e.preventDefault();
            const target = document.querySelector(this.getAttribute('href'));
            if (target) {
                target.scrollIntoView({
                    behavior: 'smooth',
                    block: 'start'
                });
                document.getElementById('navMenu').classList.remove('active');
            }
        });
    });

    // Add scroll effect to navigation
    window.addEventListener('scroll', function() {
        const nav = document.querySelector('nav');
        if (window.scrollY > 100) {
            nav.style.background = 'rgba(10, 14, 39, 0.98)';
            nav.style.boxShadow = '0 2px 30px rgba(0, 217, 255, 0.5)';
        } else {
            nav.style.background = 'rgba(10, 14, 39, 0.95)';
            nav.style.boxShadow = '0 2px 20px rgba(0, 217, 255, 0.3)';
        }
    });
</script>

</body>
</html>
