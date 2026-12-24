
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Christmas & New Year 2027</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html, body {
    min-height: 100%;
    overflow-x: hidden;
}

body {
    min-height: 100vh;
    min-height: 100dvh;
    background: linear-gradient(135deg, #061b16, #123d2c, #061b16);
    color: white;
    font-family: Georgia, serif;
    text-align: center;
}

.container {
    width: 100%;
    max-width: 650px;
    min-height: 100vh;
    min-height: 100dvh;
    margin: auto;
    padding: 40px 20px 50px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
}

/* LANGUAGE SELECTION */

#languageScreen {
    width: 100%;
    animation: appear 1.5s ease;
}

.welcome {
    color: #ffd700;
    font-size: clamp(32px, 8vw, 45px);
    margin-bottom: 20px;
}

.subtitle {
    font-size: 19px;
    margin-bottom: 30px;
}

.language-btn {
    display: block;
    width: 100%;
    max-width: 300px;
    margin: 15px auto;
    padding: 17px;
    border: 1px solid #d6b64c;
    border-radius: 30px;
    background: #164b36;
    color: white;
    font-size: 19px;
    cursor: pointer;
    transition: 0.3s;
}

.language-btn:hover {
    background: #d6a928;
    color: #10251c;
    transform: scale(1.04);
}

.instruction {
    margin-top: 30px;
    color: #ffd700;
    font-style: italic;
    line-height: 1.7;
}

/* CHRISTMAS MESSAGE */

#message {
    display: none;
    width: 100%;
    animation: appear 1.5s ease;
}

.tree {
    font-size: clamp(85px, 22vw, 125px);
    margin-bottom: 15px;
    animation: glow 2s infinite alternate;
}

h1 {
    color: #ffd700;
    font-size: clamp(27px, 7vw, 43px);
    line-height: 1.4;
    margin-bottom: 22px;
    text-shadow: 0 0 15px rgba(255,215,0,0.4);
}

p {
    font-size: clamp(16px, 4vw, 19px);
    line-height: 1.8;
    margin-bottom: 24px;
}

.signature {
    display: block;
    color: #ffd700;
    font-size: clamp(18px, 4.5vw, 22px);
    font-style: italic;
    line-height: 1.8;
    margin-top: 35px;
    margin-bottom: 40px;
}

#author {
    color: white;
    font-size: 16px;
    font-weight: bold;
    font-style: normal;
    margin-top: 12px;
    letter-spacing: 2px;
}

/* SNOW */

.snow {
    position: fixed;
    top: -30px;
    color: white;
    pointer-events: none;
    z-index: 10;
    animation: fall linear infinite;
}

/* ANIMATIONS */

@keyframes appear {
    from {
        opacity: 0;
        transform: translateY(30px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@keyframes glow {
    from {
        filter: drop-shadow(0 0 5px gold);
    }
    to {
        filter: drop-shadow(0 0 25px gold);
    }
}

@keyframes fall {
    to {
        transform: translateY(110vh);
    }
}

@media (max-width: 480px) {
    .container {
        justify-content: flex-start;
        padding-top: 55px;
    }

    #message {
        padding-top: 20px;
    }
}
</style>
</head>

<body>

<div class="container">

    <!-- LANGUAGE SELECTION -->

    <div id="languageScreen">

        <div class="welcome">🎄 Welcome! 🎄</div>

        <p class="subtitle">Choose your language</p>

        <button class="language-btn" onclick="showMessage('en')">
            🇬🇧 English
        </button>

        <button class="language-btn" onclick="showMessage('fr')">
            🇫🇷 Français
        </button>

        <button class="language-btn" onclick="showMessage('ro')">
            🇷🇴 Română
        </button>

        <p class="instruction">
            Choose a language to open your
            Christmas surprise ❤️
        </p>

    </div>

    <!-- CHRISTMAS MESSAGE -->

    <div id="message">

        <div class="tree">🎄</div>

        <h1 id="christmasTitle"></h1>

        <p id="paragraph1"></p>

        <h1 id="newYearTitle"></h1>

        <p id="paragraph2"></p>

        <p id="paragraph3"></p>

        <div class="signature">
            <div id="signature"></div>
            <div id="author"></div>
        </div>

    </div>

</div>

<script>

// TRANSLATIONS

const translations = {

    en: {
        christmas: "Merry Christmas! 🎅",
        p1: "May your Christmas be filled with love, peace, happiness and beautiful moments.",
        newYear: "✨ Happy New Year 2027! ✨",
        p2: "May the coming year bring you new opportunities, success, good health and endless blessings.",
        p3: "May all your dreams come true and may your heart always find reasons to smile.",
        signature: "With warm wishes and lots of love ❤️",
        p4: "By Felix"
    },

    fr: {
        christmas: "Joyeux Noël ! 🎅",
        p1: "Que ton Noël soit rempli d'amour, de paix, de bonheur et de merveilleux moments.",
        newYear: "✨ Bonne Année 2027 ! ✨",
        p2: "Que cette nouvelle année t'apporte de belles opportunités, du succès, une excellente santé et d'innombrables bénédictions.",
        p3: "Que tous tes rêves se réalisent et que ton cœur trouve toujours des raisons de sourire.",
        signature: "Avec mes meilleurs vœux et beaucoup d'amour ❤️",
        p4: "Par Felix"
    },

    ro: {
        christmas: "Crăciun Fericit! 🎅",
        p1: "Fie ca acest Crăciun să fie plin de iubire, pace, fericire și momente minunate.",
        newYear: "✨ La Mulți Ani 2027! ✨",
        p2: "Fie ca noul an să îți aducă noi oportunități, succes, sănătate și nenumărate binecuvântări.",
        p3: "Fie ca toate visele tale să devină realitate și inima ta să găsească mereu motive să zâmbească.",
        signature: "Cu cele mai calde urări și multă dragoste ❤️",
        p4: "De Felix"
    }

};


// DISPLAY SELECTED LANGUAGE

function showMessage(language) {

    const text = translations[language];

    if (!text) {
        console.error("Language not found:", language);
        return;
    }

    document.getElementById("christmasTitle").textContent =
        text.christmas;

    document.getElementById("paragraph1").textContent =
        text.p1;

    document.getElementById("newYearTitle").textContent =
        text.newYear;

    document.getElementById("paragraph2").textContent =
        text.p2;

    document.getElementById("paragraph3").textContent =
        text.p3;

    document.getElementById("signature").textContent =
        text.signature;

    document.getElementById("author").textContent =
        text.p4;

    // Change document language
    document.documentElement.lang = language;

    // Hide language selection
    document.getElementById("languageScreen").style.display = "none";

    // Show Christmas message
    document.getElementById("message").style.display = "block";

    // Start at top
    window.scrollTo({
        top: 0,
        behavior: "smooth"
    });

    // Start snow animation
    createSnow();
}


// GENERATE SNOWFLAKES

let snowStarted = false;

function createSnow() {

    if (snowStarted) return;

    snowStarted = true;

    for (let i = 0; i < 50; i++) {

        const snow = document.createElement("div");

        snow.className = "snow";
        snow.textContent = "❄";

        snow.style.left = Math.random() * 100 + "vw";

        snow.style.animationDuration =
            (4 + Math.random() * 6) + "s";

        snow.style.animationDelay =
            Math.random() * 5 + "s";

        snow.style.fontSize =
            (10 + Math.random() * 20) + "px";

        document.body.appendChild(snow);
    }
}

</script>

</body>
</html>
