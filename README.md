<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Ruby Joshua - Makeup Artist Portfolio</title>
<meta name="viewport" content="width=device-width,initial-scale=1">
<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
:root {
  --pink-1: #ff69b4;
  --pink-2: #ffc0e0;
  --accent: #ff1493;
  --muted: #666;
  --text: #444;
  --bg-start: #f5f5f5;
  --bg-end: #ffc0e0;
  --card-shadow: 0 5px 30px rgba(255, 105, 180, 0.15);
}
body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(135deg, var(--bg-start) 0%, var(--bg-end) 100%);
  min-height: 100vh;
  color: var(--text);
  line-height: 1.6;
  -webkit-font-smoothing: antialiased;
}
.navbar {
  background: linear-gradient(90deg, var(--pink-1), var(--pink-2));
  padding: 1.0em 0;
  box-shadow: 0 2px 10px rgba(0,0,0,0.06);
  position: sticky;
  top: 0;
  z-index: 20;
}
.navbar ul {
  list-style-type: none;
  display: flex;
  justify-content: center;
  gap: 2.5em;
  flex-wrap: wrap;
  padding: 0;
}
.navbar a {
  color: white;
  text-decoration: none;
  font-weight: 600;
  font-size: 1.05rem;
  padding: 0.45em 0.9em;
  border-radius: 25px;
  transition: all 0.25s ease;
  cursor: pointer;
}
.navbar a:hover {
  background-color: rgba(255,255,255,0.18);
  transform: translateY(-3px);
}
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 3em 1.5em;
}
.section {
  display: none;
}
.section.active {
  display: block;
}
.hero {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 2.5em;
  flex-wrap: wrap;
  background: white;
  padding: 2.5em;
  border-radius: 18px;
  box-shadow: var(--card-shadow);
}
.hero-text {
  flex: 1 1 320px;
  min-width: 260px;
}
.hero-text h1 {
  font-size: 2.6rem;
  color: var(--pink-1);
  margin-bottom: 0.25em;
}
.subtitle {
  font-size: 1.15rem;
  color: var(--muted);
  margin-bottom: 0.9em;
}
.hero-text p {
  font-size: 1rem;
  color: var(--text);
  line-height: 1.7;
}
.profile-pic {
  width: 300px;
  height: 300px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--pink-1), var(--pink-2));
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 6rem;
  color: white;
  border: 8px solid var(--pink-1);
  box-shadow: 0 10px 40px rgba(255, 105, 180, 0.22);
}
.content-section {
  background: white;
  padding: 2.2em;
  border-radius: 16px;
  box-shadow: var(--card-shadow);
  margin-bottom: 1.75em;
}
.content-section h2 {
  color: var(--pink-1);
  font-size: 2rem;
  margin-bottom: 0.8rem;
  text-align: center;
}
.content-section h3 {
  color: var(--pink-1);
  font-size: 1.2rem;
  margin-top: 1.2rem;
  margin-bottom: 0.6rem;
}
.skills-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 0.8em;
  margin-top: 1em;
  list-style: none;
}
.skill-item {
  background: linear-gradient(135deg, var(--pink-2), var(--pink-1));
  color: white;
  padding: 0.9em 1em;
  border-radius: 10px;
  font-weight: 700;
  text-align: center;
  box-shadow: 0 3px 15px rgba(255, 105, 180, 0.18);
}
.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.5em;
  margin-top: 1.5em;
}
.service-card {
  background: #fff5fa;
  padding: 1.5em;
  border-radius: 12px;
  border-left: 4px solid var(--pink-1);
  transition: transform 0.25s ease;
}
.service-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 25px rgba(255, 105, 180, 0.15);
}
.service-card h4 {
  color: var(--pink-1);
  font-size: 1.15rem;
  margin-bottom: 0.5em;
}
.gallery-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1.5em;
  margin-top: 1.5em;
}
.gallery-item {
  background: white;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: var(--card-shadow);
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}
.gallery-item:hover {
  transform: translateY(-8px);
  box-shadow: 0 14px 50px rgba(255, 105, 180, 0.18);
}
.gallery-image {
  width: 100%;
  height: 350px;
  overflow: hidden;
  background: #f0f0f0;
  display: flex;
  align-items: center;
  justify-content: center;
}
.gallery-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}
.gallery-content {
  padding: 1.2em 1.25em 1.6em;
}
.gallery-content h4 {
  color: var(--pink-1);
  font-size: 1.15rem;
  margin-bottom: 0.5em;
}
.gallery-content p {
  color: var(--text);
  font-size: 0.95rem;
  line-height: 1.6;
  margin-bottom: 0.5em;
}
.gallery-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5em;
  margin-top: 0.8em;
}
.tag {
  background: var(--pink-2);
  color: var(--pink-1);
  padding: 0.3em 0.8em;
  border-radius: 15px;
  font-size: 0.85rem;
  font-weight: 600;
}
table {
  width: 100%;
  border-collapse: collapse;
  margin-bottom: 1.2em;
}
table th {
  background: linear-gradient(135deg, var(--pink-2), var(--pink-1));
  color: white;
  padding: 0.9em;
  text-align: left;
  font-size: 0.98rem;
}
table td {
  padding: 0.9em;
  border-bottom: 1px solid var(--pink-2);
  color: var(--text);
}
.timeline-item {
  padding: 1.1em;
  margin-bottom: 1em;
  border-left: 4px solid var(--pink-1);
  background: #fff5fa;
  border-radius: 8px;
}
.timeline-item h4 {
  color: var(--pink-1);
  font-size: 1.05rem;
  margin-bottom: 0.35em;
}
.timeline-item ul {
  margin-left: 1.5em;
  margin-top: 0.5em;
}
.form-group {
  margin-bottom: 1.05em;
}
.form-group label {
  display: block;
  color: var(--pink-1);
  font-weight: 700;
  margin-bottom: 0.45em;
  font-size: 0.95rem;
}
.form-group input,
.form-group textarea {
  width: 100%;
  padding: 0.9em;
  border: 2px solid var(--pink-2);
  border-radius: 10px;
  font-size: 0.98rem;
  font-family: inherit;
  transition: border-color 0.2s ease;
}
.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: var(--pink-1);
  box-shadow: 0 4px 18px rgba(255, 105, 180, 0.08);
}
.form-group textarea {
  min-height: 130px;
  resize: vertical;
}
.submit-btn {
  background: linear-gradient(135deg, var(--pink-1), var(--accent));
  color: white;
  padding: 0.95em 1.25em;
  border: none;
  border-radius: 22px;
  font-size: 1rem;
  font-weight: 700;
  cursor: pointer;
  width: 100%;
  transition: transform 0.15s ease;
}
.submit-btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 6px 26px rgba(255,105,180,0.18);
}
.contact-details {
  margin-top: 1.1em;
  padding-top: 1.1em;
  border-top: 2px solid var(--pink-2);
}
.contact-details h3 {
  color: var(--pink-1);
  margin-bottom: 0.6em;
}
.contact-details a {
  color: var(--pink-1);
  text-decoration: none;
}
.contact-details a:hover {
  text-decoration: underline;
}
footer {
  text-align: center;
  padding: 2em 0;
  color: var(--muted);
}
@media (max-width: 880px){
  .hero {
    padding: 1.4em;
  }
  .profile-pic {
    width: 200px;
    height: 200px;
    font-size: 4rem;
  }
  .hero-text h1 {
    font-size: 1.9rem;
  }
}
</style>
</head>
<body>
<nav class="navbar">
<ul>
<li><a onclick="showSection('home')">Home</a></li>
<li><a onclick="showSection('about')">About Me</a></li>
<li><a onclick="showSection('services')">Services</a></li>
<li><a onclick="showSection('experience')">Portfolio & Experience</a></li>
<li><a onclick="showSection('contact')">Contact</a></li>
</ul>
</nav>

