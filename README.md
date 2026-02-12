<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Valentine ❤️</title>
<style>
body{
    margin:0;
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(to right,#f8cdda,#fbc2eb);
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
}

.card{
    background:white;
    width:90%;
    max-width:400px;
    padding:25px;
    border-radius:20px;
    text-align:center;
    box-shadow:0 10px 30px rgba(0,0,0,0.1);
}

button{
    padding:10px 20px;
    border:none;
    border-radius:20px;
    margin:10px;
    cursor:pointer;
    font-size:16px;
}

.yes{
    background:#ff4d88;
    color:white;
}

.no{
    background:#eee;
}

.hidden{
    display:none;
}

img{
    width:100%;
    border-radius:15px;
    margin-top:10px;
}
</style>
</head>
<body>

<div class="card" id="page1">
    <h2>💖 PATOOTIEEE 💖</h2>
    <p>Will you be my Valentine? 🥺</p>
    <button class="yes" onclick="showPage('page2')">YES ❤️</button>
    <button class="no" onclick="moveNo(this)">NO 💔</button>
</div>

<div class="card hidden" id="page2">
    <h2>Your Valentine Gifts 🎁</h2>
    <button onclick="showPage('memory')">Gift 1</button>
    <button onclick="showPage('letter')">Gift 2</button>
    <button onclick="showPage('music')">Gift 3</button>
    <br>
    <button onclick="showPage('page1')">Back</button>
</div>

<div class="card hidden" id="memory">
    <h3>Our First Special Moment ❤️</h3>
    <img src="https://via.placeholder.com/300x200">
    <p>Cooking memories together 👩‍🍳👨‍🍳</p>
    <button onclick="showPage('page2')">Back to Gifts</button>
</div>

<div class="card hidden" id="letter">
    <h3>My Dearest Love 💌</h3>
    <p>
    I fell for you in a way I never expected.  
    Every day feels brighter because of you.  
    You are my favorite person forever. ❤️
    </p>
    <button onclick="showPage('page2')">Back to Gifts</button>
</div>

<div class="card hidden" id="music">
    <h3>Our Love Sounds Like This 🎵</h3>
    <audio controls>
        <source src="your-song.mp3" type="audio/mpeg">
    </audio>
    <button onclick="showPage('page2')">Back to Gifts</button>
</div>

<script>
function showPage(id){
    let pages=document.querySelectorAll('.card');
    pages.forEach(p=>p.classList.add('hidden'));
    document.getElementById(id).classList.remove('hidden');
}

function moveNo(btn){
    btn.style.position='absolute';
    btn.style.top=Math.random()*80+'%';
    btn.style.left=Math.random()*80+'%';
}
</script>

</body>
</html>
