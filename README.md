
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Anes & Nadia 💗</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;min-height:100vh;padding:25px 14px;
 font-family:Arial,sans-serif;color:#54263d;
 background:linear-gradient(135deg,#ffe1ec,#f8c5dd,#fce8f1);
}
.container{
 max-width:650px;margin:20px auto;background:#fff8fc;
 padding:25px;border-radius:25px;
 box-shadow:0 12px 40px #a84d7830;
}
h1{text-align:center;color:#d34c88;font-size:30px}
.subtitle{text-align:center;color:#98627d}
.heart{text-align:center;font-size:38px}
.progress{height:9px;background:#f3d5e3;border-radius:20px;margin:22px 0}
#bar{height:100%;width:0;background:#e45d9b;border-radius:20px;transition:.3s}
.question{font-size:21px;font-weight:bold;text-align:center;margin:25px 0}
.answers{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.answer{
 border:2px solid #f3d2e1;background:white;
 border-radius:17px;padding:10px;cursor:pointer;
 text-align:center;transition:.2s;color:#66364e;
}
.answer:hover{transform:translateY(-3px);border-color:#df75a5}
.answer.selected{border:3px solid #df4f91;background:#ffe6f1}
.picture{
 height:105px;border-radius:12px;margin-bottom:9px;
 display:flex;align-items:center;justify-content:center;
 font-size:48px;overflow:hidden;
 background:linear-gradient(135deg,#ffd8e8,#f5b9d5);
}
.picture img{width:100%;height:100%;object-fit:cover}
.answer strong{display:block;font-size:15px;padding:4px}
button{
 border:0;background:#df5794;color:white;
 padding:15px 20px;border-radius:30px;
 font-size:16px;font-weight:bold;cursor:pointer;
 width:100%;margin-top:20px;
}
button:hover{background:#c83f7d}
#result{text-align:center;display:none}
#result h2{color:#d34c88;font-size:28px}
.review{text-align:left;background:#fff;border-radius:14px;padding:12px;margin:10px 0}
.small{font-size:13px;color:#9a7186}
@media(max-width:420px){
 .container{padding:18px}
 .answers{gap:8px}
 .picture{height:85px}
}
</style>
</head>
<body>
<div class="container">
 <div class="heart">💗 💕 💗</div>
 <h1>Anes & Nadia</h1>
 <p class="subtitle">A little challenge made with love ✨</p>

 <div id="quiz">
  <div class="progress"><div id="bar"></div></div>
  <p class="small" id="number">Question 1 of 10</p>
  <div class="question" id="question"></div>
  <div class="answers" id="answers"></div>
  <button onclick="nextQuestion()" id="next">Next question 💗</button>
 </div>

 <div id="result">
  <div class="heart">💞</div>
  <h2>Your result, Nadia!</h2>
  <h1 id="score"></h1>
  <p id="message"></p>
  <div id="review"></div>
  <button onclick="location.reload()">Try again 💕</button>
  <p class="small">Made with love by Anes ❤️</p>
 </div>
</div>

<script>
const questions = [
 {
  q:"What's my dream way to spend a day with you?",
  a:["Going on an adventure","Staying home watching movies","Going out at night","Just spending time together"],
  e:["🌍","🍿","🌙","🥰"], correct:3
 },
 {
  q:"What's something that always makes me smile?",
  a:["Your messages","Your pictures","Your voice","Your silly jokes"],
  e:["💌","📸","🎧","😂"], correct:1
 },
 {
  q:"If I could travel anywhere with you, where would I go?",
  a:["Paris 🇫🇷","Italy 🇮🇹","Japan 🇯🇵","Somewhere peaceful, just us"],
  e:["🗼","🍝","🌸","🏝️"], correct:1
 },
 {
  q:"What's my biggest red flag? 😂",
  a:["Getting jealous","Overthinking","Being stubborn","Replying late"],
  e:["😤","🤯","😎","📱"], correct:2
 },
 {
  q:"What's my favorite thing about you?",
  a:["Your personality","Your smile","Your eyes","Everything"],
  e:["💗","😊","👀","🥹"], correct:3
 },
 {
  q:"If we had a whole night together, what would I choose?",
  a:["Deep conversations","Gaming together","Watching movies","Laughing about everything"],
  e:["🌌","🎮","🎬","🤣"], correct:1
 },
 {
  q:"What's one thing I would never get tired of?",
  a:["Talking to you","Looking at you","Making you laugh","All of these"],
  e:["💬","😍","😂","❤️"], correct:3
 },
 {
  q:"How would I react if you stole my hoodie?",
  a:["Ask for it back 😂","Let you keep it","Steal something of yours","Pretend to be mad"],
  e:["🙄","🧥","😈","😤"], correct:1
 },
 {
  q:"Where would I kiss you first? 💋",
  a:["Forehead","Cheek","Lips","Hand"],
  e:["🥹","😘","💋","🤍"], correct:2
 },
 {
  q:"What's my biggest dream for us?",
  a:["Making beautiful memories","Staying together through everything","Travelling the world together","Building a future together"],
  e:["📸","❤️","✈️","🏡"], correct:3
 }
];

let current=0;
let selected=[];
let score=0;

function showQuestion(){
 const q=questions[current];
 document.getElementById("number").textContent=
  `Question ${current+1} of 10`;
 document.getElementById("bar").style.width=
  (current*10)+"%";
 document.getElementById("question").textContent=q.q;
 document.getElementById("answers").innerHTML="";

 q.a.forEach((answer,i)=>{
  const card=document.createElement("div");
  card.className="answer"+(selected[current]===i?" selected":"");
  card.innerHTML=`
   <div class="picture">${q.e[i]}</div>
   <strong>${String.fromCharCode(65+i)}. ${answer}</strong>
  `;
  card.onclick=()=>{
   selected[current]=i;
   showQuestion();
  };
  document.getElementById("answers").appendChild(card);
 });

 document.getElementById("next").textContent=
  current===9?"See my result 💗":"Next question 💗";
}

function nextQuestion(){
 if(selected[current]===undefined){
  alert("Choose an answer first, Nadia! 💕");
  return;
 }
 if(current<9){
  current++;
  showQuestion();
 }else{
  showResult();
 }
}

function showResult(){
 score=0;
 let review="";
 questions.forEach((q,i)=>{
  const right=selected[i]===q.correct;
  if(right)score++;
  review+=`
   <div class="review">
    <strong>${i+1}. ${q.q}</strong><br>
    ${right?"💚 Correct!":"💗 Not quite!"}<br>
    <span class="small">Your answer: ${q.a[selected[i]]}<br>
    Correct answer: ${q.a[q.correct]}</span>
   </div>`;
 });
 document.getElementById("quiz").style.display="none";
 document.getElementById("result").style.display="block";
 document.getElementById("score").textContent=score+"/10";
 document.getElementById("review").innerHTML=review;
 document.getElementById("message").textContent=
  score===10?"WOW! You know Anes perfectly! 😭❤️":
  score>=7?"Awww! You know him really well! 💗":
  score>=4?"Not bad! More memories to make together 🥹":
  "Looks like you need more time together! 😂💕";
}

showQuestion();
</script>
</body>
</html>
