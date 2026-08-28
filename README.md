<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simulador Quântico de Buraco de Minhoca</title>
    <!-- Carregamento robusto e direto do Three.js -->
    <script src="https://unpkg.com"></script>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            user-select: none;
        }
        body, html {
            overflow: hidden;
            width: 100%;
            height: 100%;
            background-color: #020208;
            font-family: 'Courier New', Courier, monospace;
            color: #00ffcc;
        }
        #canvas-container {
            width: 100%;
            height: 100%;
            position: absolute;
            top: 0;
            left: 0;
            z-index: 1;
        }
        /* HUD Superior */
        #hud-top {
            position: absolute;
            top: 15px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 10;
            background: rgba(2, 2, 15, 0.85);
            border: 2px solid #00ffcc;
            box-shadow: 0 0 15px rgba(0, 255, 204, 0.3);
            padding: 15px;
            border-radius: 8px;
            display: grid;
            grid-template-columns: repeat(4, 180px);
            gap: 15px;
            text-align: center;
            font-size: 0.85rem;
        }
        .hud-metric-title {
            color: #88aaff;
            font-weight: bold;
            margin-bottom: 5px;
        }
        .hud-value {
            font-size: 1.1rem;
            text-shadow: 0 0 5px #00ffcc;
        }
        /* HUD Lateral */
        #hud-left {
            position: absolute;
            top: 120px;
            left: 15px;
            z-index: 10;
            background: rgba(2, 2, 15, 0.85);
            border: 1px solid #ff0055;
            padding: 15px;
            border-radius: 6px;
            width: 260px;
            font-size: 0.8rem;
        }
        #hud-left h3 {
            color: #ff0055;
            margin-bottom: 10px;
            text-align: center;
            border-bottom: 1px solid #ff0055;
            padding-bottom: 5px;
        }
        .ia-log {
            color: #ffffff;
            margin-bottom: 8px;
            line-height: 1.3;
        }
        /* Painel de Controle */
        #control-panel {
            position: absolute;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 10;
            background: rgba(5, 5, 20, 0.9);
            border: 3px solid #3366ff;
            box-shadow: 0 0 25px rgba(51, 102, 255, 0.4);
            padding: 20px;
            border-radius: 12px;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 15px;
        }
        #panel-title {
            color: #3366ff;
            font-weight: bold;
            font-size: 1rem;
            text-transform: uppercase;
        }
        .btn-container {
            display: flex;
            gap: 20px;
        }
        .panel-btn {
            background: #111133;
            color: #3366ff;
            border: 2px solid #3366ff;
            padding: 10px 20px;
            font-family: inherit;
            font-size: 0.9rem;
            font-weight: bold;
            cursor: pointer;
            border-radius: 4px;
            transition: all 0.2s ease;
        }
        .panel-btn:hover:not(:disabled) {
            background: #3366ff;
            color: #000;
            box-shadow: 0 0 15px #3366ff;
        }
        .panel-btn:disabled {
            border-color: #333344;
            color: #444455;
            cursor: not-allowed;
        }
        #status-display {
            position: absolute;
            top: 45%;
            left: 50%;
            transform: translate(-50%, -50%);
            z-index: 5;
            font-size: 2rem;
            font-weight: bold;
            text-align: center;
            pointer-events: none;
            text-shadow: 0 0 10px rgba(0,255,204,0.8);
        }
    </style>
