# fernanda-p-gina-web
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lumina Cosméticos | Beleza Natural & Vegana</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
    <style>
        :root {
            --rosa: #e91e63;
            --rosa-claro: #f8bbd0;
            --bege: #f5e8e0;
        }
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: 'Segoe UI', sans-serif;
            line-height: 1.6;
            color: #333;
        }

        /* Header */
        header {
            background: linear-gradient(135deg, #e91e63, #f06292);
            color: white;
            position: fixed;
            width: 100%;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        nav {
            max-width: 1300px;
            margin: 0 auto;
            padding: 1rem 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .logo {
            font-size: 2.2rem;
            font-weight: 800;
            letter-spacing: 2px;
        }
        .nav-links a {
            color: white;
            text-decoration: none;
            margin: 0 18px;
            font-weight: 500;
            transition: 0.3s;
        }
        .nav-links a:hover { opacity: 0.8; }

        /* Hero */
        .hero {
            background: linear-gradient(rgba(0,0,0,0.4), rgba(0,0,0,0.4)), url('https://source.unsplash.com/1600x900/?cosmetics,beauty') center/cover no-repeat;
            height: 100vh;
            display: flex;
            align-items: center;
            text-align: center;
            color: white;
            margin-top: 76px;
        }
        .hero-content {
            max-width: 900px;
            margin: 0 auto;
            padding: 0 20px;
        }
        .hero h1 {
            font-size: 4rem;
            margin-bottom: 20px;
        }
        .hero p {
            font-size: 1.5rem;
            margin-bottom: 30px;
        }
        .btn {
            background: white;
            color: #e91e63;
            padding: 16px 45px;
            border: none;
            border-radius: 50px;
            font-size: 1.3rem;
            font-weight: bold;
            cursor: pointer;
            transition: 0.4s;
            margin: 10px;
        }
        .btn:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(233, 30, 99, 0.3);
        }

        /* Seções */
        section {
            padding: 90px 20px;
        }
        .section-title {
            text-align: center;
            font-size: 2.8rem;
            margin-bottom: 60px;
            color: var(--rosa);
        }

        /* Produtos em Destaque */
        .produtos {
            background: var(--bege);
        }
        .grid {
            max-width: 1300px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }
        .card {
            background: white;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
            transition: 0.4s;
        }
        .card:hover {
            transform: translateY(-15px);
        }
        .card img {
            width: 100%;
            height: 280px;
            object-fit: cover;
        }
        .card-content {
            padding: 25px;
        }
        .card h3 {
            color: var(--rosa);
            margin-bottom: 8px;
        }
        .preco {
            font-size: 1.6rem;
            font-weight: bold;
            color: var(--rosa);
            margin: 12px 0;
        }
        .add-cart {
            width: 100%;
            padding: 14px;
            background: var(--rosa);
            color: white;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            font-weight: bold;
            font-size: 1.1rem;
        }

        /* Benefícios */
        .beneficios {
            background: white;
        }
        .beneficios-grid {
            max-width: 1300px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
            text-align: center;
        }
        .beneficio {
            padding: 20px;
        }
        .beneficio i {
            font-size: 3.5rem;
            color: var(--rosa);
            margin-bottom: 20px;
        }

        /* Depoimentos */
        .depoimentos {
            background: #f8f1f3;
        }
        .depoimento {
            background: white;
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.08);
        }

        footer {
            background: #222;
            color: white;
            text-align: center;
            padding: 60px 20px;
        }

        @media (max-width: 768px) {
            .hero h1 { font-size: 2.8rem; }
        }
    </style>
</head>
<body>

    <!-- HEADER -->
    <header>
        <nav>
            <div class="logo">LUMINA</div>
            <div class="nav-links">
                <a href="#">Início</a>
                <a href="#produtos">Produtos</a>
                <a href="#beneficios">Por que nós?</a>
                <a href="#">Blog</a>
                <a href="#">Contato</a>
            </div>
            <i class="fas fa-shopping-bag" style="font-size:1.8rem; cursor:pointer;" onclick="verCarrinho()"></i>
        </nav>
    </header>

    <!-- HERO -->
    <section class="hero">
        <div class="hero-content">
            <h1>Beleza que ilumina de dentro para fora</h1>
            <p>Cosméticos 100% veganos • Ingredientes naturais • Resultados visíveis</p>
            <button class="btn" onclick="document.getElementById('produtos').scrollIntoView({behavior: 'smooth'})">
                Explorar Produtos
            </button>
            <button class="btn" style="background:transparent; color:white; border:2px solid white;" onclick="document.getElementById('beneficios').scrollIntoView({behavior: 'smooth'})">
                Saiba Mais
            </button>
        </div>
    </section>

    <!-- PRODUTOS EM DESTAQUE -->
    <section class="produtos" id="produtos">
        <h2 class="section-title">Produtos em Destaque</h2>
        <div class="grid">
            <div class="card">
                <img src="https://source.unsplash.com/400x300/?skincare" alt="Crema">
                <div class="card-content">
                    <h3>Crema Facial Noturna</h3>
                    <p>Ácido Hialurônico + Vitamina E</p>
                    <div class="preco">R$ 89,90</div>
                    <button class="add-cart" onclick="adicionarAoCarrinho('Crema Facial Noturna', 89.90)">Adicionar ao Carrinho</button>
                </div>
            </div>

            <div class="card">
                <img src="https://source.unsplash.com/400x300/?serum" alt="Serum">
                <div class="card-content">
                    <h3>Sérum Glow Vitamina C</h3>
                    <p>Ilumina e uniformiza o tom</p>
                    <div class="preco">R$ 119,90</div>
                    <button class="add-cart" onclick="adicionarAoCarrinho('Sérum Glow Vitamina C', 119.90)">Adicionar ao Carrinho</button>
                </div>
            </div>

            <div class="card">
                <img src="https://source.unsplash.com/400x300/?lipstick" alt="Batom">
                <div class="card-content">
                    <h3>Kit 4 Batons Matte Veganos</h3>
                    <p>Longa duração • Cores intensas</p>
                    <div class="preco">R$ 149,90</div>
                    <button class="add-cart" onclick="adicionarAoCarrinho('Kit 4 Batons Matte', 149.90)">Adicionar ao Carrinho</button>
                </div>
            </div>
        </div>
    </section>

    <!-- BENEFÍCIOS -->
    <section class="beneficios" id="beneficios">
        <h2 class="section-title">Por que escolher a Lumina?</h2>
        <div class="beneficios-grid">
            <div class="beneficio">
                <i class="fas fa-leaf"></i>
                <h3>100% Vegano</h3>
                <p>Sem ingredientes de origem animal</p>
            </div>
            <div class="beneficio">
                <i class="fas fa-flask"></i>
                <h3>Fórmulas Naturais</h3>
                <p>Com ativos de alta performance</p>
            </div>
            <div class="beneficio">
                <i class="fas fa-heart"></i>
                <h3>Cruelty-Free</h3>
                <p>Nunca testado em animais</p>
            </div>
            <div class="beneficio">
                <i class="fas fa-shield-alt"></i>
                <h3>Segurança</h3>
                <p>Dermatologicamente testado</p>
            </div>
        </div>
    </section>

    <!-- DEPOIMENTOS -->
    <section class="depoimentos">
        <h2 class="section-title">O que nossas clientes dizem</h2>
        <div class="grid" style="max-width:1100px; margin:0 auto;">
            <div class="depoimento">
                <p>"Minha pele nunca esteve tão hidratada e luminosa! O sérum é maravilhoso."</p>
                <strong>— Ana Clara, São Paulo</strong>
            </div>
            <div class="depoimento">
                <p>"Os batons são incríveis! Cor intensa e não ressecam os lábios."</p>
                <strong>— Julia Mendes, Rio de Janeiro</strong>
            </div>
        </div>
    </section>

    <footer>
        <p><strong>Lumina Cosméticos © 2026</strong></p>
        <p>Beleza natural • Vegano • Cruelty-free</p>
        <p style="margin-top:15px;">
            <i class="fab fa-instagram"></i>  @lumina.cosmeticos
        </p>
    </footer>

    <script>
        let carrinho = [];

        function adicionarAoCarrinho(nome, preco) {
            carrinho.push({nome, preco});
            alert(`${nome} adicionado ao carrinho! 💖`);
        }

        function verCarrinho() {
            if (carrinho.length === 0) {
                alert("Seu carrinho está vazio!");
            } else {
                let mensagem = "🛍️ Seu Carrinho:\n\n";
                let total = 0;
                carrinho.forEach(item => {
                    mensagem += `${item.nome} - R$ ${item.preco.toFixed(2)}\n`;
                    total += item.preco;
                });
                mensagem += `\nTotal: R$ ${total.toFixed(2)}`;
                alert(mensagem);
            }
        }
    </script>
</body>
</html>
