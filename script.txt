
const lines=[
  "I love you jaan ❤️",
  "I love you mommy 🤍",
  "I love you jaanu 💖"
];

let level=0;
const text=document.getElementById("text");
const meter=document.getElementById("level");
const bgm=document.getElementById("bgm");

document.getElementById("start").onclick=()=>{
  bgm.play();
  nextStage();
};

function nextStage(){
  const line=lines[Math.floor(Math.random()*lines.length)];
  const mode=Math.floor(Math.random()*4);
  level=Math.min(100,level+5);
  meter.innerText=level;

  text.className="";
  text.innerText="";

  if(mode===0) typeMode(line);
  if(mode===1) rainMode(line);
  if(mode===2) danceMode(line);
  if(mode===3) dreamMode(line);

  setTimeout(nextStage,4000);
}

function typeMode(line){
  text.className="type";
  text.innerText=line;
}

function rainMode(line){
  for(let i=0;i<12;i++){
    const d=document.createElement("div");
    d.className="rain";
    d.innerText=line;
    d.style.left=Math.random()*100+"%";
    d.style.fontSize="14px";
    document.body.appendChild(d);
    setTimeout(()=>d.remove(),4000);
  }
}

function danceMode(line){
  text.innerText=line;
  text.style.animation="danceText 1s infinite alternate";
}

function dreamMode(line){
  text.innerText=line;
  text.style.opacity=0.7;
}

document.addEventListener("click",()=>{
  level=Math.min(100,level+2);
  meter.innerText=level;
  if(level===100) alert("This love has no end ♾️❤️");
});