<!-- HOME SECTION -->
<div id="home" class="section active">
<div class="container">
<div class="hero">
<div class="hero-text">
<h1>Ruby Joshua</h1>
<p class="subtitle">Professional Makeup Artist</p>
<p>Welcome to my portfolio! I have had a deep passion for makeup since a very young age, which has driven me to develop strong skills in this field. I am a self-taught makeup artist with hands-on experience creating elegant and personalized looks for special occasions, including matric balls. I specialize in Bobbi Brown products and have gained in-depth knowledge of their range, application techniques, and how to achieve flawless results for different skin tones and styles. My creativity, attention to detail, and ability to enhance natural beauty allow me to deliver professional-quality makeup that makes clients feel confident and radiant.</p>
</div>
<div class="profile-pic">💄</div>
</div>
</div>
</div>

<!-- ABOUT SECTION -->
<div id="about" class="section">
<div class="container">
<section class="content-section">
<h2>About Me</h2>
<p>Hello! I'm Ruby Joshua, a passionate makeup artist based in Cape Town, South Africa. My journey in makeup artistry began at a very young age with a deep fascination for beauty and transformation. What started as a personal interest has evolved into a professional skill that I've been refining for over two years.</p>
<p>I specialize in creating looks that enhance natural beauty while making my clients feel confident and beautiful for their special occasions. Whether it's a matric ball, wedding, or any celebration, I take pride in delivering personalized makeup services tailored to each client's unique features and preferences.</p>

