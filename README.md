# Valentines-message-for-Jenny-
A sweet valentine's mensaje for Jenny 
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Para Jenny ❤️</title>

<style>
    body {
        margin: 0;
        height: 100vh;
        background: radial-gradient(circle, #ff2a7f, #0b0f1a);
        display: flex;
        justify-content: center;
        align-items: center;
        font-family: 'Courier New', monospace;
        overflow: hidden;
    }

    .editor {
        background: #0d1117;
        border-radius: 14px;
        width: 90%;
        max-width: 700px;
        padding: 20px;
        box-shadow: 0 0 40px rgba(255, 0, 127, 0.6);
        animation: float 4s ease-in-out infinite;
    }

    @keyframes float {
        0% { transform: translateY(0); }
        50% { transform: translateY(-10px); }
        100% { transform: translateY(0); }
    }

    .top {
        display: flex;
        gap: 8px;
        margin-bottom: 15px;
    }

    .dot {
        width: 12px;
        height: 12px;
        border-radius: 50%;
    }

    .red { background: #ff5f56; }
    .yellow { background: #ffbd2e; }
    .green { background: #27c93f; }

    .code {
        font-size: 1.2rem;
        line-height: 1.7;
        color: #c9d1d9;
    }

    .selector { color: #f2cc60; }
    .property { color: #79c0ff; }
    .value { color: #a5d6ff; }
    .string { color: #7ee787; }

    .cursor {
        display: inline-block;
        width: 10px;
        background: #7ee787;
        margin-left: 5px;
        animation: blink 1s infinite;
    }

    @keyframes blink {
        0% { opacity: 1; }
        50% { opacity: 0; }
        100% { opacity: 1; }
    }

    .heart {
        position: absolute;
        font-size: 20px;
        animation: rise 6s linear infinite;
        opacity: 0.7;
    }

    @keyframes rise {
        0% {
            transform: translateY(100vh) scale(0.8);
            opacity: 0;
        }
        20% { opacity: 1; }
        100% {
            transform: translateY(-10vh) scale(1.3);
            opacity: 0;
        }
    }
</style>
</head>

<body>

<div class="editor">
    <div class="top">
        <div class="dot red"></div>
        <div class="dot yellow"></div>
        <div class="dot green"></div>
    </div>

    <div class="code">
        <span class="selector">.Jenny</span> {<br>
        &nbsp;&nbsp;<span class="property">nombre</span>: <span class="string">"Jenny"</span>;<br>
        &nbsp;&nbsp;<span class="property">mensaje</span>: <span class="string">"Feliz San Valentín ❤️"</span>;<br>
        &nbsp;&nbsp;<span class="property">importancia</span>: <span class="value">infinita</span>;<br>
        &nbsp;&nbsp;<span class="property">sonrisa</span>: <span class="value">perfecta</span>;<br>
        &nbsp;&nbsp;<span class="property">lugar_en_mi_corazón</span>: <span class="value">100%</span>;<br>
        }
        <span class="cursor"></span>
    </div>
</div>

<script>
    function crearCorazon() {
        const heart = document.createElement("div");
        heart.className = "heart";
        heart.innerHTML = "❤️";
        heart.style.left = Math.random() * 100 + "vw";
        heart.style.animationDuration = (4 + Math.random() * 3) + "s";
        document.body.appendChild(heart);

        setTimeout(() => {
            heart.remove();
        }, 7000);
    }

    setInterval(crearCorazon, 500);
</script>

</body>
</html>
