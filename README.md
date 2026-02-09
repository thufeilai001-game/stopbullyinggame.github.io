<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Stop Bullying</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <style>
        body { margin: 0; overflow: hidden; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background-color: #0f172a; touch-action: none; user-select: none; -webkit-user-select: none; }
        
        /* UI Overlay */
        #ui-layer {
            position: absolute; top: 0; left: 0; width: 100%; height: 100%;
            pointer-events: none; display: flex; flex-direction: column; justify-content: space-between; z-index: 10;
        }

        /* HUD */
        #hud-top {
            padding: 20px; display: flex; justify-content: space-between; color: white;
            background: linear-gradient(to bottom, rgba(0,0,0,0.8), transparent);
            pointer-events: none;
            transition: padding 0.3s;
            width: 100%; box-sizing: border-box;
        }
        
        .stat-box {
            background: rgba(15, 23, 42, 0.85); padding: 10px 20px; border-radius: 12px;
            border: 1px solid rgba(255, 255, 255, 0.1); backdrop-filter: blur(8px);
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.4);
            display: flex; flex-direction: column; justify-content: center;
        }

        #scenario-title { font-size: 11px; color: #94a3b8; margin-bottom: 2px; text-transform: uppercase; letter-spacing: 1px; font-weight: 700; }
        #level-indicator { font-size: 18px; font-weight: 800; color: #4ade80; }
        #mission-text { font-weight: 700; color: #facc15; font-size: 14px; letter-spacing: 0.5px; max-width: 300px; }
        
        #resilience-container { margin-top: 5px; }
        #resilience-label { font-size: 10px; color: #4ade80; margin-bottom: 2px; font-weight: bold; text-transform: uppercase; }
        #resilience-bar-bg { width: 180px; height: 8px; background: #334155; border-radius: 4px; overflow: hidden; }
        #resilience-bar { width: 100%; height: 100%; background: linear-gradient(90deg, #22c55e, #4ade80); transition: width 0.5s cubic-bezier(0.4, 0, 0.2, 1); }

        /* Responsive Adjustments */
        @media (max-width: 768px) {
            #hud-top { padding: 10px; flex-direction: row; align-items: flex-start; }
            .stat-box { padding: 8px 12px; background: rgba(15, 23, 42, 0.7); max-width: 45%; }
            #scenario-title { font-size: 9px; }
            #level-indicator { font-size: 14px; }
            #mission-text { font-size: 11px; max-width: 100%; line-height: 1.2; }
            #resilience-bar-bg { width: 100px; height: 6px; }
            #resilience-label { font-size: 8px; }
        }

        /* Action Prompt (Floating Text) - Clickable */
        #action-prompt {
            position: absolute; top: 40%; left: 50%; transform: translate(-50%, -50%);
            background: rgba(16, 185, 129, 0.95); color: #fff; padding: 12px 25px;
            border-radius: 50px; font-size: 13px; font-weight: 800; letter-spacing: 1px;
            display: none; text-align: center; border: 2px solid #fff;
            pointer-events: auto; box-shadow: 0 0 20px rgba(16, 185, 129, 0.5);
            text-transform: uppercase; white-space: nowrap; cursor: pointer;
            z-index: 60; animation: popIn 0.2s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            min-width: 150px;
        }
        #action-prompt:active { transform: translate(-50%, -50%) scale(0.95); background: #059669; }
        @keyframes popIn { from { transform: translate(-50%, -50%) scale(0); } to { transform: translate(-50%, -50%) scale(1); } }

        @media (max-width: 768px) {
            #action-prompt { top: 30%; font-size: 12px; padding: 10px 20px; }
        }

        /* Dialog Box */
        #dialog-box {
            position: absolute; bottom: 30px; left: 50%; transform: translateX(-50%);
            width: 60%; max-width: 700px; background: rgba(15, 23, 42, 0.98);
            border: 1px solid rgba(255,255,255,0.1); border-left: 5px solid #4ade80;
            border-radius: 12px; padding: 25px; color: white; display: none;
            pointer-events: auto; box-shadow: 0 20px 50px rgba(0,0,0,0.9); z-index: 20;
            cursor: pointer;
        }
        
        /* Mobile Portrait Dialog */
        @media (max-width: 768px) {
            #dialog-box { 
                width: 90%; bottom: 180px; padding: 15px; 
                max-height: 35vh; overflow-y: auto;
            }
            #dialog-text { font-size: 14px; margin-bottom: 10px; }
            .choice-btn { padding: 10px 15px; font-size: 12px; margin-bottom: 5px; }
        }
        
        /* Mobile Landscape Dialog */
        @media (max-height: 500px) {
            #dialog-box { bottom: 10px; width: 85%; padding: 12px; max-height: 160px; bottom: 10px; }
            #mobile-controls { display: block; } /* Ensure controls show */
        }
        
        #dialog-header { display: flex; align-items: center; margin-bottom: 10px; }
        #dialog-icon { width: 12px; height: 12px; border-radius: 50%; background: #4ade80; margin-right: 10px; box-shadow: 0 0 10px currentColor; }
        #dialog-speaker { font-size: 12px; color: #4ade80; text-transform: uppercase; letter-spacing: 1.5px; font-weight: 800; }
        #dialog-text { font-size: 16px; line-height: 1.5; margin-bottom: 20px; color: #f1f5f9; min-height: 28px; text-shadow: 0 1px 2px rgba(0,0,0,0.5); }
        
        .choice-btn {
            background: rgba(30, 41, 59, 0.8); border: 2px solid #334155; color: #e2e8f0; 
            padding: 15px 20px; border-radius: 50px; margin-bottom: 10px; cursor: pointer; 
            transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1); font-size: 14px; font-weight: 600;
            position: relative; overflow: hidden; display: none; opacity: 0; animation: slideIn 0.3s forwards;
            display: flex; align-items: center;
        }
        .choice-marker { margin-right: 10px; color: #4ade80; font-weight: bold; }
        @keyframes slideIn { from { transform: translateX(-20px); opacity: 0; } to { transform: translateX(0); opacity: 1; } }
        .choice-btn:hover, .choice-btn:active { 
            background: #4ade80; border-color: #22c55e; color: #0f172a; 
            transform: translateX(5px) scale(1.02); box-shadow: 0 4px 12px rgba(74, 222, 128, 0.3);
        }
        .choice-btn:hover .choice-marker { color: #0f172a; }

        /* Mading Overlay */
        #mading-view {
            position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%) scale(0.9);
            width: 85%; max-width: 450px; background: #fffbf0; color: #1e1e1e; padding: 0; border: 12px solid #5d4037; border-radius: 8px;
            display: none; z-index: 30; text-align: center; box-shadow: 0 0 100px rgba(0,0,0,0.9); pointer-events: auto; opacity: 0; transition: all 0.3s ease;
        }
        #mading-view.active { transform: translate(-50%, -50%) scale(1); opacity: 1; }
        #mading-header { background: #d32f2f; color: white; padding: 15px; font-weight: 900; font-size: 20px; letter-spacing: 2px; border-bottom: 4px solid #b71c1c; }
        #mading-content {
            padding: 30px; font-family: 'Courier New', serif; font-size: 16px; line-height: 1.6;
            min-height: 150px; display: flex; align-items: center; justify-content: center;
            background: repeating-linear-gradient(to bottom, #fffbf0, #fffbf0 24px, #e0f2f1 25px);
        }
        /* Landscape Mading */
        @media (max-height: 500px) {
            #mading-view { max-width: 80%; height: 80%; overflow-y: auto; border-width: 6px; }
            #mading-content { min-height: 100px; padding: 15px; }
        }
        #mading-close { width: 100%; background: #333; color: white; border: none; padding: 15px; cursor: pointer; font-weight: bold; text-transform: uppercase; letter-spacing: 1px; }

        /* Phone */
        #phone-container {
            position: absolute; bottom: 40px; right: 40px; width: 120px; height: 220px;
            background: #0f172a; border-radius: 24px; border: 5px solid #334155;
            box-shadow: -10px 10px 30px rgba(0,0,0,0.6); display: flex; justify-content: center; align-items: center;
            transition: transform 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
        }
        @media (max-width: 768px) { #phone-container { bottom: auto; top: 70px; right: 10px; width: 70px; height: 130px; border-width: 3px; transform-origin: top right; } }
        #phone-screen { width: 92%; height: 94%; background: #000; border-radius: 15px; display: flex; flex-direction: column; align-items: center; justify-content: center; color: white; font-family: monospace; }
        .notification { background: rgba(239, 68, 68, 0.95); width: 85%; padding: 8px; border-radius: 6px; font-size: 9px; text-align: center; display: none; animation: pulse 0.5s infinite; box-shadow: 0 0 10px rgba(239, 68, 68, 0.6); border: 1px solid #fca5a5; }
        .shake { animation: shake 0.4s infinite; }
        @keyframes shake { 0%,100%{transform:translateX(0)} 25%{transform:translateX(-4px) rotate(-2deg)} 75%{transform:translateX(4px) rotate(2deg)} }

        /* --- MOBILE CONTROLS --- */
        #mobile-controls {
            position: absolute; bottom: 0; left: 0; width: 100%; height: 100%;
            pointer-events: none; z-index: 50;
            display: none; /* Shown via JS detection or media query */
        }
        /* Always show on touch devices or small screens */
        @media (pointer: coarse), (max-width: 1024px) {
            #mobile-controls { display: block; }
        }

        .control-group { pointer-events: auto; position: absolute; }
        .dpad-group { bottom: 30px; left: 30px; width: 140px; height: 140px; }
        .action-group { bottom: 30px; right: 30px; width: 130px; height: 130px; }

        /* Adjust positions for specific screens */
        @media (max-height: 500px) {
            .dpad-group { bottom: 15px; left: 15px; width: 110px; height: 110px; }
            .action-group { bottom: 15px; right: 15px; width: 110px; height: 110px; }
        }

        .dpad-btn {
            position: absolute; width: 45px; height: 45px;
            background: rgba(255, 255, 255, 0.15); border: 1px solid rgba(255,255,255,0.2); 
            border-radius: 12px; display: flex; align-items: center; justify-content: center; color: white; font-size: 20px;
            backdrop-filter: blur(4px); box-shadow: 0 4px 6px rgba(0,0,0,0.2);
            -webkit-tap-highlight-color: transparent;
        }
        @media (max-height: 500px) { .dpad-btn { width: 35px; height: 35px; } }
        
        .dpad-btn:active { background: rgba(74, 222, 128, 0.5); border-color: #4ade80; transform: scale(0.95); }
        .dpad-up { top: 0; left: 50%; transform: translateX(-50%); } 
        .dpad-down { bottom: 0; left: 50%; transform: translateX(-50%); } 
        .dpad-left { top: 50%; left: 0; transform: translateY(-50%); } 
        .dpad-right { top: 50%; right: 0; transform: translateY(-50%); }

        .action-btn {
            position: absolute; border-radius: 50%;
            display: flex; align-items: center; justify-content: center; color: white; font-weight: 800;
            box-shadow: 0 4px 10px rgba(0,0,0,0.4); text-transform: uppercase; letter-spacing: 0.5px;
            backdrop-filter: blur(4px); text-align: center;
            -webkit-tap-highlight-color: transparent;
        }
        .action-btn:active { transform: scale(0.9); box-shadow: 0 2px 5px rgba(0,0,0,0.4); }
        .btn-interact { background: rgba(34, 197, 94, 0.8); border: 2px solid #4ade80; bottom: 0; right: 0; width: 75px; height: 75px; font-size: 13px; }
        .btn-phone { background: rgba(239, 68, 68, 0.8); border: 2px solid #f87171; top: 0; left: 0; width: 55px; height: 55px; font-size: 9px; opacity: 0.8; }
        
        @media (max-height: 500px) { 
            .btn-interact { width: 60px; height: 60px; font-size: 11px; } 
            .btn-phone { width: 45px; height: 45px; } 
        }

        .overlay-screen { position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: radial-gradient(circle at center, #1e293b 0%, #020617 100%); display: flex; flex-direction: column; justify-content: center; align-items: center; color: white; z-index: 100; pointer-events: auto; text-align: center; display: none; }
        #start-screen { display: flex; padding: 20px; overflow-y: auto;}
        .scenario-container { display: flex; gap: 15px; margin-top: 30px; flex-wrap: wrap; justify-content: center; }
        .scenario-card { background: rgba(255,255,255,0.05); border: 1px solid rgba(255,255,255,0.1); padding: 20px; border-radius: 16px; width: 240px; cursor: pointer; transition: all 0.2s; text-align: left; position: relative; overflow: hidden; }
        .scenario-card:hover { background: rgba(255,255,255,0.1); border-color: #4ade80; }
        .difficulty-badge { font-size: 9px; padding: 4px 8px; border-radius: 4px; background: rgba(255,255,255,0.1); display: inline-block; margin-top: 10px; font-weight: 800; }
        button { background: linear-gradient(90deg, #22c55e, #16a34a); color: white; border: none; padding: 15px 40px; font-size: 16px; font-weight: 800; border-radius: 50px; cursor: pointer; margin-top: 30px; box-shadow: 0 5px 20px rgba(34, 197, 94, 0.4); text-transform: uppercase; }
        .grade-badge { font-size: 100px; font-weight: 900; color: #fff; text-shadow: 0 5px 20px rgba(255,255,255,0.3); margin: 20px 0; }
        
        #level-toast { position: absolute; top: 120px; left: 50%; transform: translateX(-50%); background: rgba(34, 197, 94, 0.95); color: white; padding: 8px 20px; border-radius: 30px; font-weight: bold; display: none; z-index: 50; font-size: 14px; box-shadow: 0 5px 15px rgba(0,0,0,0.3); animation: slideDown 0.5s ease; }
        @keyframes slideDown { from { top: 80px; opacity: 0; } to { top: 120px; opacity: 1; } }
    </style>
</head>
<body>

    <div id="game-container"></div>

    <div id="ui-layer">
        <div id="hud-top">
            <div class="stat-box">
                <div id="scenario-title">SKENARIO</div>
                <div id="level-indicator">LEVEL 1</div>
                <div id="mission-text">...</div>
            </div>
            <div class="stat-box" style="align-items: flex-end;">
                <div id="resilience-label">KETAHANAN</div>
                <div id="resilience-bar-bg"><div id="resilience-bar"></div></div>
            </div>
        </div>

        <div id="level-toast">Misi Selesai!</div>
        
        <div id="action-prompt" onclick="handleInput('KeyE')">TEKAN UNTUK AKSI</div>

        <div id="mading-view">
            <div id="mading-header">PENGUMUMAN SEKOLAH</div>
            <div id="mading-content">Isi Pengumuman...</div>
            <button id="mading-close" onclick="closeMading()">TUTUP</button>
        </div>

        <div id="dialog-box" onclick="handleInput('Space')">
            <div id="dialog-header">
                <div id="dialog-icon"></div>
                <div id="dialog-speaker"></div>
            </div>
            <div id="dialog-text"></div>
            <div id="choice-container"></div>
            <div id="dialog-hint" style="margin-top:15px; font-size:11px; color:#94a3b8; text-align:center;">Klik layar untuk lanjut</div>
        </div>

        <div id="phone-container">
            <div id="phone-screen">
                <div class="notification" id="phone-notif"><strong>CYBERBULLYING</strong><br>Pesan jahat...</div>
                <div id="phone-status" style="margin-top:15px; font-size:9px; color:#666;">...</div>
            </div>
        </div>
    </div>

    <div id="mobile-controls">
        <div class="control-group dpad-group">
            <div class="dpad-btn dpad-up" data-key="ArrowUp">▲</div>
            <div class="dpad-btn dpad-down" data-key="ArrowDown">▼</div>
            <div class="dpad-btn dpad-left" data-key="ArrowLeft">◀</div>
            <div class="dpad-btn dpad-right" data-key="ArrowRight">▶</div>
        </div>
        <div class="control-group action-group">
            <div class="action-btn btn-phone" data-key="Space">ABAIKAN</div>
            <div class="action-btn btn-interact" data-key="KeyE">AKSI</div>
        </div>
    </div>

    <div id="start-screen" class="overlay-screen" style="display:flex;">
        <h1 style="font-size:32px; margin-bottom:10px; color:#f8fafc; text-align:center;">STOP BULYYING!</h1>
        <p style="color:#94a3b8; margin-bottom:20px; font-size:14px;">Pilih Skenario (Klik untuk Audio)</p>
        <div class="scenario-container">
            <div class="scenario-card" id="card-easy">
                <div style="font-weight:bold; font-size:16px; margin-bottom:5px; color:#4ade80;">Gosip Kelas</div>
                <div style="font-size:12px; color:#ccc;">Sahabat menjauh karena rumor.</div>
                <div class="difficulty-badge" style="color:#4ade80; border:1px solid #4ade80;">MUDAH</div>
            </div>
            <div class="scenario-card" id="card-medium">
                <div style="font-weight:bold; font-size:16px; margin-bottom:5px; color:#facc15;">Jejak Digital</div>
                <div style="font-size:12px; color:#ccc;">Foto aib tersebar luas.</div>
                <div class="difficulty-badge" style="color:#facc15; border:1px solid #facc15;">SEDANG</div>
            </div>
            <div class="scenario-card" id="card-hard">
                <div style="font-weight:bold; font-size:16px; margin-bottom:5px; color:#f87171;">Teror Pulang</div>
                <div style="font-size:12px; color:#ccc;">Ancaman di gerbang.</div>
                <div class="difficulty-badge" style="color:#f87171; border:1px solid #f87171;">SULIT</div>
            </div>
        </div>
    </div>

    <div id="final-screen" class="overlay-screen">
        <h1 style="font-size:30px;">HASIL AKHIR</h1>
        <div id="final-grade" class="grade-badge">A</div>
        <p id="final-msg" style="color:#cbd5e1; max-width:80%; line-height:1.5; font-size:16px; text-align:center;">Luar biasa!</p>
        <button onclick="location.reload()">MAIN LAGI</button>
    </div>

    <script>
        // --- AUDIO SYSTEM (ENHANCED) ---
        const AudioSys = {
            ctx: null, masterGain: null, bgmGain: null, bgmNodes: [], isPlayingBGM: false,
            init: function() {
                if(this.ctx) return;
                const AudioContext = window.AudioContext || window.webkitAudioContext;
                this.ctx = new AudioContext();
                this.masterGain = this.ctx.createGain();
                this.masterGain.gain.value = 0.4;
                this.masterGain.connect(this.ctx.destination);
                
                this.bgmGain = this.ctx.createGain();
                this.bgmGain.gain.value = 0.08; // Volume rendah untuk BGM
                this.bgmGain.connect(this.masterGain);
                
                this.startBGM();
            },
            play: function(type) {
                if(!this.ctx) return;
                if(this.ctx.state === 'suspended') this.ctx.resume();
                
                const t = this.ctx.currentTime;
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                osc.connect(gain); gain.connect(this.masterGain);
                
                if(type==='step') {
                    // Soft footstep
                    osc.frequency.setValueAtTime(100 + Math.random()*20, t); osc.type = 'sine';
                    gain.gain.setValueAtTime(0.05, t); gain.gain.exponentialRampToValueAtTime(0.001, t+0.08);
                    osc.start(t); osc.stop(t+0.08);
                } else if(type==='interact') {
                    // UI Interact Ping
                    osc.type = 'sine'; 
                    osc.frequency.setValueAtTime(800, t); osc.frequency.exponentialRampToValueAtTime(1200, t+0.1);
                    gain.gain.setValueAtTime(0.1, t); gain.gain.exponentialRampToValueAtTime(0.001, t+0.3);
                    osc.start(t); osc.stop(t+0.3);
                } else if(type==='typewriter') {
                    // Typewriter click
                    const noise = this.ctx.createBufferSource();
                    const buffer = this.ctx.createBuffer(1, 200, this.ctx.sampleRate);
                    const data = buffer.getChannelData(0);
                    for(let i=0; i<200; i++) data[i] = (Math.random() - 0.5) * 0.2;
                    noise.buffer = buffer; noise.connect(gain); gain.gain.value = 0.08; noise.start();
                } else if(type==='tingtong') { 
                    // Notification sound
                    const osc2 = this.ctx.createOscillator(); const gain2 = this.ctx.createGain();
                    osc2.connect(gain2); gain2.connect(this.masterGain);
                    
                    osc.type = 'sine'; osc.frequency.setValueAtTime(600, t);
                    gain.gain.setValueAtTime(0.2, t); gain.gain.exponentialRampToValueAtTime(0.001, t+0.3);
                    
                    osc2.type = 'sine'; osc2.frequency.setValueAtTime(800, t+0.15);
                    gain2.gain.setValueAtTime(0.2, t+0.15); gain2.gain.exponentialRampToValueAtTime(0.001, t+0.5);
                    
                    osc.start(t); osc.stop(t+0.3);
                    osc2.start(t+0.15); osc2.stop(t+0.5);
                } else if(type==='success') {
                    // Success Chord
                    [523.25, 659.25, 783.99, 1046.50].forEach((f, i) => { // C Major 7
                        let o = this.ctx.createOscillator(); let g = this.ctx.createGain();
                        o.connect(g); g.connect(this.masterGain);
                        o.type = 'sine'; o.frequency.value = f;
                        g.gain.setValueAtTime(0.05, t + i*0.05);
                        g.gain.exponentialRampToValueAtTime(0.001, t + i*0.05 + 1.0);
                        o.start(t + i*0.05); o.stop(t + i*0.05 + 1.0);
                    });
                }
            },
            startBGM: function() {
                if(this.isPlayingBGM) return;
                this.isPlayingBGM = true;
                
                // Simple Lo-Fi Ambient Loop
                const notes = [261.63, 311.13, 349.23, 392.00]; // C minorish
                let noteIdx = 0;
                
                const playNote = () => {
                    if(!this.isPlayingBGM) return;
                    const t = this.ctx.currentTime;
                    const osc = this.ctx.createOscillator();
                    const gain = this.ctx.createGain();
                    
                    // Filter to make it sound muffled/lo-fi
                    const filter = this.ctx.createBiquadFilter();
                    filter.type = "lowpass";
                    filter.frequency.value = 800;

                    osc.connect(filter);
                    filter.connect(gain);
                    gain.connect(this.bgmGain);

                    const freq = notes[noteIdx % notes.length] * (Math.random() > 0.8 ? 0.5 : 1);
                    osc.frequency.setValueAtTime(freq, t);
                    osc.type = 'triangle';

                    // Slow attack and release
                    gain.gain.setValueAtTime(0, t);
                    gain.gain.linearRampToValueAtTime(0.1, t + 1);
                    gain.gain.linearRampToValueAtTime(0, t + 3.5);

                    osc.start(t);
                    osc.stop(t + 4);
                    
                    noteIdx++;
                    this.bgmNodes.push(osc);
                    
                    // Cleanup old nodes
                    if(this.bgmNodes.length > 5) this.bgmNodes.shift();

                    setTimeout(playNote, 2500); // Loop every 2.5s
                };
                playNote();
            }
        };

        function createCharacterModel(color, type) {
            const group = new THREE.Group();
            const skinMat = new THREE.MeshStandardMaterial({ color: 0xffdfc4, roughness: 0.5 });
            const darkHair = new THREE.MeshStandardMaterial({ color: 0x1a1a1a });
            
            let shirtColor, pantsColor;
            let isStudent = ['player', 'friend', 'leader', 'neutral', 'bully', 'distraction'].includes(type);
            let isTeacher = ['teacher', 'principal', 'counselor'].includes(type);
            let isSecurity = type === 'security';
            let isLibrarian = type === 'librarian';

            if (isStudent) { shirtColor = 0xffffff; pantsColor = 0x000080; } 
            else if (isTeacher) { shirtColor = 0xD2B48C; pantsColor = 0x8D6E63; } 
            else if (isSecurity) { 
                shirtColor = 0x002f6c; // Satpam Blue Safari
                pantsColor = 0x0f172a; // Dark pants
            }
            else if (isLibrarian) {
                shirtColor = 0x8e44ad; // Purple shirt
                pantsColor = 0x2c3e50;
            } 
            else { shirtColor = color; pantsColor = 0x333333; }

            const shirtMat = new THREE.MeshStandardMaterial({ color: shirtColor, roughness: 0.7 });
            const pantsMat = new THREE.MeshStandardMaterial({ color: pantsColor, roughness: 0.8 });

            const head = new THREE.Mesh(new THREE.SphereGeometry(0.32, 16, 16), skinMat);
            head.position.y = 1.6; head.castShadow = true; group.add(head);
            const hairGeo = new THREE.BoxGeometry(0.6, 0.25, 0.6);
            const hair = new THREE.Mesh(hairGeo, darkHair);
            hair.position.y = 1.85; group.add(hair);
            const body = new THREE.Mesh(new THREE.CylinderGeometry(0.3, 0.28, 0.75, 12), shirtMat);
            body.position.y = 1.0; body.castShadow = true; group.add(body);

            const makeLimb = (x, y, r, h, m, ay) => {
                const g = new THREE.Group(); g.position.set(x, y, 0);
                const mesh = new THREE.Mesh(new THREE.CylinderGeometry(r, r*0.8, h, 8), m);
                mesh.position.y = ay; mesh.castShadow = true; g.add(mesh);
                return g;
            };

            const lArm = makeLimb(-0.45, 1.3, 0.09, 0.65, shirtMat, -0.3); group.add(lArm); group.userData.lArm = lArm;
            const rArm = makeLimb(0.45, 1.3, 0.09, 0.65, shirtMat, -0.3); group.add(rArm); group.userData.rArm = rArm;
            const lLeg = makeLimb(-0.16, 0.65, 0.12, 0.8, pantsMat, -0.4); group.add(lLeg); group.userData.lLeg = lLeg;
            const rLeg = makeLimb(0.16, 0.65, 0.12, 0.8, pantsMat, -0.4); group.add(rLeg); group.userData.rLeg = rLeg;

            if (isStudent) {
                const bagColor = color; 
                const bag = new THREE.Mesh(new THREE.BoxGeometry(0.4, 0.5, 0.25), new THREE.MeshStandardMaterial({color: bagColor}));
                bag.position.set(0, 1.1, -0.35); group.add(bag);
            }
            if (isTeacher || isLibrarian) {
                const book = new THREE.Mesh(new THREE.BoxGeometry(0.3, 0.4, 0.05), new THREE.MeshStandardMaterial({color: 0x333333}));
                book.position.set(0.3, 0.9, 0.3); book.rotation.x = -0.5; group.add(book);
            }
            if (isSecurity) {
                const hat = new THREE.Mesh(new THREE.CylinderGeometry(0.32, 0.32, 0.1, 16), new THREE.MeshStandardMaterial({color: 0x002f6c}));
                hat.position.y = 2.0; group.add(hat);
            }
            return group;
        }

        // --- MAP & INTERIORS ---
        function createTileTexture() {
            const canvas = document.createElement('canvas'); canvas.width=512; canvas.height=512;
            const ctx = canvas.getContext('2d');
            ctx.fillStyle = '#cbd5e1'; ctx.fillRect(0,0,512,512); ctx.fillStyle = '#f8fafc'; 
            for(let i=0; i<512; i+=128) for(let j=0; j<512; j+=128) if((i+j)%256==0) ctx.fillRect(i,j,128,128); 
            const floorTex = new THREE.CanvasTexture(canvas);
            floorTex.wrapS = THREE.RepeatWrapping; floorTex.wrapT = THREE.RepeatWrapping; floorTex.repeat.set(5,10);
            return floorTex;
        }

        function createClassroomInterior(xPos, zPos, isLeft) {
            const group = new THREE.Group();
            
            // Materials
            const woodMat = new THREE.MeshStandardMaterial({color: 0x8d6e63, roughness: 0.8});
            const metalMat = new THREE.MeshStandardMaterial({color: 0x475569});
            const chairMat = new THREE.MeshStandardMaterial({color: 0xd4a373});
            
            // Desks and Chairs (Grid 3x2)
            for(let r=0; r<3; r++) { // rows
                for(let c=0; c<2; c++) { // cols
                    // Adjust spacing
                    const zOffset = (r * 3.5) - 3.5;
                    const xOffset = isLeft ? (c * -3) - 2 : (c * 3) + 2;
                    
                    // Desk
                    const desk = new THREE.Mesh(new THREE.BoxGeometry(1.2, 0.1, 0.8), woodMat);
                    desk.position.set(xOffset, 1.0, zOffset);
                    
                    const leg1 = new THREE.Mesh(new THREE.CylinderGeometry(0.05, 0.05, 1), metalMat); leg1.position.set(xOffset-0.5, 0.5, zOffset-0.3);
                    const leg2 = new THREE.Mesh(new THREE.CylinderGeometry(0.05, 0.05, 1), metalMat); leg2.position.set(xOffset+0.5, 0.5, zOffset-0.3);
                    const leg3 = new THREE.Mesh(new THREE.CylinderGeometry(0.05, 0.05, 1), metalMat); leg3.position.set(xOffset-0.5, 0.5, zOffset+0.3);
                    const leg4 = new THREE.Mesh(new THREE.CylinderGeometry(0.05, 0.05, 1), metalMat); leg4.position.set(xOffset+0.5, 0.5, zOffset+0.3);
                    
                    group.add(desk, leg1, leg2, leg3, leg4);

                    // Chair
                    const chairSeat = new THREE.Mesh(new THREE.BoxGeometry(0.6, 0.1, 0.6), chairMat);
                    chairSeat.position.set(xOffset, 0.6, zOffset + (isLeft ? 0.8 : 0.8)); // behind desk
                    const chairBack = new THREE.Mesh(new THREE.BoxGeometry(0.6, 0.6, 0.1), chairMat);
                    chairBack.position.set(xOffset, 0.9, zOffset + (isLeft ? 1.1 : 1.1));
                    
                    group.add(chairSeat, chairBack);
                }
            }

            // Whiteboard (Back Wall)
            const board = new THREE.Mesh(new THREE.BoxGeometry(0.2, 2, 4), new THREE.MeshStandardMaterial({color: 0xffffff}));
            // Position near the wall
            const wallX = isLeft ? -7 : 7;
            board.position.set(wallX - (isLeft ? 0.2 : -0.2), 3, 0);
            
            // Markers
            const tray = new THREE.Mesh(new THREE.BoxGeometry(0.3, 0.1, 2), metalMat);
            tray.position.set(wallX - (isLeft ? 0.2 : -0.2), 2, 0);
            
            group.add(board, tray);
            
            group.position.set(xPos, 0, zPos);
            return group;
        }

        let walls = [];
        function createMap() {
            const floorTex = createTileTexture();
            const plane = new THREE.Mesh(new THREE.PlaneGeometry(100, 200), new THREE.MeshStandardMaterial({map: floorTex, roughness:0.2, metalness:0.1}));
            plane.rotation.x = -Math.PI/2; plane.receiveShadow = true; scene.add(plane);
            const ceil = new THREE.Mesh(new THREE.PlaneGeometry(100, 200), new THREE.MeshBasicMaterial({color:0xe2e8f0}));
            ceil.rotation.x = Math.PI/2; ceil.position.y = 7; scene.add(ceil);
            const wallMat = new THREE.MeshStandardMaterial({color: 0xf1f5f9}); const accentMat = new THREE.MeshStandardMaterial({color: 0x94a3b8});
            
            const classFloorMat = new THREE.MeshStandardMaterial({color: 0xd4a373, roughness: 0.8});

            for(let i=0; i<10; i++) {
                const z = -50 + i*20;
                const lWall = new THREE.Mesh(new THREE.BoxGeometry(1, 7, 20), wallMat); lWall.position.set(-7.5, 3.5, z); scene.add(lWall); walls.push(lWall);
                const rWall = new THREE.Mesh(new THREE.BoxGeometry(1, 7, 20), wallMat); rWall.position.set(7.5, 3.5, z); scene.add(rWall); walls.push(rWall);
                
                // Add Classroom Floors behind walls
                const lClass = new THREE.Mesh(new THREE.PlaneGeometry(30, 20), classFloorMat);
                lClass.rotation.x = -Math.PI/2; lClass.position.set(-23, 0.05, z); scene.add(lClass);
                const rClass = new THREE.Mesh(new THREE.PlaneGeometry(30, 20), classFloorMat);
                rClass.rotation.x = -Math.PI/2; rClass.position.set(23, 0.05, z); scene.add(rClass);

                // --- ADD INTERIORS ---
                // Add furniture to the left and right classrooms
                const lInterior = createClassroomInterior(-23, z, true);
                scene.add(lInterior);
                const rInterior = createClassroomInterior(23, z, false);
                rInterior.rotation.y = Math.PI; // Face opposite way
                scene.add(rInterior);
                // ---------------------

                const lBase = new THREE.Mesh(new THREE.BoxGeometry(1.2, 0.5, 20), accentMat); lBase.position.set(-7.5, 0.25, z); scene.add(lBase);
                const rBase = new THREE.Mesh(new THREE.BoxGeometry(1.2, 0.5, 20), accentMat); rBase.position.set(7.5, 0.25, z); scene.add(rBase);
                if(i%2!==0) {
                    const door = new THREE.Mesh(new THREE.BoxGeometry(0.5, 4.5, 3), new THREE.MeshStandardMaterial({color:0x8d6e63}));
                    door.position.set(-7, 2.25, z); scene.add(door);
                    const doorR = new THREE.Mesh(new THREE.BoxGeometry(0.5, 4.5, 3), new THREE.MeshStandardMaterial({color:0x8d6e63}));
                    doorR.position.set(7, 2.25, z); scene.add(doorR);
                } else {
                    const poster = new THREE.Mesh(new THREE.BoxGeometry(0.2, 2, 1.5), new THREE.MeshBasicMaterial({color: 0x3b82f6}));
                    poster.position.set(-7, 3.5, z); scene.add(poster);
                    const trash = new THREE.Mesh(new THREE.CylinderGeometry(0.4, 0.3, 1.5), new THREE.MeshStandardMaterial({color:0x475569}));
                    trash.position.set(6.5, 0.75, z+2); scene.add(trash); walls.push(trash);
                }
            }

            const gateCol = new THREE.Mesh(new THREE.BoxGeometry(10, 5, 2), new THREE.MeshBasicMaterial({visible:false}));
            gateCol.position.set(0, 2.5, -52); walls.push(gateCol);
            
            const gateP1 = new THREE.Mesh(new THREE.BoxGeometry(2, 8, 2), new THREE.MeshStandardMaterial({color:0x7c2d12})); gateP1.position.set(-5, 4, -52); scene.add(gateP1);
            const gateP2 = new THREE.Mesh(new THREE.BoxGeometry(2, 8, 2), new THREE.MeshStandardMaterial({color:0x7c2d12})); gateP2.position.set(5, 4, -52); scene.add(gateP2);
            for(let k=0; k<8; k++) {
                const bar = new THREE.Mesh(new THREE.CylinderGeometry(0.1, 0.1, 7), new THREE.MeshStandardMaterial({color:0x111}));
                bar.position.set(-3.5 + k, 3.5, -52); scene.add(bar);
            }

            const bgP1 = new THREE.Mesh(new THREE.BoxGeometry(2, 8, 2), new THREE.MeshStandardMaterial({color:0x7c2d12})); bgP1.position.set(-5, 4, 52); scene.add(bgP1);
            const bgP2 = new THREE.Mesh(new THREE.BoxGeometry(2, 8, 2), new THREE.MeshStandardMaterial({color:0x7c2d12})); bgP2.position.set(5, 4, 52); scene.add(bgP2);
            for(let k=0; k<8; k++) {
                const bar = new THREE.Mesh(new THREE.CylinderGeometry(0.1, 0.1, 7), new THREE.MeshStandardMaterial({color:0x111}));
                bar.position.set(-3.5 + k, 3.5, 52); scene.add(bar);
            }

            const madingGroup = new THREE.Group(); madingGroup.position.set(-6.9, 3.5, 0); 
            const board = new THREE.Mesh(new THREE.BoxGeometry(0.2, 3, 6), new THREE.MeshStandardMaterial({color: 0xd2b48c, roughness: 1.0}));
            madingGroup.add(board);
            const frameMat = new THREE.MeshStandardMaterial({color: 0x5d4037});
            const fTop = new THREE.Mesh(new THREE.BoxGeometry(0.3, 0.2, 6.2), frameMat); fTop.position.y = 1.6; madingGroup.add(fTop);
            const fBot = new THREE.Mesh(new THREE.BoxGeometry(0.3, 0.2, 6.2), frameMat); fBot.position.y = -1.6; madingGroup.add(fBot);
            const header = new THREE.Mesh(new THREE.BoxGeometry(0.25, 0.5, 2), new THREE.MeshStandardMaterial({color: 0x1e293b})); 
            header.position.set(0, 1.2, 0); madingGroup.add(header);
            const colors = [0xffffff, 0xffeb3b, 0x90caf9, 0xa5d6a7];
            for(let i=0; i<6; i++) {
                const paper = new THREE.Mesh(new THREE.BoxGeometry(0.05, 0.8, 0.6), new THREE.MeshStandardMaterial({color: colors[Math.floor(Math.random()*colors.length)]}));
                paper.position.set(0.1, (Math.random()*2)-1, (Math.random()*5)-2.5); paper.rotation.x = (Math.random()-0.5)*0.2;
                madingGroup.add(paper);
            }
            scene.add(madingGroup);
            
            const targetObj = new THREE.Object3D(); targetObj.position.set(-7, 3.5, 0); scene.add(targetObj);
            const madingLight = new THREE.SpotLight(0xffffff, 2, 15, Math.PI/5, 0.3);
            madingLight.position.set(-4, 6.5, 0); madingLight.target = targetObj;
            scene.add(madingLight); scene.add(madingLight.target);

            for(let i=0; i<10; i++) {
                const z = -45 + i*12;
                const fix = new THREE.Mesh(new THREE.BoxGeometry(3, 0.2, 0.6), new THREE.MeshStandardMaterial({color:0xffffff}));
                fix.position.set(0, 6.9, z); scene.add(fix);
                const pl = new THREE.PointLight(0xffffff, 0.4, 15); pl.position.set(0, 6, z); scene.add(pl);
            }

            // STATIC PROPS (Locker, Spot, Bench) - Added directly to scene, NOT to npcGroup yet
            // Locker visual
            const locker = new THREE.Mesh(new THREE.BoxGeometry(1.5, 2.5, 1.5), new THREE.MeshStandardMaterial({color: 0x5d4037, roughness: 0.8}));
            locker.position.set(-6, 1.25, -10); 
            // Add handle
            const handle = new THREE.Mesh(new THREE.BoxGeometry(0.1, 0.3, 0.1), new THREE.MeshStandardMaterial({color: 0xcccccc}));
            handle.position.set(0.7, 0.2, 0.3); locker.add(handle);
            scene.add(locker);

            // Phone Spot visual (Black rug/area)
            const spot = new THREE.Mesh(new THREE.BoxGeometry(3, 0.1, 3), new THREE.MeshStandardMaterial({color: 0x111111, roughness:1}));
            spot.position.set(6, 0.05, 40); 
            const spotIcon = new THREE.Mesh(new THREE.BoxGeometry(1, 0.05, 1), new THREE.MeshBasicMaterial({color: 0x333333}));
            spotIcon.position.y = 0.06; spot.add(spotIcon);
            scene.add(spot);

            // Bench visual
            const bench = new THREE.Mesh(new THREE.BoxGeometry(3, 0.6, 1), new THREE.MeshStandardMaterial({color:0x8d6e63}));
            bench.position.set(6, 0.3, 20); 
            const leg1 = new THREE.Mesh(new THREE.BoxGeometry(0.2, 0.6, 1), new THREE.MeshStandardMaterial({color:0x333333})); leg1.position.x = -1.2;
            const leg2 = new THREE.Mesh(new THREE.BoxGeometry(0.2, 0.6, 1), new THREE.MeshStandardMaterial({color:0x333333})); leg2.position.x = 1.2;
            bench.add(leg1); bench.add(leg2);
            scene.add(bench);
        }

        function createParticles() {
            const geom = new THREE.BufferGeometry();
            const pos = [];
            for(let i=0; i<300; i++) {
                pos.push((Math.random()-0.5)*10, Math.random()*6, (Math.random()-0.5)*100);
            }
            geom.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
            const mat = new THREE.PointsMaterial({color:0xffffff, size:0.05, transparent:true, opacity:0.3});
            const sys = new THREE.Points(geom, mat);
            scene.add(sys);
            return sys;
        }

        // --- GAME LOGIC ---
        let scene, camera, renderer, player, npcGroup=[], keyState={}, gameState='start', resilience=100, currentLevelIndex=0, currentScenarioData, particles;
        const SCENARIOS = {
            easy: { 
                title: "GOSIP KELAS", 
                resilience: 90, 
                phoneChance:0.005, 
                madingContent: "PENGUMUMAN SEKOLAH\n\nBudayakan Verifikasi (Tabayyun) sebelum menyebarkan informasi. Gosip bisa menyakiti perasaan temanmu. Jika mendengar rumor, tanyakan langsung pada yang bersangkutan atau Guru BK.", 
                levels:[
                    { 
                        id:1, 
                        objective:"Cari Sahabat (Tas Hijau)", 
                        targetType:'friend', 
                        dialogStart:"Eh, kamu sudah dengar belum? Anak-anak di kantin lagi ngomongin hal aneh tentang kamu loh.", 
                        choices:[
                            {text:"Kok kamu tega sih?! Katanya sahabat!", resilience:-15, isCorrect:false, outcome:"Sarah: 'Loh, kok kamu marah ke aku? Aku kan cuma kasih tahu. Ya sudah deh.'"}, 
                            {text:"Hah? Gosip apa? Ceritain dong.", resilience:15, isCorrect:true, outcome:"Sarah: 'Katanya kamu curang pas ujian kemarin. Jelas itu nggak bener kan? Ayo kita luruskan.'"}
                        ] 
                    },
                    { 
                        id:2, 
                        objective:"Cek Mading", 
                        targetType:'mading', 
                        dialogStart:"(Dalam hati) Sebaiknya aku cek mading dulu, siapa tahu ada info tentang etika pergaulan.", 
                        choices:[] 
                    }, 
                    { 
                        id:3, 
                        objective:"Ketua Kelas (Tas Biru)", 
                        targetType:'leader', 
                        dialogStart:"Hei, kamu dengar nggak keributan soal gosip itu? Sebagai ketua kelas, harusnya kamu bertindak dong.", 
                        choices:[
                            {text:"Awas ya kalau kamu diam saja!", resilience:-10, isCorrect:false, outcome:"Ketua Kelas: 'Jangan ngancam gitu dong. Aku jadi males bantuin kamu.'"}, 
                            {text:"Bisa tolong bantu aku luruskan fakta?", resilience:10, isCorrect:true, outcome:"Ketua Kelas: 'Tentu, aku tahu kamu anak jujur. Nanti aku sampaikan ke teman-teman.'"}
                        ] 
                    },
                    { 
                        id:4, 
                        objective:"Wali Kelas (Guru)", 
                        targetType:'teacher', 
                        dialogStart:"Selamat siang, Nak. Kenapa wajahmu terlihat murung begitu? Ada masalah?", 
                        choices:[
                            {text:"(Menangis meraung-raung)", resilience:5, isCorrect:true, outcome:"Guru: 'Tenang, tenang dulu. Tarik napas. Ceritakan pelan-pelan ya.'"}, 
                            {text:"Saya difitnah curang ujian, Bu.", resilience:20, isCorrect:true, outcome:"Guru: 'Ibu tahu nilai kamu murni. Bagus kamu lapor. Ibu akan panggil penyebarnya.'"}
                        ] 
                    },
                    { 
                        id:5, 
                        objective:"Pelaku (Tas Merah)", 
                        targetType:'bully', 
                        dialogStart:"Eh, ngapain kamu lihat-lihat? Mau marah gara-gara omonganku tadi?", 
                        choices:[
                            {text:"Maksud lo apa nyebarin hoax?!", resilience:-10, isCorrect:false, outcome:"Pelaku: 'Dih, santai kali. Baperan banget jadi orang.'"}, 
                            {text:"Kenapa kamu bilang begitu?", resilience:15, isCorrect:true, outcome:"Pelaku: 'Eh... anu... aku cuma denger dari orang lain kok. Maaf ya kalau salah.'"}
                        ] 
                    },
                    { 
                        id:6, 
                        objective:"Klarifikasi Mading", 
                        targetType:'mading', 
                        dialogStart:"(Dalam hati) Aku harus menempel poster klarifikasi dan permintaan maaf pelaku di sini.", 
                        choices:[] 
                    },
                    { 
                        id:7, 
                        objective:"Pulang (Gerbang)", 
                        targetType:'goal', 
                        dialogStart:"(Dalam hati) Hari yang melelahkan, tapi aku berhasil menghadapinya dengan dewasa.", 
                        choices:[{text:"Jalan Pulang", resilience:0, isCorrect:true, outcome:"(Kamu melangkah pulang dengan perasaan lega)"}] 
                    }
                ]
            },
            medium: { 
                title: "JEJAK DIGITAL", 
                resilience: 80, 
                phoneChance:0.02, 
                madingContent: "UU ITE & INTERNET SEHAT\n\nMenyebarkan data pribadi atau aib orang lain (Doxing) adalah pelanggaran hukum. Pikir sebelum posting. Jejak digital sulit dihapus. Laporkan Cyberbullying ke helpdesk sekolah.", 
                levels:[
                    { 
                        id:1, 
                        objective:"Teman IT (Abu-abu)", 
                        targetType:'neutral', 
                        dialogStart:"Waduh, aku lihat fotomu yang diedit-edit itu mulai tersebar di grup angkatan. Gimana nih?", 
                        choices:[
                            {text:"Retas balik akun mereka, bro!", resilience:-5, isCorrect:false, outcome:"Teman IT: 'Wah nggak bisa, bro. Itu ilegal. Kita bisa kena masalah hukum.'"}, 
                            {text:"Bantu aku report akunnya ya?", resilience:10, isCorrect:true, outcome:"Teman IT: 'Oke, siap. Kita report massal biar akunnya di-take down.'"}
                        ] 
                    },
                    { 
                        id:2, 
                        objective:"Cek Mading", 
                        targetType:'mading', 
                        dialogStart:"(Dalam hati) Sepertinya ada info tentang hukum internet di mading.", 
                        choices:[] 
                    },
                    { 
                        id:3, 
                        objective:"Bukti Loker (Coklat)", 
                        targetType:'locker', 
                        dialogStart:"(Dalam hati) Ini loker si penyebar foto. Pintunya sedikit terbuka, aku melihat HP-nya di dalam.", 
                        choices:[
                            {text:"Ambil HP-nya dan hapus chat!", resilience:-10, isCorrect:false, outcome:"(Kamu ketahuan menggeledah barang orang lain. Situasi makin rumit)"}, 
                            {text:"Foto layar HP-nya buat bukti.", resilience:10, isCorrect:true, outcome:"(Cekrek! Kamu mendapatkan bukti digital tanpa menyentuh barangnya)"}
                        ] 
                    },
                    { 
                        id:4, 
                        objective:"Area Sinyal (Hitam)", 
                        targetType:'phone_spot', 
                        dialogStart:"(Dalam hati) Sinyal di titik hitam ini paling kuat. Waktunya upload bukti ke website pengaduan.", 
                        choices:[{text:"Upload Bukti Laporan", resilience:15, isCorrect:true, outcome:"(Loading... Laporan terkirim sukses ke server sekolah)"}] 
                    },
                    { 
                        id:5, 
                        objective:"Tenang (Bench)", 
                        targetType:'bench', 
                        dialogStart:"(Dalam hati) Jantungku berdebar kencang. Aku butuh duduk sebentar.", 
                        choices:[
                            {text:"Baca komentar netizen", resilience:-15, isCorrect:false, outcome:"(Komentar jahat membuatmu semakin cemas dan sedih)"}, 
                            {text:"Tarik napas, tutup mata", resilience:15, isCorrect:true, outcome:"(Huuuf... Kamu merasa lebih tenang dan siap menghadapi masalah)"}
                        ] 
                    },
                    { 
                        id:6, 
                        objective:"Lapor BK", 
                        targetType:'counselor', 
                        dialogStart:"Silakan duduk. Ibu sudah menerima notifikasi laporanmu. Ada yang ingin disampaikan?", 
                        choices:[
                            {text:"Pokoknya keluarkan dia, Bu!", resilience:0, isCorrect:true, outcome:"Guru BK: 'Ibu mengerti kemarahanmu. Kami akan proses sesuai aturan.'"}, 
                            {text:"Ini bukti tambahan, Bu.", resilience:20, isCorrect:true, outcome:"Guru BK: 'Bagus sekali kamu punya bukti konkret. Ini memudahkan investigasi.'"}
                        ] 
                    },
                    { 
                        id:7, 
                        objective:"Pulang", 
                        targetType:'goal', 
                        dialogStart:"(Dalam hati) Masalah belum selesai, tapi aku sudah melakukan langkah yang benar.", 
                        choices:[{text:"Pulang ke Rumah", resilience:0, isCorrect:true, outcome:"(Kamu pulang dengan kepala tegak)"}] 
                    }
                ]
            },
            hard: { 
                title: "TEROR PULANG", 
                resilience: 70, 
                phoneChance:0.04, 
                madingContent: "DARURAT SEKOLAH\n\nJika merasa diikuti atau diancam saat jam pulang:\n1. Jangan keluar area sekolah sendirian.\n2. Tunggu di Pos Satpam.\n3. Hubungi Orang Tua/Wali segera.", 
                levels:[
                    { 
                        id:1, 
                        objective:"Gerbang Belakang", 
                        targetType:'back_gate', 
                        dialogStart:"(Dalam hati) Gerbang depan penuh anak-anak yang mengancamku. Coba lewat belakang...", 
                        choices:[{text:"Cek Gembok", resilience:0, isCorrect:true, outcome:"(Sial! Gemboknya karatan dan terkunci rapat. Tidak bisa lewat sini)"}] 
                    },
                    { 
                        id:2, 
                        objective:"Satpam (Biru Tua)", 
                        targetType:'security', 
                        dialogStart:"Ada apa dek? Kok mondar-mandir gelisah begitu di jam pulang?", 
                        choices:[
                            {text:"Nggak ada apa-apa kok, Pak.", resilience:-20, isCorrect:false, outcome:"Satpam: 'Ya sudah kalau gitu, hati-hati ya.' (Kamu sendirian lagi)"}, 
                            {text:"Pak, ada yang nungguin saya di depan.", resilience:15, isCorrect:true, outcome:"Satpam: 'Waduh, preman sekolah ya? Sini, aman di pos Bapak dulu.'"}
                        ] 
                    },
                    { 
                        id:3, 
                        objective:"Sembunyi Perpus (Ungu)", 
                        targetType:'librarian', 
                        dialogStart:"Sstt.. Perpustakaan sudah mau tutup. Kamu mau ngapain?", 
                        choices:[{text:"Izin sembunyi sebentar, Bu.", resilience:10, isCorrect:true, outcome:"Pustakawan: 'Oh, ada yang gangguin ya? Masuk dulu, kunci pintunya.'"}] 
                    },
                    { 
                        id:4, 
                        objective:"Cari Sinyal Hitam", 
                        targetType:'phone_spot', 
                        dialogStart:"(Dalam hati) Aku harus menelpon Ayah. Sinyal di sini bagus.", 
                        choices:[
                            {text:"Bilang aku ekskul tambahan.", resilience:-20, isCorrect:false, outcome:"(Ayah: 'Oh oke, pulangnya jangan malam-malam.' Kamu terjebak!)"}, 
                            {text:"Yah, tolong jemput, aku takut.", resilience:20, isCorrect:true, outcome:"(Ayah: 'Ayah berangkat sekarang! Tunggu di dalam gerbang!')"}
                        ] 
                    },
                    { 
                        id:5, 
                        objective:"Lapor Kepsek", 
                        targetType:'principal', 
                        dialogStart:"Bapak lihat dari CCTV kamu tampak ketakutan. Siapa yang mengancammu?", 
                        choices:[{text:"Geng motor sekolah sebelah, Pak.", resilience:15, isCorrect:true, outcome:"Kepsek: 'Bapak akan koordinasi dengan polisi patroli segera.'"}] 
                    },
                    { 
                        id:6, 
                        objective:"Tunggu Satpam", 
                        targetType:'security', 
                        dialogStart:"Ayahmu sudah di jalan dek. Tunggu di sini sampai mobilnya kelihatan ya.", 
                        choices:[{text:"Siap Pak, makasih.", resilience:5, isCorrect:true, outcome:"(Kamu menunggu dengan waspada di balik pos satpam)"}] 
                    },
                    { 
                        id:7, 
                        objective:"Lari ke Ruang Depan", 
                        targetType:'front_gate', 
                        dialogStart:"(Klakson Mobil Berbunyi) Itu mobil Ayah di Ruang Depan! Cepat lari!", 
                        choices:[{text:"Lari ke Mobil!", resilience:0, isCorrect:true, outcome:"(Kamu masuk mobil dan membanting pintu. Selamat!)"}] 
                    }
                ]
            }
        };

        const COLORS = { friend:0x4caf50, teacher:0xffeb3b, counselor:0xb91c1c, security:0x002f6c, principal:0xffffff, neutral:0x94a3b8, player:0xff6b6b, leader:0x3b82f6, bully:0xef4444, locker:0x8d6e63, librarian: 0x8e44ad };

        function init() {
            scene = new THREE.Scene(); scene.background = new THREE.Color(0x0f172a); scene.fog = new THREE.Fog(0x0f172a, 10, 50);
            camera = new THREE.PerspectiveCamera(60, window.innerWidth/window.innerHeight, 0.1, 1000);
            renderer = new THREE.WebGLRenderer({antialias:true}); renderer.setSize(window.innerWidth, window.innerHeight);
            renderer.shadowMap.enabled = true;
            document.getElementById('game-container').appendChild(renderer.domElement);
            const hemi = new THREE.HemisphereLight(0xffffff, 0x444444, 0.5); scene.add(hemi);
            const dir = new THREE.DirectionalLight(0xffffff, 0.6); dir.position.set(10, 30, 10); dir.castShadow = true; scene.add(dir);
            createMap(); createPlayer(); particles = createParticles();
            document.getElementById('card-easy').addEventListener('click', ()=>startGame('easy'));
            document.getElementById('card-medium').addEventListener('click', ()=>startGame('medium'));
            document.getElementById('card-hard').addEventListener('click', ()=>startGame('hard'));
            window.addEventListener('resize', onResize);
            document.addEventListener('keydown', e => { keyState[e.code]=true; if(e.code==='Space'||e.code==='KeyE') handleInput(e.code); });
            document.addEventListener('keyup', e => keyState[e.code]=false);
            setupMobileControls();
            animate();
        }

        function setupMobileControls() {
            const btns = document.querySelectorAll('.dpad-btn, .action-btn');
            btns.forEach(btn => {
                const key = btn.getAttribute('data-key');
                btn.addEventListener('touchstart', (e) => { 
                    e.preventDefault(); 
                    keyState[key] = true; 
                    if(key === 'KeyE' || key === 'Space') handleInput(key);
                });
                btn.addEventListener('touchend', (e) => { 
                    e.preventDefault(); 
                    keyState[key] = false; 
                });
            });
        }

        function createPlayer() {
            player = createCharacterModel(COLORS.player, 'player');
            player.position.set(0, 0, 48); player.rotation.y = Math.PI;
            scene.add(player);
        }

        function startGame(key) {
            currentScenarioData = SCENARIOS[key]; currentLevelIndex = 0; resilience = currentScenarioData.resilience;
            
            // Clear only dynamic NPCs, keep static triggers separate conceptually
            npcGroup.forEach(n => scene.remove(n)); 
            npcGroup = [];

            // Define interaction triggers (invisible boxes)
            const triggers = [
                {type:'goal', pos:{x:0, z:-48}, size:{x:12, z:6}}, 
                {type:'front_gate', pos:{x:0, z:-42}, size:{x:12, z:6}}, // Trigger Front Gate (Lobby) dipindah ke depan (-42)
                {type:'back_gate', pos:{x:0, z:52}, size:{x:10, z:2}},
                {type:'mading', pos:{x:-4, z:0}, size:{x:8, z:8}}, 
                {type:'locker', pos:{x:-6, z:-10}, size:{x:2.5, z:2.5}}, 
                {type:'phone_spot', pos:{x:6, z:40}, size:{x:4, z:4}},    
                {type:'bench', pos:{x:6, z:20}, size:{x:4, z:2}}
            ];

            triggers.forEach(t => {
                const mesh = new THREE.Mesh(new THREE.BoxGeometry(t.size.x, 5, t.size.z), new THREE.MeshBasicMaterial({visible:false}));
                mesh.position.set(t.pos.x, 2.5, t.pos.z); 
                mesh.userData = { type: t.type, size: t.size }; // STORE SIZE HERE
                npcGroup.push(mesh); scene.add(mesh);
            });

            // Add dynamic NPCs
            const levels = currentScenarioData.levels;
            const staticTypes = ['goal', 'locker', 'phone_spot', 'bench', 'mading', 'back_gate', 'front_gate'];
            levels.forEach(lvl => {
                if(!staticTypes.includes(lvl.targetType)) {
                    let z = (Math.random()*60) - 30; let x = Math.random()>0.5 ? 3.5 : -3.5;
                    let c = COLORS[lvl.targetType] || 0xff00ff; createNPC(x, 0, z, c, lvl.targetType);
                }
            });
            for(let i=0; i<3; i++) createNPC(Math.random()>0.5?4:-4, 0, (Math.random()*60)-30, 0x64748b, 'distraction');
            
            player.position.set(0, 0, 48); player.rotation.y = Math.PI;
            document.querySelector('.overlay-screen').style.display='none';
            document.getElementById('start-screen').style.display='none';
            document.getElementById('scenario-title').innerText = currentScenarioData.title;
            loadLevel(0);
        }

        function createNPC(x, y, z, c, t) {
            const n = createCharacterModel(c, t); n.position.set(x,y,z); n.userData={type:t};
            n.rotation.y = Math.random()*Math.PI*2; scene.add(n); npcGroup.push(n);
        }

        function loadLevel(i) {
            gameState = 'playing';
            const l = currentScenarioData.levels[i];
            document.getElementById('level-indicator').innerText = "LEVEL " + (i+1);
            document.getElementById('mission-text').innerText = l.objective;
            const toast = document.getElementById('level-toast');
            toast.innerText = "Misi Baru: " + l.objective; toast.style.display = 'block';
            setTimeout(()=>toast.style.display='none', 3000);
            setTimeout(()=>openDialog("PIKIRANMU", l.dialogStart, null), 800);
        }

        let phoneRinging = false;

        function updateMovement() {
            if(gameState !== 'playing') { animateChar(player, false); return; }
            let dx=0, dz=0, move=false, s=0.15;
            if(keyState['KeyW'] || keyState['ArrowUp']) { dz = -s; move=true; }
            if(keyState['KeyS'] || keyState['ArrowDown']) { dz = s; move=true; }
            if(keyState['KeyA'] || keyState['ArrowLeft']) { dx = -s; move=true; }
            if(keyState['KeyD'] || keyState['ArrowRight']) { dx = s; move=true; }
            if(move) {
                const next = player.position.clone(); next.x+=dx; next.z+=dz;
                if(!checkColl(next)) { player.position.x+=dx; player.position.z+=dz; }
                player.rotation.y = Math.atan2(dx, dz);
                animateChar(player, true);
            } else animateChar(player, false);
            camera.position.lerp(new THREE.Vector3(player.position.x, 9, player.position.z+12), 0.1);
            camera.lookAt(player.position);
        }

        function animateChar(c, m) {
            const t = Date.now()*0.012;
            if(m) {
                c.userData.lLeg.rotation.x = Math.sin(t)*0.6; c.userData.rLeg.rotation.x = Math.sin(t+Math.PI)*0.6;
                c.userData.lArm.rotation.x = Math.sin(t+Math.PI)*0.6; c.userData.rArm.rotation.x = Math.sin(t)*0.6;
                c.position.y = Math.abs(Math.sin(t*2))*0.06;
                if(c===player && Math.sin(t)>0.9) AudioSys.play('step');
            } else {
                c.userData.lLeg.rotation.x=0; c.userData.rLeg.rotation.x=0;
                c.userData.lArm.rotation.x=0; c.userData.rArm.rotation.x=0;
                c.position.y=0;
            }
        }

        function checkColl(p) {
            if(p.x>6.5 || p.x<-6.5 || p.z>55 || p.z<-55) return true;
            for(let n of npcGroup) {
                if(!['goal','back_gate','mading','locker','phone_spot','bench','front_gate'].includes(n.userData.type)) {
                     if(p.distanceTo(n.position) < 1.0) return true;
                }
            }
            for(let w of walls) {
                const dx = Math.abs(p.x - w.position.x); const dz = Math.abs(p.z - w.position.z);
                if(dx < 1.2 && dz < 1.2) return true; 
            }
            return false;
        }

        function handlePhoneIgnore() {
            phoneRinging = false;
            document.getElementById('phone-container').classList.remove('shake');
            document.getElementById('phone-notif').style.display = 'none';
            document.getElementById('phone-status').innerText = "Standby";
            resilience = Math.min(100, resilience + 5);
            updateUI();
            document.getElementById('action-prompt').style.display = 'none';
        }

        function checkInteractions(exec) {
            if(gameState!=='playing') return;
            
            const lvl = currentScenarioData.levels[currentLevelIndex];
            let candidates = [];

            // 1. Scan all objects
            npcGroup.forEach(n => {
                let dist = player.position.distanceTo(n.position);
                let isCandidate = false;

                // Static Objects Logic (Box collision)
                if(['goal','back_gate','mading','locker','phone_spot','bench','front_gate'].includes(n.userData.type)) {
                    // Use stored size or default
                    let sx = n.userData.size ? n.userData.size.x / 2 : 2; 
                    let sz = n.userData.size ? n.userData.size.z / 2 : 2;
                    
                    // Check if inside box + small buffer
                    let dx = Math.abs(player.position.x - n.position.x);
                    let dz = Math.abs(player.position.z - n.position.z);
                    
                    if (dx < sx + 0.5 && dz < sz + 0.5) {
                        dist = 0; // Inside area
                        isCandidate = true;
                    } else if (dx < sx + 1.5 && dz < sz + 1.5) {
                         dist = Math.max(dx-sx, dz-sz); // Close to area
                         isCandidate = true;
                    }
                } 
                // Character Logic (Radial distance)
                else {
                    if (dist < 2.5) { // Reduced from 4.0 to 2.5 for precision
                        isCandidate = true;
                    }
                }

                if (isCandidate) {
                    candidates.push({ node: n, dist: dist });
                }
            });

            if (candidates.length === 0) {
                document.getElementById('action-prompt').style.display='none';
                return;
            }

            // 2. Sort Candidates
            // Priority: Is Objective Target > Distance
            candidates.sort((a, b) => {
                const aIsTarget = a.node.userData.type === lvl.targetType;
                const bIsTarget = b.node.userData.type === lvl.targetType;
                
                if (aIsTarget && !bIsTarget) return -1;
                if (!aIsTarget && bIsTarget) return 1;
                return a.dist - b.dist;
            });

            const closest = candidates[0].node;

            // 3. Update UI Text based on target
            const promptBtn = document.getElementById('action-prompt');
            let label = "INTERAKSI";
            
            // Determine label text
            if (closest.userData.type === lvl.targetType) {
                label = "MISI: " + (mapTypeToLabel(closest.userData.type)); 
            } else {
                label = mapTypeToLabel(closest.userData.type);
            }
            
            promptBtn.innerText = "TEKAN: " + label;
            promptBtn.style.display = 'block';

            // 4. Execution logic
            if(exec) {
                if(closest.userData.type === lvl.targetType) {
                    AudioSys.play('interact');
                    if (closest.userData.type === 'mading') {
                        showMadingView();
                    } else {
                        const choices = [...lvl.choices];
                        let speakerName = "TEMAN";
                        if(lvl.targetType === 'leader') speakerName = "KETUA KELAS";
                        else if(lvl.targetType === 'teacher') speakerName = "GURU WALI KELAS";
                        else if(lvl.targetType === 'counselor') speakerName = "GURU BK";
                        else if(lvl.targetType === 'principal') speakerName = "KEPALA SEKOLAH";
                        else if(lvl.targetType === 'security') speakerName = "PAK SATPAM";
                        else if(lvl.targetType === 'bully') speakerName = "PELAKU";
                        else if(lvl.targetType === 'librarian') speakerName = "PUSTAKAWAN";
                        else if(['locker', 'phone_spot', 'bench', 'goal', 'back_gate', 'front_gate'].includes(lvl.targetType)) speakerName = "PIKIRANMU";
                        
                        openDialog(speakerName, lvl.dialogStart, choices);
                    }
                } else if(closest.userData.type === 'distraction') {
                    AudioSys.play('tingtong'); resilience-=5; updateUI();
                    openDialog("SISWA LAIN", "Duh, maaf ya aku lagi buru-buru mau ke toilet.", null);
                } else if (closest.userData.type === 'back_gate' && lvl.targetType !== 'back_gate') {
                        openDialog("GERBANG BELAKANG", "Gerbang ini dikunci rantai besar. Tidak bisa lewat sini.", null);
                } else if (closest.userData.type === 'mading' && lvl.targetType !== 'mading') {
                        showMadingView();
                }
            } 
        }

        function mapTypeToLabel(type) {
            const dict = {
                'friend': 'TEMAN', 'leader': 'KETUA KELAS', 'teacher': 'GURU', 'bully': 'SISWA',
                'mading': 'MADING', 'locker': 'LOKER', 'phone_spot': 'SINYAL', 'bench': 'KURSI',
                'security': 'SATPAM', 'back_gate': 'GERBANG', 'goal': 'MOBIL/GERBANG', 
                'distraction': 'SISWA LAIN', 'librarian': 'PUSTAKAWAN', 'counselor': 'GURU BK',
                'principal': 'KEPSEK', 'neutral': 'TEMAN IT', 'front_gate': 'RUANG DEPAN'
            };
            return dict[type] || 'AKSI';
        }

        function showMadingView() {
            gameState = 'mading';
            document.getElementById('mading-content').innerText = currentScenarioData.madingContent;
            document.getElementById('mading-view').classList.add('active');
            document.getElementById('mading-view').style.display = 'block';
            document.getElementById('action-prompt').style.display = 'none';
        }

        function closeMading() {
            document.getElementById('mading-view').classList.remove('active');
            document.getElementById('mading-view').style.display = 'none';
            const lvl = currentScenarioData.levels[currentLevelIndex];
            if (lvl.targetType === 'mading') {
                 resilience = Math.min(100, Math.max(0, resilience + 10));
                 updateUI();
                 AudioSys.play('success');
                 openDialog("PIKIRANMU", "Informasi ini sangat berguna. Aku jadi lebih paham aturannya.", null);
                 document.getElementById('dialog-box').userData.complete = true;
            } else {
                gameState = 'playing';
            }
        }

        let typeWriterInterval;

        function openDialog(spk, txt, ch) {
            gameState='dialog';
            const b = document.getElementById('dialog-box');
            document.getElementById('dialog-speaker').innerText=spk;
            const txtElem = document.getElementById('dialog-text');
            txtElem.innerText = ""; 
            
            // Set Color based on speaker
            let color = '#4ade80'; // Default Green
            if(spk.includes('SISWA LAIN') || spk.includes('PELAKU')) color = '#ef4444';
            if(spk.includes('GURU') || spk.includes('SATPAM') || spk.includes('KEPALA')) color = '#facc15';
            if(spk.includes('PIKIRANMU')) color = '#60a5fa'; // Blue for thoughts

            document.getElementById('dialog-speaker').style.color = color;
            document.getElementById('dialog-icon').style.backgroundColor = color;
            b.style.borderLeftColor = color;

            const c = document.getElementById('choice-container'); c.innerHTML='';
            b.userData={}; // Reset userData at start of dialog to prevent race condition

            let i = 0;
            clearInterval(typeWriterInterval);
            
            typeWriterInterval = setInterval(() => {
                if (i < txt.length) {
                    txtElem.innerHTML += txt.charAt(i);
                    i++;
                    if (i % 3 === 0) AudioSys.play('typewriter');
                } else {
                    clearInterval(typeWriterInterval);
                    if(ch && ch.length > 0) {
                        ch.forEach((x, idx) => {
                            const btn = document.createElement('div'); btn.className='choice-btn';
                            btn.innerHTML = `<span class="choice-marker">▶</span> ${x.text}`;
                            btn.style.animationDelay = `${idx * 0.1}s`; 
                            btn.style.display = 'flex'; 
                            btn.onclick = (e) => {
                                e.stopPropagation();
                                resilience = Math.min(100, Math.max(0, resilience+x.resilience));
                                updateUI();
                                if(x.isCorrect) AudioSys.play('success'); else AudioSys.play('tingtong');
                                // Recursive call for outcome but treat as info (no choices)
                                openDialog(x.isCorrect ? "RESPON" : "RESPON", x.outcome, null); 
                                b.userData.complete = x.isCorrect;
                            };
                            c.appendChild(btn);
                        });
                        document.getElementById('dialog-hint').style.display='none';
                    } else {
                        document.getElementById('dialog-hint').style.display='block';
                        b.userData.isInfo=true;
                    }
                }
            }, 25);

            b.style.display='block';
            document.getElementById('action-prompt').style.display='none';
        }

        function closeDialog() {
            const b = document.getElementById('dialog-box'); 
            b.style.display='none';
            if(b.userData.complete) {
                currentLevelIndex++;
                if(currentLevelIndex < currentScenarioData.levels.length) {
                    loadLevel(currentLevelIndex);
                } else {
                    endGame();
                }
            } else gameState='playing';
        }

        function endGame() {
            gameState='end';
            const scr = document.getElementById('final-screen');
            const gr = document.getElementById('final-grade');
            const msg = document.getElementById('final-msg');
            let g='C';
            if(resilience > 80) g='A'; else if(resilience > 50) g='B';
            gr.innerText=g;
            if(g==='A') msg.innerText="Luar biasa! Kamu menangani masalah dengan sangat dewasa.";
            else if(g==='B') msg.innerText="Bagus, tapi jangan ragu untuk mencari bantuan lebih cepat.";
            else msg.innerText="Kamu selamat, tapi cobalah untuk lebih tenang lain kali.";
            scr.style.display='flex';
        }

        function updateUI() {
            document.getElementById('resilience-bar').style.width = resilience+'%';
            if(resilience<=0) endGame();
        }

        function handleInput(c) {
            AudioSys.init();
            if(gameState==='dialog') {
                const b = document.getElementById('dialog-box');
                if(b.userData.isInfo && (c === 'Space' || c === 'Click')) closeDialog();
            } else if(gameState==='playing') {
                if(c==='KeyE') checkInteractions(true);
                if(c==='Space' && phoneRinging) handlePhoneIgnore();
            }
        }

        function animate() {
            requestAnimationFrame(animate);
            if(gameState==='playing') {
                updateMovement(); checkInteractions(false);
                if(particles) particles.rotation.y += 0.0005;
                if(!phoneRinging && Math.random() < currentScenarioData.phoneChance) {
                    phoneRinging=true; AudioSys.play('tingtong');
                    document.getElementById('phone-notif').style.display='block';
                    document.getElementById('phone-status').innerText = "ABAIKAN (SPASI)";
                }
                if(phoneRinging) { resilience-=0.05; updateUI(); }
            }
            renderer.render(scene, camera);
        }

        function onResize() {
            camera.aspect=window.innerWidth/window.innerHeight; camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        }

        init();
    </script>
</body>
</html>
