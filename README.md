# fernanda-p-gina-web
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lumina Cosméticos | Beleza Natural</title>
    <style>
        :root {
            --rosa: #e91e63;
            --rosa-claro: #f8bbd0;
        }
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Segoe UI', sans-serif;
            line-height: 1.6;
            color: #333;
        }
        header {
            background: linear-gradient(135deg, #e91e63, #f06292);
            color: white;
            padding: 1rem 0;
            position: fixed;
            width: 100%;
            z-index: 1000;
        }
        nav {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 20px;
        }
        .logo {
            font-size: 2rem;
            font-weight: bold;
        }
        .hero {
            background: url('https://source.unsplash.com/1600x900/?cosmetics,beauty') center/cover no-repeat;
            height: 100vh;
            display: flex;
            align-items: center;
            text-align: center;
            color: white;
            margin-top: 70px;
        }
        .hero-content {
            max-width: 800px;
            margin: 0 auto;
            padding: 0 20px;
        }
        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 20px;
        }
        .hero p {
            font-size: 1.4rem;
            margin-bottom: 30px;
        }
        .btn {
            background: white;
            color: #e91e63;
            padding: 15px 40px;
            border: none;
            border-radius: 50px;
            font-size: 1.2rem;
            font-weight: bold;
            cursor: pointer;
            transition: 0.3s;
        }
        .btn:hover {
            transform: scale(1.05);
            background: #f8bbd0;
        }
        .produtos {
            padding: 80px 20px;
            max-width: 1200px;
            margin: 0 auto;
        }
        .section-title {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 50px;
            color: #e91e63;
        }
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
        }
        .card {
            background: white;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 10px 20px rgba(0,0,0,0.1);
            transition: 0.3s;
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
            padding: 20px;
        }
        .card h3 {
            color: #e91e63;
            margin-bottom: 10px;
        }
        .preco {
            font-size: 1.5rem;
            font-weight: bold;
            color: #e91e63;
            margin: 10px 0;
        }
        .add-cart {
            width: 100%;
            padding: 12px;
            background: #e91e63;
            color: white;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            font-weight: bold;
        }
        footer {
            background: #333;
            color: white;
            text-align: center;
            padding: 40px 20px;
        }
    </style>
</head>
<body>

    <header>
        <nav>
            <div class="logo">LUMINA</div>
            <div>
                <a href="#" style="color:white; margin:0 15px; text-decoration:none;">Início</a>
                <a href="#" style="color:white; margin:0 15px; text-decoration:none;">Produtos</a>
                <a href="#" style="color:white; margin:0 15px; text-decoration:none;">Sobre</a>
                <a href="#" style="color:white; margin:0 15px; text-decoration:none;">Contato</a>
            </div>
        </nav>
    </header>

    <section class="hero">
        <div class="hero-content">
            <h1>Beleza que ilumina sua pele</h1>
            <p>Cosméticos naturais e veganos com ingredientes de alta performance</p>
            <button class="btn" onclick="document.getElementById('produtos').scrollIntoView({behavior: 'smooth'})">
                Ver Produtos
            </button>
        </div>
    </section>

    <section class="produtos" id="produtos">
        <h2 class="section-title">Nossos Destaques</h2>
        
        <div class="grid">
            <!-- Produto 1 -->
            <div class="card">
                <img src="https://source.unsplash.com/400x300/?skincare" alt="Crema Facial">
                <div class="card-content">
                    <h3>Crema Hidratante Facial</h3>
                    <p>Com ácido hialurônico e vitamina C</p>
                    <div class="preco">R$ 89,90</div>
                    <button class="add-cart" onclick="adicionarAoCarrinho('Crema Hidratante Facial')">Adicionar ao Carrinho</button>
                </div>
            </div>

            <!-- Produto 2 -->
            <div class="card">
                <img src="https://source.unsplash.com/400x300/?serum" alt="Serum">
                <div class="card-content">
                    <h3>Sérum Anti-idade</h3>
                    <p>Retinol + Niacinamida</p>
                    <div class="preco">R$ 129,90</div>
                    <button class="add-cart" onclick="adicionarAoCarrinho('Sérum Anti-idade')">Adicionar ao Carrinho</button>
                </div>
            </div>

            <!-- Produto 3 -->
            <div class="card">
                <img src="https://source.unsplash.com/400x300/?lipstick" alt="Batom">
                <div class="card-content">
                    <h3>Batom Matte Vegano</h3>
                    <p>Longa duração - 12 tons</p>
                    <div class="preco">R$ 45,90</div>
                    <button class="add-cart" onclick="adicionarAoCarrinho('Batom Matte Vegano')">Adicionar ao Carrinho</button>
                </div>
            </div>
        </div>
    </section>

    <footer>
        <p><strong>Lumina Cosméticos</strong> © 2026 - Todos os direitos reservados</p>
        <p>Beleza natural • Vegano • Cruelty-free</p>
    </footer>

    <script>
        function adicionarAoCarrinho(produto) {
            alert(`${produto} foi adicionado ao carrinho! 💖`);
        }
    </script>
</body>
</html>
