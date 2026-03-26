<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Para mi Eterno Damian</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Pirata+One&family=IM+Fell+English+SC&family=Pinyon+Script&display=swap');

        :root {
            --paper: #c9b08b;
            --ink: #111111;
            --blood: #7b0000;
            --gold: #7a6333;
            --wood: #2c1e12;
        }

        body {
            background-color: #000;
            margin: 0;
            padding: 0;
            color: var(--ink);
            display: flex;
            flex-direction: column;
            align-items: center;
            font-family: 'IM Fell English SC', serif;
            overflow-x: hidden;
        }

        /* --- PANTALLA INICIAL: CAJA MUSICAL --- */
        #music-box-overlay {
            position: fixed;
            top: 0; left: 0;
            width: 100vw; height: 100vh;
            background: radial-gradient(circle, #1a1a1a, #000);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 2000;
            transition: transform 1.5s cubic-bezier(0.7, 0, 0.3, 1);
        }

        .music-box {
            width: 200px;
            height: 150px;
            background: var(--wood);
            border: 4px solid var(--gold);
            border-radius: 10px;
            position: relative;
            cursor: pointer;
            box-shadow: 0 20px 50px rgba(0,0,0,0.8);
            transform-style: preserve-3d;
            transition: transform 0.5s;
        }

        .music-box:hover { transform: scale(1.05); }

        .lid {
            position: absolute;
            top: -5px; left: -4px;
            width: 208px; height: 160px;
            background: var(--wood);
            border: 4px solid var(--gold);
            border-radius: 10px;
            transform-origin: top;
            transition: transform 1s;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .lid::after {
            content: 'D ❦ M';
            color: var(--gold);
            font-family: 'Pirata One';
            font-size: 2rem;
        }

        #music-box-overlay.opened .lid { transform: rotateX(-110deg); }
        #music-box-overlay.opened { transform: translateY(-100%); }

        .click-text {
            color: var(--gold);
            margin-top: 30px;
            font-family: 'Pinyon Script', cursive;
            font-size: 1.5rem;
            animation: pulse 2s infinite;
        }

        @keyframes pulse { 0%, 100% { opacity: 0.5; } 50% { opacity: 1; } }

        /* --- EL GRIMORIO --- */
        .grimorio {
            background-color: var(--paper);
            width: 100%;
            max-width: 650px;
            padding: 60px 25px;
            margin: 20px;
            box-shadow: inset 0 0 100px rgba(0,0,0,0.4), 0 0 50px rgba(0,0,0,1);
            background-image: url('https://www.transparenttextures.com/patterns/old-map.png');
            position: relative;
            border: 20px solid transparent;
            border-image: url('https://i.postimg.cc/8Pz5m5f0/border-vintage.png') 100 round;
        }

        header h1 {
            font-family: 'Pirata One', cursive;
            font-size: 3.5rem;
            text-align: center;
            margin: 0;
            border-bottom: 1px solid var(--blood);
        }

        .confesion {
            font-size: 1.2rem;
            line-height: 2;
            text-align: justify;
            padding: 20px;
        }

        .confesion strong { color: var(--blood); font-family: 'Pirata One'; font-size: 1.4rem; }

        /* --- RELICARIOS CORAZÓN --- */
        .grid-latidos {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
            padding: 20px;
        }

        .relicario {
            width: 90px; height: 90px;
            position: relative;
            cursor: pointer;
            margin: auto;
        }

        .mitad {
            position: absolute; width: 50%; height: 100%;
            background: var(--blood);
            box-shadow: inset 0 0 10px rgba(0,0,0,0.5);
            transition: transform 0.6s ease;
            z-index: 3;
        }
        .izquierda { left: 0; border-radius: 50px 50px 0 50px; transform-origin: left; }
        .derecha { right: 0; border-radius: 50px 50px 50px 0; transform-origin: right; }

        .foto {
            width: 100%; height: 100%;
            position: absolute; top:0; left:0;
            z-index: 1; border-radius: 5px;
            border: 2px solid var(--gold);
            background: #000; overflow: hidden;
        }
        .foto img { width: 100%; height: 100%; object-fit: cover; }

        .relicario.abierto .izquierda { transform: rotateY(-140deg); }
        .relicario.abierto .derecha { transform: rotateY(140deg); }

        #frase-flotante {
            position: fixed; top: 50%; left: 50%;
            transform: translate(-50%, -50%);
            background: rgba(0,0,0,0.9); color: #fff;
            padding: 20px; border: 1px solid var(--blood);
            font-family: 'Pinyon Script', cursive; font-size: 2rem;
            z-index: 1000; display: none; text-align: center;
            width: 80%; border-radius: 10px;
        }

        footer { text-align: center; padding: 40px 0; border-top: 1px solid var(--ink); }
        .firma { font-family: 'Pinyon Script'; font-size: 3rem; }
    </style>
