
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>School Project</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    min-height: 100vh;
    font-family: Arial, sans-serif;
    background: #eef1f5;
    color: #333;
    transition: 1s;
}

.project {
    max-width: 750px;
    margin: 60px auto;
    padding: 35px;
    background: white;
    border-radius: 10px;
    box-shadow: 0 5px 20px #0001;
}

.header {
    border-bottom: 2px solid #ddd;
    padding-bottom: 15px;
}

.header h2 {
    color: #34495e;
}

.details {
    margin-top: 35px;
    line-height: 2;
}

.project-button {
    margin-top: 30px;
    padding: 13px 25px;
    background: #34495e;
    color: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
}

.project-button:hover {
    background: #526b85;
}

/* LOVE LETTER */

body.romantic {
    background: linear-gradient(135deg, #ffe0eb, #f6b6cc, #e9c5ff);
    font-family: Georgia, serif;
    color: #914d69;
    overflow-x: hidden;
}

.love-letter {
    display: none;
    width: 90%;
    max-width: 600px;
    margin: 50px auto;
    padding: 35px;
    background: #fffaf2;
    border-radius: 15px;
    box-shadow: 0 10px 40px #a64d7940;
    line-height: 1.9;
    animation: reveal 1.5s ease;
    position: relative;
    z-index: 2;
}

.love-letter h1 {
    text-align: center;
    color: #c65f88;
    font-family: Georgia, serif;
}

.love-letter p {
    white-space: pre-line;
}

.signature {
    text-align: right;
    margin-top: 35px;
    font-style: italic;
}

.heart {
    position: fixed;
    bottom: -30px;
    animation: float 7s linear forwards;
    pointer-events: none;
    opacity: .7;
}

@keyframes reveal {
    from {
        opacity: 0;
        transform: translateY(30px) scale(.95);
    }
    to {
        opacity: 1;
        transform: translateY(0) scale(1);
    }
}

@keyframes float {
    to {
        transform: translateY(-110vh) rotate(360deg);
        opacity: 0;
    }
}

.music-label {
    text-align: center;
    font-size: 13px;
    margin-top: 20px;
}
</style>
</head>

<body>

<!-- NORMAL SCHOOL PROJECT -->

<div class="project" id="project">

    <div class="header">
        <p>ACADEMIC PROJECT | 2026</p>
        <h2>Personal Reflection and Appreciation</h2>
    </div>

    <div class="details">
        <p><b>Subject:</b> Personal Development</p>
        <p><b>Project Title:</b> Understanding the Importance of Special Connections</p>
        <p><b>Prepared by:</b> Your Name</p>
        <p><b>Submitted to:</b> My Special Teacher</p>

        <hr>

        <h3>Introduction</h3>
        <p>
            This project aims to discuss the importance of
            meaningful connections, appreciation, and the
            little things that make life special.
        </p>

        <h3>Project Content</h3>
        <p>
            Click the button below to view the complete
            presentation.
        </p>
    </div>

    <button class="project-button" onclick="revealLetter()">
        View Project →
    </button>

</div>


<!-- SECRET LOVE LETTER -->

<div class="love-letter" id="loveLetter">

    <h1>To My Favorite Person ♡</h1>

    <p>Dear Love,</p>

    <p>
I know you probably expected an ordinary project, but I actually have something more special to show you.

I just wanted to take this opportunity to tell you how much you mean to me.

You make my ordinary days feel special. Your presence, your smile, and even the smallest moments we share mean more to me than words can explain.

I may not always find the perfect words to express my feelings, but I hope you know that I genuinely appreciate you.

Thank you for being part of my life. I hope I can continue making you happy, supporting you, and reminding you how special you are.

If there's one thing I want you to remember, it's that you are loved, appreciated, and important to me.

    </p>

    <p class="signature">
        With all my love,<br>
        Your Name ♡
    </p>

    <div class="music-label">
        ♫ A song dedicated to you ♫
    </div>

</div>

<audio id="backgroundMusic" loop>
    <source src="song.mp3" type="audio/mpeg">
</audio>

<script>

function revealLetter() {

    document.getElementById("project").style.display = "none";

    document.body.classList.add("romantic");

    document.getElementById("loveLetter").style.display = "block";

    const music = document.getElementById("backgroundMusic");

    music.play().catch(() => {
        alert("Please check that song.mp3 is in the same folder as this HTML file.");
    });

    setInterval(createHeart, 500);
}

function createHeart() {

    const heart = document.createElement("div");

    heart.className = "heart";
    heart.innerHTML = "♡";

    heart.style.left = Math.random() * 100 + "vw";
    heart.style.fontSize = (15 + Math.random() * 25) + "px";
    heart.style.animationDuration = (4 + Math.random() * 4) + "s";

    document.body.appendChild(heart);

    setTimeout(() => heart.remove(), 8000);
}

</script>

</body>
</html>