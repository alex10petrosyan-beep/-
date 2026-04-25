# -<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Geometry Dash - GameZone</title>
<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: linear-gradient(135deg, #0a0f1f, #111827);
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  font-family: Arial, sans-serif;
}

.game-container {
  width: 100%;
  max-width: 800px;
  background: linear-gradient(180deg, #1a1f35, #0f1419);
  border-radius: 20px;
  padding: 20px;
  box-shadow: 0 0 40px rgba(0, 234, 255, 0.3);
}

.game-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: white;
  margin-bottom: 20px;
  background: rgba(0, 234, 255, 0.1);
  padding: 15px;
  border-radius: 10px;
}

.score-display {
  font-size: 24px;
  font-weight: bold;
  color: #00eaff;
}

.level-display {
  font-size: 18px;
  color: #7d5fff;
}

.status {
  font-size: 20px;
  font-weight: bold;
  color: #ff4444;
}

.status.playing {
  color: #00ff00;
}

canvas {
  display: block;
  width: 100%;
  height: 500px;
  background: linear-gradient(180deg, #0f1419 0%, #1a1f35 100%);
  border: 3px solid #00eaff;
  border-radius: 10px;
  cursor: pointer;
}

.controls {
  margin-top: 20px;
  text-align: center;
  color: white;
}

.btn-start {
  padding: 15px 40px;
  background: #00eaff;
  color: #111;
  border: none;
  border-radius: 25px;
  font-size: 18px;
  font-weight: bold;
  cursor: pointer;
  margin: 10px;
  transition: all 0.3s;
}

.btn-start:hover {
  background: #7d5fff;
  color: white;
  transform: scale(1.05);
}

.btn-start:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.instructions {
  margin-top: 20px;
  padding: 15px;
  background: rgba(125, 95, 255, 0.2);
  border-left: 4px solid #7d5fff;
  color: #aaa;
  border-radius: 5px;
}

.instructions p {
  margin: 8px 0;
  font-size: 14px;
}

.leaderboard {
  margin-top: 20px;
  padding: 15px;
  background: rgba(0, 234, 255, 0.1);
  border-radius: 10px;
  color: white;
}

.leaderboard h3 {
  color: #00eaff;
  margin-bottom: 10px;
}

.leaderboard-item {
  display: flex;
  justify-content: space-between;
  padding: 8px 0;
  border-bottom: 1px solid rgba(0, 234, 255, 0.2);
  font-size: 14px;
}

.leaderboard-item:last-child {
  border-bottom: none;
}
</style>
</head>
<body>

<div class="game-container">
  <div class="game-info">
    <div class="score-display">Score: <span id="score">0</span></div>
    <div class="level-display">Level: <span id="level">1</span></div>
    <div class="status" id="status">Нажмите СТАРТ</div>
  </div>

  <canvas id="gameCanvas"></canvas>

  <div class="controls">
    <button class="btn-start" id="startBtn" onclick="startGame()">СТАРТ</button>
    <button class="btn-start" id="pauseBtn" onclick="pauseGame()" disabled>ПАУЗА</button>
    <button class="btn-start" id="resetBtn" onclick="resetGame()">СБРОС</button>
  </div>

  <div class="instructions">
    <p>⬆️ <strong>ПРОБЕЛ</strong> или <strong>СТРЕЛКА ВВЕРХ</strong> - прыжок</p>
    <p>🎯 Избегайте препятствий и доберитесь до конца уровня</p>
    <p>⚡ Увеличивайте скорость по мере прохождения</p>
    <p>🏆 Собирайте звёзды за бонусные очки</p>
  </div>

  <div class="leaderboard">
    <h3>🏆 Топ результаты</h3>
    <div id="leaderboardList"></div>
  </div>
</div>

<script>
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');

// Изменение размера canvas
function resizeCanvas() {
  canvas.width = canvas.offsetWidth;
  canvas.height = canvas.offsetHeight;
}
resizeCanvas();
window.addEventListener('resize', resizeCanvas);

// Переменные игры
let gameRunning = false;
let gamePaused = false;
let score = 0;
let level = 1;
let gameSpeed = 5;
let jumpPower = 15;

// Объект игрока
const player = {
  x: 50,
  y: canvas.height - 100,
  width: 30,
  height: 30,
  velocityY: 0,
  jumping: false,
  color: '#00eaff'
};

// Массивы препятствий и звёзд
let obstacles = [];
let stars = [];
let platforms = [];

// Клавиши
const keys = {};
window.addEventListener('keydown', (e) => {
  keys[e.key] = true;
  if (e.key === ' ' || e.key === 'ArrowUp') {
    e.preventDefault();
    if (gameRunning && !gamePaused && player.jumping === false) {
      player.velocityY = -jumpPower;
      player.jumping = true;
    }
  }
});

window.addEventListener('keyup', (e) => {
  keys[e.key] = false;
});

// Клик по canvas
canvas.addEventListener('click', () => {
  if (gameRunning && !gamePaused && player.jumping === false) {
    player.velocityY = -jumpPower;
    player.jumping = true;
  }
});

// Функция генерации препятствий
function generateObstacles() {
  const lastObstacle = obstacles[obstacles.length - 1];
  const minDistance = 150;
  const maxDistance = 300;

  if (!lastObstacle || canvas.width - lastObstacle.x > minDistance) {
    const distance = Math.random() * (maxDistance - minDistance) + minDistance;
    const nextX = lastObstacle ? lastObstacle.x + distance : canvas.width + 100;
    const obstacleType = Math.random();

    if (obstacleType < 0.6) {
      // Шипы
      obstacles.push({
        x: nextX,
        y: canvas.height - 50,
        width: 25,
        height: 50,
        type: 'spike',
        color: '#ff4444'
      });
    } else if (obstacleType < 0.85) {
      // Блоки
      obstacles.push({
        x: nextX,
        y: canvas.height - 70,
        width: 40,
        height: 70,
        type: 'block',
        color: '#ffaa00'
      });
    } else {
      // Летающие враги
      obstacles.push({
        x: nextX,
        y: Math.random() * (canvas.height - 150) + 50,
        width: 35,
        height: 35,
        type: 'enemy',
        color: '#ff6644',
        velocityY: Math.random() > 0.5 ? 2 : -2
      });
    }

    // Звёзды возле препятствий
    if (Math.random() > 0.5) {
      stars.push({
        x: nextX + 70,
        y: Math.random() * (canvas.height - 200) + 50,
        radius: 10,
        collected: false
      });
    }
  }
}

// Функция обновления
function update() {
  if (!gameRunning || gamePaused) return;

  // Гравитация
  player.velocityY += 0.5;
  player.y += player.velocityY;

  // Проверка приземления
  if (player.y + player.height >= canvas.height - 20) {
    player.y = canvas.height - player.height - 20;
    player.velocityY = 0;
    player.jumping = false;
  }

  // Движение препятствий
  for (let i = obstacles.length - 1; i >= 0; i--) {
    obstacles[i].x -= gameSpeed;

    // Летающие враги
    if (obstacles[i].type === 'enemy') {
      obstacles[i].y += obstacles[i].velocityY;
      if (obstacles[i].y <= 0 || obstacles[i].y >= canvas.height - 50) {
        obstacles[i].velocityY *= -1;
      }
    }

    // Удаление препятствий за экраном
    if (obstacles[i].x + obstacles[i].width < 0) {
      obstacles.splice(i, 1);
      score += 10;
      document.getElementById('score').textContent = score;
    }
  }

  // Движение звёзд
  for (let i = stars.length - 1; i >= 0; i--) {
    stars[i].x -= gameSpeed;

    // Удаление звёзд за экраном
    if (stars[i].x < 0) {
      stars.splice(i, 1);
    }
  }

  // Генерация новых препятствий
  generateObstacles();

  // Увеличение сложности
  if (score % 100 === 0 && score > 0) {
    gameSpeed += 0.5;
    jumpPower = 15 + (gameSpeed - 5) * 0.5;
    level = Math.floor(score / 100) + 1;
    document.getElementById('level').textContent = level;
  }

  // Проверка столкновений с препятствиями
  for (let obstacle of obstacles) {
    if (checkCollision(player, obstacle)) {
      endGame();
      return;
    }
  }

  // Проверка сбора звёзд
  for (let star of stars) {
    if (!star.collected && Math.sqrt(Math.pow(player.x + player.width/2 - star.x, 2) + 
        Math.pow(player.y + player.height/2 - star.y, 2)) < player.width/2 + star.radius) {
      star.collected = true;
      score += 50;
      document.getElementById('score').textContent = score;
    }
  }

  // Проверка смерти (падение)
  if (player.y > canvas.height) {
    endGame();
  }
}

// Функция проверки столкновений
function checkCollision(rect1, rect2) {
  return rect1.x < rect2.x + rect2.width &&
         rect1.x + rect1.width > rect2.x &&
         rect1.y < rect2.y + rect2.height &&
         rect1.y + rect1.height > rect2.y;
}

// Функция рисования
function draw() {
  // Очистка canvas
  ctx.fillStyle = 'rgba(15, 20, 25, 0.2)';
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  // Сетка фона
  ctx.strokeStyle = 'rgba(0, 234, 255, 0.05)';
  ctx.lineWidth = 1;
  for (let i = 0; i < canvas.width; i += 30) {
    ctx.beginPath();
    ctx.moveTo(i, 0);
    ctx.lineTo(i, canvas.height);
    ctx.stroke();
  }

  // Земля
  ctx.fillStyle = '#00eaff';
  ctx.fillRect(0, canvas.height - 20, canvas.width, 20);

  // Игрок
  ctx.fillStyle = player.color;
  ctx.fillRect(player.x, player.y, player.width, player.height);
  ctx.strokeStyle = '#ffffff';
  ctx.lineWidth = 2;
  ctx.strokeRect(player.x, player.y, player.width, player.height);

  // Препятствия
  for (let obstacle of obstacles) {
    ctx.fillStyle = obstacle.color;
    if (obstacle.type === 'spike') {
      // Шипы
      ctx.beginPath();
      ctx.moveTo(obstacle.x + obstacle.width/2, obstacle.y);
      ctx.lineTo(obstacle.x + obstacle.width, obstacle.y + obstacle.height);
      ctx.lineTo(obstacle.x, obstacle.y + obstacle.height);
      ctx.closePath();
      ctx.fill();
    } else {
      ctx.fillRect(obstacle.x, obstacle.y, obstacle.width, obstacle.height);
    }
  }

  // Звёзды
  for (let star of stars) {
    if (!star.collected) {
      drawStar(star.x, star.y, 5, star.radius, 0);
    }
  }
}

// Функция рисования звезды
function drawStar(cx, cy, spikes, outerRadius, rotationOffset) {
  ctx.fillStyle = '#ffff00';
  ctx.strokeStyle = '#ffaa00';
  ctx.lineWidth = 1;
  let rot = Math.PI / 2 * 3;
  let step = Math.PI / spikes;
  ctx.beginPath();
  ctx.moveTo(cx, cy - outerRadius);
  for (let i = 0; i < spikes; i++) {
    ctx.lineTo(cx + Math.cos(rot) * outerRadius, cy + Math.sin(rot) * outerRadius);
    rot += step;
    ctx.lineTo(cx + Math.cos(rot) * (outerRadius * 0.5), cy + Math.sin(rot) * (outerRadius * 0.5));
    rot += step;
  }
  ctx.lineTo(cx, cy - outerRadius);
  ctx.closePath();
  ctx.fill();
  ctx.stroke();
}

// Функция игрового цикла
function gameLoop() {
  update();
  draw();
  requestAnimationFrame(gameLoop);
}

// Функции управления игрой
function startGame() {
  gameRunning = true;
  gamePaused = false;
  document.getElementById('startBtn').disabled = true;
  document.getElementById('pauseBtn').disabled = false;
  document.getElementById('status').textContent = 'Игра началась!';
  document.getElementById('status').classList.add('playing');
}

function pauseGame() {
  gamePaused = !gamePaused;
  document.getElementById('pauseBtn').textContent = gamePaused ? 'ПРОДОЛЖИТЬ' : 'ПАУЗА';
  document.getElementById('status').textContent = gamePaused ? 'Пауза' : 'Игра началась!';
}

function resetGame() {
  gameRunning = false;
  gamePaused = false;
  score = 0;
  level = 1;
  gameSpeed = 5;
  jumpPower = 15;
  player.y = canvas.height - 100;
  player.velocityY = 0;
  player.jumping = false;
  obstacles = [];
  stars = [];
  document.getElementById('score').textContent = '0';
  document.getElementById('level').textContent = '1';
  document.getElementById('startBtn').disabled = false;
  document.getElementById('pauseBtn').disabled = true;
  document.getElementById('pauseBtn').textContent = 'ПАУЗА';
  document.getElementById('status').textContent = 'Нажмите СТАРТ';
  document.getElementById('status').classList.remove('playing');
  updateLeaderboard();
}

function endGame() {
  gameRunning = false;
  gamePaused = false;
  document.getElementById('startBtn').disabled = false;
  document.getElementById('pauseBtn').disabled = true;
  document.getElementById('status').textContent = `💀 Конец! Счёт: ${score}`;
  document.getElementById('status').classList.remove('playing');
  saveScore();
  updateLeaderboard();
}

// Лидерборд
function saveScore() {
  let scores = JSON.parse(localStorage.getItem('geometryDashScores') || '[]');
  scores.push({ score: score, date: new Date().toLocaleDateString() });
  scores.sort((a, b) => b.score - a.score);
  scores = scores.slice(0, 5);
  localStorage.setItem('geometryDashScores', JSON.stringify(scores));
}

function updateLeaderboard() {
  const scores = JSON.parse(localStorage.getItem('geometryDashScores') || '[]');
  const leaderboard = document.getElementById('leaderboardList');
  leaderboard.innerHTML = '';
  scores.forEach((item, index) => {
    const div = document.createElement('div');
    div.className = 'leaderboard-item';
    div.innerHTML = `<span>#${index + 1} - ${item.score} очков</span><span>${item.date}</span>`;
    leaderboard.appendChild(div);
  });
}

// Инициализация
updateLeaderboard();
gameLoop();
</script>

</body>
</html>