</head>
<body>

    <div id="canvas-container"></div>
    <div id="status-display">SISTEMA OFFLINE</div>

    <div id="hud-top">
        <div>
            <div class="hud-metric-title">RAIO / LARGURA</div>
            <div id="val-dimensao" class="hud-value">0.0m / 0.0m</div>
        </div>
        <div>
            <div class="hud-metric-title">CIRCUNFERÊNCIA</div>
            <div id="val-circunferencia" class="hud-value">0.0m</div>
        </div>
        <div>
            <div class="hud-metric-title">TEMPERATURA</div>
            <div id="val-temperatura" class="hud-value">2.73 K</div>
        </div>
        <div>
            <div class="hud-metric-title">PRESSÃO / COMPR.</div>
            <div id="val-pressao-comp" class="hud-value">0 EPa / 1500m</div>
        </div>
    </div>

    <div id="hud-left">
        <h3>CÁLCULOS DA IA (BORDO)</h3>
        <div class="ia-log"><strong>MHD Flux:</strong> <span id="ia-mhd" style="color:#00ffcc">100%</span></div>
        <div class="ia-log"><strong>M.A.S.M:</strong> <span id="ia-masm" style="color:#00ffcc">100%</span></div>
        <div class="ia-log"><strong>SROS Shield:</strong> <span id="ia-sros" style="color:#00ffcc">0.0 TW</span></div>
        <div class="ia-log" id="ia-status" style="margin-top:15px; color:#ffaa00; border-top:1px dashed #555; padding-top:5px;">Aguardando Ignição...</div>
    </div>

    <div id="control-panel">
        <div id="panel-title">PAINEL DE COMANDO INTEGRADO</div>
        <div class="btn-container">
            <button id="btn-nave-a" class="panel-btn">IGNIÇÃO NAVE A</button>
            <button id="btn-nave-b" class="panel-btn" disabled>AMPLIAR PORTAL (NAVE B)</button>
        </div>
    </div>

    <script>
        // --- TELEMETRIA DA SIMULAÇÃO ---
        let sim = {
            tempo: 0,
            fase: "IDLE", 
            raio: 0.0,
            largura: 0.0,
            circunferencia: 0.0,
            temperatura: 2.73,
            pressao: 0.0,
            comprimento: 1500.0,
            mhd: 100.0,
            masm: 100.0,
            sros: 0.0
        };

        // --- MOTOR RENDERING 3D SEGURO ---
        const container = document.getElementById('canvas-container');
        const scene = new THREE.Scene();
        scene.background = new THREE.Color(0x020208);

        const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 1000);
        camera.position.set(0, 0, 40);

        const renderer = new THREE.WebGLRenderer({ antialias: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        container.appendChild(renderer.domElement);

        // Geometria nativa infalível: Formato de funil/toroide gravitacional
        const geometry = new THREE.TorusGeometry(12, 4, 24, 70);
        const material = new THREE.MeshBasicMaterial({
            color: 0x0055ff,
            wireframe: true,
            transparent: true,
            opacity: 0.5
        });
        const wormhole = new THREE.Mesh(geometry, material);
        scene.add(wormhole);

        // Partículas de Plasma Energético (MHD)
        const particleCount = 600;
        const particleGeo = new THREE.BufferGeometry();
        const posArray = new Float32Array(particleCount * 3);

        for(let i=0; i < particleCount * 3; i++) {
            posArray[i] = (Math.random() - 0.5) * 60;
        }
        particleGeo.setAttribute('position', new THREE.BufferAttribute(posArray, 3));
        const particleMat = new THREE.PointsMaterial({
            size: 0.3,
            color: 0x00ffcc
        });
        const plasmaParticles = new THREE.Points(particleGeo, particleMat);
        scene.add(plasmaParticles);

        // --- COMPORTAMENTO DA INTERFACE E EVENTOS ---
        const btnNaveA = document.getElementById('btn-nave-a');
        const btnNaveB = document.getElementById('btn-nave-b');
        const statusDisplay = document.getElementById('status-display');

        btnNaveA.addEventListener('click', () => {
            sim.fase = "NAVE_A";
            btnNaveA.disabled = true;
            statusDisplay.innerHTML = "NAVE A: ABRINDO PORTAL";
            statusDisplay.style.color = "#00ffcc";
        });

        btnNaveB.addEventListener('click', () => {
            sim.fase = "NAVE_B";
            btnNaveB.disabled = true;
            statusDisplay.innerHTML = "NAVE B: EXPANDINDO HORIZONTE";
            statusDisplay.style.color = "#3366ff";
        });

        // --- CÁLCULOS FÍSICOS DA IA ---
        function atualizarFisica() {
            if (sim.fase === "NAVE_A") {
                sim.tempo += 0.2;
                if (sim.tempo <= 50) {
                    sim.raio = (sim.tempo / 50.0) * 50.0;
                    sim.temperatura = 2.73 + (1.2e9 * (1 - Math.exp(-sim.tempo / 10.0)));
                    sim.pressao = (sim.tempo / 50.0) * 5.0;
                    sim.mhd = 60.0 + (sim.tempo * 0.76);
                    sim.masm = 100.0 - (sim.tempo * 0.2);
                    sim.sros = 150.0 * Math.sin(sim.tempo / 5.0) + 200.0;
                    document.getElementById('ia-status').innerText = "[MHD] Ajustando campos plasmáticos...";
                } else {
                    btnNaveB.disabled = false;
                    statusDisplay.innerHTML = "AGUARDANDO NAVE B (PAINEL)";
                    statusDisplay.style.color = "#ffaa00";
                    document.getElementById('ia-status').innerText = "[SISTEMA] Estável. Pronto para expansão.";
                }
            } 
            else if (sim.fase === "NAVE_B") {
                if (sim.tempo < 100) {
                    sim.tempo += 0.2;
                    let fator = (sim.tempo - 50) / 50.0;
                    sim.raio = 50.0 + (fator * 450.0);
