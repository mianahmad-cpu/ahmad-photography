<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Ahmad Photography</title>  
  
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">  
  
<style>  
*{  
    margin:0;  
    padding:0;  
    box-sizing:border-box;  
    scroll-behavior:smooth;  
    font-family: 'Poppins', sans-serif;  
}  
  
body{  
    background:#0f0f0f;  
    color:white;  
}  
  
header{  
    position:fixed;  
    width:100%;  
    padding:20px 50px;  
    display:flex;  
    justify-content:space-between;  
    align-items:center;  
    background:rgba(0,0,0,0.7);  
    backdrop-filter:blur(10px);  
    z-index:1000;  
}  
  
header h1{  
    letter-spacing:3px;  
    font-weight:700;  
}  
  
nav a{  
    color:white;  
    text-decoration:none;  
    margin-left:30px;  
    transition:0.3s;  
}  
  
nav a:hover{  
    color:#f39c12;  
}  
  
.hero{  
    height:100vh;  
    background:url('https://images.unsplash.com/photo-1492724441997-5dc865305da7') no-repeat center/cover;  
    display:flex;  
    justify-content:center;  
    align-items:center;  
    flex-direction:column;  
    text-align:center;  
}  
  
.hero h2{  
    font-size:50px;  
    animation:fadeIn 2s ease-in-out;  
}  
  
.hero p{  
    margin-top:15px;  
    font-size:18px;  
    opacity:0.8;  
}  
  
.btn{  
    margin-top:25px;  
    padding:12px 30px;  
    background:#f39c12;  
    border:none;  
    color:white;  
    cursor:pointer;  
    transition:0.3s;  
    border-radius:30px;  
}  
  
.btn:hover{  
    background:#e67e22;  
    transform:scale(1.05);  
}  
  
section{  
    padding:100px 50px;  
    text-align:center;  
}  
  
.gallery{  
    display:grid;  
    grid-template-columns:repeat(auto-fit,minmax(280px,1fr));  
    gap:20px;  
    margin-top:40px;  
}  
  
.gallery img{  
    width:100%;  
    border-radius:15px;  
    transition:0.4s;  
}  
  
.gallery img:hover{  
    transform:scale(1.05);  
}  
  
.about p{  
    max-width:700px;  
    margin:20px auto;  
    opacity:0.8;  
    line-height:1.6;  
}  
  
.contact-box{  
    max-width:500px;  
    margin:30px auto;  
}  
  
.contact-box input,   
.contact-box textarea{  
    width:100%;  
    padding:12px;  
    margin:10px 0;  
    border:none;  
    border-radius:8px;  
}  
  
footer{  
    background:black;  
    padding:20px;  
    text-align:center;  
    opacity:0.7;  
}  
  
@keyframes fadeIn{  
    from{opacity:0; transform:translateY(30px);}  
    to{opacity:1; transform:translateY(0);}  
}  
  
@media(max-width:768px){  
    header{  
        flex-direction:column;  
    }  
    nav{  
        margin-top:10px;  
    }  
}  
</style>  
</head>  
  
<body>  
  
<header>  
    <h1>AHMAD</h1>  
    <nav>  
        <a href="#home">Home</a>  
        <a href="#gallery">Gallery</a>  
        <a href="#about">About</a>  
        <a href="#contact">Contact</a>  
    </nav>  
</header>  
  
<section class="hero" id="home">  
    <h2>Capturing Cinematic Moments</h2>  
    <p>Professional Photographer | Weddings • Portraits • Events</p>  
    <button class="btn" onclick="document.getElementById('contact').scrollIntoView()">Book Now</button>  
</section>  
  
<section id="gallery">  
    <h2>My Portfolio</h2>  
    <div class="gallery">  
        <img src="https://images.unsplash.com/photo-1504203700686-0f8e3d1b75e9">  
        <img src="https://images.unsplash.com/photo-1519681393784-d120267933ba">  
        <img src="https://images.unsplash.com/photo-1472214103451-9374bd1c798e">  
        <img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee">  
    </div>  
</section>  
  
<section class="about" id="about">  
    <h2>About Me</h2>  
    <p>  
        Hi, I'm Ahmad — a passionate photographer who transforms moments into timeless memories.  
        I specialize in wedding shoots, cinematic portraits, and event photography.  
        My goal is to capture emotions, not just pictures.  
    </p>  
</section>  
  
<section id="contact">  
    <h2>Contact Me</h2>  
    <div class="contact-box">  
        <input type="text" placeholder="Your Name">  
        <input type="email" placeholder="Your Email">  
        <textarea rows="5" placeholder="Your Message"></textarea>  
        <button class="btn">Send Message</button>  
    </div>  
</section>  
  
<footer>  
    © 2026 Ahmad Photography | All Rights Reserved  
</footer>  
  
</body>  
</html>  
