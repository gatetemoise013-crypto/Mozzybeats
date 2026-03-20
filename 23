<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Gatete Video Hub</title>
<style>
body {
  margin:0;
  font-family: Arial;
  background:#0f0f0f;
  color:white;
}
header {
  background:#202020;
  padding:15px;
  text-align:center;
  font-size:24px;
  color:red;
}
.container {
  display:flex;
  flex-wrap:wrap;
  justify-content:center;
  margin-top:20px;
}
.video-card {
  background:#1c1c1c;
  margin:10px;
  padding:10px;
  border-radius:10px;
  width:300px;
}
video {
  width:100%;
  border-radius:10px;
}
button {
  margin-top:5px;
  padding:8px;
  border:none;
  background:red;
  color:white;
  cursor:pointer;
}
.views, .likes {
  font-size:14px;
  color:#aaa;
}
</style>
</head>

<body>

<header>🔥 Gatete Video Hub 🔥</header>

<div class="container">

  <div class="video-card">
    <video controls>
      <source src="video1.mp4" type="video/mp4">
    </video>
    <div class="views">Views: <span id="v1">0</span></div>
    <button onclick="like(1)">👍 Like</button>
    <div class="likes" id="l1">Likes: 0</div>
  </div>

  <div class="video-card">
    <video controls>
      <source src="video2.mp4" type="video/mp4">
    </video>
    <div class="views">Views: <span id="v2">0</span></div>
    <button onclick="like(2)">👍 Like</button>
    <div class="likes" id="l2">Likes: 0</div>
  </div>

</div>

<script>
// Views
function updateViews(id) {
  let v = localStorage.getItem("views"+id) || 0;
  v++;
  localStorage.setItem("views"+id, v);
  document.getElementById("v"+id).innerText = v;
}
updateViews(1);
updateViews(2);

// Likes
function like(id){
  let l = localStorage.getItem("likes"+id) || 0;
  l++;
  localStorage.setItem("likes"+id, l);
  document.getElementById("l"+id).innerText = "Likes: " + l;
}
</script>

</body>
</html>
