<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ultimate Basketball Scoreboard & League Manager</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #111;
      color: white;
    }

    .container {
      padding: 20px;
    }

    .title {
      text-align: center;
      font-size: 40px;
      margin-bottom: 20px;
      font-weight: bold;
      color: gold;
    }

    .scoreboard {
      display: grid;
      grid-template-columns: 1fr 180px 1fr;
      gap: 15px;
      align-items: center;
      margin-bottom: 20px;
    }

    .team {
      background: #1c1c1c;
      border: 3px solid #444;
      border-radius: 15px;
      padding: 15px;
    }

    .team h2 {
      margin-top: 0;
      text-align: center;
      color: #00d9ff;
    }

    .center-board {
      background: #222;
      border-radius: 15px;
      padding: 15px;
      text-align: center;
      border: 3px solid gold;
    }

    .score {
      font-size: 70px;
      text-align: center;
      font-weight: bold;
      margin: 10px 0;
      color: #00ff66;
    }

    .btn-group {
      display: flex;
      flex-wrap: wrap;
      gap: 5px;
      justify-content: center;
      margin-bottom: 10px;
    }

    button {
      padding: 8px 12px;
      border: none;
      border-radius: 6px;
      cursor: pointer;
      background: #0055ff;
      color: white;
      font-weight: bold;
    }

    button:hover {
      background: #0088ff;
    }

    .info-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 15px;
      margin-top: 20px;
    }

    .card {
      background: #1c1c1c;
      border-radius: 12px;
      padding: 15px;
      border: 2px solid #333;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 10px;
    }

    th, td {
      border: 1px solid #444;
      padding: 6px;
      text-align: center;
      font-size: 12px;
    }

    th {
      background: #333;
      color: gold;
    }

    input {
      width: 90%;
      padding: 5px;
      border-radius: 4px;
      border: none;
      text-align: center;
    }

    .bracket {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 10px;
    }

    .bracket div {
      background: #222;
      padding: 10px;
      border-radius: 8px;
      border: 1px solid #555;
    }

    .trophy {
      font-size: 50px;
      text-align: center;
      color: gold;
    }

    .clock {
      font-size: 45px;
      font-weight: bold;
      color: #ff4444;
    }

    .status {
      display: flex;
      justify-content: space-between;
      margin: 8px 0;
    }

    .logo {
      width: 70px;
      height: 70px;
      border-radius: 50%;
      background: #444;
      margin: auto;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 28px;
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="title">🏀 Ultimate Basketball Championship League</div>

    <div class="scoreboard">
      <div class="team">
        <div class="logo">🏴</div>
        <h2 contenteditable="true">HOME TEAM</h2>
        <div class="score" id="homeScore">0</div>

        <div class="btn-group">
          <button onclick="addPoints('home',1)">+1 Point</button>
          <button onclick="addPoints('home',2)">+2 Points</button>
          <button onclick="addPoints('home',3)">+3 Points</button>
        </div>

        <div class="status"><span>Season Record:</span><input value="0-0"></div>
        <div class="status"><span>Coach Record:</span><input value="0-0"></div>
        <div class="status"><span>Assistant Coach:</span><input value="0-0"></div>
        <div class="status"><span>Technical Fouls:</span><input value="0"></div>
        <div class="status"><span>Bonus:</span><input value="NO"></div>
        <div class="status"><span>Penalty:</span><input value="NO"></div>
        <div class="status"><span>Team Fouls:</span><input value="0"></div>
        <div class="status"><span>Assists:</span><input value="0"></div>
        <div class="status"><span>Blocks:</span><input value="0"></div>
        <div class="status"><span>Charges:</span><input value="0"></div>
        <div class="status"><span>Free Throws:</span><input value="0"></div>
        <div class="status"><span>Field Goals:</span><input value="0"></div>
        <div class="status"><span>3PT Shots:</span><input value="0"></div>
      </div>

      <div class="center-board">
        <div>CHAMPIONSHIP GAME</div>
        <div class="clock" id="gameClock">20:00</div>
        <button onclick="startClock()">Start</button>
        <button onclick="stopClock()">Stop</button>
        <button onclick="resetClock()">Reset</button>

        <h3>Shot Clock</h3>
        <div class="clock" id="shotClock">24</div>
        <button onclick="startShotClock()">Start Shot Clock</button>
        <button onclick="resetShotClock()">Reset Shot Clock</button>

        <h3>Quarter</h3>
        <input value="1st Quarter">

        <div class="trophy">🏆</div>
        <h3 contenteditable="true">League Championship Trophy</h3>
      </div>

      <div class="team">
        <div class="logo">🚩</div>
        <h2 contenteditable="true">AWAY TEAM</h2>
        <div class="score" id="awayScore">0</div>

        <div class="btn-group">
          <button onclick="addPoints('away',1)">+1 Point</button>
          <button onclick="addPoints('away',2)">+2 Points</button>
          <button onclick="addPoints('away',3)">+3 Points</button>
        </div>

        <div class="status"><span>Season Record:</span><input value="0-0"></div>
        <div class="status"><span>Coach Record:</span><input value="0-0"></div>
        <div class="status"><span>Assistant Coach:</span><input value="0-0"></div>
        <div class="status"><span>Technical Fouls:</span><input value="0"></div>
        <div class="status"><span>Bonus:</span><input value="NO"></div>
        <div class="status"><span>Penalty:</span><input value="NO"></div>
        <div class="status"><span>Team Fouls:</span><input value="0"></div>
        <div class="status"><span>Assists:</span><input value="0"></div>
        <div class="status"><span>Blocks:</span><input value="0"></div>
        <div class="status"><span>Charges:</span><input value="0"></div>
        <div class="status"><span>Free Throws:</span><input value="0"></div>
        <div class="status"><span>Field Goals:</span><input value="0"></div>
        <div class="status"><span>3PT Shots:</span><input value="0"></div>
      </div>
    </div>

    <div class="info-grid">
      <div class="card">
        <h2>Home Team Players (15)</h2>
        <table>
          <tr>
            <th>#</th>
            <th>Name</th>
            <th>Position</th>
            <th>PTS</th>
            <th>REB</th>
            <th>FOULS</th>
            <th>Salary</th>
          </tr>
          <tbody id="homePlayers"></tbody>
        </table>
      </div>

      <div class="card">
        <h2>Away Team Players (15)</h2>
        <table>
          <tr>
            <th>#</th>
            <th>Name</th>
            <th>Position</th>
            <th>PTS</th>
            <th>REB</th>
            <th>FOULS</th>
            <th>Salary</th>
          </tr>
          <tbody id="awayPlayers"></tbody>
        </table>
      </div>
    </div>

    <div class="info-grid">
      <div class="card">
        <h2>32-Team Bracketology</h2>
        <div class="bracket" id="bracket"></div>
      </div>

      <div class="card">
        <h2>MVP Player Career Record</h2>
        <table>
          <tr>
            <th>Player</th>
            <th>Career Points</th>
            <th>Career Rebounds</th>
            <th>Career Assists</th>
            <th>MVP Awards</th>
          </tr>
          <tr>
            <td><input value="MVP Name"></td>
            <td><input value="0"></td>
            <td><input value="0"></td>
            <td><input value="0"></td>
            <td><input value="0"></td>
          </tr>
        </table>
      </div>
    </div>

    <div class="info-grid">
      <div class="card">
        <h2>Gameplay Status</h2>
        <textarea style="width:100%;height:120px;background:#111;color:white;border:none;padding:10px;">
Enter live gameplay commentary here...
        </textarea>
      </div>

      <div class="card">
        <h2>Championship League Names</h2>
        <ul>
          <li contenteditable="true">National Basketball Championship</li>
          <li contenteditable="true">Elite Pro League</li>
          <li contenteditable="true">World Hoops Finals</li>
          <li contenteditable="true">Legends Basketball Cup</li>
        </ul>
      </div>
    </div>
  </div>

  <script>
    let homeScore = 0;
    let awayScore = 0;

    function addPoints(team, pts) {
      if (team === 'home') {
        homeScore += pts;
        document.getElementById('homeScore').innerText = homeScore;
      } else {
        awayScore += pts;
        document.getElementById('awayScore').innerText = awayScore;
      }
    }

    // Game Clock
    let gameSeconds = 1200;
    let gameInterval;

    function updateGameClock() {
      const min = Math.floor(gameSeconds / 60);
      const sec = gameSeconds % 60;
      document.getElementById('gameClock').innerText =
        `${String(min).padStart(2, '0')}:${String(sec).padStart(2, '0')}`;

      if (gameSeconds > 0) {
        gameSeconds--;
      }
    }

    function startClock() {
      clearInterval(gameInterval);
      gameInterval = setInterval(updateGameClock, 1000);
    }

    function stopClock() {
      clearInterval(gameInterval);
    }

    function resetClock() {
      gameSeconds = 1200;
      updateGameClock();
    }

    // Shot Clock
    let shotSeconds = 24;
    let shotInterval;

    function updateShotClock() {
      document.getElementById('shotClock').innerText = shotSeconds;
      if (shotSeconds > 0) {
        shotSeconds--;
      }
    }

    function startShotClock() {
      clearInterval(shotInterval);
      shotInterval = setInterval(updateShotClock, 1000);
    }

    function resetShotClock() {
      clearInterval(shotInterval);
      shotSeconds = 24;
      document.getElementById('shotClock').innerText = shotSeconds;
    }

    // Players Tables
    const positions = [
      'Point Guard',
      'Shooting Guard',
      'Small Forward',
      'Power Forward',
      'Center'
    ];

    function generatePlayers(tableId) {
      const tbody = document.getElementById(tableId);

      for (let i = 1; i <= 15; i++) {
        const row = document.createElement('tr');

        row.innerHTML = `
          <td>${i}</td>
          <td><input value="Player ${i}"></td>
          <td><input value="${positions[(i - 1) % 5]}"></td>
          <td><input value="0"></td>
          <td><input value="0"></td>
          <td><input value="0"></td>
          <td><input value="$0"></td>
        `;

        tbody.appendChild(row);
      }
    }

    generatePlayers('homePlayers');
    generatePlayers('awayPlayers');

    // 32 Team Bracket
    const bracket = document.getElementById('bracket');
    for (let i = 1; i <= 32; i++) {
      const team = document.createElement('div');
      team.contentEditable = true;
      team.innerText = `Team ${i}`;
      bracket.appendChild(team);
    }

    updateGameClock();
    resetShotClock();
  </script>
</body>
</html>
