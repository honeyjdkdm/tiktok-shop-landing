# tiktok-shop-landing
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Método TikTok Shop - Fature Alto em 2025</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: #333;
        }

        .container {
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
        }

        .header {
            text-align: center;
            padding: 40px 0;
            background: rgba(255, 255, 255, 0.95);
            border-radius: 20px;
            margin-bottom: 30px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
            backdrop-filter: blur(10px);
            animation: slideDown 0.8s ease-out;
        }

        @keyframes slideDown {
            from {
                opacity: 0;
                transform: translateY(-50px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .headline {
            font-size: 2.2rem;
            font-weight: bold;
            color: #2d3436;
            margin-bottom: 20px;
            line-height: 1.2;
        }

        .highlight {
            background: linear-gradient(120deg, #ff6b6b, #4ecdc4);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            font-weight: 900;
        }

        .section {
            background: rgba(255, 255, 255, 0.95);
            margin: 30px 0;
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.1);
            backdrop-filter: blur(10px);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            animation: fadeInUp 0.8s ease-out;
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .section:hover {
            transform: translateY(-5px);
            box-shadow: 0 25px 50px rgba(0, 0, 0, 0.15);
        }

        .section-title {
            font-size: 1.8rem;
            font-weight: bold;
            color: #2d3436;
            margin-bottom: 20px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .pain-section {
            border-left: 5px solid #ff6b6b;
            background: linear-gradient(135deg, #fff5f5, #ffffff);
        }

        .solution-section {
            border-left: 5px solid #00b894;
            background: linear-gradient(135deg, #f0fff4, #ffffff);
        }

        .bonus-section {
            border-left: 5px solid #fdcb6e;
            background: linear-gradient(135deg, #fffbf0, #ffffff);
        }

        .guarantee-section {
            border-left: 5px solid #6c5ce7;
            background: linear-gradient(135deg, #f8f7ff, #ffffff);
        }

        .benefits-list {
            list-style: none;
            margin: 20px 0;
        }

        .benefits-list li {
            padding: 15px;
            margin: 10px 0;
            background: rgba(116, 185, 255, 0.1);
            border-radius: 10px;
            border-left: 4px solid #74b9ff;
            transition: all 0.3s ease;
        }

        .benefits-list li:hover {
            background: rgba(116, 185, 255, 0.2);
            transform: translateX(10px);
        }

        .bonus-item {
            display: flex;
            align-items: center;
            gap: 15px;
            padding: 20px;
            margin: 15px 0;
            background: rgba(253, 203, 110, 0.1);
            border-radius: 15px;
            border: 2px solid rgba(253, 203, 110, 0.3);
            transition: all 0.3s ease;
        }

        .bonus-item:hover {
            background: rgba(253, 203, 110, 0.2);
            transform: scale(1.02);
        }

        .emoji {
            font-size: 2rem;
        }

        .cta-section {
            text-align: center;
            padding: 50px;
            background: linear-gradient(135deg, #00b894, #00cec9);
            color: white;
            border-radius: 20px;
            margin: 40px 0;
            position: relative;
            overflow: hidden;
        }

        .cta-section::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
            animation: shimmer 3s infinite;
        }

        @keyframes shimmer {
            0% { left: -100%; }
            100% { left: 100%; }
        }

        .cta-button {
            display: inline-block;
            padding: 20px 50px;
            background: linear-gradient(135deg, #ff6b6b, #ee5a52);
            color: white;
            text-decoration: none;
            border-radius: 50px;
            font-size: 1.3rem;
            font-weight: bold;
            margin: 20px 0;
            box-shadow: 0 10px 30px rgba(255, 107, 107, 0.4);
            transition: all 0.3s ease;
            position: relative;
            z-index: 1;
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(255, 107, 107, 0.6);
            background: linear-gradient(135deg, #ee5a52, #ff6b6b);
        }

        .guarantee-badge {
            display: inline-block;
            background: linear-gradient(135deg, #6c5ce7, #a29bfe);
            color: white;
            padding: 15px 30px;
            border-radius: 50px;
            font-weight: bold;
            margin: 20px 0;
            box-shadow: 0 8px 25px rgba(108, 92, 231, 0.3);
        }

        .pulse {
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }

        .social-proof {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 20px;
            margin: 30px 0;
            flex-wrap: wrap;
        }

        .proof-item {
            background: rgba(255, 255, 255, 0.9);
            padding: 20px;
            border-radius: 15px;
            text-align: center;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s ease;
        }

        .proof-item:hover {
            transform: translateY(-5px);
        }

        .urgency {
            background: linear-gradient(135deg, #e17055, #d63031);
            color: white;
            padding: 20px;
            border-radius: 15px;
            text-align: center;
            margin: 20px 0;
            font-weight: bold;
            animation: glow 2s ease-in-out infinite alternate;
        }

        @keyframes glow {
            from { box-shadow: 0 0 20px rgba(225, 112, 85, 0.4); }
            to { box-shadow: 0 0 30px rgba(225, 112, 85, 0.8); }
        }

        @media (max-width: 768px) {
            .container {
                padding: 10px;
            }
            
            .headline {
                font-size: 1.8rem;
            }
            
            .section {
                padding: 25px;
                margin: 20px 0;
            }
            
            .section-title {
                font-size: 1.5rem;
            }
            
            .cta-button {
                padding: 15px 40px;
                font-size: 1.1rem;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- HEADER -->
        <div class="header">
            <h1 class="headline">
                Como começar na <span class="highlight">TikTok Shop</span> e faturar alto em <span class="highlight">2025</span> mesmo sem estoque, sem experiência e sem gastar com anúncios
            </h1>
            <div class="urgency">
                🔥 OFERTA LIMITADA - Acesso liberado apenas hoje!
            </div>
        </div>

        <!-- IDENTIFICAÇÃO DA DOR -->
        <div class="section pain-section">
            <h2 class="section-title">
                🚨 Você já tentou renda extra que não deu em nada?
            </h2>
            <p style="font-size: 1.2rem; margin-bottom: 20px;">
                Aplicativos que pagam centavos, cursos complicados ou negócios que exigem investimento alto?
            </p>
            <p style="font-size: 1.3rem; font-weight: bold; color: #e17055;">
                A TikTok Shop chegou para mudar isso: qualquer pessoa pode começar a vender produtos online, sem precisar ter estoque, sem precisar aparecer e com risco zero.
            </p>
        </div>

        <!-- SOLUÇÃO -->
        <div class="section solution-section">
            <h2 class="section-title">
                🚀 A Solução que Você Estava Esperando
            </h2>
            <p style="font-size: 1.2rem; margin-bottom: 25px;">
                Com o <strong>Método TikTok Shop</strong>, você terá um passo a passo validado para:
            </p>
            <ul class="benefits-list">
                <li>✅ Criar sua conta e ser aprovado rapidamente</li>
                <li>✅ Escolher produtos campeões que já vendem milhares</li>
                <li>✅ Cadastrar e começar a lucrar em poucos dias</li>
                <li>✅ Escalar sem precisar investir em anúncios</li>
            </ul>
            <p style="font-size: 1.2rem; font-weight: bold; color: #00b894;">
                Tudo de forma prática, direta e aplicável mesmo para iniciantes.
            </p>
        </div>

        <!-- BÔNUS EXCLUSIVOS -->
        <div class="section bonus-section">
            <h2 class="section-title">
                🎁 Bônus Exclusivos Para Quem Age Hoje
            </h2>
            <p style="font-size: 1.2rem; margin-bottom: 25px; color: #d63031; font-weight: bold;">
                Só quem acessa por este link recebe também:
            </p>
            
            <div class="bonus-item">
                <span class="emoji">📊</span>
                <div>
                    <strong>Planilha de Gestão de Lucros TikTok Shop</strong><br>
                    Controle total do seu negócio na palma da mão
                </div>
            </div>
            
            <div class="bonus-item">
                <span class="emoji">📋</span>
                <div>
                    <strong>Lista de 15 produtos quentes para 2025</strong><br>
                    Produtos já validados e prontos para cadastrar
                </div>
            </div>
            
            <div class="bonus-item">
                <span class="emoji">🤝</span>
                <div>
                    <strong>Acesso ao Grupo VIP no WhatsApp</strong><br>
                    Suporte, networking e insights exclusivos
                </div>
            </div>
        </div>

        <!-- GARANTIA -->
        <div class="section guarantee-section">
            <h2 class="section-title">
                🔒 Garantia de Satisfação
            </h2>
            <div class="guarantee-badge pulse">
                7 DIAS DE GARANTIA TOTAL
            </div>
            <p style="font-size: 1.2rem; text-align: center;">
                Você tem <strong>7 dias</strong> para testar o método.<br>
                Se não gostar, seu dinheiro é <strong>devolvido sem burocracia</strong>.
            </p>
        </div>

        <!-- PROVA SOCIAL -->
        <div class="social-proof">
            <div class="proof-item">
                <div style="font-size: 2rem; color: #00b894;">📈</div>
                <div><strong>+10.000</strong><br>Produtos vendidos</div>
            </div>
            <div class="proof-item">
                <div style="font-size: 2rem; color: #fdcb6e;">⭐</div>
                <div><strong>4.9/5</strong><br>Avaliação média</div>
            </div>
            <div class="proof-item">
                <div style="font-size: 2rem; color: #6c5ce7;">👥</div>
                <div><strong>+5.000</strong><br>Alunos ativos</div>
            </div>
        </div>

        <!-- CTA PRINCIPAL -->
        <div class="cta-section">
            <h2 style="font-size: 2rem; margin-bottom: 20px;">
                🎯 Sua Oportunidade é AGORA!
            </h2>
            <p style="font-size: 1.3rem; margin-bottom: 30px;">
                Não deixe essa chance passar. A TikTok Shop está explodindo e quem entrar agora sai na frente!
            </p>
            <a href="https://pay.kiwify.com.br/ND3l7rH?afid=BfslHNT9" class="cta-button pulse">
                👉 QUERO MEU ACESSO AGORA
            </a>
            <p style="font-size: 1rem; margin-top: 20px; opacity: 0.9;">
                Acesso imediato após a compra • Suporte em português • 100% online
            </p>
        </div>

        <!-- URGÊNCIA FINAL -->
        <div class="urgency">
            ⚡ ATENÇÃO: Esta oferta pode sair do ar a qualquer momento!
        </div>
    </div>

    <script>
        // Adicionar animações quando elementos entram na viewport
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.animationDelay = '0s';
                    entry.target.style.animationFillMode = 'both';
                }
            });
        }, observerOptions);

        document.querySelectorAll('.section').forEach(section => {
            observer.observe(section);
        });

        // Efeito de contagem para números
        function animateNumbers() {
            const numbers = document.querySelectorAll('.proof-item strong');
            numbers.forEach(num => {
                const target = parseInt(num.textContent.replace(/[^\d]/g, ''));
                const increment = target / 100;
                let current = 0;
                
                const timer = setInterval(() => {
                    current += increment;
                    if (current >= target) {
                        current = target;
                        clearInterval(timer);
                    }
                    num.textContent = current >= 1000 ? 
                        '+' + Math.floor(current/1000) + '.' + String(Math.floor(current%1000)).padStart(3, '0') :
                        '+' + Math.floor(current);
                }, 20);
            });
        }

        // Iniciar animação quando a seção de prova social estiver visível
        const proofObserver = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    animateNumbers();
                    proofObserver.unobserve(entry.target);
                }
            });
        });

        proofObserver.observe(document.querySelector('.social-proof'));

        // Efeito parallax suave no scroll
        window.addEventListener('scroll', () => {
            const scrolled = window.pageYOffset;
            const parallax = document.querySelector('.header');
            const speed = scrolled * 0.5;
            parallax.style.transform = `translateY(${speed}px)`;
        });
    </script>
</body>
</html>
