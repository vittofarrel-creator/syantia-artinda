#   
<!DOCTYPE html>  
<html lang="id">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Untuk Syantia Artinda ❤️</title>  
  
<style>  
body {  
    margin: 0;  
    padding: 0;  
    font-family: 'Segoe UI', sans-serif;  
    background: linear-gradient(135deg, #ff6f91, #ff9671);  
    overflow: hidden;  
    display: flex;  
    justify-content: center;  
    align-items: center;  
    height: 100vh;  
    text-align: center;  
    color: white;  
}  
  
.container {  
    background: rgba(255,255,255,0.15);  
    backdrop-filter: blur(15px);  
    padding: 35px;  
    border-radius: 25px;  
    width: 90%;  
    max-width: 550px;  
    box-shadow: 0 15px 40px rgba(0,0,0,0.3);  
    z-index: 2;  
    animation: fadeIn 2s ease-in-out;  
}  
  
h1 {  
    font-size: 28px;  
    margin-bottom: 15px;  
}  
  
p {  
    font-size: 17px;  
    line-height: 1.6;  
}  
  
.spotify {  
    margin-top: 20px;  
    border-radius: 15px;  
    overflow: hidden;  
}  
  
.heart {  
    position: fixed;  
    top: -10px;  
    font-size: 20px;  
    animation: fall linear infinite;  
    color: #fff;  
}  
  
@keyframes fall {  
    to {  
        transform: translateY(110vh);  
    }  
}  
  
@keyframes fadeIn {  
    from {opacity: 0; transform: translateY(20px);}  
    to {opacity: 1; transform: translateY(0);}  
}  
</style>  
</head>  
  
<body>  
  
<div class="container">  
    <h1>Untuk Syantia Artinda ❤️</h1>  
    <p>  
        Kalau lagu ini terputar, aku selalu teringat kamu.  
        Tentang perasaan yang sulit dijelaskan,  
        tentang rindu yang selalu menemukan jalannya pulang.  
    </p>  
    <p>  
        Terima kasih sudah menjadi bagian terindah dalam hidupku.  
        Semoga setiap nada yang kita dengar hari ini,  
        menjadi saksi bahwa cinta ini nyata.  
    </p>  
  
    <div class="spotify">  
        <iframe style="border-radius:12px"   
        src="https://open.spotify.com/embed/track/1fDFHXcykq4iw8Gg7s5hG9?utm_source=generator"   
        width="100%" height="80" frameBorder="0"   
        allowfullscreen="" allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture">  
        </iframe>  
    </div>  
</div>  
  
<script>  
function createHeart() {  
    const heart = document.createElement("div");  
    heart.classList.add("heart");  
    heart.innerHTML = "❤️";  
    heart.style.left = Math.random() * 100 + "vw";  
    heart.style.animationDuration = (Math.random() * 3 + 2) + "s";  
    heart.style.opacity = Math.random();  
    heart.style.fontSize = (Math.random() * 20 + 15) + "px";  
    document.body.appendChild(heart);  
  
    setTimeout(() => {  
        heart.remove();  
    }, 5000);  
}  
  
setInterval(createHeart, 200);  
</script>  
  
</body>  
</html>  
