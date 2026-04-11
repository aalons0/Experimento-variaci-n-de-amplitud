<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Experimento de Percepción Auditiva</title>
<style>
    body {
        margin: 0;
        font-family: Arial, sans-serif;
        background: #0f1115;
        color: #fff;
        display: flex;
        justify-content: center;
        align-items: center;
        height: 100vh;
    }

    .container {
        background: #1a1d24;
        padding: 30px;
        border-radius: 20px;
        width: 500px;
        box-shadow: 0 0 20px rgba(0,0,0,0.5);
    }

    h1 {
        text-align: center;
    }

    p {
        line-height: 1.5;
    }

    button {
        background: #3a86ff;
        border: none;
        padding: 12px 20px;
        border-radius: 12px;
        color: white;
        cursor: pointer;
        margin-top: 10px;
        width: 100%;
    }

    button:hover {
        background: #265ecf;
    }

    .options button {
        margin-top: 10px;
    }

    input, select {
        width: 100%;
        padding: 10px;
        border-radius: 10px;
        border: none;
        margin-top: 10px;
        background: #2a2f3a;
        color: white;
    }

    .hidden {
        display: none;
    }
</style>
</head>
<body>

<div class="container">

    <div id="intro">
        <h1>Experimento Auditivo</h1>
        <p>
        Escucharás pares de sonidos. Primero oirás un sonido base, luego otro con posible variación de volumen.
        </p>
        <p>
        Tu tarea es indicar cuál suena más fuerte.
        </p>

        <label>Edad:</label>
        <input type="number" id="age">

        <label>Conocimientos musicales:</label>
        <select id="music">
            <option>Sin conocimientos</option>
            <option>Conocimientos básicos</option>
            <option>Estudios medios</option>
            <option>Estudios superiores</option>
        </select>

        <button onclick="startExperiment()">Comenzar</button>
    </div>

    <div id="experiment" class="hidden">
        <h1 id="trialTitle"></h1>
        <p>Escucha atentamente:</p>

        <button onclick="playTrial()">▶ Reproducir sonidos</button>

        <div class="options hidden" id="options">
            <p>¿Cuándo suena más fuerte el sonido?</p>
            <button onclick="answer(1)">Primer sonido</button>
            <button onclick="answer(2)">Segundo sonido</button>
        </div>
    </div>

    <div id="end" class="hidden">
        <h1>Gracias</h1>
        <p>El experimento ha finalizado.</p>
    </div>

</div>

<script>
const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
const SCRIPT_URL = "https://script.google.com/macros/s/AKfycbxot66M0UjDMI0mXczAVTULGxUhscL95_CJ66X0boK54PfmYM3ZpMK_sdHxEL-O4UYMsA/exec";

let trials = [];
let currentTrial = 0;
let responses = [];

const baseAmplitude = 0.4;

function dbToGain(db) {
    return Math.pow(10, db / 20);
}

function createTrials() {
    const freqs = [100, 500, 2000];
    const types = ["sine", "sawtooth"];
    let variations = [1,2,3,4,5];

    function createTrials() {
    const freqs = [100, 500, 2000];
    const types = ["sine", "sawtooth"];

    let trialList = [];

    types.forEach(type => {

        // Crear 15 intervalos únicos por tipo de onda
        let magnitudes = [1,2,3,4,5];
        let steps = [];

        // 5 valores × 3 frecuencias = 15
        magnitudes.forEach(m => {
            steps.push(m, m, m);
        });

        // Mitad ascendente, mitad descendente
        let half = Math.floor(steps.length / 2);
        let signed = steps.map((m, i) => i < half ? m : -m);

        // Mezclar para evitar patrones
        signed.sort(() => Math.random() - 0.5);

        let index = 0;

        freqs.forEach(freq => {
            for (let i = 0; i < 5; i++) {
                trialList.push({
                    type,
                    freq,
                    db: signed[index++]
                });
            }
        });

    });

    // Mezcla global de todas las pruebas
    return trialList.sort(() => Math.random() - 0.5);
}

function playTone(freq, type, gainValue, startTime) {
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();

    osc.type = type;
    osc.frequency.value = freq;
    gain.gain.value = gainValue;

    osc.connect(gain);
    gain.connect(audioCtx.destination);

    osc.start(startTime);
    osc.stop(startTime + 1);
}

function playTrial() {
    const trial = trials[currentTrial];
    const now = audioCtx.currentTime;

    // sonido base
    playTone(trial.freq, trial.type, baseAmplitude, now);

    // sonido modificado
    const modifiedGain = baseAmplitude * dbToGain(trial.db);
    playTone(trial.freq, trial.type, modifiedGain, now + 1.5);

    document.getElementById("options").classList.remove("hidden");
}

function answer(choice) {
    responses.push({
        trial: trials[currentTrial],
        answer: choice
    });

    currentTrial++;

    if (currentTrial >= trials.length) {
        endExperiment();
    } else {
        nextTrial();
    }
}

function nextTrial() {
    document.getElementById("options").classList.add("hidden");
    document.getElementById("trialTitle").innerText =
        `Prueba ${currentTrial + 1} de ${trials.length}`;
}

function startExperiment() {
    audioCtx.resume(); //
    trials = createTrials();

    document.getElementById("intro").classList.add("hidden");
    document.getElementById("experiment").classList.remove("hidden");

    nextTrial();
}

function endExperiment() {
    document.getElementById("experiment").classList.add("hidden");
    document.getElementById("end").classList.remove("hidden");

    const age = document.getElementById("age").value;
    const music = document.getElementById("music").value;

    const payload = {
    edad: age,
    musica: music,
    results: responses.map(r => ({
        type: r.trial.type,
        freq: r.trial.freq,
        step: r.trial.db,
        choice: r.answer,
        correct:
            (r.trial.db > 0 && r.answer === 2) ||
            (r.trial.db < 0 && r.answer === 1)
    }))
};

fetch(SCRIPT_URL, {
    method: "POST",
    body: JSON.stringify(payload),
    headers: {
        "Content-Type": "application/json"
    }
});
    }));

    fetch(SCRIPT_URL, {
        method: "POST",
        body: JSON.stringify(dataToSend),
        headers: {
            "Content-Type": "application/json"
        }
    })
    .then(res => res.json())
    .then(data => console.log("Guardado:", data))
    .catch(err => console.error("Error:", err));
}

</script>

</body>
</html>
}
