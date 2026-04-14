<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Tic Tac Toe PRO</title>

<style>
:root{
  --bg:#0f172a;
  --card:#1e293b;
  --text:white;
}

.light{
  --bg:#f1f5f9;
  --card:#e2e8f0;
  --text:#111;
}

body{
  background:var(--bg);
  color:var(--text);
  text-align:center;
  font-family:Arial;
}

.board{
  display:grid;
  grid-template-columns:repeat(3,90px);
  gap:10px;
  justify-content:center;
  margin-top:20px;
}

.cell{
  width:90px;
  height:90px;
  background:var(--card);
  font-size:35px;
  display:flex;
  align-items:center;
  justify-content:center;
  border-radius:10px;
  cursor:pointer;
  transition:0.2s;
}

.cell:hover{transform:scale(1.05);}

.win{
  background:#22c55e !important;
  animation:flash 0.5s infinite alternate;
}

@keyframes flash{
  from{opacity:1;}
  to{opacity:0.5;}
}

button, select{
  margin:5px;
  padding:8px 12px;
  border:none;
  border-radius:8px;
  background:#3b82f6;
  color:white;
  cursor:pointer;
}

.score{
  margin-top:10px;
}
</style>
</head>

<body>

<h1>🎮 Tic Tac Toe PRO 😈</h1>

<select id="mode">
  <option value="ai">🤖 AI</option>
  <option value="pvp">👥 2 Players</option>
</select>

<button onclick="toggleTheme()">🌗 Theme</button>

<h2 id="status"></h2>

<div class="score">
X: <span id="xScore">0</span> |
O: <span id="oScore">0</span>
</div>

<div class="board" id="board"></div>

<button onclick="restart()">🔄 Restart</button>

<script>
let cells=["","","","","","","","",""];
let current="X";
let gameActive=true;

let xScore=localStorage.getItem("xScore")||0;
let oScore=localStorage.getItem("oScore")||0;

const board=document.getElementById("board");

function updateScore(){
  document.getElementById("xScore").innerText=xScore;
  document.getElementById("oScore").innerText=oScore;
}

function createBoard(){
  board.innerHTML="";
  cells.forEach((v,i)=>{
    let d=document.createElement("div");
    d.className="cell";
    d.innerText=v;
    d.onclick=()=>move(i);
    board.appendChild(d);
  });
}

function move(i){
  if(cells[i]||!gameActive)return;
  cells[i]=current;

  if(check()) return;

  current=current==="X"?"O":"X";
  createBoard();
  status();

  if(document.getElementById("mode").value==="ai" && current==="O"){
    setTimeout(aiMove,300);
  }
}

function aiMove(){
  let bestScore=-Infinity;
  let moveIndex;

  for(let i=0;i<9;i++){
    if(cells[i]===""){
      cells[i]="O";
      let score=minimax(cells,0,false);
      cells[i]="";
      if(score>bestScore){
        bestScore=score;
        moveIndex=i;
      }
    }
  }

  cells[moveIndex]="O";
  if(check()) return;

  current="X";
  createBoard();
  status();
}

function minimax(board,depth,isMax){
  let result=evaluate();
  if(result!==null) return result;

  if(isMax){
    let best=-Infinity;
    for(let i=0;i<9;i++){
      if(board[i]===""){
        board[i]="O";
        best=Math.max(best,minimax(board,depth+1,false));
        board[i]="";
      }
    }
    return best;
  }else{
    let best=Infinity;
    for(let i=0;i<9;i++){
      if(board[i]===""){
        board[i]="X";
        best=Math.min(best,minimax(board,depth+1,true));
        board[i]="";
      }
    }
    return best;
  }
}

function evaluate(){
  const win=[
    [0,1,2],[3,4,5],[6,7,8],
    [0,3,6],[1,4,7],[2,5,8],
    [0,4,8],[2,4,6]
  ];

  for(let w of win){
    let[a,b,c]=w;
    if(cells[a]&&cells[a]===cells[b]&&cells[a]===cells[c]){
      return cells[a]==="O"?10:-10;
    }
  }

  if(!cells.includes("")) return 0;
  return null;
}

function check(){
  const win=[
    [0,1,2],[3,4,5],[6,7,8],
    [0,3,6],[1,4,7],[2,5,8],
    [0,4,8],[2,4,6]
  ];

  for(let w of win){
    let[a,b,c]=w;
    if(cells[a]&&cells[a]===cells[b]&&cells[a]===cells[c]){
      highlight(w);
      gameActive=false;

      if(cells[a]==="X"){
        xScore++;
        localStorage.setItem("xScore",xScore);
      }else{
        oScore++;
        localStorage.setItem("oScore",oScore);
      }

      updateScore();
      document.getElementById("status").innerText=cells[a]+" Wins 🎉";
      return true;
    }
  }

  if(!cells.includes("")){
    document.getElementById("status").innerText="Draw 🤝";
    gameActive=false;
    return true;
  }

  return false;
}

function highlight(arr){
  let c=document.querySelectorAll(".cell");
  arr.forEach(i=>c[i].classList.add("win"));
}

function restart(){
  cells=["","","","","","","","",""];
  current="X";
  gameActive=true;
  createBoard();
  status();
}

function status(){
  document.getElementById("status").innerText=current+" Turn";
}

function toggleTheme(){
  document.body.classList.toggle("light");
}

updateScore();
createBoard();
status();
</script>

</body>
</html># index.html
