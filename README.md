<!DOCTYPE html>
<html>
<head>
    <title>Mini Geometry Dash</title>
    <style>
        body { margin: 0; display: flex; justify-content: center; align-items: center; height: 100vh; background: #1a1a1a; overflow: hidden; font-family: 'Arial', sans-serif; }
        canvas { background: #222; border-bottom: 5px solid #00ffff; box-shadow: 0 0 20px rgba(0,255,255,0.2); }
        #info { position: absolute; top: 10px; color: #00ffff; font-size: 20px; text-transform: uppercase; letter-spacing: 2px; }
    </style>
</head>
<body>
    <div id="info">Nhanh tay lên! Nhấn SPACE hoặc Click để Nhảy</div>
    <canvas id="game"></canvas>

<script>
    const canvas = document.getElementById('game');
    const ctx = canvas.getContext('2d');

    canvas.width = 800;
    canvas.height = 400;

    // Cấu hình nhân vật (Khối vuông)
    let player = {
        x: 100, y: 350, size: 30,
        dy: 0, jumpForce: -12, gravity: 0.6,
        grounded: false, rotation: 0
    };

    let obstacles = [];
    let gameSpeed = 5;
    let score = 0;
    let frames = 0;

    // Điều khiển
    const jump = () => {
        if (player.grounded) {
            player.dy = player.jumpForce;
            player.grounded = false;
        }
    };
    window.addEventListener('keydown', (e) => { if(e.code === 'Space') jump(); });
    window.addEventListener('mousedown', jump);

    function update() {
        // Trọng lực
        player.dy += player.gravity;
        player.y += player.dy;

        // Giới hạn mặt đất
        if (player.y + player.size > 400) {
            player.y = 400 - player.size;
            player.dy = 0;
            player.grounded = true;
            // Làm tròn góc xoay khi chạm đất cho đẹp
            player.rotation = Math.round(player.rotation / 90) * 90;
        } else {
            // Xoay khối vuông khi đang nhảy
            player.rotation += 5;
        }

        // Tạo vật cản (Tam giác)
        if (frames % 90 === 0) {
            obstacles.push({ x: canvas.width, w: 30, h: 40 });
        }

        // Di chuyển vật cản
        obstacles.forEach((obs, index) => {
            obs.x -= gameSpeed;

            // Kiểm tra va chạm (Đơn giản hóa)
            if (player.x < obs.x + obs.w && player.x + player.size > obs.x &&
                player.y + player.size > 400 - obs.h) {
                // Thua cuộc
                alert("Game Over! Điểm của bạn: " + Math.floor(score));
                resetGame();
            }

            if (obs.x + obs.w < 0) obstacles.splice(index, 1);
        });

        score += 0.1;
        frames++;
    }

    function draw() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);

        // Vẽ nhân vật (Khối vuông có xoay)
        ctx.save();
        ctx.translate(player.x + player.size/2, player.y + player.size/2);
        ctx.rotate(player.rotation * Math.PI / 180);
        ctx.fillStyle = "#00ffff";
        ctx.fillRect(-player.size/2, -player.size
