# https-orzulardagi_osmon.github.io
<!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8">
  <title>Orzulardagi Osmon</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

<div id="main">
  <h1>Orzungizni biz bilan ulashing</h1>
  <button id="startBtn">Ulashish</button>
</div>

<div id="formPage">
  <textarea id="orzuInput" placeholder="Orzuingizni yozing..."></textarea>
  <button id="sendBtn">Yuborish</button>
  <p id="javobText" style="display:none;">Biz sizning orzuingiz ushalishini tilaymiz 🙂</p>
</div>

<div id="adminPage">
  <h2>Orzular roʻyxati</h2>
  <ul id="orzuList"></ul>
</div>

<script src="script.js"></script>
</body>
</html>
// tugmalar
const startBtn = document.getElementById("startBtn");
const sendBtn = document.getElementById("sendBtn");

// sahifalar
const mainPage  = document.getElementById("main");
const formPage  = document.getElementById("formPage");
const adminPage = document.getElementById("adminPage");

const orzuInput = document.getElementById("orzuInput");
const orzuList  = document.getElementById("orzuList");

// bosilganda
startBtn.onclick = () => {
  mainPage.style.display = "none";
  formPage.style.display = "flex";
}

sendBtn.onclick = () => {
  const matn = orzuInput.value.trim();
  if (matn.length > 0) {
    alert("Biz sizning orzuingiz ushalishini tilaymiz 🙂");
    saqlash(matn);
    orzuInput.value = "";
  }
};

// localStorage ga yozib qo'yamiz
function saqlash(soz) {
  let all = JSON.parse(localStorage.getItem("orzular") || "[]");
  all.push(soz);
  localStorage.setItem("orzular", JSON.stringify(all));
}

// admin paneli :) 
function adminKirish() {
  const url = window.location.href;
  if (url.includes("#admin?parol=0099")) {
    mainPage.style.display = "none";
    formPage.style.display = "none";
    adminPage.style.display = "block";

    let all = JSON.parse(localStorage.getItem("orzular") || "[]");
    orzuList.innerHTML = "";
    all.forEach((a) => {
      const li = document.createElement("li");
      li.innerText = a;
      orzuList.appendChild(li);
    });
  }
}
adminKirish();
body {
  margin: 0;
  padding: 0;
  font-family: sans-serif;
  color: white;
  background: black;
  text-align: center;
}

#main {
  position: absolute;
  top: 0; left: 0;
  width: 100%; height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  background: #000;
}

#main h1 {
  font-size: 35px;
  margin-bottom: 20px;
}

#main button {
  padding: 15px 35px;
  font-size: 22px;
  background: #00ff75;
  border: none;
  border-radius: 5px;
  color: #000;
}

#formPage {
  display: none;
  min-height: 100vh;
  background: url("https://i.imgur.com/EKlG0dA.jpg") no-repeat center/cover;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

#formPage textarea {
  width: 80%;
  height: 150px;
  font-size: 18px;
  padding: 10px;
}

#formPage button {
  margin-top: 15px;
  padding: 15px 35px;
  background:#00ff75;
  border:none;
  font-size:20px;
}

#adminPage {
  display:none;
  padding: 30px;
}
