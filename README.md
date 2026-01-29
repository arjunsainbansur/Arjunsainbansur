inde.html
<!--
**arjunsainbansur/Arjunsainbansur** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Government Vacancy Portal ENTERPRISE + Razorpay</title>
<script src="https://checkout.razorpay.com/v1/checkout.js"></script>
<style>
:root{--bg:#f4f6f8;--card:#fff;--main:#0b5ed7;--text:#000}
body.dark{--bg:#121212;--card:#1f1f1f;--main:#4dabf7;--text:#fff}
body{margin:0;font-family:Arial;background:var(--bg);color:var(--text)}
header{background:var(--main);color:#fff;padding:25px;text-align:center}
nav{background:#083a8c;padding:12px;text-align:center}
nav a{color:white;margin:0 15px;text-decoration:none;font-weight:bold}
.container{max-width:1100px;margin:auto;padding:20px}
.card{background:var(--card);padding:15px;margin:15px 0;border-radius:10px;box-shadow:0 2px 8px rgba(0,0,0,.2)}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:15px}
button{background:var(--main);color:white;border:none;padding:10px 15px;border-radius:6px;cursor:pointer}
input,select{width:100%;padding:10px;margin:6px 0;border-radius:6px;border:1px solid #ccc}
footer{background:var(--main);color:white;text-align:center;padding:12px}
</style>
</head>
<body>

<header>
<h1>Government Vacancy Portal ENTERPRISE</h1>
<p>Enterprise Job + Real Payment System</p>
<button onclick="toggleDark()">🌙 Dark Mode</button>
</header>

<nav>
<a href="#dashboard">Dashboard</a>
<a href="#jobs">Vacancies</a>
<a href="#apply">Apply</a>
<a href="#payment">Payment</a>
<a href="#admin">Admin</a>
<a href="#login">Login</a>
</nav>

<div class="container" id="dashboard">
<h2>Analytics Dashboard</h2>
<div class="grid">
<div class="card"><h3>Total Jobs</h3><p id="totalJobs">0</p></div>
<div class="card"><h3>Total Users</h3><p id="totalUsers">0</p></div>
<div class="card"><h3>Applications</h3><p id="totalApps">0</p></div>
<div class="card"><h3>Payments</h3><p id="totalPay">0</p></div>
</div>
</div>

<div class="container" id="jobs">
<h2>Vacancies</h2>
<input id="searchInput" placeholder="Search job..." onkeyup="filterJobs()">
<div id="jobList"></div>
</div>

<div class="container" id="apply">
<h2>Apply for Job</h2>
<div class="card">
<input id="appName" placeholder="Name">
<input id="appEmail" placeholder="Email">
<input type="file">
<button onclick="submitApplication()">Submit Application</button>
</div>
</div>

<div class="container" id="payment">
<h2>Application Fee Payment (Razorpay)</h2>
<div class="card">
<p>Fee: ₹100</p>
<button id="payBtn">Pay Now</button>
<p id="payStatus"></p>
</div>
</div>

<div class="container" id="admin">
<h2>Admin Panel</h2>
<div class="card">
<input id="jobTitle" placeholder="Job Title">
<input id="jobQual" placeholder="Qualification">
<input id="jobDate" placeholder="Last Date">
<button onclick="addJob()">Post Job</button>
</div>
<h3>Applications List</h3>
<div id="appList"></div>
</div>

<div class="container" id="login">
<h2>Login System</h2>
<div class="card">
<input id="username" placeholder="Username">
<input id="password" type="password" placeholder="Password">
<select id="role"><option>User</option><option>Admin</option></select>
<button onclick="register()">Register</button>
<button onclick="login()">Login</button>
</div>
</div>

<footer>© 2026 Government Vacancy Portal ENTERPRISE</footer>

<script>
let jobs=JSON.parse(localStorage.getItem('jobs'))||[
{title:'Clerk',qual:'Graduate',date:'30 June 2026'},
{title:'Police Constable',qual:'12th Pass',date:'15 July 2026'}];
let users=JSON.parse(localStorage.getItem('users'))||[];
let appsData=JSON.parse(localStorage.getItem('appsData'))||[];
let payments=Number(localStorage.getItem('payments')||0);

function displayJobs(){
 jobList.innerHTML='';
 jobs.forEach((j,i)=>{
 jobList.innerHTML+=`<div class='card job'><h3>${j.title}</h3><p>${j.qual}</p><p>${j.date}</p><button onclick='removeJob(${i})'>Delete</button></div>`;
 });
 updateDashboard();
}

function addJob(){
 jobs.push({title:jobTitle.value,qual:jobQual.value,date:jobDate.value});
 localStorage.setItem('jobs',JSON.stringify(jobs));
 displayJobs();
}

function removeJob(i){ jobs.splice(i,1); localStorage.setItem('jobs',JSON.stringify(jobs)); displayJobs(); }

function filterJobs(){
 let s=searchInput.value.toLowerCase();
 document.querySelectorAll('.job').forEach(j=>{
 let t=j.innerText.toLowerCase();
 j.style.display=t.includes(s)?'block':'none';
 });
}

function submitApplication(){
 appsData.push({name:appName.value,email:appEmail.value});
 localStorage.setItem('appsData',JSON.stringify(appsData));
 alert('Application Saved. Please Pay Fee');
 renderApps(); updateDashboard();
}

function renderApps(){
 appList.innerHTML='';
 appsData.forEach(a=>{
 appList.innerHTML+=`<div class='card'><p>${a.name} - ${a.email}</p></div>`;
 });
}

// Razorpay Demo
document.getElementById('payBtn').onclick=function(){
 var options={
 key:'YOUR_RAZORPAY_KEY',
 amount:10000,
 currency:'INR',
 name:'Gov Vacancy Portal',
 description:'Application Fee',
 handler:function(response){
 payments++; localStorage.setItem('payments',payments);
 payStatus.innerText='Payment Success: '+response.razorpay_payment_id;
 updateDashboard();
 }
 };
 var rzp=new Razorpay(options); rzp.open();
}

function register(){ users.push({u:username.value,p:password.value,r:role.value}); localStorage.setItem('users',JSON.stringify(users)); updateDashboard(); }
function login(){ let ok=users.find(x=>x.u===username.value&&x.p===password.value); alert(ok?'Login Success':'Invalid'); }

function updateDashboard(){
 totalJobs.innerText=jobs.length;
 totalUsers.innerText=users.length;
 totalApps.innerText=appsData.length;
 totalPay.innerText=payments;
}

function toggleDark(){document.body.classList.toggle('dark')}

displayJobs(); renderApps(); updateDashboard();
</script>
</body>
</html>
