<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For My Kuchupuchu</title>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
<style>
body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background: linear-gradient(135deg, #ffb6c1, #ffc0cb, #ffd1dc);
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    margin: 0;
}
.slide {
    display: none;
    background: rgba(255,255,255,0.9);
    padding: 30px;
    border-radius: 20px;
    text-align: center;
    width: 90%;
    max-width: 600px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.1);
}
.slide.active { display: block; }
button {
    padding: 10px 20px;
    margin: 20px 10px 0 10px;
    border: none;
    border-radius: 10px;
    background-color: #ff6b6b;
    color: white;
    font-size: 1rem;
    cursor: pointer;
}
.game-area {
    width: 100%;
    height: 300px;
    background-color: #ffeef2;
    border-radius: 15px;
    margin-top: 20px;
    position: relative;
    overflow: hidden;
}
.image-placeholder {
    width: 100%;
    height: 150px;
    background: linear-gradient(135deg, #ffb6c1 0%, #ffc0cb 100%);
    border-radius: 15px;
    display: flex;
    align-items: center;
    justify-content: center;
    margin: 15px 0;
    color: #fff;
    font-size: 1.2rem;
    box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
}
</style>
</head>
<body>

<!-- Slide 1: Letter -->
<div class="slide active" id="slide1">
    <h2>Dear Kuchupuchu 💖</h2>
    <p>Sorry for my bad behaviour 😔. I hope you forgive me.</p>
    <p>Here’s a special message just for you 💌</p>
    <div class="image-placeholder">A Special Memory For You 💖</div>
    <div class="signature">
        <p><strong>With all my love,</strong></p>
        <p>Yours sincerely,</p>
        <p>ur kishuuuu</p>
    </div>
    <button onclick="nextSlide()">Next</button>
</div>

<!-- Slide 2: Song -->
<div class="slide" id="slide2">
    <h2>Your Special Song 🎵</h2>
    <audio id="mysong" controls autoplay>
        <source src="song.mp3" type="audio/mpeg">
        Your browser does not support the audio element.
    </audio>
    <button onclick="prevSlide()">Previous</button>
    <button onclick="nextSlide()">Next</button>
</div>

<!-- Slide 3: Cute Note -->
<div class="slide" id="slide3">
    <h2>Sweet Note ✏️</h2>
    <p>Sorry dear 💖, you are very special to me.</p>
    <p>Keep smiling, always 😊</p>
    <button onclick="prevSlide()">Previous</button>
    <button onclick="nextSlide()">Next</button>
</div>

<!-- Slide 4: Game -->
<div class="slide" id="slide4">
    <h2>Fun Game 🎮</h2>
    <p>Click on the hearts! Catch 10 hearts to unlock a surprise letter ❤️</p>
    <div class="game-area" id="game"></div>
    <div id="finalLetter" style="display:none;">
        <h2>Yay! 🎉</h2>
        <p>You caught 10 hearts! Here's a special letter again 💌</p>
        <p>Dear Kuchupuchu, I love you and hope this makes you smile 😘</p>
    </div>
    <button onclick="prevSlide()">Previous</button>
</div>

<script>
let currentSlide = 1;
const totalSlides = 4;

function showSlide(n) {
    for (let i = 1; i <= totalSlides; i++) {
        document.getElementById('slide' + i).classList.remove('active');
    }
    document.getElementById('slide' + n).classList.add('active');
    currentSlide = n;
}

function nextSlide() {
    if(currentSlide < totalSlides) showSlide(currentSlide + 1);
}

function prevSlide() {
    if(currentSlide > 1) showSlide(currentSlide - 1);
}

// Game Logic
const game = document.getElementById('game');
let score = 0;
if(game){
    function spawnHeart(){
        let heart = document.createElement('div');
        heart.textContent = '❤️';
        heart.style.position = 'absolute';
        heart.style.top = '0px';
        heart.style.left = Math.random() * (game.clientWidth - 30) + 'px';
        heart.style.fontSize = '2rem';
        game.appendChild(heart);

        let top = 0;
        let interval = setInterval(()=>{
            top += 2;
            heart.style.top = top + 'px';
            if(top > game.clientHeight - 30) {
                top = 0;
                heart.style.left = Math.random() * (game.clientWidth - 30) + 'px';
            }
        }, 20);

        heart.onclick = () => {
            score++;
            heart.remove();
            if(score < 10) spawnHeart();
            else {
                document.getElementById('finalLetter').style.display = 'block';
            }
        }
    }
    spawnHeart();
}
</script>

</body>
</html>
