
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Our Little Love Story ❤️</title>

<style>
* {
    box-sizing: border-box;
}

html {
    overflow-x: hidden;
}

body {
    margin: 0;
    padding: 18px 12px 35px;
    min-height: 100vh;
    min-height: 100dvh;
    font-family: 'Segoe UI', Arial, sans-serif;
    background: linear-gradient(135deg, #ff758c, #ff9aaf, #ffc3a0);
    display: flex;
    justify-content: center;
    align-items: center;
    overflow-x: hidden;
    overflow-y: auto;
}

.container {
    width: 100%;
    max-width: 460px;
    margin: auto;
    text-align: center;
}

.card {
    background: rgba(255,255,255,0.96);
    padding: 25px 18px;
    border-radius: 23px;
    box-shadow: 0 12px 35px rgba(120,0,50,0.2);
}

h1 {
    color: #df2867;
    font-size: clamp(23px, 6vw, 30px);
    margin: 8px 0 12px;
}

p {
    color: #666;
    font-size: 15px;
    line-height: 1.6;
}

.heart {
    font-size: 40px;
    animation: heartbeat 1.4s infinite;
}

button {
    border: none;
    border-radius: 30px;
    padding: 12px 23px;
    font-size: 15px;
    font-weight: bold;
    cursor: pointer;
    margin: 9px 4px;
    touch-action: manipulation;
    -webkit-tap-highlight-color: transparent;
}

.primary-btn {
    color: white;
    background: linear-gradient(135deg, #e91e63, #ff6090);
    box-shadow: 0 5px 14px rgba(233,30,99,0.25);
}

.secondary-btn {
    color: #e91e63;
    background: #ffe3ec;
}

button:active {
    transform: scale(0.97);
}

.screen {
    display: none;
    animation: fadeIn 0.6s ease;
}

.screen.active {
    display: block;
}

/* Photo section */

.photo-card {
    padding: 12px;
}

.photo-title {
    margin: 8px 0 14px;
}

.photo-wrapper {
    width: 100%;
    position: relative;
    overflow: hidden;
    border-radius: 15px;
    background: #fce4ec;
}

.photo-wrapper img {
    display: block;
    width: 100%;
    height: auto;
    object-fit: contain;
}

/* Speech bubble above each person's head */

.speech-bubble {
    position: absolute;
    top: 27%;
    max-width: 46%;
    padding: 8px 11px;
    border-radius: 15px;
    font-size: clamp(11px, 3vw, 14px);
    font-weight: 600;
    line-height: 1.35;
    color: #593044;
    background: white;
    box-shadow: 0 3px 12px rgba(0,0,0,0.2);
    opacity: 0;
    transform: scale(0.7);
    transition: all 0.35s ease;
    z-index: 3;
    overflow-wrap: anywhere;
}

.speech-bubble.show {
    opacity: 1;
    transform: scale(1);
}

.speech-bubble.him {
    left: 43%;
    border-bottom-left-radius: 3px;
}

.speech-bubble.her {
    left: 58%;
    border-bottom-right-radius: 3px;
}

/* Conversation area */

.conversation-heading {
    margin: 20px 0 5px;
    color: #df2867;
    font-size: 21px;
}

.conversation-list {
    margin-top: 18px;
    text-align: left;
    display: flex;
    flex-direction: column;
    gap: 10px;
}

.message {
    max-width: 85%;
    padding: 10px 13px;
    border-radius: 15px;
    font-size: 14px;
    line-height: 1.5;
    animation: fadeIn 0.4s ease;
}

.message.him {
    align-self: flex-start;
    background: #ffe0eb;
    color: #8c2450;
    border-bottom-left-radius: 4px;
}

.message.her {
    align-self: flex-end;
    background: #f5e4ff;
    color: #65377c;
    border-bottom-right-radius: 4px;
}

.sender {
    display: block;
    font-size: 11px;
    font-weight: bold;
    opacity: 0.7;
    margin-bottom: 3px;
}

#nextBtn {
    min-width: 165px;
}

.final-note {
    display: none;
    color: #d81b60;
    font-size: 17px;
    font-weight: bold;
    margin-top: 18px;
}

.floating {
    position: fixed;
    top: -35px;
    z-index: 20;
    pointer-events: none;
    animation: fall linear forwards;
}

@keyframes heartbeat {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.15); }
}