</head>
<body>

    <div id="music-box-overlay" onclick="abrirCaja()">
        <div class="music-box">
            <div class="lid"></div>
        </div>
        <p class="click-text">Toca para abrir mi corazón...</p>
    </div>

    <audio id="cancion" loop>
        <source src="https://www.mboxdrive.com/elvis-presley-cant-help-falling-in-love-official-audio-online-audio-converter.com_.mp3" type="audio/mpeg">
    </audio>

    <div id="frase-flotante"></div>

    <div class="grimorio">
        <header>
            <h1>Para Damian</h1>
            <p style="font-family: 'Pinyon Script'; color: var(--blood); font-size: 1.5rem; text-align: center;">Mi único refugio</p>
        </header>

        <section class="confesion">
            <p>
                Damian, amor de mi vida... Te escribo esto porque a veces siento que mi corazón no puede contener todo lo que siento por ti. Te amo de la forma más pura que existe, porque eres la única persona que logra hacerme sentir realmente a salvo en este mundo. Simplemente eres tú lo que me hace querer despertar cada día con una sonrisa.
            </p>
            <p>
                Te amo por tu paciencia, por tu forma de mirarme y porque a tu lado descubrí lo que es el amor de verdad. Mi mayor deseo es estar contigo siempre, envejecer a tu lado y apoyarte en cada batalla. <strong>Mi entrega es absoluta:</strong> estoy dispuesta a darte todo lo que soy, cada suspiro y cada latido. Soy tuya, hoy y para siempre. <strong>Te amo más que a nada.</strong>
            </p>
        </section>

        <div class="grid-latidos" id="grid">
            </div>

        <footer>
            <div id="contador" style="font-family: 'Pirata One'; font-size: 2rem;"></div>
            <div class="firma">Mariela</div>
            <p style="font-size: 0.7rem; letter-spacing: 3px; opacity: 0.5;">24.11.2025</p>
        </footer>
    </div>

    <script>
        // Función para abrir la caja y empezar la música
        function abrirCaja() {
            const overlay = document.getElementById('music-box-overlay');
            const audio = document.getElementById('cancion');
            
            overlay.classList.add('opened');
            audio.play();

            // Eliminar el overlay después de la animación para permitir scroll
            setTimeout(() => {
                overlay.style.display = 'none';
                document.body.style.overflow = 'auto';
            }, 1500);
        }

        const fotos = [
            {url: "https://i.postimg.cc/B83YH5zQ/IMG-20260305-152907-509.jpg", frase: "Eres mi destino."},
            {url: "https://i.postimg.cc/Tp8sqWhQ/IMG-20260225-152542-920.webp", frase: "Te amo infinitamente."},
            {url: "https://i.postimg.cc/cvkMhVX4/IMG-20260225-152344-796.webp", frase: "Siempre nosotros."},
            {url: "https://i.postimg.cc/QVk61NKd/196df29dd7ea466bd7c92715c7ec4eb7.jpg", frase: "Mi vida es tuya."},
            {url: "https://i.postimg.cc/YGM6CMSx/IMG-20260225-141332-465.webp", frase: "Contigo soy feliz."},
            {url: "https://i.postimg.cc/zykX1r4S/IMG-20260220-024700-558.jpg", frase: "Mi refugio eterno."},
            {url: "https://i.postimg.cc/mtLmwx7N/2a9c28de686054872fd726df565fe760.jpg", frase: "Eres mi tesoro."},
            {url: "https://i.postimg.cc/K3bHbd6J/IMG-20260220-021932-919.jpg", frase: "Amor de mi alma."},
            {url: "https://i.postimg.cc/tY8ZSpWw/IMG-20251119-155600-833.webp", frase: "Tú y yo por siempre."},
            {url: "https://i.postimg.cc/6TLHn64R/96ce4f5a52baabdcc3481c95500d44f7.jpg", frase: "Mi luz en la sombra."},
            {url: "https://i.postimg.cc/mtP1ytz9/IMG-20251203-003432-743.jpg", frase: "No hay nadie como tú."},
            {url: "https://i.postimg.cc/jLDn4LwN/IMG-20251203-003447-161.jpg", frase: "Nuestra historia es eterna."},
            {url: "https://i.postimg.cc/9z8q9GMw/IMG-20251203-003448-390.jpg", frase: "Mi corazón te eligió."},
            {url: "https://i.postimg.cc/tYqB50F6/IMG-20251203-003450-704.jpg", frase: "Eres mi magia."},
            {url: "https://i.postimg.cc/SJnYfJ2r/IMG-20251203-003512-472.jpg", frase: "Te amo Damian."},
            {url: "https://i.postimg.cc/nMRQmvzj/IMG-20251209-200005-558.webp", frase: "Un pacto inquebrantable."},
            {url: "https://i.postimg.cc/w3fsNhv6/IMG-20251210-210547-099.webp", frase: "Eres mi persona favorita."},
            {url: "https://i.postimg.cc/F1gP3Fkx/IMG-20251221-213425-256.jpg", frase: "Amor eterno."},
            {url: "https://i.postimg.cc/ThYDhkR6/IMG-20260125-200951-103.webp", frase: "Mi paz."},
            {url: "https://i.postimg.cc/CdLqdvwr/IMG-20260129-200628-925.webp", frase: "Gracias por existir."},
            {url: "https://i.postimg.cc/CdHvkMnH/IMG-20251221-213737-164.jpg", frase: "Tu risa es mi motor."},
            {url: "https://i.postimg.cc/LhByL4gk/IMG-20251221-213823-372.jpg", frase: "Contigo todo es mejor."},
            {url: "https://i.postimg.cc/hhbCT4QL/IMG-20251221-213827-236.jpg", frase: "Mi único amor."},
            {url: "https://i.postimg.cc/kR46Z5TH/IMG-20260220-021845-432.jpg", frase: "Almas gemelas."},
            {url: "https://i.postimg.cc/ft5SBdfp/IMG-20260220-022039-997.jpg", frase: "Mi vida entera."},
            {url: "https://i.postimg.cc/9R1wJ9Y1/IMG-20260220-024250-066.jpg", frase: "Promesa de eternidad."},
            {url: "https://i.postimg.cc/343DX1my/IMG-20260220-024657-403.jpg", frase: "Eres mi sol."},
            {url: "https://i.postimg.cc/Z0FfpYvn/IMG-20260305-152913-634.jpg", frase: "Mi gran amor."},
            {url: "https://i.postimg.cc/yWXfc63N/IMG-20260305-152935-474.jpg", frase: "Te amo Mariela."},
            {url: "https://i.postimg.cc/xJ9bv5M1/IMG-20260225-141321-555.webp", frase: "Nuestro amor no tiene fin."},
            {url: "https://i.postimg.cc/HJwy8RJf/IMG-20260225-152400-282.webp", frase: "Eres mi sueño hecho realidad."},
            {url: "https://i.postimg.cc/Lqt1gwqw/IMG-20260305-152847-480.jpg", frase: "Eternamente tuya."},
            {url: "https://i.postimg.cc/4nb8V4H4/IMG-20260315-WA0009.jpg", frase: "Mi tesoro más grande."},
            {url: "https://i.postimg.cc/t7trWRnX/IMG-20260322-WA0025.jpg", frase: "Amor verdadero."},
            {url: "https://i.postimg.cc/Z0FfpYvm/IMG-20260324-WA0059.jpg", frase: "Tú y yo."},
            {url: "https://i.postimg.cc/G9JMG3Td/IMG-20260324-WA0064.jpg", frase: "Pacto de amor."}
        ];

        const grid = document.getElementById('grid');
        fotos.forEach(item => {
            const div = document.createElement('div');
            div.className = 'relicario';
            div.onclick = function() {
                this.classList.toggle('abierto');
                const flote = document.getElementById('frase-flotante');
                flote.innerText = item.frase;
                flote.style.display = 'block';
                setTimeout(() => flote.style.display = 'none', 2000);
            };
            div.innerHTML = `
                <div class="mitad izquierda"></div>
                <div class="mitad derecha"></div>
                <div class="foto"><img src="${item.url}"></div>
            `;
            grid.appendChild(div);
        });

        const inicio = new Date(2025, 10, 24);
        function updateCounter() {
            const dias = Math.floor((new Date() - inicio) / (1000*60*60*24));
            document.getElementById('contador').innerText = dias + " DÍAS DE AMOR";
        }
        updateCounter();
    </script>
</body>
</html>
