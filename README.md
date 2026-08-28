<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simulação: Abertura do Buraco de Minhoca</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body, html {
            width: 100%;
            height: 100%;
            overflow: hidden;
            background-color: #020208;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        canvas {
            display: block;
            width: 100vw;
            height: 100vh;
        }

        #hud {
            position: absolute;
            top: 20px;
            left: 20px;
            color: #4af2a1;
            text-shadow: 0 0 5px rgba(74, 242, 161, 0.5);
            pointer-events: none;
        }

        h1 {
            font-size: 1.2rem;
            letter-spacing: 2px;
            margin-bottom: 5px;
        }

        #status {
            font-size: 0.9rem;
            color: #88aaff;
        }
    </style>
</head>
<body>

    <div id="hud">
        <h1>SISTEMA DE DOBRA CLASSE HORIZON</h1>
        <div id="status">STATUS: Inicializando sequenciador...</div>
    </div>

    <canvas id="simulador"></canvas>

    <script>
        const canvas = document.getElementById('simulador');
        const ctx = canvas.getContext('2d');
        const statusTxt = document.getElementById('status');

        // Ajusta o tamanho do canvas para a tela cheia
        function resize() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }
        window.addEventListener('resize', resize);
        resize();

        // Parâmetros Centrais
        const cx = canvas.width / 2;
        const cy = canvas.height / 2;
        
        // Estado da animação: 0 = Disparo, 1 = Singularidade/Fenda, 2 = Expansão, 3 = Estabilizado
        let fase = 0; 
        let tempoFase = 0;

        // Propriedades dos elementos da cena
        const naves = [
            { angulo: 0, raioOrbita: 250 },
            { angulo: (2 * Math.PI) / 3, raioOrbita: 250 },
            { angulo: (4 * Math.PI) / 3, raioOrbita: 250 }
        ];

        let wormholeRaio = 0;
        let feixeIntensidade = 0;
        let corFeixe = 'rgba(0, 100, 255, '; // Começa azul

        // Estrelas de fundo estáticas
        const estrelas = [];
        for (let i = 0; i < 150; i++) {
            estrelas.push({
                x: Math.random() * canvas.width,
                y: Math.random() * canvas.height,
                tamanho: Math.random() * 1.5,
                brilho: Math.random()
            });
        }

        // Loop Principal de Renderização e Lógica
        function animar() {
            // Limpa a tela criando um leve rastro (efeito de pós-brilho no espaço)
            ctx.fillStyle = 'rgba(2, 2, 8, 0.3)';
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            
            tempoFase++;

            // Desenha estrelas de fundo
            ctx.fillStyle = '#ffffff';
            estrelas.forEach(est => {
                ctx.globalAlpha = 0.5 + Math.sin(tempoFase * 0.05 + est.brilho * 10) * 0.5;
                ctx.fillRect(est.x, est.y, est.tamanho, est.tamanho);
            });
            ctx.globalAlpha = 1.0; // Reseta transparência

            // --- MÁQUINA DE ESTADOS DA SIMULAÇÃO ---
            if (fase === 0) {
                statusTxt.innerText = "STATUS: Disparando feixes de antimatéria sincronizados...";
                if (feixeIntensidade < 1) feixeIntensidade += 0.01;
                
                if (tempoFase > 120) { 
                    fase = 1; 
                    tempoFase = 0; 
                }
            } 
            else if (fase === 1) {
                statusTxt.innerText = "STATUS: Singularidade criada. Iniciando fenda magnética...";
                corFeixe = 'rgba(150, 0, 255, '; // Muda para violeta
                
                if (tempoFase > 100) { 
                    fase = 2; 
                    tempoFase = 0; 
                }
            } 
            else if (fase === 2) {
                statusTxt.innerText = "STATUS: Afastamento coordenado. Expandindo horizonte de eventos...";
                
                // Afasta as naves e expande o buraco de minhoca
                naves.forEach(n => n.raioOrbita += 1.2);
                if (wormholeRaio < 160) wormholeRaio += 1.5;
                
                if (tempoFase > 150) { 
                    fase = 3; 
                    tempoFase = 0; 
                }
            } 
            else if (fase === 3) {
                statusTxt.innerText = "STATUS: Buraco de minhoca estabilizado. Passagem aberta.";
                // Reduz sutilmente a intensidade dos feixes mantenedores
                if (feixeIntensidade > 0.4) feixeIntensidade -= 0.005; 
            }

            // --- RENDERIZAÇÃO DOS ELEMENTOS ---

            // 1. Desenha o Buraco de Minhoca / Singularidade
            if (fase === 1) {
                // Desenha o pequeno ponto negro / fresta de luz inicial
                ctx.shadowBlur = 20;
                ctx.shadowColor = "#ffffff";
                ctx.fillStyle = "#ffffff";
                ctx.beginPath();
                ctx.ellipse(cx, cy, 8, 2, tempoFase * 0.05, 0, 2 * Math.PI);
                ctx.fill();
                
                ctx.fillStyle = "#000000";
                ctx.beginPath();
                ctx.arc(cx, cy, 3, 0, 2 * Math.PI);
                ctx.fill();
            } 
            else if (fase >= 2) {
                // Efeito visual do horizonte de eventos expandido
                ctx.shadowBlur = 40;
                ctx.shadowColor = "rgba(130, 0, 255, 0.6)";
                
                // Distorção externa do espaço (Lente Gravitacional)
                let gradExt = ctx.createRadialGradient(cx, cy, wormholeRaio, cx, cy, wormholeRaio + 60);
                gradExt.addColorStop(0, 'rgba(150, 50, 255, 0.5)');
                gradExt.addColorStop(0.2, 'rgba(0, 100, 255, 0.2)');
                gradExt.addColorStop(1, 'rgba(0,0,0,0)');
                ctx.fillStyle = gradExt;
                ctx.beginPath();
                ctx.arc(cx, cy, wormholeRaio + 60, 0, 2 * Math.PI);
                ctx.fill();

                // Centro Negro Absoluto da Singularidade
                ctx.shadowBlur = 0;
                ctx.fillStyle = "#000000";
                ctx.beginPath();
                ctx.arc(cx, cy, wormholeRaio, 0, 2 * Math.PI);
                ctx.fill();

                // Anel de brilho interno estabilizado
                ctx.strokeStyle = "rgba(255, 255, 255, 0.9)";
                ctx.lineWidth = 3;
                ctx.shadowBlur = 15;
                ctx.shadowColor = "#ffffff";
                ctx.beginPath();
                ctx.arc(cx, cy, wormholeRaio, 0, 2 * Math.PI);
                ctx.stroke();
            }
            ctx.shadowBlur = 0; // Limpa efeitos de sombra para os próximos desenhos

            // 2. Desenha as Naves e os Feixes de Energia
            naves.forEach(nave => {
                // Rotaciona as naves levemente ao longo do tempo para dar dinamismo dinâmico
                let anguloAtual = nave.angulo + (tempoFase * 0.002);
                let nx = cx + Math.cos(anguloAtual) * nave.raioOrbita;
                let ny = cy + Math.sin(anguloAtual) * nave.raioOrbita;

                // Desenha o feixe de energia se estiver ativo
                if (feixeIntensidade > 0) {
                    ctx.strokeStyle = corFeixe + feixeIntensidade + ')';
                    ctx.lineWidth = fase === 1 ? 5 + Math.sin(tempoFase * 0.5) * 2 : 4;
                    ctx.beginPath();
                    
                    if (fase >= 2) {
                        // Na fase de expansão os feixes se fixam nas bordas externas do buraco
                        let bx = cx + Math.cos(anguloAtual) * wormholeRaio;
                        let by = cy + Math.sin(anguloAtual) * wormholeRaio;
                        ctx.moveTo(nx, ny);
                        ctx.lineTo(bx, by);
                    } else {
                        // No início os feixes convergem exatamente no centro exato
                        ctx.moveTo(nx, ny);
                        ctx.lineTo(cx, cy);
                    }
                    ctx.stroke();
                }

                // Desenha a estrutura da Nave (Cruzador Horizon)
                ctx.save();
                ctx.translate(nx, ny);
                ctx.rotate(anguloAtual + Math.PI); // Aponta a proa da nave para o centro

                // Corpo da Nave
                ctx.fillStyle = '#3a3d52';
                ctx.beginPath();
                ctx.moveTo(0, -15);  // Proa
                ctx.lineTo(-10, 15); // Asa Esquerda
                ctx.lineTo(0, 8);    // Popa interna
                ctx.lineTo(10, 15);  // Asa Direita
                ctx.closePath();
                ctx.fill();

                // Detalhes metálicos e luzes de energia
                ctx.fillStyle = '#5c6180';
                ctx.fillRect(-3, 0, 6, 5);

                ctx.fillStyle = corFeixe + '1)';
                ctx.beginPath();
                ctx.arc(0, -12, 2, 0, 2 * Math.PI); // Luz do projetor na proa
                ctx.fill();

                ctx.restore();
            });

            requestAnimationFrame(animar);
        }

        // Inicia a execução do código
        animar();
    </script>
</body>
</html>