@keyframes fadeIn {
    from {
        opacity: 0;
        transform: translateY(8px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@keyframes fall {
    to {
        transform: translateY(110vh) rotate(360deg);
        opacity: 0;
    }
}

@media(max-width: 480px) {
    body {
        padding: 12px 9px 25px;
        align-items: flex-start;
    }

    .container {
        max-width: 390px;
    }

    .card {
        padding: 20px 14px;
        border-radius: 19px;
    }

    p {
        font-size: 14px;
    }

    button {
        font-size: 14px;
        padding: 11px 19px;
    }

    .photo-card {
        padding: 9px;
    }

    .speech-bubble {
        padding: 6px 8px;
    }
}
</style>
</head>

<body>

<div class="container">

    <!-- HOME SCREEN -->
    <section class="card screen active" id="homeScreen">

        <div class="heart">❤️</div>

        <h1>Our Little Love Story</h1>

        <p>
            Some moments become memories,
            and some people become our favourite part of life.
        </p>

        <p>
            I have something special for us, Kash. 🥰
        </p>

        <button class="primary-btn" onclick="showPhoto()">
            See our conversation 💌
        </button>

    </section>


    <!-- PHOTO SCREEN -->
    <section class="card screen photo-card" id="photoScreen">

        <h1 class="photo-title">Us, Together ❤️</h1>

        <p>
            One picture, a thousand memories...
        </p>

        <div class="photo-wrapper" id="photoWrapper">

            <!-- Upload your photo to GitHub as our-photo.jpg -->
            <img
                src="our-photo.jpg.jpeg"
                alt="Our special picture"
                id="couplePhoto"
            >

            <div class="speech-bubble" id="speechBubble"></div>

        </div>

        <button
            class="primary-btn"
            id="startBtn"
            onclick="startConversation()"
        >
            Start conversation ❤️
        </button>

        <div id="conversationArea" style="display:none;">

            <h2 class="conversation-heading">
                Our little chat 💕
            </h2>

            <p id="progressText">A little conversation between us...</p>

            <div class="conversation-list" id="conversationList"></div>

            <button
                class="primary-btn"
                id="nextBtn"
                onclick="nextMessage()"
            >
                Next message 💬
            </button>

            <div class="final-note" id="finalNote">
                And this is just the beginning... ❤️
                <br>
                More memories, more smiles, forever together. 💍
            </div>

            <button
                class="secondary-btn"
                id="replayBtn"
                style="display:none;"
                onclick="replayConversation()"
            >
                Replay our conversation ↻
            </button>

        </div>

    </section>

</div>


<script>

/* Screen navigation */

function showPhoto() {
    document.getElementById("homeScreen").classList.remove("active");
    document.getElementById("photoScreen").classList.add("active");

    window.scrollTo({
        top: 0,
        behavior: "smooth"
    });
}


/* Our conversation: 8 messages */

const messages = [
    {
        person: "him",
        name: "Me ❤️",
        text: "Hi..."
    },
    {
        person: "her",
        name: "Kash 🥰",
        text: "Hii 😊"
    },
    {
        person: "him",
        name: "Me ❤️",
        text: "You know something? You look really beautiful in this picture. ❤️"
    },
    {
        person: "her",
        name: "Kash 🥰",
        text: "Only in this picture? 😏"
    },
    {
        person: "him",
        name: "Me ❤️",
        text: "Nooo! You look beautiful every single time I see you. ❤️"
    },
    {
        person: "her",
        name: "Kash 🥰",
        text: "Haha! Someone is being extra romantic today. 🙈"
    },
    {
        person: "him",
        name: "Me ❤️",
        text: "What can I do? My favourite person makes me like this. 😘"
    },
    {
        person: "her",
        name: "Kash 🥰",
        text: "Then promise you'll keep making me smile like this. ❤️"
    }
];

let currentMessage = 0;


/* Start conversation */

function startConversation() {

    document.getElementById("startBtn").style.display = "none";

    document.getElementById("conversationArea").style.display = "block";

    currentMessage = 0;

    nextMessage();

    document.getElementById("conversationArea").scrollIntoView({
        behavior: "smooth",
        block: "nearest"
    });
}


/* Show next message */

function nextMessage() {

    if (currentMessage >= messages.length) {
        return;
    }

    const msg = messages[currentMessage];

    const bubble = document.getElementById("speechBubble");

    // Show message above the correct person's head
    bubble.className = "speech-bubble " + msg.person;
    bubble.textContent = msg.text;

    // Restart bubble animation
    bubble.classList.remove("show");

    void bubble.offsetWidth;

    bubble.classList.add("show");

    // Add message to conversation below the photo
    const messageDiv = document.createElement("div");

    messageDiv.className = "message " + msg.person;

    messageDiv.innerHTML =
        '<span class="sender">' + msg.name + '</span>' +
        escapeHTML(msg.text);

    document.getElementById("conversationList").appendChild(messageDiv);

    currentMessage++;

    document.getElementById("progressText").textContent =
        "Message " + currentMessage + " of " + messages.length + " 💌";

    if (currentMessage === messages.length) {

        document.getElementById("nextBtn").style.display = "none";

        document.getElementById("finalNote").style.display = "block";

        document.getElementById("replayBtn").style.display = "inline-block";

        startHeartRain();

    }
}


/* Safely display text */

function escapeHTML(text) {
    return text.replace(/[&<>"']/g, function(char) {
        return {
            "&": "&amp;",
            "<": "&lt;",
            ">": "&gt;",
            '"': "&quot;",
            "'": "&#039;"
        }[char];
    });
}


/* Replay conversation */

function replayConversation() {

    currentMessage = 0;

    document.getElementById("conversationList").innerHTML = "";

    document.getElementById("speechBubble").className = "speech-bubble";

    document.getElementById("speechBubble").textContent = "";

    document.getElementById("progressText").textContent =
        "A little conversation between us...";

    document.getElementById("nextBtn").style.display = "inline-block";

    document.getElementById("finalNote").style.display = "none";

    document.getElementById("replayBtn").style.display = "none";

    nextMessage();
}


/* Floating hearts */

function startHeartRain() {

    const emojis = ["❤️", "💕", "💖", "🌹", "🌸", "💗", "✨"];

    let count = 0;

    const interval = setInterval(function() {

        const item = document.createElement("div");

        item.className = "floating";

        item.textContent =
            emojis[Math.floor(Math.random() * emojis.length)];

        item.style.left = Math.random() * 100 + "vw";

        item.style.fontSize = (18 + Math.random() * 20) + "px";

        item.style.animationDuration = (3 + Math.random() * 3) + "s";

        document.body.appendChild(item);

        setTimeout(function() {
            item.remove();
        }, 6500);

        count++;

        if (count >= 35) {
            clearInterval(interval);
        }

    }, 180);
}

</script>

</body>
</html>
