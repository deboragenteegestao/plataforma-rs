https://plataforma-debora.web.app

plataforma-RS/
│
├── index.html          → Tela inicial + login
├── style.css           → Design responsivo (rosa, branco e preto)
├── app.js              → Lógica da plataforma (Firebase)
├── firebase-config.js  → Configurações do Firebase
└── assets/             → imagens, ícones, logo se quiser

<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <title>Plataforma R&S - Débora</title>
  <link rel="stylesheet" href="style.css">
  <!-- Firebase SDK -->
  <script src="https://www.gstatic.com/firebasejs/8.10.0/firebase-app.js"></script>
  <script src="https://www.gstatic.com/firebasejs/8.10.0/firebase-auth.js"></script>
  <script src="https://www.gstatic.com/firebasejs/8.10.0/firebase-firestore.js"></script>
</head>
<body>
  <header>
    <h1>Plataforma R&S - Débora</h1>
  </header>

  <!-- Login -->
  <section id="loginSection" class="container">
    <h2>Olá, candidato! Eu sou a Débora 😄</h2>
    <p>Bem-vindo(a) à minha plataforma de vagas. Aqui você não paga nada para se candidatar!</p>

    <input type="email" id="emailLogin" placeholder="E-mail">
    <input type="password" id="senhaLogin" placeholder="Senha">
    <button onclick="login()">Entrar</button>
  </section>

  <!-- Painel do Candidato -->
  <section id="painelCandidato" class="container" style="display:none;">
    <h2 id="bemvindoCandidato"></h2>
    <h3>Vagas disponíveis</h3>
    <div id="vagasCandidato"></div>
  </section>

  <!-- Painel do Admin -->
  <section id="painelAdmin" class="container" style="display:none;">
    <h2>Painel Administrador</h2>
    <h3>Cadastrar Vaga</h3>
    <input type="text" id="tituloVaga" placeholder="Título">
    <textarea id="descricaoVaga" placeholder="Descrição"></textarea>
    <button onclick="cadastrarVaga()">Salvar</button>

    <h3>Vagas abertas</h3>
    <div id="listaVagasAdmin"></div>
  </section>

  <script src="firebase-config.js"></script>
  <script src="app.js"></script>
</body>
</html>

// ⚠️ Substituir pelos dados do seu Firebase
const firebaseConfig = {
  apiKey: "SUA_API_KEY",
  authDomain: "SEU_PROJETO.firebaseapp.com",
  projectId: "SEU_PROJETO",
  storageBucket: "SEU_PROJETO.appspot.com",
  messagingSenderId: "SEU_ID",
  appId: "SUA_APP_ID"
};

firebase.initializeApp(firebaseConfig);
const auth = firebase.auth();
const db = firebase.firestore();


// LOGIN
function login(){
  let email = document.getElementById("emailLogin").value;
  let senha = document.getElementById("senhaLogin").value;
  
  auth.signInWithEmailAndPassword(email, senha)
    .then(user => {
      if(email.includes("admin")) {
        document.getElementById("loginSection").style.display="none";
        document.getElementById("painelAdmin").style.display="block";
        carregarVagasAdmin();
      } else {
        document.getElementById("loginSection").style.display="none";
        document.getElementById("painelCandidato").style.display="block";
        document.getElementById("bemvindoCandidato").innerText = "Bem-vindo(a), " + email;
        carregarVagasCandidato();
      }
    })
    .catch(err => alert(err.message));
}

// CADASTRAR VAGA (Admin)
function cadastrarVaga(){
  let titulo = document.getElementById("tituloVaga").value;
  let descricao = document.getElementById("descricaoVaga").value;

  db.collection("vagas").add({
    titulo, descricao, dataInicio: new Date(), candidatos: []
  });
  alert("Vaga cadastrada!");
  carregarVagasAdmin();
}

// LISTAR VAGAS (Admin)
function carregarVagasAdmin(){
  let lista = document.getElementById("listaVagasAdmin");
  lista.innerHTML = "";
  db.collection("vagas").get().then(snapshot=>{
    snapshot.forEach(doc=>{
      let v = doc.data();
      lista.innerHTML += `<p><strong>${v.titulo}</strong> - ${v.descricao}</p>`;
    });
  });
}

// LISTAR VAGAS (Candidato)
function carregarVagasCandidato(){
  let vagasDiv = document.getElementById("vagasCandidato");
  vagasDiv.innerHTML = "";
  db.collection("vagas").get().then(snapshot=>{
    snapshot.forEach(doc=>{
      let v = doc.data();
      vagasDiv.innerHTML += `<div><strong>${v.titulo}</strong><br>${v.descricao}<br>
      <button onclick="candidatar('${doc.id}')">Candidatar-se</button></div>`;
    });
  });
}

// CANDIDATURA
function candidatar(vagaId){
  let user = auth.currentUser;
  if(user){
    db.collection("vagas").doc(vagaId).update({
      candidatos: firebase.firestore.FieldValue.arrayUnion({
        email: user.email,
        status: "em análise",
        data: new Date()
      })
    });
    alert("Você se candidatou!");
  }
}

firebase login
firebase init
firebase deploy
  
