<!DOCTYPE html>
<html>
<head>
<title>Simple Bank</title>
<style>
body{
font-family: Arial;
background:#f2f2f2;
text-align:center;
}

.container{
background:white;
width:300px;
margin:auto;
padding:20px;
margin-top:100px;
border-radius:10px;
box-shadow:0 0 10px gray;
}

input{
width:90%;
padding:10px;
margin:10px;
}

button{
padding:10px 20px;
background:#2a7de1;
color:white;
border:none;
border-radius:5px;
cursor:pointer;
}

.dashboard{
display:none;
}

.balance{
font-size:30px;
color:green;
}
</style>
</head>

<body>

<div class="container" id="login">
<h2>Simple Bank Login</h2>
<input type="text" id="user" placeholder="Username"><br>
<input type="password" id="pass" placeholder="Password"><br>
<button onclick="login()">Login</button>
</div>

<div class="container dashboard" id="dashboard">
<h2>Welcome to Simple Bank</h2>
<p>Your Balance</p>
<div class="balance">?50,000</div>
<button onclick="logout()">Logout</button>
</div>

<script>
function login(){
let u=document.getElementById("user").value;
let p=document.getElementById("pass").value;

if(u==="admin" && p==="1234"){
document.getElementById("login").style.display="none";
document.getElementById("dashboard").style.display="block";
}else{
alert("Wrong login");
}
}

function logout(){
location.reload();
}
</script>

</body>
</html>
