<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Empório do Nego Rocha - Caldo de Cana, Pastel e Lanches</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: Arial, sans-serif; line-height: 1.6; color: #333; }
        header { background: linear-gradient(135deg, #FF8C00, #FFD700); color: white; text-align: center; padding: 2rem; }
        nav { background: #228B22; padding: 1rem; }
        nav ul { list-style: none; display: flex; justify-content: center; flex-wrap: wrap; }
        nav li { margin: 0 1rem; }
        nav a { color: white; text-decoration: none; font-weight: bold; }
        .hero { background: #FFD700; text-align: center; padding: 4rem 2rem; }
        .hero img { max-width: 100%; height: 300px; object-fit: cover; border-radius: 10px; } /* Coloca sua imagem aqui */
        .produtos, .contato { padding: 3rem 2rem; max-width: 1200px; margin: auto; }
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 2rem; margin-top: 2rem; }
        .card { background: white; border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.1); padding: 1.5rem; text-align: center; }
        .btn-wa { background: #25D366; color: white; padding: 1rem 2rem; text-decoration: none; border-radius: 50px; font-weight: bold; display: inline-block; margin-top: 1rem; }
        footer { background: #228B22; color: white; text-align: center; padding: 1rem; }
        @media (max-width: 768px) { nav ul { flex-direction: column; } }
    </style>
</head>
<body>
    <header>
        <h1>🍹 Empório do Nego Rocha 🍘</h1>
        <p>Caldo de Cana Geladinho, Pastéis Crocantes e Lanches Deliciosos!</p>
    </header>
    <nav>
        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#produtos">Produtos</a></li>
            <li><a href="#contato">Contato</a></li>
        </ul>
    </nav>
    <section id="home" class="hero">
        <h2>Bem-vindo ao Empório!</h2>
        <p>O melhor caldo de cana de Olímpia! Fresquinho e natural, com pastéis quentinhos pros parnas.</p>
        <!-- INSIRA SUA IMAGEM AQUI: <img src="sua-imagem.jpg" alt="Empório do Nego Rocha"> -->
        <p><em>Envie a imagem pro src!</em></p>
    </section>
    <section id="produtos" class="produtos">
        <h2>Nossos Produtos</h2>
        <div class="grid">
            <div class="card">
                <h3>🍹 Caldo de Cana</h3>
                <p>Geladinho, puro e doce. R$ 5,00</p>
            </div>
            <div class="card">
                <h3>🍘 Pastel</h3>
                <p>Carne, queijo ou mix. Crocante! R$ 8,00</p>
            </div>
            <div class="card">
                <h3>🍔 Lanche</h3>
                <p>X-tudo ou vegano. Saciante! R$ 15,00</p>
            </div>
        </div>
    </section>
    <section id="contato" class="contato">
        <h2>Fale Conosco</h2>
        <p>Peça pelo WhatsApp agora!</p>
        <a href="https://wa.me/5517991672624?text=Oi%20Nego%20Rocha%2C%20quero%20caldo%20de%20cana%20e%20pastel%21" class="btn-wa" target="_blank">📱 Pedir no Whats (17) 99167-2624</a>
    </section>
    <footer>
        <p>&copy; 2026 Empório do Nego Rocha - Olímpia/SP. Feito com ❤️ pela Perplexity.</p>
    </footer>
</body>
</html>