<h3>My Expertise</h3>
<ul class="skills-list">
<li class="skill-item">Makeup Application</li>
<li class="skill-item">Bobbi Brown Products</li>
<li class="skill-item">Natural & Glam Looks</li>
<li class="skill-item">Color Matching</li>
<li class="skill-item">Contouring & Highlighting</li>
<li class="skill-item">Client Consultation</li>
</ul>
</section>

<section class="content-section">
<h3>Why Choose Me</h3>
<p>I believe that makeup should enhance your natural beauty, not mask it. My approach is personalized and attentive—I take the time to understand your vision, skin type, and preferences to create a look that makes you feel like the best version of yourself. With extensive experience using Bobbi Brown products and working with diverse skin tones, I ensure flawless, long-lasting results that photograph beautifully and feel comfortable throughout your event.</p>
</section>
</div>
</div>

<!-- SERVICES SECTION -->
<div id="services" class="section">
<div class="container">
<section class="content-section">
<h2>My Services</h2>
<p>I offer professional makeup services for various special occasions, ensuring you look and feel your absolute best.</p>

<div class="services-grid">
<div class="service-card">
<h4>✨ Matric Ball Makeup</h4>
<p>Specialized makeup for your special night. From natural elegance to full glam, I'll create a look that complements your dress and makes you shine.</p>
</div>

<div class="service-card">
<h4>💍 Bridal Makeup</h4>
<p>Beautiful, long-lasting bridal makeup that photographs perfectly and stays flawless throughout your wedding day.</p>
</div>

<div class="service-card">
<h4>🎉 Special Events</h4>
<p>Professional makeup for birthdays, graduations, photoshoots, and any occasion where you want to look your best.</p>
</div>

<div class="service-card">
<h4>💄 Makeup Consultations</h4>
<p>Personalized consultation to discuss your vision, try different looks, and plan the perfect makeup for your event.</p>
</div>
</div>

<div style="margin-top: 2em; padding: 1.5em; background: #fff5fa; border-radius: 12px; border-left: 4px solid var(--pink-1);">
<h3>Products I Use</h3>
<p>I work extensively with <strong>Bobbi Brown</strong> products, known for their high quality and natural-looking results. I have in-depth knowledge of their complete range and how to achieve flawless makeup for different skin tones and styles.</p>
</div>
</section>
</div>
</div>

<!-- EXPERIENCE SECTION -->
<div id="experience" class="section">
<div class="container">
<section class="content-section">
<h2>My Makeup Portfolio</h2>
<p style="text-align: center; margin-bottom: 2em;">View my complete portfolio showcasing 8 different makeup looks I've created. Download the PDF to see the full range of my work!</p>

<div style="text-align: center; margin: 2em 0;">
<a href="c:\Users\HPD\Downloads\make up looks.pdf" download="c:\Users\HPD\Downloads\make up looks.pdf" style="
  display: inline-block;
  background: linear-gradient(135deg, var(--pink-1), var(--accent));
  color: white;
  padding: 1.2em 2.5em;
  border-radius: 30px;
  text-decoration: none;
  font-weight: 700;
  font-size: 1.1rem;
  box-shadow: 0 5px 25px rgba(255, 105, 180, 0.3);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
" onmouseover="this.style.transform='translateY(-5px) scale(1.05)'; this.style.boxShadow='0 8px 35px rgba(255, 105, 180, 0.4)';" onmouseout="this.style.transform='translateY(0) scale(1)'; this.style.boxShadow='0 5px 25px rgba(255, 105, 180, 0.3)';">
  📄 Download My Portfolio (PDF)
</a>
</div>

<div style="margin-top: 2em; padding: 1.5em; background: #fff5fa; border-radius: 12px; border-left: 4px solid var(--pink-1);">
<h3>What's Inside:</h3>
<ul style="margin-left: 1.5em; margin-top: 0.5em; line-height: 1.8;">
<li>8 Complete makeup looks showcasing different styles</li>
<li>Natural glam to full creative looks</li>
<li>Examples of my work for matric balls, special events, and more</li>
<li>High-quality images of finished makeup applications</li>
</ul>
</div>
</section>

