!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Doula Vida & Amor</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family: Arial, sans-serif;
}

body{
    background:#fffaf8;
    color:#444;
}

header{
    background:linear-gradient(135deg,#f7c5cc,#f8e1e7);
    padding:20px 8%;
    display:flex;
    justify-content:space-between;
    align-items:center;
}

.logo{
    font-size:28px;
    font-weight:bold;
    color:#b85c74;
}

nav a{
    text-decoration:none;
    color:#444;
    margin-left:20px;
    font-weight:bold;
}

.hero{
    min-height:80vh;
    display:flex;
    align-items:center;
    justify-content:center;
    text-align:center;
    padding:50px 8%;
    background:linear-gradient(rgba(255,255,255,.8),rgba(255,255,255,.8)),
    url('https://images.unsplash.com/photo-1516589178581-6cd7833ae3b2');
    background-size:cover;
    background-position:center;
}

.hero-content h1{
    font-size:3rem;
    color:#b85c74;
    margin-bottom:20px;
}

.hero-content p{
    font-size:1.2rem;
    margin-bottom:30px;
}

.btn{
    display:inline-block;
    background:#b85c74;
    color:white;
    padding:15px 30px;
    text-decoration:none;
    border-radius:30px;
}

section{
    padding:80px 8%;
}

.titulo{
    text-align:center;
    margin-bottom:50px;
    color:#b85c74;
    font-size:2rem;
}

.cards{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:25px;
}

.card{
    background:white;
    padding:30px;
    border-radius:15px;
    box-shadow:0 5px 15px rgba(0,0,0,.08);
}

.card h3{
    margin-bottom:15px;
    color:#b85c74;
}

.sobre{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:40px;
    align-items:center;
}

.sobre img{
    width:100%;
    border-radius:15px;
}

.depoimentos{
    background:#fdeff2;
}

.depoimento{
    background:white;
    padding:25px;
    border-radius:15px;
    margin-bottom:20px;
}

.contato{
    text-align:center;
}

form{
    max-width:600px;
    margin:auto;
}

input, textarea{
    width:100%;
    padding:15px;
    margin-bottom:15px;
    border:1px solid #ddd;
    border-radius:10px;
}

button{
    background:#b85c74;
    color:white;
    border:none;
    padding:15px 30px;
    border-radius:30px;
    cursor:pointer;
}

footer{
    background:#b85c74;
    color:white;
    text-align:center;
    padding:25px;
}

@media(max-width:768px){
    .sobre{
        grid-template-columns:1fr;
    }

    .hero-content h1{
        font-size:2rem;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">Doula Vida & Amor</div>
    <nav>
        <a href="#sobre">Sobre</a>
        <a href="#servicos">Serviços</a>
        <a href="#depoimentos">Depoimentos</a>
        <a href="#contato">Contato</a>
    </nav>
</header>

<section class="hero">
    <div class="hero-content">
        <h1>Seu parto com acolhimento, respeito e segurança</h1>
        <p>Acompanhamento emocional e físico durante a gestação, parto e pós-parto.</p>
        <a href="#contato" class="btn">Agendar Atendimento</a>
    </div>
</section>

<section id="sobre">
    <h2 class="titulo">Sobre Mim</h2>

    <div class="sobre">
        <img src="https://images.unsplash.com/photo-1517841905240-472988babdf9" alt="Doula">

        <div>
            <h3>Atendimento Humanizado</h3>
            <br>
            <p>
                Sou doula especializada em oferecer apoio contínuo às gestantes e suas famílias.
                Meu objetivo é proporcionar uma experiência positiva, respeitosa e acolhedora em todas as fases da maternidade.
            </p>
        </div>
    </div>
</section>

<section id="servicos">
    <h2 class="titulo">Serviços</h2>

    <div class="cards">
        <div class="card">
            <h3>Gestação</h3>
            <p>Orientações, encontros e preparação emocional para o parto.</p>
        </div>

        <div class="card">
            <h3>Parto</h3>
            <p>Acompanhamento contínuo com suporte físico e emocional.</p>
        </div>

        <div class="card">
            <h3>Pós-Parto</h3>
            <p>Auxílio na adaptação da família e nos cuidados iniciais.</p>
        </div>

        <div class="card">
            <h3>Plano de Parto</h3>
            <p>Construção personalizada do plano de parto da gestante.</p>
        </div>
    </div>
</section>

<section class="depoimentos" id="depoimentos">
    <h2 class="titulo">Depoimentos</h2>

    <div class="depoimento">
        "Ter uma doula ao meu lado trouxe tranquilidade e confiança para viver meu parto." – Ana Paula
    </div>

    <div class="depoimento">
        "Um atendimento extremamente humano e acolhedor. Recomendo a todas as gestantes." – Juliana
    </div>
</section>

<section class="contato" id="contato">
    <h2 class="titulo">Entre em Contato</h2>

    <form>
        <input type="text" placeholder="Nome">
        <input type="email" placeholder="E-mail">
        <input type="tel" placeholder="Telefone">
        <textarea rows="5" placeholder="Como posso ajudar?"></textarea>
        <button type="submit">Enviar Mensagem</button>
    </form>
</section>

<footer>
    © 2026 Doula Vida & Amor - Todos os direitos reservados.
</footer>

</body>
</html># Doula---Livia-Siqueira-
site de explanação de como é importante para uma grávida a presença de uma doula em sua gestação
