<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/2.16.105/pdf.min.js"></script>

<style>
body{margin:0;font-family:Arial;background:#2b2b2b;color:white;}
.tela{display:none;} .ativa{display:block;}

input,select,button{
  display:block;margin:10px auto;padding:10px;
  width:80%;max-width:320px;
}

.livro{
  background:#3a3a3a;margin:10px;padding:10px;border-radius:10px;
  display:flex;gap:10px;
}

.capa{width:90px;height:120px;}

#leitura{
  position:fixed; inset:0;
  background:black;
}

#leitor{
  width:100%; height:100%;
  display:flex; justify-content:center; align-items:center;
}

.botaoPlus{
  position:fixed; bottom:20px; right:20px;
  width:60px;height:60px;
  background:#ff9800;border-radius:50%;
  display:flex;justify-content:center;align-items:center;
  font-size:30px;color:white;
}
</style>
</head>

<body>

<!-- LOGIN -->
<div id="login" class="tela ativa">
  <h2>Entrar</h2>

  <input id="nomeConta" placeholder="Seu nome">

  <select id="idiomaUsuario">
    <option value="pt">Português</option>
    <option value="en">English</option>
    <option value="es">Español</option>
  </select>

  <input type="file" id="foto" accept="image/*">

  <button onclick="entrar()">Continuar</button>
</div>

<!-- HOME -->
<div id="home" class="tela">
  <h2>📚 Biblioteca</h2>

  <div style="display:flex;gap:10px;padding:10px;">
    <img id="fotoPerfil" style="width:40px;height:40px;border-radius:50%;">
    <span id="nomeUsuario"></span>
  </div>

  <div id="listaLivros"></div>

  <div id="formLivro" style="display:none;">
    <input type="file" id="file" accept="application/pdf">

    <select id="idiomaLivro">
      <option value="pt">Português</option>
      <option value="en">English</option>
      <option value="es">Español</option>
    </select>

    <input id="titulo" placeholder="Nome do livro">

    <button id="btnAdd" onclick="adicionarLivro()">Adicionar</button>
  </div>

  <div class="botaoPlus" onclick="toggleForm()">+</div>
</div>

<!-- LEITOR -->
<div id="leitura" class="tela">
  <div id="leitor"></div>
</div>

<script>
let usuario=null;
let livros=[];
let db;
let pdfDoc=null;
let paginaAtual=1;
let carregando=false;

// 🔥 IndexedDB
const request=indexedDB.open("BibliotecaDB",1);

request.onupgradeneeded=e=>{
  db=e.target.result;
  db.createObjectStore("livros",{keyPath:"nome"});
};

request.onsuccess=e=>{
  db=e.target.result;
  carregarLivrosDB();
};

function salvarLivroDB(livro){
  const tx=db.transaction("livros","readwrite");
  tx.objectStore("livros").put(livro);
}

function carregarLivrosDB(){
  const tx=db.transaction("livros","readonly");
  const store=tx.objectStore("livros");

  store.openCursor().onsuccess=e=>{
    const cursor=e.target.result;
    if(cursor){
      livros.push(cursor.value);
      cursor.continue();
      atualizarLista();
    }
  };
}

// carregar usuario
window.onload=()=>{
  const dados=JSON.parse(localStorage.getItem("dados"));
  if(dados){
    usuario=dados.usuario;

    nomeUsuario.innerText=usuario.nome;
    fotoPerfil.src=usuario.foto;

    mostrar("home");
  }
};

// salvar usuario
function salvarUser(){
  localStorage.setItem("dados",JSON.stringify({usuario}));
}

// login
function entrar(){
  const nome=nomeConta.value.trim();
  const idioma=idiomaUsuario.value;

  if(!nome)return alert("Digite seu nome!");

  const fotoFile=foto.files[0];

  const salvar=(img)=>{
    usuario={nome,idioma,foto:img};
    salvarUser();

    nomeUsuario.innerText=nome;
    fotoPerfil.src=img;

    mostrar("home");
  };

  if(fotoFile){
    const r=new FileReader();
    r.onload=e=>salvar(e.target.result);
    r.readAsDataURL(fotoFile);
  }else{
    salvar("https://via.placeholder.com/40");
  }
}

