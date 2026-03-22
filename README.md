<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Anatomía Focus Mode</title>
  <script src="https://cdn.jsdelivr.net/npm/framer-motion/dist/framer-motion.umd.js"></script>
  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', sans-serif;
      background: linear-gradient(to bottom, #1db954, #121212 40%);
      color: #fff;
    }
    .container {
      padding: 20px;
      max-width: 900px;
      margin: auto;
    }
    h1 {
      font-size: 2.5rem;
    }
    .playlist {
      margin-top: 20px;
      background: rgba(0,0,0,0.6);
      backdrop-filter: blur(10px);
      border-radius: 15px;
      padding: 15px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.5);
    }
    .track {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 12px;
      border-radius: 10px;
      transition: all 0.3s ease;
    }
    .track:hover {
      background: rgba(255,255,255,0.1);
      transform: scale(1.02);
    }
    .title {
      font-weight: bold;
    }
    .artist {
      font-size: 0.9rem;
      color: #ccc;
    }
    button {
      background: #1db954;
      border: none;
      padding: 10px;
      border-radius: 50%;
      color: white;
      cursor: pointer;
      font-size: 1rem;
      transition: transform 0.2s ease;
    }
    button:hover {
      transform: scale(1.2);
    }
    .player {
      position: fixed;
      bottom: 0;
      left: 0;
      right: 0;
      background: #181818;
      padding: 10px 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-top: 1px solid #333;
    }
    .progress {
      width: 100%;
      height: 5px;
      background: #333;
      margin: 0 10px;
      border-radius: 5px;
      overflow: hidden;
    }
    .progress-bar {
      height: 100%;
      width: 0%;
      background: #1db954;
      transition: width 0.3s;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>🎧 Anatomía Focus Mode</h1>
    <p>Modo estudio tipo Spotify</p>

    <div class="playlist" id="playlist"></div>
  </div>

  <div class="player">
    <div id="nowPlaying">Nada en reproducción</div>
    <div class="progress"><div class="progress-bar" id="progressBar"></div></div>
  </div>

  <script>
    const songs = [
      {title: 'Weightless', artist: 'Marconi Union'},
      {title: 'Time', artist: 'Hans Zimmer'},
      {title: 'Experience', artist: 'Ludovico Einaudi'},
      {title: 'River Flows in You', artist: 'Yiruma'},
      {title: 'Cornfield Chase', artist: 'Hans Zimmer'},
      {title: 'Clair de Lune', artist: 'Debussy'}
    ];

    const playlist = document.getElementById('playlist');
    const nowPlaying = document.getElementById('nowPlaying');
    const progressBar = document.getElementById('progressBar');

    songs.forEach(song => {
      const div = document.createElement('div');
      div.className = 'track';
      div.innerHTML = `
        <div>
          <div class="title">${song.title}</div>
          <div class="artist">${song.artist}</div>
        </div>
        <button onclick="playSong('${song.title}')">▶</button>
      `;
      playlist.appendChild(div);
    });

    let interval;

    function playSong(song) {
      nowPlaying.textContent = 'Reproduciendo: ' + song;
      let progress = 0;
      clearInterval(interval);
      interval = setInterval(() => {
        progress += 1;
        progressBar.style.width = progress + '%';
        if (progress >= 100) clearInterval(interval);
      }, 100);
    }
  </script>
</body>
</html>
