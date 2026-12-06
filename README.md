# Ex 09 Event Registration Web Application
## Date:6.12.2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
~~~html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Sports Day Events</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Arial,sans-serif;background:#1b1b2f;min-height:100vh;display:flex;align-items:center;justify-content:center;padding:16px}
.phone{width:100%;max-width:380px;border:8px solid #0d0d0d;border-radius:36px;background:linear-gradient(160deg,#e8f1ff,#c9dcff 50%,#ffe3d0)}
.screen{display:none;flex-direction:column;align-items:center;padding:24px 20px;min-height:640px}
.screen.active{display:flex}
.logo{width:100%;height:auto;color:#0b3d91;font-weight:bold;text-align:center}
h1{color:#0b3d91;margin:20px 0 6px;font-size:24px;text-align:center}
h2{color:#d62828;margin:20px 0 14px;font-size:17px;text-align:center}
.big{font-size:80px;margin-top:20px}
p{color:#444;font-size:14px;text-align:center;margin-bottom:22px}
.btn{width:100%;padding:12px;margin-bottom:12px;border:0;border-radius:6px;background:#e63b19;color:#fff;font-weight:bold;cursor:pointer}
.btn.b{background:#0b3d91}
ul{list-style:none;width:100%}
li{background:#fff;margin-bottom:10px;padding:12px;border-radius:8px;border-left:5px solid #e63b19;font-weight:bold;cursor:pointer}
form{width:100%}
label{display:block;font-size:12px;font-weight:bold;margin:8px 0 3px}
input,select{width:100%;padding:9px;border:1px solid #9bb4d9;border-radius:6px}
.link{background:none;border:0;color:#0b3d91;text-decoration:underline;cursor:pointer;margin-top:8px}
</style>
</head>
<body>
<div class="phone">

<section class="screen active" id="home">
  <img class="logo" src="logo.png" alt="Saveetha Engineering College">
  <div class="big">🏆</div>
  <h1>SPORTS DAY EVENTS</h1>
  <p>Register now and join the sports celebration!</p>
  <button class="btn" onclick="show('events')">View Events</button>
  <button class="btn b" onclick="show('register')">Register</button>
</section>

<section class="screen" id="events">
  <img class="logo" src="logo.png" alt="Saveetha Engineering College">
  <h2>UPCOMING EVENTS</h2>
  <ul id="list"></ul>
  <button class="link" onclick="show('home')">← Back</button>
</section>

<section class="screen" id="register">
  <img class="logo" src="logo.png" alt="Saveetha Engineering College">
  <h2>EVENT REGISTRATION FORM</h2>
  <form id="form">
    <label>Full Name</label><input id="name" required>
    <label>Email ID</label><input id="email" type="email" required>
    <label>Mobile Number</label><input id="mobile" pattern="[0-9]{10}" maxlength="10" required>
    <label>Department</label><input id="dept" required>
    <label>Register Number</label><input id="regno" required>
    <label>Age</label><input id="age" type="number" min="16" max="40" required>
    <label>Gender</label>
    <select id="gender" required><option value="">Select</option><option>Male</option><option>Female</option><option>Other</option></select>
    <label>Event</label><select id="event" required></select>
    <button class="btn" style="margin-top:14px">Register</button>
  </form>
  <button class="link" onclick="show('home')">← Back</button>
</section>

<section class="screen" id="thanks">
  <img class="logo" src="logo.png" alt="Saveetha Engineering College">
  <div class="big">🎉</div>
  <h1>THANK YOU</h1>
  <p id="msg">We are waiting for your participation!</p>
  <button class="btn" onclick="show('home')">Back to Home</button>
</section>

</div>
<script>
const events=["Athletics","Badminton","Volleyball","Cricket","Kabaddi","Carrom","Chess"];
const sel=document.getElementById("event");
sel.innerHTML='<option value="">Select event</option>';
events.forEach(e=>{
  const li=document.createElement("li");li.textContent=e;
  li.onclick=()=>{sel.value=e;show("register")};
  document.getElementById("list").appendChild(li);
  sel.add(new Option(e));
});
function show(id){
  document.querySelectorAll(".screen").forEach(s=>s.classList.remove("active"));
  document.getElementById(id).classList.add("active");
}
document.getElementById("form").onsubmit=function(e){
  e.preventDefault();
  document.getElementById("msg").textContent=
    document.getElementById("name").value+", you are registered for "+sel.value+". See you there!";
  this.reset();show("thanks");
};
</script>
</body>
</html>
~~~


## OUTPUT:
<img width="1707" height="945" alt="image" src="https://github.com/user-attachments/assets/7f30051e-72da-4da4-8858-b3b6351378d7" />
<img width="1707" height="937" alt="image" src="https://github.com/user-attachments/assets/5e8901e3-080d-4864-a808-e626baa76d80" />
<img width="1382" height="937" alt="image" src="https://github.com/user-attachments/assets/fed8cf95-6325-4c91-a8f2-34c86efa3b44" />
<img width="1635" height="922" alt="image" src="https://github.com/user-attachments/assets/fbe581d8-3739-42b5-a953-7cd7bef1bac2" />




## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