<section class="content-section">
<h2>Professional Experience</h2>

<div class="timeline-item">
<h4>Freelance Makeup Artist</h4>
<p><strong>Duration:</strong> 2023 - Present</p>
<ul>
<li>Provided professional makeup services for 15+ matric balls and special occasions</li>
<li>Specialized in natural and glam looks using Bobbi Brown products</li>
<li>Built strong client relationships through personalized consultations</li>
<li>Achieved 100% client satisfaction through attention to detail and customized approach</li>
<li>Managed bookings, scheduling, and client communications independently</li>
<li>Maintained strict hygiene standards and sanitized all tools between clients</li>
</ul>
</div>
</section>

<section class="content-section">
<h2>Education & Certifications</h2>
<table>
<thead>
<tr>
<th>Institution</th>
<th>Qualification</th>
<th>Year</th>
</tr>
</thead>
<tbody>
<tr>
<td>Plumstead High School</td>
<td>Matric Certificate</td>
<td>2024</td>
</tr>
<tr>
<td>CTU Training Solutions</td>
<td>Software Development (First Year)</td>
<td>2025-2026</td>
</tr>
<tr>
<td>Self-Taught</td>
<td>Makeup Artistry & Bobbi Brown Techniques</td>
<td>2023-Present</td>
</tr>
</tbody>
</table>

<div style="margin-top: 1em;">
<h3>Additional Certifications</h3>
<ul style="margin-left: 1.5em; margin-top: 0.5em;">
<li>AZ-900 Microsoft Azure Fundamentals</li>
<li>Python Certificate</li>
<li>CSS and HTML Certiport Certificate</li>
</ul>
</div>
</section>
</div>
</div>

<!-- CONTACT SECTION -->
<div id="contact" class="section">
<div class="container">
<section class="content-section">
<h2>Get In Touch</h2>
<p style="text-align: center; margin-bottom: 1.5em;">Ready to book your makeup session? I'd love to hear from you! Fill out the form below or contact me directly.</p>

<form id="contactForm" onsubmit="handleSubmit(event)">
<div class="form-group">
<label for="name">Name</label>
<input id="name" name="name" type="text" required placeholder="Your full name">
</div>

<div class="form-group">
<label for="email">Email</label>
<input id="email" name="email" type="email" required placeholder="your.email@example.com">
</div>

<div class="form-group">
<label for="event">Event Type</label>
<input id="event" name="event" type="text" placeholder="e.g., Matric Ball, Wedding, Birthday">
</div>

<div class="form-group">
<label for="date">Preferred Date</label>
<input id="date" name="date" type="date">
</div>

<div class="form-group">
<label for="message">Message</label>
<textarea id="message" name="message" required placeholder="Tell me about your event and the look you envision..."></textarea>
</div>

<button type="submit" class="submit-btn">Send Message</button>
</form>

<div id="formSuccess" style="display:none; margin-top:1em; padding: 1em; background: #d4edda; color: #155724; border-radius: 8px; text-align: center;">
<p>Thank you! Your message has been sent. I'll get back to you soon to discuss your booking.</p>
</div>

<div class="contact-details">
<h3>Contact Information</h3>
<p><strong>Email:</strong> <a href="mailto:rubyjoshua171@gmail.com">rubyjoshua171@gmail.com</a></p>
<p><strong>Phone:</strong> <a href="tel:+27698206900">+27 69 820 6900</a></p>
<p><strong>Location:</strong> Cape Town, Western Cape, South Africa</p>
<p><strong>Service Area:</strong> Cape Town and surrounding areas</p>
</div>
</section>
</div>
</div>

<footer>
<p>&copy; 2025 Ruby Joshua - Professional Makeup Artist</p>
</footer>

<script>
function showSection(sectionId) {
  const sections = document.querySelectorAll('.section');
  sections.forEach(section => {
    section.classList.remove('active');
  });
  document.getElementById(sectionId).classList.add('active');
  window.scrollTo(0, 0);
}

function handleSubmit(event) {
  event.preventDefault();
  document.getElementById('formSuccess').style.display = 'block';
  document.getElementById('contactForm').reset();
  setTimeout(() => {
    document.getElementById('formSuccess').style.display = 'none';
  }, 5000);
}
</script>
</body>
</html>
