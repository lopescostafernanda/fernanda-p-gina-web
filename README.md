# fernanda-p-gina-web
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lumina Cosméticos | Beleza Natural</title>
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
            transition: background 0.4s;
        }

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
        .logo { font-size: 2.2rem; font-weight: 800; }

        .hero {
            background: linear-gradient(rgba(0,0,0,0.45), rgba(0,0,0,0.45)), url('https://source.unsplash.com/1600x900/?cosmetics,beauty') center/cover;
            height: 100vh;
            display: flex;
            align-items: center;
            text-align: center;
            color: white;
            margin-top: 76px;
        }
        .hero h1 { font-size: 3.8rem; margin-bottom: 20px; }

        .btn {
            padding: 16px 45px;
            border-radius: 50px;
            font-weight: bold;
            cursor: pointer;
            transition: 0.4s;
            margin: 10px;
        }
        .btn-primary {
            background: white;
            color: #e91e63;
        }
        .btn-primary:hover { transform: scale(1.08); }

        .section-title {
            text-align: center;
            font-size: 2.8rem;
            margin-bottom: 60px;
            color: var(--rosa);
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
        .card:hover { transform: translateY(-15px); }
        .card img { width: 100%; height: 280px; object-fit: cover; }

        .add-cart {
            width: 100%;
            padding: 14px;
            background: var(--rosa);
            color: white;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            font-weight: bold;
        }

        /* Interatividade extra */
        .modal {
            display: none;
            position: fixed;
            top: 0; left: 0;
            width: 100%; height: 100%;
            background: rgba(0,0,0,0.7);
            z-index: 2000;
            align-items: center;
            justify-content: center;
        }
        .modal-content {
            background: white;
            padding: 30px;
            border-radius: 20px;
            max-width: 400px;
            text-align: center;
        }

        footer { background: #222; color: white; text-align: center; padding: 60px 20px; }
    </style>
</head>
<body>

    <header>
        <nav>
            <div class="logo">LUMINA</div>
            <div>
                <button onclick="toggleDarkMode()" style="background:none; border:none; color:white; font-size:1.5rem; cursor:pointer;">
                    <i class="fas fa-moon"></i>
                </button>
            </div>
        </nav>
    </header>

    <section class="hero">
        <div style="max-width:900px; margin:0 auto; padding:0 20px;">
            <h1>Beleza que ilumina de dentro para fora</h1>
            <p style="font-size:1.5rem; margin:20px 0;">Cosméticos 100% veganos com ingredientes naturais</p>
            <button class="btn btn-primary" onclick="document.getElementById('produtos').scrollIntoView({behavior: 'smooth'})">
                Ver Produtos
            </button>
        </div>
    </section>

    <!-- Produtos -->
    <section id="produtos" style="padding:90px 20px; background:#f5e8e0;">
        <h2 class="section-title">Nossos Destaques</h2>
        <div class="grid">
            <div class="card">
                <img src="https://source.unsplash.com/400x300/?skincare" alt="Crema">
                <div style="padding:25px;">
                    <h3>Crema Facial Noturna</h3>
                    <p>Ácido Hialurônico + Vitamina E</p>
                    <div style="font-size:1.6rem; font-weight:bold; color:var(--rosa); margin:12px 0;">R$ 89,90</div>
                    <button class="add-cart" onclick="adicionarAoCarrinho(this, 'Crema Facial Noturna', 89.90)">Adicionar ao Carrinho</button>
                </div>
            </div>

            <div class="card">
                <img src="https://source.unsplash.com/400x300/?serum" alt="Serum">
                <div style="padding:25px;">
                    <h3>Sérum Glow Vitamina C</h3>
                    <p>Ilumina e uniformiza o tom</p>
                    <div style="font-size:1.6rem; font-weight:bold; color:var(--rosa); margin:12px 0;">R$ 119,90</div>
                    <button class="add-cart" onclick="adicionarAoCarrinho(this, 'Sérum Glow Vitamina C', 119.90)">Adicionar ao Carrinho</button>
                </div>
            </div>

            <div class="card">
                <img src="https://source.unsplash.com/400x300/?lipstick" alt="Batom">
                <div style="padding:25px;">
                    <h3>Kit 4 Batons Matte</h3>
                    <p>Longa duração • Vegano</p>
                    <div style="font-size:1.6rem; font-weight:bold; color:var(--rosa); margin:12px 0;">R$ 149,90</div>
                    <button class="add-cart" onclick="adicionarAoCarrinho(this, 'Kit 4 Batons Matte', 149.90)">Adicionar ao Carrinho</button>
                </div>
            </div>
        </div>
    </section>

    <!-- Modal -->
    <div class="modal" id="modal">
        <div class="modal-content">
            <h2>Produto adicionado! 💖</h2>
            <p id="modal-text"></p>
            <button class="btn btn-primary" onclick="fecharModal()" style="margin-top:20px;">Continuar Comprando</button>
        </div>
    </div>

    <footer>
        <p><strong>Lumina Cosméticos © 2026</strong> • Vegano • Cruelty-Free</p>
    </footer>

    <script>
        // Carrinho
        let carrinho = [];

        function adicionarAoCarrinho(botao, nome, preco) {
            carrinho.push({nome, preco});
            
            // Feedback visual no botão
            const textoOriginal = botao.textContent;
            botao.textContent = "✓ Adicionado!";
            botao.style.background = "#4caf50";
            
            setTimeout(() => {
                botao.textContent = textoOriginal;
                botao.style.background = "";
            }, 1500);

            // Mostrar modal
            document.getElementById('modal-text').textContent = `${nome} foi adicionado ao carrinho!`;
            document.getElementById('modal').style.display = 'flex';
        }

        function fecharModal() {
            document.getElementById('modal').style.display = 'none';
        }

        // Dark Mode
        function toggleDarkMode() {
            document.body.classList.toggle('dark-mode');
            
            if (document.body.classList.contains('dark-mode')) {
                document.documentElement.style.setProperty('--rosa', '#ff4081');
                alert("🌙 Modo Escuro ativado!");
            } else {
                document.documentElement.style.setProperty('--rosa', '#e91e63');
                alert("☀️ Modo Claro ativado!");
            }
        }

        // Tecla ESC fecha modal
        document.addEventListener('keydown', (e) => {
            if (e.key === "Escape") {
                fecharModal();
            }
        });

        // Mensagem de boas-vindas
        window.onload = () => {
            console.log("%cBem-vinda à Lumina Cosméticos! ✨", "color:#e91e63; font-size:16px; font-weight:bold;");
        };
    </script>
</body>
</html>
