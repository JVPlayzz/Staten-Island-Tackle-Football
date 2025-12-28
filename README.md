<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Staten Island Football</title>

<meta name="viewport" content="width=390, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">

<style>
*{box-sizing:border-box}
body{
  font-family:-apple-system,BlinkMacSystemFont,Arial;
  background:linear-gradient(180deg,#0a0f1f,#020617);
  margin:0;color:#e5e7eb;text-align:center
}
.app{max-width:390px;margin:auto;min-height:100vh}
header{background:#020617;padding:28px}
main{padding:20px}
h1{font-size:2.2em;margin:0}
h2{font-size:1.9em}
.card{
  background:#0f172a;padding:28px;border-radius:18px;
  box-shadow:0 0 30px rgba(30,144,255,.25)
}
button{
  width:100%;padding:18px;font-size:1.25em;
  background:#1e90ff;color:#fff;border:none;border-radius:14px
}
button:disabled{background:#475569}
input,select{
  width:100%;padding:18px;margin:14px 0;
  border-radius:12px;border:none;font-size:1.1em
}
.hidden{display:none}
.loading-bar{
  background:#1e293b;border-radius:12px;
  overflow:hidden;margin-top:20px
}
.loading-fill{
  height:22px;width:0;
  background:#1e90ff;
  animation:load 3s forwards
}
@keyframes load{to{width:100%}}
.accept{color:#22c55e;font-size:1.6em}
.reject{color:#ef4444;font-size:1.4em}
.practice{
  margin-top:15px;padding:15px;
  background:#020617;border-radius:12px
}
.scan{animation:pulse 1.2s infinite}
@keyframes pulse{0%{opacity:.3}50%{opacity:1}100%{opacity:.3}}
.teamReveal{
  font-size:1.6em;margin-top:20px;
  animation:pop .6s ease-out forwards
}
@keyframes pop{from{transform:scale(.5);opacity:0}to{transform:scale(1);opacity:1}}
</style>
</head>

<body>
<div class="app">

<!-- HOME -->
<div id="homePage">
<header><h1>Staten Island Football</h1></header>
<main>
<div class="card">
<p>Official Staten Island tackle football league.</p>
<button onclick="goToRegistration()">Register Now</button>
</div>
</main>
</div>

<!-- REGISTRATION -->
<div id="registrationPage" class="hidden">
<header><h1>Registration</h1></header>
<main>
<div class="card">
<input id="firstName" placeholder="First Name">
<input id="lastName" placeholder="Last Name">
<input id="phone" placeholder="Phone Number">

<select id="position">
<option value="">Select Position</option>
<option>Quarterback (QB)</option>
<option>Running Back (RB)</option>
<option>Wide Receiver (WR)</option>
<option>Safety (S)</option>
<option>Tight End (TE)</option>
<option>Linebacker (LB)</option>
<option>Offensive Line (OL)</option>
<option>Defensive Line (DL)</option>
</select>

<select id="season">
<option value="">Select Season</option>
<option>Spring 2026</option><option>Fall 2026</option>
<option>Spring 2027</option><option>Fall 2027</option>
<option>Spring 2028</option><option>Fall 2028</option>
<option>Spring 2029</option><option>Fall 2029</option>
<option>Spring 2030</option><option>Fall 2030</option>
</select>

<button id="submitBtn" disabled onclick="startApproval()">Submit</button>
</div>
</main>
</div>

<!-- APPROVAL -->
<div id="approvalPage" class="hidden">
<header><h1>Coach Approval</h1></header>
<main>
<div class="card">
<p><strong>CONGRATS! Coaches will see u soon!</strong></p>
<div class="loading-bar"><div class="loading-fill"></div></div>
</div>
</main>
</div>

<!-- RESULT -->
<div id="resultPage" class="hidden">
<header><h1>Status</h1></header>
<main>
<div class="card" id="resultText"></div>
</main>
</div>

<!-- PRANK -->
<div id="prankPage" class="hidden">
<header><h1>😂</h1></header>
<main>
<div class="card">
<h2>YOU GOT PRANKED BY JAKE VOTO LOL 🤣</h2>
</div>
</main>
</div>

</div>

<script>
const inputs=document.querySelectorAll("input,select");
inputs.forEach(i=>i.oninput=checkForm);

function checkForm(){
 submitBtn.disabled=!(
  firstName.value &&
  lastName.value &&
  phone.value &&
  position.value &&
  season.value
 );
}

function goToRegistration(){
 homePage.classList.add("hidden");
 registrationPage.classList.remove("hidden");
}

function startApproval(){
 registrationPage.classList.add("hidden");
 approvalPage.classList.remove("hidden");
 setTimeout(showResult,3000);
}

function practiceDateFromSeason(){
 const [term,year]=season.value.split(" ");
 const month=term==="Spring"?2:8; // March / September
 const d=new Date(year,month,15);
 return d.toDateString();
}

function showResult(){
 approvalPage.classList.add("hidden");
 resultPage.classList.remove("hidden");

 const accepted=[
  "Quarterback (QB)",
  "Running Back (RB)",
  "Wide Receiver (WR)",
  "Safety (S)"
 ];

 const teams=[
  "Staten Island Sharks",
  "Tottenville Bulls",
  "North Shore Knights",
  "Richmond Hill Hawks"
 ];

 const coaches=[
  "Coach Mike DeLuca",
  "Coach Anthony Russo",
  "Coach Brian O’Connor",
  "Coach Salvatore Marino",
  "Coach Kevin Romano"
 ];

 const team=teams[Math.floor(Math.random()*teams.length)];
 const coach=coaches[Math.floor(Math.random()*coaches.length)];

 if(accepted.includes(position.value)){
  resultText.innerHTML=`
   <div class="accept">✅ ACCEPTED</div>
   <p class="scan">Assigning Team & Coach...</p>
  `;

  setTimeout(()=>{
   resultText.innerHTML+=`
    <div class="teamReveal">🏆 ${team}</div>
    <p><strong>Head Coach:</strong> ${coach}</p>
    <div class="practice">
      📍 South Shore Athletic Complex – Field 3<br>
      📅 ${practiceDateFromSeason()}<br>
      ⏰ 6:30 PM – 8:30 PM
    </div>
   `;
  },1500);
 } else {
  resultText.innerHTML=`
   <div class="reject">❌ NOT ACCEPTED</div>
   <p>Thank u for registering.</p>
  `;
 }

 setTimeout(()=>{
  resultPage.classList.add("hidden");
  prankPage.classList.remove("hidden");
 },5500);
}
</script>

</body>
</html>
