
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MateVida Digital: Carrera de Operaciones</title>
    <style>
        :root {
            --bg-pista: #0B0F17;
            --verde-neon: #39FF14;
            --naranja-neon: #FF6700;
            --azul-neon: #00D2FF;
            --rojo-laser: #FF0055;
            --amarillo-pista: #FFD700;
            --blanco: #FFFFFF;
            --color-glow: var(--azul-neon);
        }

        * { 
            box-sizing: border-box; 
            margin: 0; 
            padding: 0; 
            font-family: 'Segoe UI', Roboto, sans-serif; 
        }

        body {
            background-color: var(--bg-pista);
            background-image: 
                linear-gradient(rgba(255, 255, 255, 0.03) 1px, transparent 1px),
                linear-gradient(90deg, rgba(255, 255, 255, 0.03) 1px, transparent 1px);
            background-size: 40px 40px;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 12px;
            overflow-x: hidden;
        }

        /* Contenedor del Tablero de Juego */
        .contenedor-carrera {
            background: rgba(15, 22, 36, 0.95);
            width: 100%;
            max-width: 760px;
            border-radius: 24px;
            border: 4px solid var(--color-glow);
            box-shadow: 0 0 35px var(--color-glow), inset 0 0 20px rgba(0, 0, 0, 0.7);
            overflow: hidden;
            position: relative;
            transition: border-color 0.4s ease, box-shadow 0.4s ease;
        }

        /* Barra de Estado de la Carrera */
        .panel-control {
            background: linear-gradient(90deg, #1E293B, #0F172A);
            padding: 15px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 3px solid rgba(255, 255, 255, 0.1);
            color: var(--blanco);
            font-size: clamp(14px, 4vw, 18px);
            font-weight: 800;
        }

        #cronometro {
            color: var(--amarillo-pista);
            text-shadow: 0 0 8px rgba(255, 215, 0, 0.5);
        }

        /* Pantallas de Flujo */
        .pantalla {
            padding: 30px 20px;
            text-align: center;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 25px;
        }

        #escenario-juego, #escenario-final { display: none; }

        .titulo-carrera {
            font-size: clamp(26px, 7.5vw, 40px);
            color: var(--blanco);
            font-weight: 900;
            text-shadow: 0 0 12px var(--color-glow);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .descripcion {
            color: #94A3B8;
            font-size: clamp(14px, 3.8vw, 16px);
            max-width: 520px;
            line-height: 1.5;
        }

        /* Cuadrícula de Modos de Operación */
        .menu-operaciones {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(135px, 1fr));
            gap: 16px;
            width: 100%;
            max-width: 550px;
        }

        .btn-circuito {
            background: rgba(255, 255, 255, 0.03);
            color: var(--blanco);
            border: 3px solid rgba(255, 255, 255, 0.15);
            padding: 20px 10px;
            border-radius: 20px;
            font-size: clamp(16px, 4.5vw, 19px);
            font-weight: 800;
            cursor: pointer;
            transition: all 0.2s ease;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 10px;
            box-shadow: 0 5px 0 rgba(0,0,0,0.4);
        }

        .btn-circuito span { font-size: clamp(26px, 7vw, 34px); }

        /* Colores llamativos individuales para los botones de inicio */
        .btn-circuito[data-op="suma"]:hover { border-color: var(--verde-neon); box-shadow: 0 0 20px rgba(57, 255, 20, 0.4); background: rgba(57, 255, 20, 0.05); }
        .btn-circuito[data-op="resta"]:hover { border-color: var(--azul-neon); box-shadow: 0 0 20px rgba(0, 210, 255, 0.4); background: rgba(0, 210, 255, 0.05); }
        .btn-circuito[data-op="multi"]:hover { border-color: var(--naranja-neon); box-shadow: 0 0 20px rgba(255, 103, 0, 0.4); background: rgba(255, 103, 0, 0.05); }
        .btn-circuito[data-op="divi"]:hover { border-color: var(--rojo-laser); box-shadow: 0 0 20px rgba(255, 0, 85, 0.4); background: rgba(255, 0, 85, 0.05); }
        .btn-circuito:active { transform: translateY(4px); box-shadow: none; }

        /* Pantalla del Panel Matemático (Fórmula) */
        .tablero-operacion {
            background: #0F172A;
            border: 3px solid var(--color-glow);
            border-radius: 20px;
            width: 100%;
            max-width: 450px;
            padding: 15px;
            font-size: clamp(36px, 10vw, 54px);
            font-weight: 900;
            color: var(--blanco);
            text-shadow: 0 0 15px var(--color-glow);
            box-shadow: inset 0 0 20px rgba(0,0,0,0.8);
        }

        /* PISTA DE CARRERAS VISUAL ANIMADA */
        .pista-visual {
            background: #1E293B;
            width: 100%;
            height: 45px;
            border-radius: 12px;
            position: relative;
            border: 2px solid #475569;
            overflow: hidden;
            display: flex;
            align-items: center;
            box-shadow: inset 0 0 10px rgba(0,0,0,0.5);
        }

        .linea-pista {
            position: absolute;
            width: 100%;
            height: 4px;
            background: repeating-linear-gradient(90deg, #FFD700 0px, #FFD700 20px, transparent 20px, transparent 40px);
            top: calc(50% - 2px);
            z-index: 1;
        }

        .auto-carreras {
            font-size: 28px;
            position: absolute;
            left: 0%;
            z-index: 2;
            transition: left 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            transform: scaleX(-1); /* Hace que el auto mire hacia la derecha */
        }

        .meta-bandera {
            position: absolute;
            right: 5px;
            font-size: 20px;
            z-index: 2;
        }

        /* Área de Opciones de Conducción (Botones Volante) */
        .zona-respuestas {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 14px;
            width: 100%;
            max-width: 420px;
            margin-top: 10px;
        }

        .btn-respuesta {
            background: linear-gradient(135deg, #334155 0%, #1E293B 100%);
            border: 3px solid #475569;
            color: var(--blanco);
            font-size: clamp(22px, 6vw, 32px);
            font-weight: 900;
            padding: clamp(12px, 3.5vw, 20px);
            border-radius: 16px;
            cursor: pointer;
            box-shadow: 0 5px 0 #0F172A, 0 6px 12px rgba(0,0,0,0.4);
            transition: all 0.15s ease;
            text-align: center;
        }

        .btn-respuesta:hover {
            border-color: var(--amarillo-pista);
            box-shadow: 0 5px 0 #0F172A, 0 0 15px rgba(255, 215, 0, 0.3);
            transform: scale(1.02);
        }

        .btn-respuesta:active {
            transform: translateY(4px);
            box-shadow: 0 1px 0 #0F172A;
        }

        /* Estados de validación */
        .turbo-correcto {
            background: linear-gradient(135deg, #22C55E 0%, #166534 100%) !important;
            border-color: var(--verde-neon) !important;
            box-shadow: 0 0 20px var(--verde-neon) !important;
            transform: scale(0.95);
            opacity: 0;
            transition: all 0.4s ease-out;
            pointer-events: none;
        }

        .frenazo-error {
            background: linear-gradient(135deg, #EF4444 0%, #991B1B 100%) !important;
            border-color: var(--rojo-laser) !important;
            box-shadow: 0 0 15px var(--rojo-laser) !important;
            pointer-events: none;
        }

        #panel-feedback {
            min-height: 26px;
            font-weight: 800;
            font-size: clamp(15px, 4vw, 18px);
            letter-spacing: 0.5px;
        }

        .btn-accion-final {
            background: var(--verde-neon);
            color: #0B0F17;
            font-size: clamp(18px, 5vw, 22px);
            font-weight: 900;
            padding: 14px 40px;
            border: none;
            border-radius: 16px;
            cursor: pointer;
            box-shadow: 0 6px 0 #15803D;
            text-transform: uppercase;
            transition: all 0.1s;
        }
        .btn-accion-final:active { transform: translateY(4px); box-shadow: none; }

        .record-eficiencia {
            font-size: clamp(50px, 15vw, 75px);
            color: var(--verde-neon);
            font-weight: 900;
            text-shadow: 0 0 20px rgba(57, 255, 20, 0.4);
        }

        /* ========================================== */
        /* RESPONSIVIDAD TOTAL MÓVIL */
        /* ========================================== */
        @media (max-width: 600px) {
            .pantalla { padding: 20px 12px; gap: 20px; }
            .zona-respuestas { max-width: 100%; gap: 10px; }
        }
    </style>
</head>
<body>

    <div class="contenedor-carrera" id="bloque-juego">
        <!-- Indicadores de Carrera -->
        <div class="panel-control">
            <span id="pista-titulo">🏎️ Gran Premio Matemático</span>
            <span>⏱️ Tiempo: <span id="cronometro">0s</span></span>
        </div>

        <!-- FASE 1: GARAJE / SELECCIÓN DE CIRCUITO -->
        <div id="escenario-inicio" class="pantalla">
            <h3 class="titulo-carrera">Carrera de Operaciones 🏁</h3>
            <p class="descripcion">Resuelve las operaciones de forma correcta para inyectar nitro a tu motor. ¡Tienes 30 vueltas para cruzar la bandera de cuadros!</p>
            
            <div class="menu-operaciones">
                <button class="btn-circuito" data-op="suma" onclick="iniciarCarrera('suma')">
                    <span>🟢</span> Sumas
                </button>
                <button class="btn-circuito" data-op="resta" onclick="iniciarCarrera('resta')">
                    <span>🔵</span> Restas
                </button>
                <button class="btn-circuito" data-op="multi" onclick="iniciarCarrera('multi')">
                    <span>🟠</span> Multiplicar
                </button>
                <button class="btn-circuito" data-op="divi" onclick="iniciarCarrera('divi')">
                    <span>🔴</span> Divisiones
                </button>
            </div>
        </div>

        <!-- FASE 2: PISTA Y COMPETICIÓN ACTIVA -->
        <div id="escenario-juego" class="pantalla">
            <div style="color: #94A3B8; font-weight: 800; font-size: 14px; text-transform: uppercase;">
                Vuelta de Pista: <span id="marcador-vuelta" style="color: var(--blanco)">1</span> / 30
            </div>

            <!-- Panel de Ecuación Eléctrica -->
            <div class="tablero-operacion" id="visor-formula">0 + 0</div>

            <!-- Pista de Progreso Visual -->
            <div class="pista-visual">
                <div class="linea-pista"></div>
                <div class="auto-carreras" id="auto-jugador">🏎️</div>
                <div class="meta-bandera">🏁</div>
            </div>

            <!-- Volante de Opciones (Cuadrícula) -->
            <div class="zona-respuestas" id="volante-opciones"></div>

            <!-- Caja de Mensajes en boxes -->
            <div id="panel-feedback"></div>
        </div>

        <!-- FASE 3: PODIO FINAL -->
        <div id="escenario-final" class="pantalla">
            <h2 class="titulo-carrera">¡Línea de Meta Cruzada! 🏆</h2>
            <div class="record-eficiencia" id="eficiencia-final">0%</div>
            <p class="descripcion" id="resumen-carrera"></p>
            <button class="btn-accion-final" onclick="reiniciarCarrera()">Siguiente Circuito 🔄</button>
        </div>
    </div>

    <script>
        // Lógica de Operaciones Matemáticas y Control del Juego
        let modoSeleccionado = '';
        let loteOperaciones = [];
        let indexActual = 0;
        const totalVueltasMax = 30;

        let aciertosPerfectos = 0;
        let erroresEnVueltaActual = 0;
        let tiempoSegundos = 0;
        let controlReloj = null;
        let operacionVigente = null;

        // Audio Nativo del Motor (Web Audio API)
        let motorAudioCtx = null;
        function activarAudioMotor() {
            if (!motorAudioCtx) motorAudioCtx = new (window.AudioContext || window.webkitAudioContext)();
        }

        function playSonidoCarrera(tipo) {
            activarAudioMotor();
            if (!motorAudioCtx) return;

            const osc = motorAudioCtx.createOscillator();
            const gain = motorAudioCtx.createGain();
            osc.connect(gain);
            gain.connect(motorAudioCtx.destination);

            if (tipo === 'nitro_ok') {
                osc.type = 'sine';
                osc.frequency.setValueAtTime(400, motorAudioCtx.currentTime);
                osc.frequency.exponentialRampToValueAtTime(1200, motorAudioCtx.currentTime + 0.2);
                gain.gain.setValueAtTime(0.2, motorAudioCtx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.01, motorAudioCtx.currentTime + 0.2);
                osc.start(); osc.stop(motorAudioCtx.currentTime + 0.2);
            } else if (tipo === 'frenazo_err') {
                osc.type = 'sawtooth';
                osc.frequency.setValueAtTime(220, motorAudioCtx.currentTime);
                osc.frequency.linearRampToValueAtTime(80, motorAudioCtx.currentTime + 0.3);
                gain.gain.setValueAtTime(0.3, motorAudioCtx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.01, motorAudioCtx.currentTime + 0.3);
                osc.start(); osc.stop(motorAudioCtx.currentTime + 0.3);
            }
        }

        function cambiarEstiloPista(op) {
            const raiz = document.documentElement;
            let hex = '#00D2FF';
            if (op === 'suma') hex = '#39FF14';
            if (op === 'resta') hex = '#00D2FF';
            if (op === 'multi') hex = '#FF6700';
            if (op === 'divi') hex = '#FF0055';
            raiz.style.setProperty('--color-glow', hex);
        }

        // Generación de Datos Aligned a 3ro y 4to de Primaria
        function crearCircuitoMatematico(op) {
            let temp = [];
            for (let i = 0; i < 60; i++) {
                let n1 = 0, n2 = 0, res = 0, simbolo = '';
                switch(op) {
                    case 'suma':
                        n1 = Math.floor(Math.random() * 80) + 15;
                        n2 = Math.floor(Math.random() * 80) + 10;
                        res = n1 + n2;
                        simbolo = `${n1} + ${n2}`;
                        break;
                    case 'resta':
                        n1 = Math.floor(Math.random() * 90) + 20;
                        n2 = Math.floor(Math.random() * (n1 - 6)) + 5;
                        res = n1 - n2;
                        simbolo = `${n1} − ${n2}`;
                        break;
                    case 'multi':
                        n1 = Math.floor(Math.random() * 11) + 2; // Tablas del 2 al 12
                        n2 = Math.floor(Math.random() * 10) + 1;
                        res = n1 * n2;
                        simbolo = `${n1} × ${n2}`;
                        break;
                    case 'divi':
                        n2 = Math.floor(Math.random() * 8) + 2; // Divisores simples
                        res = Math.floor(Math.random() * 10) + 1;
                        n1 = n2 * res;
                        simbolo = `${n1} ÷ ${n2}`;
                        break;
                }
                temp.push({ texto: simbolo, resultado: res });
            }
            return temp.sort(() => Math.random() - 0.5).slice(0, totalVueltasMax);
        }

        function iniciarCarrera(opSelected) {
            activarAudioMotor();
            modoSeleccionado = opSelected;
            cambiarEstiloPista(opSelected);

            const tags = { suma: "Circuito de Sumas 🟢", resta: "Pista de Restas 🔵", multi: "Autódromo Multiplicación 🟠", divi: "Ruta de Divisiones 🔴" };
            document.getElementById('pista-titulo').innerText = tags[opSelected];

            loteOperaciones = crearCircuitoMatematico(opSelected);
            indexActual = 0;
            aciertosPerfectos = 0;
            tiempoSegundos = 0;

            document.getElementById('escenario-inicio').style.display = 'none';
            document.getElementById('escenario-juego').style.display = 'flex';

            ejecutarVueltaPista();
            
            clearInterval(controlReloj);
            controlReloj = setInterval(() => {
                tiempoSegundos++;
                document.getElementById('cronometro').innerText = tiempoSegundos + 's';
            }, 1000);
        }

        function armarDesviosFalsos(correcto) {
            let set = new Set([correcto]);
            while (set.size < 4) {
                let margen = Math.floor(Math.random() * 14) - 7;
                let valorFalso = correcto + (margen === 0 ? 3 : margen);
                if (valorFalso >= 0 && valorFalso <= 200) set.add(valorFalso);
            }
            return Array.from(set).sort(() => Math.random() - 0.5);
        }

        function ejecutarVueltaPista() {
            erroresEnVueltaActual = 0;
            document.getElementById('panel-feedback').innerText = '';
            
            operacionVigente = loteOperaciones[indexActual];
            document.getElementById('marcador-vuelta').innerText = (indexActual + 1);
            document.getElementById('visor-formula').innerText = operacionVigente.texto;

            // Avanzar el coche proporcionalmente en la pista
            let ratioPorcentaje = (indexActual / totalVueltasMax) * 85; 
            document.getElementById('auto-jugador').style.left = ratioPorcentaje + '%';

            const opcionesMezcladas = armarDesviosFalsos(operacionVigente.resultado);
            const contenedorVolante = document.getElementById('volante-opciones');
            contenedorVolante.innerHTML = '';

            opcionesMezcladas.forEach(num => {
                const btn = document.createElement('button');
                btn.className = 'btn-respuesta';
                btn.innerText = num;
                btn.onclick = () => acelerarVehiculo(num, btn);
                contenedorVolante.appendChild(btn);
            });
        }

        function acelerarVehiculo(seleccionado, botonHTML) {
            const feedback = document.getElementById('panel-feedback');

            if (seleccionado === operacionVigente.resultado) {
                playSonidoCarrera('nitro_ok');
                botonHTML.classList.add('turbo-correcto');
                feedback.innerText = '¡NITRO ACTIVADO! ⚡🏎️';
                feedback.style.color = 'var(--verde-neon)';

                if (erroresEnVueltaActual === 0) aciertosPerfectos++;

                // Bloquear los botones para evitar doble clic
                document.querySelectorAll('.btn-respuesta').forEach(b => b.style.pointerEvents = 'none');

                setTimeout(() => {
                    if (indexActual < totalVueltasMax - 1) {
                        indexActual++;
                        ejecutarVueltaPista();
                    } else {
                        // Mover el auto completamente a la meta antes del final
                        document.getElementById('auto-jugador').style.left = '90%';
                        setTimeout(finalizarGranPremio, 600);
                    }
                }, 1000);
            } else {
                // Si el alumno falla, NO SE MUESTRA LA RESPUESTA CORRECTA
                // Se penaliza visualmente y se le invita a recalcular
                playSonidoCarrera('frenazo_err');
                botonHTML.classList.add('frenazo-error');
                feedback.innerText = '⚠️ El auto derrapó. ¡Calcula de nuevo!';
                feedback.style.color = 'var(--rojo-laser)';
                erroresEnVueltaActual++;

                setTimeout(() => {
                    botonHTML.classList.remove('frenazo-error');
                }, 600);
            }
        }

        function finalizarGranPremio() {
            clearInterval(controlReloj);
            document.getElementById('escenario-juego').style.display = 'none';
            document.getElementById('escenario-final').style.display = 'flex';

            const porcentajeEficacia = Math.round((aciertosPerfectos / totalVueltasMax) * 100);
            document.getElementById('eficiencia-final').innerText = porcentajeEficacia + '%';

            let msg = `Completaste el circuito en un tiempo total de <b>${tiempoSegundos} segundos</b>. `;
            if (porcentajeEficacia === 100) {
                msg += "¡Campeón Invicto de la Copa Oro! Tu velocidad y precisión numérica han sido perfectas. ¡Impresionante! 🏆🥇🏎️";
            } else if (porcentajeEficacia >= 75) {
                msg += "¡Gran Podio! Eres un piloto experto en la pista de cálculo rápido. ✨🏁";
            } else {
                msg += "¡Cruzaste la meta con éxito! Buen esfuerzo en los boxes. Sigue practicando para mejorar tu tiempo en la siguiente carrera. 🛠️🚗";
            }
            document.getElementById('resumen-carrera').innerHTML = msg;
        }

        function reiniciarCarrera() {
            clearInterval(controlReloj);
            tiempoSegundos = 0;
            document.getElementById('cronometro').innerText = '0s';
            document.getElementById('pista-titulo').innerText = "🏎️ Gran Premio Matemático";
            document.documentElement.style.setProperty('--color-glow', 'var(--azul-neon)');

            document.getElementById('escenario-final').style.display = 'none';
            document.getElementById('escenario-juego').style.display = 'none';
            document.getElementById('escenario-inicio').style.display = 'flex';
        }
    </script>
</body>
</html>
