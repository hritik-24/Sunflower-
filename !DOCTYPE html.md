<!DOCTYPE html>  
<html>  
<head>  
<title>Valentine</title>  
  
<style>  
body{  
text-align:center;  
background:linear-gradient(#ff9a9e,#fad0c4);  
font-family:Arial;  
overflow:hidden;  
}  
  
h1{  
margin-top:120px;  
font-size:42px;  
color:white;  
}  
  
button{  
padding:15px 35px;  
font-size:20px;  
border:none;  
border-radius:12px;  
margin:20px;  
cursor:pointer;  
position:relative;  
}  
  
#yes{  
background:red;  
color:white;  
}  
  
#no{  
background:white;  
position:absolute;  
}  
  
.heart{  
position:fixed;  
font-size:24px;  
animation:fall 5s linear infinite;  
}  
  
@keyframes fall{  
0%{top:-10%;}  
100%{top:100%;}  
}  
</style>  
</head>  
  
<body>  
  
<h1>Will you be my Valentine? ❤️</h1>  
  
<button id="yes" onclick="yesClick()">YES</button>  
<button id="no" onmouseover="moveNo()">NO</button>  
  
<script>  
  
function yesClick(){  
window.location.href="https://wa.me/9519950713?text=I%20said%20YES%20❤️";  
}  
  
function moveNo(){  
let btn=document.getElementById("no");  
btn.style.top=Math.random()*400+"px";  
btn.style.left=Math.random()*400+"px";  
}  
  
setInterval(function(){  
let heart=document.createElement("div");  
heart.innerHTML="❤️";  
heart.className="heart";  
heart.style.left=Math.random()*100+"%";  
document.body.appendChild(heart);  
setTimeout(()=>heart.remove(),5000);  
},300);  
  
</script>  
  
</body>  
</html>  
