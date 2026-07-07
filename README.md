# global-wall
My Global Wall Project
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Global Wall</title>

<style>

body{
background:#111;
font-family:Arial;
color:white;
margin:0;
padding:20px;
}

h1{
text-align:center;
}

.wall{
display:grid;
grid-template-columns:repeat(4,1fr);
gap:15px;
margin-top:30px;
}

.poster{
background:#222;
border:2px solid #444;
padding:20px;
text-align:center;
border-radius:10px;
transition:0.3s;
}

.poster:hover{
transform:scale(1.05);
border-color:gold;
}

.poster img{
width:100%;
height:150px;
object-fit:cover;
border-radius:8px;
}

button{
margin-top:10px;
padding:10px 20px;
background:gold;
border:none;
cursor:pointer;
border-radius:8px;
}

</style>

</head>

<body>

<h1>🌍 GLOBAL WALL</h1>

<p align="center">
Welcome to the World's Biggest Digital Wall
</p>

<div class="wall">

<div class="poster">

<img src="https://via.placeholder.com/300x150">

<h3>Your Company</h3>

<p>Poster Slot</p>

<a href="https://google.com" target="_blank">

<button>Visit Website</button>

</a>

</div>

<div class="poster">

<img src="https://via.placeholder.com/300x150">

<h3>Available</h3>

<p>₹100</p>

</div>

<div class="poster">

<img src="https://via.placeholder.com/300x150">

<h3>Available</h3>

<p>₹100</p>

</div>

<div class="poster">

<img src="https://via.placeholder.com/300x150">

<h3>Available</h3>

<p>₹100</p>

</div>

</div>

</body>

</html>