function mostrar(t){
  document.querySelectorAll(".tela").forEach(x=>x.classList.remove("ativa"));
  document.getElementById(t).classList.add("ativa");
}

function toggleForm(){
  formLivro.style.display = formLivro.style.display==="none"?"block":"none";
}

// adicionar livro
async function adicionarLivro(){
  if(carregando) return;

  carregando=true;

  const btn=document.getElementById("btnAdd");
  btn.innerText="Carregando...";
  btn.disabled=true;

  try{
    const file=document.getElementById("file").files[0];
    const titulo=document.getElementById("titulo").value.trim();
    const idiomaLivro=document.getElementById("idiomaLivro").value;

    if(!file||!titulo){
      alert("Preencha!");
      return;
    }

    const data=await file.arrayBuffer();

    const pdf=await pdfjsLib.getDocument({data}).promise;
    const page=await pdf.getPage(1);

    const canvas=document.createElement("canvas");
    const ctx=canvas.getContext("2d");

    const vp=page.getViewport({scale:2});
    canvas.width=vp.width;
    canvas.height=vp.height;

    await page.render({canvasContext:ctx,viewport:vp}).promise;

    const capa=canvas.toDataURL();

    const livro={
      nome:titulo,
      idioma:idiomaLivro,
      capa:capa,
      data:data
    };

    livros.push(livro);
    salvarLivroDB(livro);

    atualizarLista();
    toggleForm();

  }catch(e){
    alert("Erro ao adicionar livro");
    console.error(e);
  }

  carregando=false;
  btn.innerText="Adicionar";
  btn.disabled=false;
}

// lista
function atualizarLista(){
  listaLivros.innerHTML="";

  livros
    .filter(l=>l.idioma===usuario.idioma)
    .forEach(l=>{
      const div=document.createElement("div");
      div.className="livro";

      div.innerHTML=`<img src="${l.capa}" class="capa">${l.nome}`;
      div.onclick=()=>abrir(l);

      listaLivros.appendChild(div);
    });
}

// abrir
async function abrir(l){
  mostrar("leitura");

  pdfDoc=await pdfjsLib.getDocument({data:l.data}).promise;
  paginaAtual=1;
  renderizarPagina(paginaAtual);
}

// render HD
async function renderizarPagina(n){
  const page=await pdfDoc.getPage(n);

  const base=page.getViewport({scale:1});

  const scale=Math.max(
    window.innerWidth/base.width,
    window.innerHeight/base.height
  );

  const viewport=page.getViewport({scale});

  const canvas=document.createElement("canvas");
  const ctx=canvas.getContext("2d");

  const dpr=window.devicePixelRatio||1;

  canvas.width=viewport.width*dpr;
  canvas.height=viewport.height*dpr;

  canvas.style.width=viewport.width+"px";
  canvas.style.height=viewport.height+"px";

  ctx.setTransform(dpr,0,0,dpr,0,0);

  await page.render({canvasContext:ctx,viewport}).promise;

  leitor.innerHTML="";
  leitor.appendChild(canvas);
}

// swipe
let startX=0;

document.addEventListener("touchstart",e=>{
  startX=e.touches[0].clientX;
});

document.addEventListener("touchend",e=>{
  let endX=e.changedTouches[0].clientX;

  if(endX<startX-50 && paginaAtual<pdfDoc.numPages){
    paginaAtual++;
    renderizarPagina(paginaAtual);
  }

  if(endX>startX+50){
    if(paginaAtual===1){
      mostrar("home");
      return;
    }
    paginaAtual--;
    renderizarPagina(paginaAtual);
  }
});
</script>

</body>
</html>
