# simulador-<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Quantum Predictor Pro</title>
    <style>
        :root {
            --bg-color: #0a0b10;
            --panel-bg: rgba(18, 20, 32, 0.7);
            --primary: #8a2be2;
            --secondary: #00f2fe;
            --text: #ffffff;
            --text-muted: #6c7293;
            --success: #00ff87;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            overflow-x: hidden;
            background: radial-gradient(circle at 50% 50%, #1a1235 0%, #0a0b10 100%);
        }

        /* Contenedor Principal */
        .app-container {
            width: 100%;
            max-width: 450px;
            padding: 20px;
        }

        .panel {
            background: var(--panel-bg);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 24px;
            padding: 30px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.5);
            position: relative;
            overflow: hidden;
        }

        /* Cabecera */
        .header {
            text-align: center;
            margin-bottom: 25px;
        }

        .header h1 {
            font-size: 24px;
            font-weight: 800;
            letter-spacing: 1px;
            background: linear-gradient(45deg, var(--secondary), var(--primary));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .header p {
            color: var(--text-muted);
            font-size: 12px;
            margin-top: 5px;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        /* Área del Gráfico / Display */
        .display-area {
            background: rgba(0, 0, 0, 0.4);
            border-radius: 16px;
            height: 180px;
            margin-bottom: 25px;
            position: relative;
            display: flex;
            justify-content: center;
            align-items: center;
            border: 1px solid rgba(255, 255, 255, 0.05);
        }

        #canvas-grafico {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            border-radius: 16px;
        }

        .result-text {
            font-size: 48px;
            font-weight: 900;
            color: var(--text);
            text-shadow: 0 0 20px rgba(0, 242, 254, 0.6);
            z-index: 2;
            transition: all 0.3s ease;
        }

        /* Pantalla de Carga Superpuesta */
        .loader-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(10, 11, 16, 0.95);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 10;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.3s ease;
        }

        .loader-overlay.active {
            opacity: 1;
            pointer-events: auto;
        }

        .spinner {
            width: 60px;
            height: 60px;
            border: 4px solid rgba(138, 43, 226, 0.1);
            border-left-color: var(--secondary);
            border-radius: 50%;
            animation: spin 1s linear infinite;
            margin-bottom: 15px;
            box-shadow: 0 0 15px rgba(0, 242, 254, 0.2);
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        .loader-text {
            font-size: 14px;
            color: var(--secondary);
            letter-spacing: 1px;
            font-weight: 600;
        }

        /* Información de la Señal */
        .info-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            margin-bottom: 25px;
        }

        .info-box {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(255, 255, 255, 0.05);
            padding: 12px;
            border-radius: 12px;
            text-align: center;
        }

        .info-label {
            font-size: 11px;
            color: var(--text-muted);
            text-transform: uppercase;
            margin-bottom: 4px;
        }

        .info-value {
            font-size: 15px;
            font-weight: 700;
        }

        /* Botón de Acción */
        .btn-main {
            width: 100%;
            background: linear-gradient(90deg, var(--primary), var(--secondary));
            border: none;
            padding: 16px;
            border-radius: 14px;
            color: white;
            font-size: 16px;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 8px 24px rgba(138, 43, 226, 0.3);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .btn-main:hover {
            transform: translateY(-2px);
            box-shadow: 0 12px 30px rgba(0, 242, 254, 0.4);
        }

        .btn-main:disabled {
            background: #252736;
            color: var(--text-muted);
            cursor: not-allowed;
            transform: none;
            box-shadow: none;
        }

        /* Historial */
        .history-section {
            margin-top: 30px;
        }

        .history-title {
            font-size: 12px;
            color: var(--text-muted);
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 10px;
            display: flex;
            justify-content: space-between;
        }

        .history-tags {
            display: flex;
            gap: 8px;
            overflow-x: auto;
            padding-bottom: 5px;
        }

        .tag {
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(255, 255, 255, 0.08);
            padding: 6px 12px;
            border-radius: 8px;
            font-size: 12px;
            font-weight: 600;
            color: var(--secondary);
            animation: fadeIn 0.4s ease forwards;
        }

        @pragma-fade {
            from { opacity: 0; transform: translateY(5px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>

<div class="app-container">
    <div class="panel">
        
        <div class="loader-overlay" id="loader">
            <div class="spinner"></div>
            <div class="loader-text" id="loader-status">CONECTANDO AL SERVIDOR...</div>
        </div>

        <div class="header">
            <h1>QUANTUM PREDICTOR</h1>
            <p>Simulador de Análisis v4.2</p>
        </div>

        <div class="display-area">
            <canvas id="canvas-grafico"></canvas>
            <div class="result-text" id="display-multiplier">0.00x</div>
        </div>

        <div class="info-grid">
            <div class="info-box">
                <div class="info-label">Intervalo de Validez</div>
                <div class="info-value" id="validez-time">--:--:--</div>
            </div>
            <div class="info-box">
                <div class="info-label">Fiabilidad Sim.</div>
                <div class="info-value" id="fiabilidad-rate" style="color: var(--success);">98.4%</div>
            </div>
        </div>

        <button class="btn-main" id="btn-action" onclick="ejecutarAnalisis()">Obtener Predicción</button>

        <div class="history-section">
            <div class="history-title">
                <span>Historial de Sesión</span>
                <span style="color: var(--secondary);">Últimos 4</span>
            </div>
            <div class="history-tags" id="history-box">
                <div class="tag" style="color: var(--text-muted)">Sin registros</div>
            </div>
        </div>

    </div>
</div>

<script>
    const mensajesCarga = [
        "SINCRONIZANDO BASE DE DATOS...",
        "ANALIZANDO MULTIPLICADORES...",
        "EXTRAYENDO VENTANA ÓPTIMA...",
        "PREPARANDO SEÑAL..."
    ];

    let historial = [];
    const canvas = document.getElementById('canvas-grafico');
    const ctx = canvas.getContext('2d');

    function initCanvas() {
        canvas.width = canvas.offsetWidth;
        canvas.height = canvas.offsetHeight;
        limpiarCanvas();
    }

    function limpiarCanvas() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
    }

    function animarCurva(progreso, valorActual) {
        limpiarCanvas();
        ctx.strokeStyle = '#00f2fe';
        ctx.lineWidth = 3;
        ctx.shadowBlur = 10;
        ctx.shadowColor = '#00f2fe';

        ctx.beginPath();
        ctx.moveTo(0, canvas.height);
        
        let currentX = canvas.width * progreso;
        let currentY = canvas.height - (canvas.height * 0.7 * Math.pow(progreso, 2));
        
        ctx.quadraticCurveTo(canvas.width * 0.5 * progreso, canvas.height, currentX, currentY);
        ctx.stroke();
    }

    window.onload = initCanvas;
    window.onresize = initCanvas;

    function ejecutarAnalisis() {
        const btn = document.getElementById('btn-action');
        const loader = document.getElementById('loader');
        const loaderStatus = document.getElementById('loader-status');
        const displayMult = document.getElementById('display-multiplier');
        const validezBox = document.getElementById('validez-time');

        btn.disabled = true;
        loader.classList.add('active');
        limpiarCanvas();

        let msgIndex = 0;
        loaderStatus.innerText = mensajesCarga[msgIndex];
        const intervalMsgs = setInterval(() => {
            msgIndex++;
            if(msgIndex < mensajesCarga.length) {
                loaderStatus.innerText = mensajesCarga[msgIndex];
            }
        }, 800);

        setTimeout(() => {
            clearInterval(intervalMsgs);
            loader.classList.remove('active');
            
            // Generar multiplicador simulado entre 1.20 y 4.80
            const multFinal = (Math.random() * (4.8 - 1.2) + 1.2).toFixed(2);
            
            // Definir ventana de validez de 2 minutos
            const ahora = new Date();
            ahora.setMinutes(ahora.getMinutes() + 2);
            const horaStr = ahora.toTimeString().split(' ')[0];
            validezBox.innerText = horaStr;

            // Animación del contador interactivo
            const duracionAnimacion = 2200; 
            const startTime = performance.now();

            function actualizarContador(currentTime) {
                const elap = currentTime - startTime;
                const progreso = Math.min(elap / duracionAnimacion, 1);
                
                const actual = (1.00 + (multFinal - 1.00) * progreso).toFixed(2);
                displayMult.innerText = actual + "x";
                
                animarCurva(progreso, actual);

                if (progreso < 1) {
                    requestAnimationFrame(actualizarContador);
                } else {
                    displayMult.style.color = '#00ff87';
                    displayMult.style.transform = 'scale(1.1)';
                    setTimeout(() => {
                        displayMult.style.color = 'var(--text)';
                        displayMult.style.transform = 'scale(1)';
                    }, 500);
                    
                    actualizarHistorial(multFinal + "x");
                    btn.disabled = false;
                }
            }
            
            requestAnimationFrame(actualizarContador);

        }, 3200);
    }

    function actualizarHistorial(nuevoValor) {
        historial.unshift(nuevoValor);
        if(historial.length > 4) historial.pop();

        const box = document.getElementById('history-box');
        box.innerHTML = '';

        historial.forEach(item => {
            const tag = document.createElement('div');
            tag.className = 'tag';
            tag.innerText = item;
            box.appendChild(tag);
        });
    }
</script>

</body>
</html>
