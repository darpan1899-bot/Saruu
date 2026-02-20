# Saruu
Game
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pong Game</title>
    <style>
        body {
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
            color: #fff;
            font-family: Arial, sans-serif;
        }

        #gameContainer {
            position: relative;
        }

        canvas {
            display: block;
            background-color: #000;
            border: 3px solid #fff;
            box-shadow: 0 0 20px rgba(255, 255, 255, 0.3);
        }

        #scoreboard {
            display: flex;
            justify-content: space-between;
            width: 800px;
            margin-top: 20px;
            font-size: 24px;
            font-weight: bold;
        }

        #instructions {
            margin-top: 20px;
            text-align: center;
            font-size: 14px;
            max-width: 800px;
        }
    </style>
</head>
<body>
    <h1>🏓 Pong Game</h1>
    <div id="gameContainer">
        <canvas id="pong" width="800" height="400"></canvas>
        <div id="scoreboard">
            <div>Player: <span id="playerScore">0</span></div>
            <div>Computer: <span id="computerScore">0</span></div>
        </div>
    </div>
    <div id="instructions">
        <p><strong>Controls:</strong> Use <strong>Arrow Up/Down</strong> or <strong>Mouse</strong> to move your paddle</p>
        <p><strong>Goal:</strong> Bounce the ball past the computer's paddle to score!</p>
    </div>

    <script>
        const canvas = document.getElementById("pong");
        const context = canvas.getContext("2d");

        // Game variables
        const paddleWidth = 10;
        const paddleHeight = 100;
        const ballSize = 10;

        // Player paddle (left side)
        const player = {
            x: 0,
            y: canvas.height / 2 - paddleHeight / 2,
            width: paddleWidth,
            height: paddleHeight,
            color: "#00FF41",
            dy: 0
        };

        // Computer paddle (right side)
        const computer = {
            x: canvas.width - paddleWidth,
            y: canvas.height / 2 - paddleHeight / 2,
            width: paddleWidth,
            height: paddleHeight,
            color: "#FF006E",
            dy: 0
        };

        // Ball
        const ball = {
            x: canvas.width / 2,
            y: canvas.height / 2,
            size: ballSize,
            speedX: 5,
            speedY: 5,
            color: "#FFFF00",
            maxSpeed: 8
        };

        // Score
        let playerScore = 0;
        let computerScore = 0;

        // Control variables
        let upPressed = false;
        let downPressed = false;
        let mouseY = canvas.height / 2;

        // Event listeners for keyboard controls
        document.addEventListener("keydown", (event) => {
            if (event.key === "ArrowUp") upPressed = true;
            if (event.key === "ArrowDown") downPressed = true;
        });

        document.addEventListener("keyup", (event) => {
            if (event.key === "ArrowUp") upPressed = false;
            if (event.key === "ArrowDown") downPressed = false;
        });

        // Mouse control
        document.addEventListener("mousemove", (event) => {
            const rect = canvas.getBoundingClientRect();
            mouseY = event.clientY - rect.top;
        });

        // Update game state
        function update() {
            // Move player paddle with keyboard
            if (upPressed && player.y > 0) {
                player.y -= 10;
            }
            if (downPressed && player.y < canvas.height - paddleHeight) {
                player.y += 10;
            }

            // Move player paddle with mouse
            if (mouseY > 0 && mouseY < canvas.height) {
                player.y = mouseY - paddleHeight / 2;
                // Keep paddle within bounds
                if (player.y < 0) player.y = 0;
                if (player.y > canvas.height - paddleHeight) player.y = canvas.height - paddleHeight;
            }

            // Computer AI - follows the ball with slight delay
            const computerCenter = computer.y + paddleHeight / 2;
            const difficulty = 0.08; // Adjust for easier/harder gameplay
            if (computerCenter < ball.y - 35) {
                computer.y += (ball.y - computerCenter) * difficulty;
            } else if (computerCenter > ball.y + 35) {
                computer.y -= (computerCenter - ball.y) * difficulty;
            }

            // Keep computer paddle within bounds
            if (computer.y < 0) computer.y = 0;
            if (computer.y > canvas.height - paddleHeight) computer.y = canvas.height - paddleHeight;

            // Move ball
            ball.x += ball.speedX;
            ball.y += ball.speedY;

            // Ball collision with top and bottom walls
            if (ball.y - ball.size / 2 <= 0 || ball.y + ball.size / 2 >= canvas.height) {
                ball.speedY = -ball.speedY;
                // Prevent ball from getting stuck
                if (ball.y - ball.size / 2 <= 0) ball.y = ball.size / 2;
                if (ball.y + ball.size / 2 >= canvas.height) ball.y = canvas.height - ball.size / 2;
            }

            // Ball collision with player paddle
            if (
                ball.x - ball.size / 2 <= player.x + player.width &&
                ball.y >= player.y &&
                ball.y <= player.y + player.height
            ) {
                ball.speedX = -ball.speedX;
                ball.x = player.x + player.width + ball.size / 2;
                // Add spin based on where ball hits paddle
                const deltaY = ball.y - (player.y + player.height / 2);
                ball.speedY += deltaY * 0.05;
            }

            // Ball collision with computer paddle
            if (
                ball.x + ball.size / 2 >= computer.x &&
                ball.y >= computer.y &&
                ball.y <= computer.y + computer.height
            ) {
                ball.speedX = -ball.speedX;
                ball.x = computer.x - ball.size / 2;
                // Add spin based on where ball hits paddle
                const deltaY = ball.y - (computer.y + computer.height / 2);
                ball.speedY += deltaY * 0.05;
            }

            // Limit ball speed
            if (Math.abs(ball.speedY) > ball.maxSpeed) {
                ball.speedY = ball.speedY > 0 ? ball.maxSpeed : -ball.maxSpeed;
            }

            // Ball out of bounds - score points
            if (ball.x < 0) {
                computerScore++;
                document.getElementById("computerScore").textContent = computerScore;
                resetBall();
            }
            if (ball.x > canvas.width) {
                playerScore++;
                document.getElementById("playerScore").textContent = playerScore;
                resetBall();
            }
        }

        // Reset ball to center
        function resetBall() {
            ball.x = canvas.width / 2;
            ball.y = canvas.height / 2;
            ball.speedX = (Math.random() > 0.5 ? 1 : -1) * 5;
            ball.speedY = (Math.random() - 0.5) * 5;
        }

        // Draw functions
        function drawRect(x, y, width, height, color) {
            context.fillStyle = color;
            context.fillRect(x, y, width, height);
        }

        function drawBall() {
            context.fillStyle = ball.color;
            context.fillRect(ball.x - ball.size / 2, ball.y - ball.size / 2, ball.size, ball.size);
        }

        function drawCenterLine() {
            context.strokeStyle = "rgba(255, 255, 255, 0.3)";
            context.setLineDash([10, 10]);
            context.beginPath();
            context.moveTo(canvas.width / 2, 0);
            context.lineTo(canvas.width / 2, canvas.height);
            context.stroke();
            context.setLineDash([]);
        }

        function draw() {
            // Clear canvas
            context.fillStyle = "#000";
            context.fillRect(0, 0, canvas.width, canvas.height);

            // Draw center line
            drawCenterLine();

            // Draw paddles
            drawRect(player.x, player.y, player.width, player.height, player.color);
            drawRect(computer.x, computer.y, computer.width, computer.height, computer.color);

            // Draw ball
            drawBall();
        }

        // Game loop
        function gameLoop() {
            update();
            draw();
            requestAnimationFrame(gameLoop);
        }

        // Start the game
        gameLoop();
    </script>
</body>
</html>
