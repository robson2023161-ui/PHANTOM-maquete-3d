# PHANTOM-maquete-3d
Maquete 3d phantom. 
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Maquete 3D Hiper-Realista - Projeto PHANTOM</title>
    <style>
        * {
            box-sizing: border-box;
            user-select: none;
        }
        body {
            margin: 0;
            overflow: hidden;
            background-color: #0d1117;
            font-family: 'Segoe UI', system-ui, -apple-system, Roboto, sans-serif;
            color: #ffffff;
        }
        #canvas-container {
            width: 100vw;
            height: 100vh;
            display: block;
        }
        #ui-layer {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            padding: 20px;
        }
        .header {
            text-align: center;
            background: rgba(13, 17, 23, 0.75);
            padding: 16px 28px;
            border-radius: 14px;
            pointer-events: auto;
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            max-width: 520px;
            width: 100%;
            margin: 0 auto;
            box-shadow: 0 20px 40px rgba(0,0,0,0.5);
        }
        .header h1 {
            margin: 0;
            font-size: clamp(1.2rem, 3vw, 1.5rem);
            letter-spacing: 2px;
            font-weight: 800;
            color: #ffffff;
            text-transform: uppercase;
        }
        .header h1 span { color: #ff3333; }
        .header p {
            font-size: clamp(0.7rem, 1.5vw, 0.8rem);
            color: #a0aec0;
            margin: 4px 0 0 0;
            letter-spacing: 1px;
        }
        .controls {
            text-align: center;
            margin-bottom: 15px;
            pointer-events: auto;
            display: flex;
            justify-content: center;
            gap: 15px;
            flex-wrap: wrap;
        }
        .btn {
            background: rgba(0, 230, 118, 0.15);
            border: 1.5px solid #00e676;
            color: #00e676;
            padding: 12px 24px;
            border-radius: 8px;
            font-size: 0.85rem;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 1px;
            backdrop-filter: blur(8px);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.3);
            flex: 1;
            min-width: 200px;
            max-width: 300px;
        }
        .btn:hover, .btn:active {
            background: #00e676;
            color: #000000;
            box-shadow: 0 0 25px rgba(0, 230, 118, 0.5);
            transform: translateY(-2px);
        }
        .btn-danger {
            border-color: #ff3333;
            color: #ff3333;
            background: rgba(255, 51, 51, 0.15);
        }
        .btn-danger:hover, .btn-danger:active {
            background: #ff3333;
            color: #ffffff;
            box-shadow: 0 0 25px rgba(255, 51, 51, 0.5);
        }
        .btn.active {
            box-shadow: inset 0 0 10px rgba(0,0,0,0.5), 0 0 15px currentColor;
        }
        .panels {
            display: flex;
            justify-content: space-between;
            align-items: flex-end;
            width: 100%;
            gap: 20px;
        }
        .panel {
            background: rgba(18, 24, 38, 0.85);
            border: 1px solid rgba(255, 255, 255, 0.12);
            padding: 18px 22px;
            border-radius: 14px;
            width: 100%;
            max-width: 380px;
            pointer-events: auto;
            backdrop-filter: blur(16px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.6);
        }
        .panel-a { border-left: 5px solid #00e676; }
        .panel-b { border-left: 5px solid #ff3333; }
        .panel h2 {
            margin: 0 0 12px 0;
            font-size: clamp(0.9rem, 2vw, 1.1rem);
            letter-spacing: 1px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .panel-a h2 { color: #00e676; }
        .panel-b h2 { color: #ff3333; }
        .metric {
            display: flex;
            justify-content: space-between;
            margin-bottom: 8px;
            font-size: clamp(0.75rem, 1.5vw, 0.85rem);
            color: #cbd5e0;
            border-bottom: 1px solid rgba(255, 255, 255, 0.05);
            padding-bottom: 6px;
        }
        .metric strong { color: #ffffff; text-align: right;}
        .badge {
            display: inline-block;
            padding: 4px 8px;
            border-radius: 6px;
            font-size: 0.7rem;
            font-weight: 700;
        }
        .badge-green { background: rgba(0, 230, 118, 0.2); color: #00e676; border: 1px solid #00e676; }
        .badge-red { background: rgba(255, 51, 51, 0.2); color: #ff3333; border: 1px solid #ff3333; }

        /* MODO RESPONSIVO: CELULARES E TABLETS NA VERTICAL */
        @media (max-width: 850px) {
            #ui-layer {
                padding: 15px;
            }
            .panels {
                flex-direction: column;
                align-items: center;
                gap: 15px;
            }
            .panel {
                max-width: 100%;
                padding: 12px 16px;
            }
            .metric {
                margin-bottom: 6px;
                padding-bottom: 4px;
            }
        }

        /* MODO RESPONSIVO: DISPOSITIVOS NA HORIZONTAL (PAISAGEM) / TELAS PEQUENAS */
        @media (max-height: 600px) {
            #ui-layer {
                padding: 10px;
                justify-content: flex-start;
                gap: 10px;
                overflow-y: auto;
                pointer-events: auto; /* Permite scroll se os painéis passarem da tela */
            }
            #ui-layer > div { pointer-events: none; } /* O canvas ainda recebe toque fora dos painéis */
            .header, .panel, .controls { pointer-events: auto; }
            .header { padding: 10px; }
            .panels { flex-direction: row; align-items: flex-start; }
            .controls { margin-bottom: 5px; }
            .btn { padding: 8px 16px; }
        }
        
        @media (max-height: 600px) and (max-width: 750px) {
            .panels { flex-direction: column; align-items: center; }
        }
    </style>
</head>
<body>
    <div id="canvas-container"></div>
    
    <div id="ui-layer">
        <div class="header">
            <h1>PROJETO <span>PHANTOM</span></h1>
            <p>MAQUETE ARQUITETÔNICA INTERATIVA DE ALTA FIDELIDADE</p>
        </div>
        
        <div>
            <div class="controls">
                <button id="btnPessoas" class="btn" onclick="simularPresenca()">🚶 Com Pessoas</button>
                <button id="btnPhantom" class="btn btn-danger active" onclick="simularAusencia()">🚫 Sem Pessoas</button>
            </div>

            <div class="panels">
                <div class="panel panel-a">
                    <h2>CASA A <span class="badge badge-green">PHANTOM</span></h2>
                    <div class="metric"><span>Pessoas Presentes:</span> <strong id="pessoasA">Não (Casa Vazia)</strong></div>
                    <div class="metric"><span>Carga Standby:</span> <strong style="color:#00e676" id="standbyA">0 Watts (Cortado)</strong></div>
                    <div class="metric"><span>Economia Estimada:</span> <strong style="color:#00e676">15% na Fatura</strong></div>
                    <div class="metric"><span>Status do Sistema:</span> <strong id="statusA" style="color:#00e676">Autônomo Ativo</strong></div>
                </div>
                
                <div class="panel panel-b">
                    <h2>CASA B <span class="badge badge-red">CONVENCIONAL</span></h2>
                    <div class="metric"><span>Pessoas Presentes:</span> <strong id="pessoasB">Não (Casa Vazia)</strong></div>
                    <div class="metric"><span>Carga Standby:</span> <strong style="color:#ff3333">180 Watts (Dreno)</strong></div>
                    <div class="metric"><span>Desperdício Mensal:</span> <strong style="color:#ff3333">130 kWh/mês</strong></div>
                    <div class="metric"><span>Status do Sistema:</span> <strong style="color:#ff3333">Sem Automação</strong></div>
                </div>
            </div>
        </div>
    </div>

    <!-- Three.js + OrbitControls -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>

    <script>
        // --- 1. CONFIGURAÇÃO DO RENDERIZADOR & CENA ---
        const scene = new THREE.Scene();
        scene.background = new THREE.Color('#0c1017');
        scene.fog = new THREE.FogExp2('#0c1017', 0.007);

        const camera = new THREE.PerspectiveCamera(36, window.innerWidth / window.innerHeight, 0.1, 1000);
        camera.position.set(0, 36, 46);

        const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: false, powerPreference: "high-performance" });
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
        renderer.shadowMap.enabled = true;
        renderer.shadowMap.type = THREE.PCFSoftShadowMap;
        renderer.toneMapping = THREE.ACESFilmicToneMapping;
        renderer.toneMappingExposure = 1.15;
        renderer.outputEncoding = THREE.sRGBEncoding;
        document.getElementById('canvas-container').appendChild(renderer.domElement);

        const controls = new THREE.OrbitControls(camera, renderer.domElement);
        controls.enableDamping = true;
        controls.dampingFactor = 0.05;
        controls.maxPolarAngle = Math.PI / 2.1;
        controls.minDistance = 15;
        controls.maxDistance = 90;
        controls.target.set(0, 1, 1);

        // --- 2. MATERIAIS DE ALTA QUALIDADE ---
        const matWallOuter = new THREE.MeshStandardMaterial({ color: 0x2d3748, roughness: 0.8, metalness: 0.1 });
        const matWallInner = new THREE.MeshStandardMaterial({ color: 0xf7fafc, roughness: 0.9 });
        const matBase = new THREE.MeshStandardMaterial({ color: 0x1a202c, roughness: 0.6 });
        const matWoodFloor = new THREE.MeshStandardMaterial({ color: 0xbd8c61, roughness: 0.45, metalness: 0.05 });
        const matTileFloor = new THREE.MeshStandardMaterial({ color: 0xe2e8f0, roughness: 0.2, metalness: 0.1 });
        const matSkirting = new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.5 });
        const matGrass = new THREE.MeshStandardMaterial({ color: 0x38a169, roughness: 0.95 });
        const matAsphalt = new THREE.MeshStandardMaterial({ color: 0x1a202c, roughness: 0.9 });
        const matSidewalk = new THREE.MeshStandardMaterial({ color: 0xcbd5e0, roughness: 0.7 });
        
        // Materiais de Móveis
        const matSofa = new THREE.MeshStandardMaterial({ color: 0x4a5568, roughness: 0.85 });
        const matSofaCushion = new THREE.MeshStandardMaterial({ color: 0xedf2f7, roughness: 0.8 });
        const matWoodDark = new THREE.MeshStandardMaterial({ color: 0x3c2415, roughness: 0.5 });
        const matWoodLight = new THREE.MeshStandardMaterial({ color: 0xd69e2e, roughness: 0.5 });
        const matBedDuvet = new THREE.MeshStandardMaterial({ color: 0xe2e8f0, roughness: 0.9 });
        const matPillow = new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.9 });
        const matMetalChrome = new THREE.MeshStandardMaterial({ color: 0xe2e8f0, metalness: 0.95, roughness: 0.1 });
        const matGlass = new THREE.MeshPhysicalMaterial({ color: 0xffffff, transparent: true, opacity: 0.3, roughness: 0.1, transmission: 0.9 });
        const matTvScreen = new THREE.MeshStandardMaterial({ color: 0x050505, roughness: 0.1 });
        const matPlantLeaf = new THREE.MeshStandardMaterial({ color: 0x276749, roughness: 0.6 });
        const matPlantPot = new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.3 });

        // --- 3. ILUMINAÇÃO AVANÇADA DO CENÁRIO ---
        const ambientLight = new THREE.AmbientLight(0xffffff, 0.65);
        scene.add(ambientLight);

        const sunLight = new THREE.DirectionalLight(0xfffaf0, 1.3);
        sunLight.position.set(25, 45, 30);
        sunLight.castShadow = true;
        sunLight.shadow.mapSize.width = 4096;
        sunLight.shadow.mapSize.height = 4096;
        sunLight.shadow.camera.near = 0.5;
        sunLight.shadow.camera.far = 120;
        sunLight.shadow.camera.left = -30;
        sunLight.shadow.camera.right = 30;
        sunLight.shadow.camera.top = 30;
        sunLight.shadow.camera.bottom = -30;
        sunLight.shadow.bias = -0.0003;
        scene.add(sunLight);

        // Luz de preenchimento azulada suave
        const fillLight = new THREE.DirectionalLight(0x90cdf4, 0.4);
        fillLight.position.set(-20, 20, -20);
        scene.add(fillLight);

        // --- 4. BASE DA MAQUETE E EXTERIOR REALISTA ---
        const basePedestal = new THREE.Mesh(new THREE.BoxGeometry(54, 1.5, 42), matBase);
        basePedestal.position.set(0, -0.75, 1);
        basePedestal.receiveShadow = true;
        scene.add(basePedestal);

        // Rua Frontal com Meio-Fio
        const road = new THREE.Mesh(new THREE.PlaneGeometry(50, 7), matAsphalt);
        road.rotation.x = -Math.PI / 2;
        road.position.set(0, 0.02, 16.5);
        road.receiveShadow = true;
        scene.add(road);

        // Faixas de Sinalização da Rua
        for (let x = -21; x <= 21; x += 6) {
            const stripe = new THREE.Mesh(new THREE.PlaneGeometry(2.5, 0.35), new THREE.MeshBasicMaterial({ color: 0xffffff }));
            stripe.rotation.x = -Math.PI / 2;
            stripe.position.set(x, 0.03, 16.5);
            scene.add(stripe);
        }

        // Calçada
        const sidewalk = new THREE.Mesh(new THREE.BoxGeometry(50, 0.25, 3.5), matSidewalk);
        sidewalk.position.set(0, 0.125, 11.25);
        sidewalk.receiveShadow = true;
        scene.add(sidewalk);

        // Faixa de Jardim Central entre as duas casas
        const centerGarden = new THREE.Mesh(new THREE.BoxGeometry(3.5, 0.2, 21), matGrass);
        centerGarden.position.set(0, 0.1, -1);
        centerGarden.receiveShadow = true;
        scene.add(centerGarden);

        const centerPath = new THREE.Mesh(new THREE.BoxGeometry(1.2, 0.22, 21), matSidewalk);
        centerPath.position.set(0, 0.1, -1);
        centerPath.receiveShadow = true;
        scene.add(centerPath);

        // --- GERADOR DE ÁRVORES DE MAQUETE REALISTAS ---
        function createRealisticTree() {
            const tree = new THREE.Group();
            
            // Tronco de madeira detalhado
            const trunkMat = new THREE.MeshStandardMaterial({ color: 0x3d2314, roughness: 0.9 });
            const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.12, 0.18, 2.2, 8), trunkMat);
            trunk.position.y = 1.1;
            trunk.castShadow = true;
            tree.add(trunk);

            // Copas compostas
            const leafColors = [0x2f855a, 0x276749, 0x38a169];
            for (let i = 0; i < 18; i++) {
                const size = 0.35 + Math.random() * 0.4;
                const col = leafColors[Math.floor(Math.random() * leafColors.length)];
                const leafMat = new THREE.MeshStandardMaterial({ color: col, roughness: 0.95 });
                const cluster = new THREE.Mesh(new THREE.DodecahedronGeometry(size, 1), leafMat);
                
                const angle = Math.random() * Math.PI * 2;
                const radius = Math.random() * 0.5;
                const height = 1.6 + Math.random() * 1.5;

                cluster.position.set(Math.cos(angle) * radius, height, Math.sin(angle) * radius);
                cluster.castShadow = true;
                tree.add(cluster);
            }
            return tree;
        }

        // Adicionar Árvores
        const tree1 = createRealisticTree(); tree1.position.set(0, 0.2, -3); scene.add(tree1);
        const tree2 = createRealisticTree(); tree2.position.set(0, 0.2, 5); scene.add(tree2);
        const tree3 = createRealisticTree(); tree3.position.set(-22, 0.2, 11.25); scene.add(tree3);
        const tree4 = createRealisticTree(); tree4.position.set(22, 0.2, 11.25); scene.add(tree4);

        // Arbustos Frontais
        function createHedge(x, z, w, d) {
            const hedge = new THREE.Mesh(new THREE.BoxGeometry(w, 0.7, d), new THREE.MeshStandardMaterial({ color: 0x22543d, roughness: 0.9 }));
            hedge.position.set(x, 0.45, z);
            hedge.castShadow = true;
            scene.add(hedge);
        }
        createHedge(-11.5, 9.8, 18, 0.7);
        createHedge(11.5, 9.8, 18, 0.7);

        // Muros Frontais e Portões
        function createFrontWalls(xOffset) {
            const group = new THREE.Group();
            const wall = new THREE.Mesh(new THREE.BoxGeometry(19, 1.2, 0.3), matWallOuter);
            wall.position.set(0, 0.6, 0);
            wall.castShadow = true;
            group.add(wall);

            const gate = new THREE.Mesh(new THREE.BoxGeometry(2.8, 1.5, 0.1), new THREE.MeshStandardMaterial({ color: 0x111111, metalness: 0.8, roughness: 0.2 }));
            gate.position.set(0, 0.75, 0);
            group.add(gate);

            group.position.set(xOffset, 0, 9.2);
            scene.add(group);
        }
        createFrontWalls(-11.5);
        createFrontWalls(11.5);

        // --- 5. BONECOS 3D (PESSOAS REALISTAS EM MINIATURA) ---
        const groupPessoasA = new THREE.Group();
        const groupPessoasB = new THREE.Group();

        function createPersonFigure(shirtColor, pantsColor, isSitting = false) {
            const person = new THREE.Group();
            
            const matSkin = new THREE.MeshStandardMaterial({ color: 0xfbd38d, roughness: 0.6 });
            const matShirt = new THREE.MeshStandardMaterial({ color: shirtColor, roughness: 0.7 });
            const matPants = new THREE.MeshStandardMaterial({ color: pantsColor, roughness: 0.8 });

            const head = new THREE.Mesh(new THREE.SphereGeometry(0.22, 12, 12), matSkin);
            head.position.y = isSitting ? 1.4 : 2.1;
            head.castShadow = true;
            person.add(head);

            const hair = new THREE.Mesh(new THREE.SphereGeometry(0.23, 10, 10), new THREE.MeshStandardMaterial({ color: 0x2d3748, roughness: 0.9 }));
            hair.position.set(0, isSitting ? 1.45 : 2.15, -0.02);
            person.add(hair);

            const torso = new THREE.Mesh(new THREE.CylinderGeometry(0.25, 0.22, 0.8, 10), matShirt);
            torso.position.y = isSitting ? 0.95 : 1.5;
            torso.castShadow = true;
            person.add(torso);

            if (!isSitting) {
                const legL = new THREE.Mesh(new THREE.CylinderGeometry(0.1, 0.09, 0.9), matPants);
                legL.position.set(-0.12, 0.65, 0);
                legL.castShadow = true;
                
                const legR = new THREE.Mesh(new THREE.CylinderGeometry(0.1, 0.09, 0.9), matPants);
                legR.position.set(0.12, 0.65, 0);
                legR.castShadow = true;

                person.add(legL, legR);
            } else {
                const legL = new THREE.Mesh(new THREE.BoxGeometry(0.18, 0.18, 0.6), matPants);
                legL.position.set(-0.12, 0.55, 0.25);
                
                const legR = new THREE.Mesh(new THREE.BoxGeometry(0.18, 0.18, 0.6), matPants);
                legR.position.set(0.12, 0.55, 0.25);

                person.add(legL, legR);
            }
            return person;
        }

        // Pessoas na Casa A (Esquerda)
        const personA1 = createPersonFigure(0x3182ce, 0x2b6cb0, true);
        personA1.position.set(-15, 0.2, 5.2);
        personA1.rotation.y = 0;
        groupPessoasA.add(personA1);

        const personA2 = createPersonFigure(0xdd6b20, 0x1a202c, false);
        personA2.position.set(-16.5, 0.2, -9);
        personA2.rotation.y = Math.PI / 2;
        groupPessoasA.add(personA2);

        // Pessoas na Casa B (Direita)
        const personB1 = createPersonFigure(0xe53e3e, 0x2d3748, true);
        personB1.position.set(8, 0.2, 5.2);
        groupPessoasB.add(personB1);

        const personB2 = createPersonFigure(0x38a169, 0x742a2a, false);
        personB2.position.set(16.5, 0.2, -7);
        personB2.rotation.y = -Math.PI / 2;
        groupPessoasB.add(personB2);

        scene.add(groupPessoasA);
        scene.add(groupPessoasB);

        // --- 6. ARMAZENAMENTO DOS LEDS STANDBY ---
        const indicatorsA = [];
        const indicatorsB = [];

        // --- 7. CONSTRUÇÃO DETALHADA DAS CASAS (ESTRUTURA E MOBILIÁRIO REALISTA) ---
        function buildDetailedHouse(xOffset, isCasaA) {
            const house = new THREE.Group();
            house.position.x = xOffset;

            // Pisos
            const mainFloor = new THREE.Mesh(new THREE.BoxGeometry(19, 0.2, 20), matWoodFloor);
            mainFloor.position.set(0, 0.1, -1);
            mainFloor.receiveShadow = true;
            house.add(mainFloor);

            const bathFloor = new THREE.Mesh(new THREE.BoxGeometry(5.8, 0.22, 6.8), matTileFloor);
            bathFloor.position.set(isCasaA ? 3.5 : -3.5, 0.1, -1);
            bathFloor.receiveShadow = true;
            house.add(bathFloor);

            // Paredes
            const addWall = (w, d, px, pz) => {
                const wallGroup = new THREE.Group();
                const wall = new THREE.Mesh(new THREE.BoxGeometry(w, 3.4, d), matWallInner);
                wall.position.y = 1.7;
                wall.castShadow = true;
                wall.receiveShadow = true;
                wallGroup.add(wall);

                const skirting = new THREE.Mesh(new THREE.BoxGeometry(w + 0.05, 0.2, d + 0.05), matSkirting);
                skirting.position.y = 0.1;
                wallGroup.add(skirting);

                wallGroup.position.set(px, 0, pz);
                house.add(wallGroup);
            };

            addWall(19, 0.5, 0, -11);
            addWall(0.5, 20, -9.25, -1);
            addWall(0.5, 20, 9.25, -1);
            addWall(19, 0.5, 0, 9);
            addWall(19, 0.4, 0, -3.5);
            addWall(0.4, 7.5, isCasaA ? 0.6 : -0.6, -7.25);
            
            const bX = isCasaA ? 3.5 : -3.5;
            addWall(5.8, 0.4, bX, 2.4);
            addWall(0.4, 6.8, isCasaA ? 0.6 : -0.6, -1);

            // Sala
            const sofaGroup = new THREE.Group();
            const sofaBase = new THREE.Mesh(new THREE.BoxGeometry(5.2, 0.5, 2.2), matSofa);
            sofaBase.position.y = 0.25;
            sofaBase.castShadow = true;
            
            const sofaBack = new THREE.Mesh(new THREE.BoxGeometry(5.2, 1.1, 0.5), matSofa);
            sofaBack.position.set(0, 0.8, 0.85);
            sofaBack.castShadow = true;

            for(let i = -1.8; i <= 1.8; i += 1.8) {
                const cushion = new THREE.Mesh(new THREE.BoxGeometry(1.6, 0.3, 1.6), matSofaCushion);
                cushion.position.set(i, 0.55, -0.1);
                cushion.castShadow = true;
                sofaGroup.add(cushion);
            }
            sofaGroup.add(sofaBase, sofaBack);
            sofaGroup.position.set(-3.5, 0, 5.5);
            house.add(sofaGroup);

            const rug = new THREE.Mesh(new THREE.PlaneGeometry(5.8, 3.8), new THREE.MeshStandardMaterial({ color: 0xe2e8f0, roughness: 0.9 }));
            rug.rotation.x = -Math.PI / 2;
            rug.position.set(-3.5, 0.21, 5.5);
            house.add(rug);

            const coffeeTable = new THREE.Mesh(new THREE.BoxGeometry(2.2, 0.45, 1.2), matWoodDark);
            coffeeTable.position.set(-3.5, 0.425, 5.5);
            coffeeTable.castShadow = true;
            
            const vase = new THREE.Mesh(new THREE.CylinderGeometry(0.15, 0.1, 0.35), matPlantPot);
            vase.position.set(-3.5, 0.8, 5.5);
            house.add(coffeeTable, vase);

            const rack = new THREE.Mesh(new THREE.BoxGeometry(4.5, 0.7, 0.8), matWoodDark);
            rack.position.set(-3.5, 0.45, 1.4);
            rack.castShadow = true;

            const tvFrame = new THREE.Mesh(new THREE.BoxGeometry(3.8, 2.2, 0.1), matTvScreen);
            tvFrame.position.set(-3.5, 2.0, 1.4);
            tvFrame.castShadow = true;
            house.add(rack, tvFrame);

            const plantGroup = new THREE.Group();
            const pot = new THREE.Mesh(new THREE.CylinderGeometry(0.4, 0.3, 0.8), matPlantPot);
            pot.position.y = 0.4;
            pot.castShadow = true;
            plantGroup.add(pot);

            for (let i = 0; i < 7; i++) {
                const leaf = new THREE.Mesh(new THREE.SphereGeometry(0.35, 8, 8), matPlantLeaf);
                leaf.scale.set(0.5, 1.5, 0.5);
                leaf.position.set((Math.random() - 0.5) * 0.4, 0.9 + Math.random() * 0.4, (Math.random() - 0.5) * 0.4);
                leaf.castShadow = true;
                plantGroup.add(leaf);
            }
            plantGroup.position.set(-8, 0, 1.5);
            house.add(plantGroup);

            // Jantar (Casa B)
            if (!isCasaA) {
                const diningGroup = new THREE.Group();
                const tableTop = new THREE.Mesh(new THREE.BoxGeometry(3.2, 0.15, 3.2), matWoodDark);
                tableTop.position.y = 1.2;
                tableTop.castShadow = true;
                diningGroup.add(tableTop);

                for (let dx of [-1.1, 1.1]) {
                    for (let dz of [-1.1, 1.1]) {
                        const chair = new THREE.Mesh(new THREE.BoxGeometry(0.6, 1.2, 0.6), matSofa);
                        chair.position.set(dx, 0.6, dz);
                        chair.castShadow = true;
                        diningGroup.add(chair);
                    }
                }
                diningGroup.position.set(4.5, 0, 5.5);
                house.add(diningGroup);
            }

            // Quarto
            const bedGroup = new THREE.Group();
            const headboard = new THREE.Mesh(new THREE.BoxGeometry(4.2, 1.8, 0.3), matWoodDark);
            headboard.position.set(0, 0.9, -2.1);
            headboard.castShadow = true;

            const bedFrame = new THREE.Mesh(new THREE.BoxGeometry(4.0, 0.6, 4.2), matWoodDark);
            bedFrame.position.y = 0.3;
            bedFrame.castShadow = true;

            const duvet = new THREE.Mesh(new THREE.BoxGeometry(3.8, 0.4, 3.2), matBedDuvet);
            duvet.position.set(0, 0.6, 0.4);
            duvet.castShadow = true;

            const pillow1 = new THREE.Mesh(new THREE.BoxGeometry(1.5, 0.2, 0.9), matPillow);
            pillow1.position.set(-1.0, 0.7, -1.2);
            const pillow2 = new THREE.Mesh(new THREE.BoxGeometry(1.5, 0.2, 0.9), matPillow);
            pillow2.position.set(1.0, 0.7, -1.2);

            bedGroup.add(headboard, bedFrame, duvet, pillow1, pillow2);
            bedGroup.position.set(isCasaA ? 5 : -5, 0, -7.5);
            house.add(bedGroup);

            for (let side of [-1, 1]) {
                const sideTable = new THREE.Mesh(new THREE.BoxGeometry(0.9, 0.8, 0.9), matWoodDark);
                sideTable.position.set((isCasaA ? 5 : -5) + side * 2.7, 0.4, -9.2);
                sideTable.castShadow = true;

                const lampShade = new THREE.Mesh(new THREE.CylinderGeometry(0.25, 0.4, 0.5), new THREE.MeshStandardMaterial({ color: 0xfff5ea, emissive: 0xffa042, emissiveIntensity: 0.8 }));
                lampShade.position.set((isCasaA ? 5 : -5) + side * 2.7, 1.25, -9.2);

                const lampLight = new THREE.PointLight(0xffa042, 0.7, 7);
                lampLight.position.set((isCasaA ? 5 : -5) + side * 2.7, 1.3, -9.2);

                house.add(sideTable, lampShade, lampLight);
            }

            // Cozinha
            const kitchenGroup = new THREE.Group();
            const counter = new THREE.Mesh(new THREE.BoxGeometry(5.8, 1.1, 1.4), new THREE.MeshStandardMaterial({ color: 0x2d3748, roughness: 0.3 }));
            counter.position.set(0, 0.55, 0);
            counter.castShadow = true;

            const sink = new THREE.Mesh(new THREE.BoxGeometry(1.4, 0.05, 0.9), matMetalChrome);
            sink.position.set(1.0, 1.11, 0);
            
            const faucet = new THREE.Mesh(new THREE.CylinderGeometry(0.04, 0.04, 0.5), matMetalChrome);
            faucet.position.set(1.0, 1.4, -0.3);

            const fridge = new THREE.Mesh(new THREE.BoxGeometry(1.8, 3.2, 1.6), new THREE.MeshStandardMaterial({ color: 0xa0aec0, metalness: 0.8, roughness: 0.2 }));
            fridge.position.set(isCasaA ? -3.5 : 3.5, 1.6, 0);
            fridge.castShadow = true;

            kitchenGroup.add(counter, sink, faucet, fridge);
            kitchenGroup.position.set(isCasaA ? -4.2 : 4.2, 0, -10);
            house.add(kitchenGroup);

            // Banheiro
            const bathGroup = new THREE.Group();
            const toilet = new THREE.Mesh(new THREE.BoxGeometry(0.8, 0.9, 1.3), new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.1 }));
            toilet.position.set(1.8, 0.45, -2.2);

            const showerGlass = new THREE.Mesh(new THREE.BoxGeometry(0.1, 3.0, 2.8), matGlass);
            showerGlass.position.set(-1.0, 1.5, -2.0);

            bathGroup.add(toilet, showerGlass);
            bathGroup.position.set(bX, 0, 0);
            house.add(bathGroup);

            // Iluminação
            const addCeilingLight = (px, pz) => {
                const light = new THREE.PointLight(0xffedd5, 0.85, 14);
                light.position.set(px, 3.2, pz);
                house.add(light);
            };
            addCeilingLight(-3.5, 5);
            addCeilingLight(isCasaA ? -4.2 : 4.2, -9);
            addCeilingLight(isCasaA ? 5 : -5, -7);

            // Tomadas / LEDs
            const createIndicator = (px, py, pz, rotY) => {
                const group = new THREE.Group();
                const plate = new THREE.Mesh(
                    new THREE.BoxGeometry(0.9, 0.9, 0.06),
                    new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.2 })
                );
                
                const ledColor = isCasaA ? 0x00e676 : 0xff3333;
                const ledMat = new THREE.MeshStandardMaterial({
                    color: ledColor,
                    emissive: ledColor,
                    emissiveIntensity: 2.5
                });
                
                const ledSpot = new THREE.Mesh(new THREE.CylinderGeometry(0.2, 0.2, 0.08, 16), ledMat);
                ledSpot.rotation.x = Math.PI / 2;
                ledSpot.position.z = 0.04;

                group.add(plate, ledSpot);
                group.position.set(px, py, pz);
                group.rotation.y = rotY;
                house.add(group);

                if (isCasaA) indicatorsA.push({ mat: ledMat });
                else indicatorsB.push({ mat: ledMat });
            };

            createIndicator(-7.8, 1.6, 5, Math.PI / 2);
            createIndicator(isCasaA ? -2 : 2, 1.6, -10.7, 0);
            createIndicator(isCasaA ? 8.8 : -8.8, 1.6, -7, isCasaA ? -Math.PI/2 : Math.PI/2);
            createIndicator(bX, 1.6, 2.1, 0);

            scene.add(house);
        }

        buildDetailedHouse(-11.5, true);
        buildDetailedHouse(11.5, false);

        // --- 8. LÓGICA DE INTERATIVIDADE E NAVEGAÇÃO ---
        let comPessoas = false;

        function simularAusencia() {
            comPessoas = false;
            
            // Esconder pessoas
            groupPessoasA.visible = false;
            groupPessoasB.visible = false;

            // Atualizar UI
            document.getElementById('btnPhantom').classList.add('active');
            document.getElementById('btnPessoas').classList.remove('active');

            // Métricas Casa A
            document.getElementById('pessoasA').innerText = "Não (Casa Vazia)";
            document.getElementById('pessoasA').style.color = "#ffffff";
            document.getElementById('standbyA').innerText = "0 Watts (Cortado)";
            document.getElementById('standbyA').style.color = "#00e676";
            document.getElementById('statusA').innerText = "Autônomo Ativo";
            document.getElementById('statusA').style.color = "#00e676";

            // Métricas Casa B
            document.getElementById('pessoasB').innerText = "Não (Casa Vazia)";
            document.getElementById('pessoasB').style.color = "#ffffff";

            // Leds (PHANTOM cortou os LEDs, Casa B continua desperdiçando)
            indicatorsA.forEach(ind => {
                ind.mat.emissiveIntensity = 0;
                ind.mat.color.setHex(0x555555);
            });
            indicatorsB.forEach(ind => {
                ind.mat.emissiveIntensity = 2.5;
                ind.mat.color.setHex(0xff3333);
            });
        }

        function simularPresenca() {
            comPessoas = true;
            
            // Mostrar pessoas
            groupPessoasA.visible = true;
            groupPessoasB.visible = true;

            // Atualizar UI
            document.getElementById('btnPessoas').classList.add('active');
            document.getElementById('btnPhantom').classList.remove('active');

            // Métricas Casa A
            document.getElementById('pessoasA').innerText = "Sim (Em Uso)";
            document.getElementById('pessoasA').style.color = "#00e676";
            document.getElementById('standbyA').innerText = "Uso Normal";
            document.getElementById('standbyA').style.color = "#cbd5e0";
            document.getElementById('statusA').innerText = "Monitorando...";
            document.getElementById('statusA').style.color = "#cbd5e0";

            // Métricas Casa B
            document.getElementById('pessoasB').innerText = "Sim (Em Uso)";
            document.getElementById('pessoasB').style.color = "#ff3333";

            // Leds
            indicatorsA.forEach(ind => {
                ind.mat.emissiveIntensity = 2.5;
                ind.mat.color.setHex(0x00e676);
            });
            indicatorsB.forEach(ind => {
                ind.mat.emissiveIntensity = 2.5;
                ind.mat.color.setHex(0xff3333);
            });
        }

        // Inicializa estado padrão (Vazio/Phantom Ativo)
        simularAusencia();

        // --- 9. EVENTOS DE RESPONSIVIDADE E LOOP 3D ---
        // Redimensionar Canvas ao alterar tamanho da tela (Celular deitando, resize no desktop, etc)
        window.addEventListener('resize', () => {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        });

        // Loop de Animação e Renderização
        function animate() {
            requestAnimationFrame(animate);
            controls.update(); // Necessário para habilitar o "damping" suave
            renderer.render(scene, camera);
        }

        // Inicia
        animate();
    </script>
</body>
</html>

