html_v6 = r'''<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SINHHOCTHAYDONG - Trò Chơi Tương Tác Sinh Học Thầy Đồng</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js"></script>
    <style>
        :root {
            --primary: #15803d;
            --primary-dark: #166534;
            --card: #ffffff;
            --text: #1e293b;
            --opt-a: #ef4444;
            --opt-b: #3b82f6;
            --opt-c: #f59e0b;
            --opt-d: #10b981;
        }
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        body { background: linear-gradient(135deg, #dcfce7 0%, #bbf7d0 100%); color: var(--text); min-height: 100vh; display: flex; flex-direction: column; align-items: center; padding: 20px; }
        .container { width: 100%; max-width: 1000px; background: var(--card); border-radius: 20px; box-shadow: 0 15px 35px rgba(21, 128, 61, 0.15); padding: 30px; }
        header { text-align: center; margin-bottom: 22px; border-bottom: 2px solid #e2e8f0; padding-bottom: 14px; }
        header h1 { color: var(--primary-dark); font-size: 2.2rem; text-transform: uppercase; letter-spacing: 1.5px; }
        header p { color: #475569; margin-top: 6px; font-size: 1.02rem; font-weight: 500; }
        .setup-section { display: flex; flex-direction: column; gap: 16px; }
        .guide-note { background: #fefce8; border: 1px solid #fef08a; color: #854d0e; padding: 14px; border-radius: 12px; font-size: 0.94rem; line-height: 1.6; }
        .upload-box { border: 3px dashed #4ade80; background: #f0fdf4; border-radius: 15px; padding: 26px 20px; text-align: center; cursor: pointer; transition: all 0.25s; display: block; }
        .upload-box:hover { background: #dcfce7; border-color: var(--primary); }
        .upload-box input[type="file"] { display: none; }
        .upload-icon { font-size: 2.6rem; margin-bottom: 6px; }
        .status-bar { display: none; padding: 11px 15px; border-radius: 10px; font-size: 0.95rem; line-height: 1.5; white-space: pre-wrap; background: #eff6ff; border: 1px solid #bfdbfe; color: #1e3a8a; }
        .status-bar.error { background: #fef2f2; border-color: #fecaca; color: #991b1b; }
        .status-bar.success { background: #f0fdf4; border-color: #bbf7d0; color: #166534; }
        .settings-row { display: flex; gap: 14px; flex-wrap: wrap; justify-content: center; align-items: center; background: #f8fafc; border: 1px solid #e2e8f0; padding: 13px 16px; border-radius: 12px; font-size: 0.95rem; }
        .settings-row label { display: inline-flex; align-items: center; gap: 7px; cursor: pointer; font-weight: 500; color: #334155; }
        .num-setting { display: inline-flex; align-items: center; gap: 6px; background: #fff; border: 1px solid #cbd5e1; padding: 5px 10px; border-radius: 10px; font-weight: 600; color: #1e293b; }
        .num-setting input[type="number"] { width: 58px; padding: 3px 6px; border: 1px solid #94a3b8; border-radius: 6px; font-size: 0.96rem; font-weight: bold; text-align: center; color: var(--primary-dark); }
        .step-btn { background: #e2e8f0; border: none; width: 26px; height: 26px; border-radius: 6px; font-weight: bold; font-size: 1rem; cursor: pointer; display: inline-flex; align-items: center; justify-content: center; color: #1e293b; }
        .step-btn:hover { background: #cbd5e1; }
        .sound-box { background: #f8fafc; border: 1px solid #cbd5e1; border-radius: 14px; padding: 16px; }
        .sound-box h3 { color: var(--primary-dark); font-size: 1.06rem; margin-bottom: 12px; }
        .sound-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
        @media (max-width: 768px) { .sound-grid { grid-template-columns: 1fr; } }
        .sound-card { background: #fff; border: 1px solid #e2e8f0; border-radius: 12px; padding: 12px; display: flex; flex-direction: column; gap: 8px; }
        .sound-card-title { font-weight: 700; color: #1e293b; font-size: 0.98rem; }
        .sound-controls { display: flex; gap: 8px; align-items: center; }
        .sound-controls select { flex: 1; padding: 8px 10px; border: 1px solid #cbd5e1; border-radius: 8px; font-size: 0.94rem; background: #fff; color: #1e293b; }
        .pack-box { background: #f8fafc; border: 1px solid #cbd5e1; border-radius: 14px; padding: 16px; }
        .pack-box h3 { color: var(--primary-dark); font-size: 1.08rem; margin-bottom: 10px; display: flex; align-items: center; gap: 8px; }
        .pack-save-row { display: flex; gap: 10px; flex-wrap: wrap; margin-bottom: 12px; }
        .pack-save-row input[type="text"] { flex: 1; min-width: 200px; padding: 10px 12px; border: 1px solid #cbd5e1; border-radius: 10px; font-size: 0.98rem; }
        .pack-list { display: flex; flex-direction: column; gap: 8px; max-height: 220px; overflow-y: auto; }
        .pack-item { display: flex; justify-content: space-between; align-items: center; gap: 10px; flex-wrap: wrap; background: #fff; border: 1px solid #e2e8f0; border-left: 4px solid var(--primary); padding: 10px 12px; border-radius: 10px; }
        .pack-info { font-size: 0.96rem; color: #1e293b; }
        .pack-info small { color: #64748b; display: block; font-size: 0.85rem; }
        .pack-actions { display: flex; gap: 6px; }
        .empty-pack { color: #64748b; font-size: 0.93rem; font-style: italic; padding: 6px 2px; }
        .btn { background: var(--primary); color: white; border: none; padding: 12px 22px; font-size: 1.02rem; font-weight: bold; border-radius: 12px; cursor: pointer; display: inline-flex; align-items: center; justify-content: center; gap: 6px; }
        .btn:hover { background: var(--primary-dark); }
        .btn-success { background: #059669; }
        .btn-secondary { background: #475569; }
        .btn-danger { background: #dc2626; }
        .btn-danger:hover { background: #b91c1c; }
        .btn-sm { padding: 7px 12px; font-size: 0.88rem; border-radius: 8px; }
        .preview-list { max-height: 300px; overflow-y: auto; border: 1px solid #cbd5e1; border-radius: 12px; padding: 14px; background: #f8fafc; display: none; }
        .preview-item { background: white; padding: 11px 14px; border-radius: 8px; margin-bottom: 8px; border-left: 4px solid var(--primary); }
        .preview-item.warn-item { border-left-color: #f59e0b; background: #fffbeb; }
        .correct-tag { color: #059669; font-weight: bold; background: #d1fae5; padding: 2px 8px; border-radius: 4px; font-size: 0.9rem; }
        .warn-tag { color: #b45309; font-weight: bold; background: #fef3c7; padding: 2px 8px; border-radius: 4px; font-size: 0.83rem; margin-left: 8px; }
        .game-section { display: none; }
        .game-header { display: flex; justify-content: space-between; align-items: center; background: #f1f5f9; padding: 13px 18px; border-radius: 12px; margin-bottom: 20px; font-size: 1.12rem; font-weight: bold; flex-wrap: wrap; gap: 10px; }
        .timer-wrap { display: inline-flex; align-items: center; gap: 6px; }
        .timer { background: #fee2e2; color: #dc2626; padding: 6px 15px; border-radius: 20px; font-size: 1.25rem; transition: transform 0.15s; }
        .timer.urgent { animation: pulse 0.6s infinite alternate; background: #dc2626; color: #fff; }
        @keyframes pulse { from { transform: scale(1); } to { transform: scale(1.08); } }
        .question-box { background: #14532d; color: white; padding: 28px 22px; border-radius: 16px; font-size: 1.5rem; line-height: 1.5; margin-bottom: 20px; text-align: center; }
        .options-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
        @media (max-width: 768px) { .options-grid { grid-template-columns: 1fr; } }
        .option-btn { padding: 18px 20px; border: none; border-radius: 16px; color: white; font-size: 1.2rem; font-weight: bold; text-align: left; cursor: pointer; display: flex; align-items: center; gap: 13px; box-shadow: 0 5px 0 rgba(0,0,0,0.15); }
        .option-btn:disabled { cursor: default; opacity: 0.72; }
        .opt-0 { background: var(--opt-a); } .opt-1 { background: var(--opt-b); } .opt-2 { background: var(--opt-c); } .opt-3 { background: var(--opt-d); }
        .opt-letter { background: rgba(255,255,255,0.25); width: 40px; height: 40px; border-radius: 50%; display: flex; align-items: center; justify-content: center; flex-shrink: 0; }
        .option-btn.correct-ans { background: #16a34a !important; opacity: 1 !important; border: 4px solid #bbf7d0; }
        .option-btn.wrong-ans { background: #475569 !important; opacity: 0.5 !important; }
        .game-controls { margin-top: 20px; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px; }
        .auto-next-hint { color: #15803d; font-weight: 600; font-size: 0.96rem; }
        .result-section { display: none; text-align: center; padding: 28px 10px; }
        .score-circle { width: 155px; height: 155px; border-radius: 50%; background: var(--primary); color: white; display: flex; flex-direction: column; align-items: center; justify-content: center; margin: 18px auto; font-size: 2.4rem; font-weight: bold; }
        .score-circle span { font-size: 0.98rem; font-weight: normal; }
    </style>
</head>
<body>
<div class="container">
    <header>
        <h1>🧬 SINHHOCTHAYDONG</h1>
        <p>Hệ thống trò chơi trắc nghiệm tương tác - Sinh học Thầy Đồng</p>
    </header>

    <div id="setupScreen" class="setup-section">
        <div class="guide-note">
            <strong>📌 Quy chuẩn file Word (.docx):</strong><br>
            • Gõ tay chữ <b>Câu 1:</b>, <b>Câu 2.</b> hoặc <b>1.</b> (không dùng đánh số tự động Auto Numbering của Word).<br>
            • Đáp án bắt đầu bằng <b>A.</b>, <b>B.</b>, <b>C.</b>, <b>D.</b> (hỗ trợ cả Tab, Enter, Shift+Enter).<br>
            • <b>Đáp án đúng:</b> Gạch chân (<u>U</u>), hoặc tô màu chữ khác đen, hoặc bôi đậm duy nhất đáp án đúng.
        </div>

        <label class="upload-box" for="wordInput">
            <div class="upload-icon">📄</div>
            <h3>Bấm vào đây để chọn file đề Word (.docx)</h3>
            <p style="color: #64748b; margin-top: 5px;">Đọc trực tiếp file .docx trên trình duyệt</p>
            <input type="file" id="wordInput" accept=".docx">
        </label>

        <div id="statusBar" class="status-bar"></div>

        <!-- KHO LƯU GÓI CÂU HỎI -->
        <div class="pack-box">
            <h3>📚 Kho lưu gói câu hỏi (lưu trên trình duyệt)</h3>
            <div class="pack-save-row">
                <input type="text" id="packNameInput" placeholder="Đặt tên gói (ví dụ: Bài 3 - Tế bào, Bài 4 - Mô...)">
                <button type="button" class="btn btn-sm" onclick="saveCurrentPack()">💾 Lưu gói hiện tại</button>
            </div>
            <div id="packList" class="pack-list"></div>
        </div>

        <!-- CÀI ĐẶT THỜI GIAN & TỰ CHUYỂN CÂU -->
        <div class="settings-row">
            <div class="num-setting" title="Thời gian đếm ngược mỗi câu (5 - 120 giây)">
                ⏱️ Thời gian/câu:
                <button type="button" class="step-btn" onclick="adjustStep('timePerQuestionInput', -5, 5, 120)">−</button>
                <input type="number" id="timePerQuestionInput" value="20" min="5" max="120" step="1">
                <span>giây</span>
                <button type="button" class="step-btn" onclick="adjustStep('timePerQuestionInput', 5, 5, 120)">+</button>
            </div>

            <div class="num-setting" title="Thời gian chờ trước khi tự chuyển câu (1 - 15 giây)">
                ⏩ Tự chuyển sau:
                <button type="button" class="step-btn" onclick="adjustStep('autoNextSecInput', -0.5, 1, 15)">−</button>
                <input type="number" id="autoNextSecInput" value="2.5" min="1" max="15" step="0.5">
                <span>giây</span>
                <button type="button" class="step-btn" onclick="adjustStep('autoNextSecInput', 0.5, 1, 15)">+</button>
            </div>

            <label><input type="checkbox" id="autoNextEnabled" checked> Bật tự chuyển câu</label>
            <label><input type="checkbox" id="shuffleQuestions"> 🔀 Trộn câu hỏi</label>
            <label><input type="checkbox" id="shuffleOptions" checked> 🎲 Trộn đáp án</label>
            <label><input type="checkbox" id="soundEnabled" checked> 🔊 Âm thanh</label>
        </div>

        <!-- DANH MỤC CHỌN & NGHE THỬ ÂM THANH ĐÚNG / SAI -->
        <div class="sound-box">
            <h3>🎵 Danh mục chọn & nghe thử âm thanh Đúng / Sai</h3>
            <div class="sound-grid">
                <div class="sound-card">
                    <div class="sound-card-title">✅ Âm thanh trả lời ĐÚNG</div>
                    <div class="sound-controls">
                        <select id="correctSoundSelect" onchange="saveSoundPrefs()">
                            <option value="fanfare" selected>1. Fanfare chiến thắng + Chuông (Khuyên dùng)</option>
                            <option value="levelup">2. Vút lên Level-Up trò chơi</option>
                            <option value="dingding">3. Ting-Ting đôi vui tươi</option>
                            <option value="applause">4. Hợp âm vinh quang (Chord)</option>
                        </select>
                        <button type="button" class="btn btn-success btn-sm" onclick="testSelectedSound('correct')">▶ Nghe thử</button>
                    </div>
                </div>

                <div class="sound-card">
                    <div class="sound-card-title">❌ Âm thanh trả lời SAI</div>
                    <div class="sound-controls">
                        <select id="wrongSoundSelect" onchange="saveSoundPrefs()">
                            <option value="gameshow" selected>1. Buzzer gameshow gọn (Khuyên dùng)</option>
                            <option value="wahwah">2. Wah-wah hài hước (Ồ ôi...)</option>
                            <option value="bonk">3. Bonk trầm nhẹ (Dự giờ êm tai)</option>
                            <option value="custom_wav">4. File wrong.wav (nếu có trên GitHub)</option>
                        </select>
                        <button type="button" class="btn btn-danger btn-sm" onclick="testSelectedSound('wrong')">▶ Nghe thử</button>
                    </div>
                </div>
            </div>
        </div>

        <div style="display: flex; gap: 12px; justify-content: center; flex-wrap: wrap;">
            <button type="button" class="btn btn-secondary" onclick="loadSampleQuestions()">🎲 Dùng thử 5 câu mẫu</button>
            <button type="button" id="startBtn" class="btn btn-success" style="display: none;" onclick="startGame()">🚀 BẮT ĐẦU (<span id="qCount">0</span> câu)</button>
        </div>

        <div id="previewContainer" class="preview-list"></div>
    </div>

    <div id="gameScreen" class="game-section">
        <div class="game-header">
            <div>Câu <span id="currentIdx">1</span> / <span id="totalIdx">10</span></div>
            <div class="timer-wrap">
                <button type="button" class="btn btn-secondary btn-sm" onclick="adjustLiveTime(-5)" title="Giảm 5 giây">−5s</button>
                <div class="timer" id="timerBadge">⏱️ <span id="timeLeft">20</span>s</div>
                <button type="button" class="btn btn-secondary btn-sm" onclick="adjustLiveTime(5)" title="Cộng thêm 5 giây">+5s</button>
            </div>
            <div>Điểm: <span id="scoreDisplay" style="color: var(--primary);">0</span></div>
            <button type="button" class="btn btn-secondary btn-sm" id="soundToggleBtn" onclick="toggleSound()">🔊</button>
        </div>
        <div id="questionText" class="question-box"></div>
        <div id="optionsContainer" class="options-grid"></div>
        <div class="game-controls">
            <button type="button" class="btn btn-secondary" onclick="resetToHome()">🏠 Đổi bộ đề</button>
            <span id="autoNextHint" class="auto-next-hint"></span>
            <button type="button" id="nextBtn" class="btn" style="display: none;" onclick="nextQuestion()">Câu tiếp theo ➡️</button>
        </div>
    </div>

    <div id="resultScreen" class="result-section">
        <h2 style="font-size: 2rem; color: var(--primary-dark);">🎉 HOÀN THÀNH PHẦN THI!</h2>
        <div class="score-circle">
            <div id="finalScore">0/10</div>
            <span>Câu trả lời đúng</span>
        </div>
        <p id="feedbackText" style="font-size: 1.3rem; margin-bottom: 22px; color: #334155; font-weight: 600;"></p>
        <div style="display: flex; gap: 15px; justify-content: center; flex-wrap: wrap;">
            <button type="button" class="btn" onclick="startGame()">🔄 Chơi lại</button>
            <button type="button" class="btn btn-secondary" onclick="resetToHome()">📂 Tải đề mới</button>
        </div>
    </div>
</div>

<audio id="wrongAudio" src="wrong.wav" preload="auto"></audio>

<script>
    const STORAGE_KEY = 'SINHHOCTHAYDONG_PACKS_V1';
    const SOUND_PREF_KEY = 'SINHHOCTHAYDONG_SOUND_PREFS_V1';
    let baseQuestions = [], questions = [], currentQuestionIndex = 0, score = 0;
    let timerInterval = null, autoNextTimeout = null, timeLeft = 20;
    let soundOn = true, audioCtx = null;

    function getNumberInRange(id, fallback, min, max, isFloat) {
        const inp = document.getElementById(id);
        let val = isFloat ? parseFloat(inp.value) : parseInt(inp.value, 10);
        if (isNaN(val)) val = fallback;
        val = Math.max(min, Math.min(max, val));
        inp.value = isFloat ? Number(val.toFixed(1)) : val;
        return val;
    }

    function adjustStep(id, delta, min, max) {
        const isFloat = Math.abs(delta) < 1;
        const cur = getNumberInRange(id, isFloat ? 2.5 : 20, min, max, isFloat);
        const next = Math.max(min, Math.min(max, cur + delta));
        document.getElementById(id).value = isFloat ? Number(next.toFixed(1)) : next;
    }

    function getConfiguredTime() {
        return getNumberInRange('timePerQuestionInput', 20, 5, 120, false);
    }

    function getAutoNextDelayMs() {
        return getNumberInRange('autoNextSecInput', 2.5, 1, 15, true) * 1000;
    }

    function adjustLiveTime(delta) {
        timeLeft = Math.max(1, Math.min(180, timeLeft + delta));
        updateTimerUI();
    }

    function updateTimerUI() {
        document.getElementById('timeLeft').textContent = timeLeft;
        const badge = document.getElementById('timerBadge');
        if (timeLeft <= 5) badge.classList.add('urgent');
        else badge.classList.remove('urgent');
    }

    function setStatus(msg, type) {
        const bar = document.getElementById('statusBar');
        bar.textContent = msg;
        bar.className = 'status-bar' + (type ? ' ' + type : '');
        bar.style.display = 'block';
    }

    function getAudioContext() {
        if (!audioCtx) {
            const AC = window.AudioContext || window.webkitAudioContext;
            if (AC) audioCtx = new AC();
        }
        if (audioCtx && audioCtx.state === 'suspended') audioCtx.resume();
        return audioCtx;
    }

    function toggleSound() {
        soundOn = !soundOn;
        document.getElementById('soundToggleBtn').textContent = soundOn ? '🔊' : '🔇';
        document.getElementById('soundEnabled').checked = soundOn;
    }

    function saveSoundPrefs() {
        try {
            localStorage.setItem(SOUND_PREF_KEY, JSON.stringify({
                correct: document.getElementById('correctSoundSelect').value,
                wrong: document.getElementById('wrongSoundSelect').value
            }));
        } catch (e) {}
    }

    function loadSoundPrefs() {
        try {
            const raw = localStorage.getItem(SOUND_PREF_KEY);
            if (!raw) return;
            const p = JSON.parse(raw);
            if (p.correct) document.getElementById('correctSoundSelect').value = p.correct;
            if (p.wrong) document.getElementById('wrongSoundSelect').value = p.wrong;
        } catch (e) {}
    }

    function playTone(ctx, type, fStart, fEnd, t, dur, gainPeak, filterFreq) {
        const now = ctx.currentTime;
        const o = ctx.createOscillator(), g = ctx.createGain();
        o.type = type;
        o.frequency.setValueAtTime(fStart, now + t);
        if (fEnd !== null) o.frequency.linearRampToValueAtTime(fEnd, now + t + dur);
        let nodeOut = o;
        if (filterFreq) {
            const flt = ctx.createBiquadFilter();
            flt.type = 'lowpass';
            flt.frequency.setValueAtTime(filterFreq, now + t);
            o.connect(flt);
            nodeOut = flt;
        }
        g.gain.setValueAtTime(0.001, now + t);
        g.gain.linearRampToValueAtTime(gainPeak, now + t + 0.02);
        g.gain.exponentialRampToValueAtTime(0.001, now + t + dur);
        nodeOut.connect(g);
        g.connect(ctx.destination);
        o.start(now + t);
        o.stop(now + t + dur + 0.03);
    }

    function playCorrectSound(mode) {
        const ctx = getAudioContext();
        if (!ctx) return;
        if (mode === 'levelup') {
            [523.25, 659.25, 783.99, 1046.5, 783.99, 1046.5].forEach((f, i) => {
                playTone(ctx, 'square', f, null, i * 0.07, i === 5 ? 0.35 : 0.11, 0.09, 2800);
            });
        } else if (mode === 'dingding') {
            playTone(ctx, 'sine', 1318.5, null, 0.0, 0.18, 0.24);
            playTone(ctx, 'sine', 1760.0, null, 0.14, 0.45, 0.26);
        } else if (mode === 'applause') {
            [523.25, 659.25, 783.99, 1046.5].forEach(f => {
                playTone(ctx, 'triangle', f, null, 0.0, 0.65, 0.18);
            });
        } else {
            // fanfare
            [
                { f: 523.25, t: 0.00, d: 0.14, g: 0.22 },
                { f: 659.25, t: 0.09, d: 0.14, g: 0.24 },
                { f: 783.99, t: 0.18, d: 0.16, g: 0.26 },
                { f: 1046.50, t: 0.28, d: 0.55, g: 0.28 },
                { f: 1318.51, t: 0.28, d: 0.55, g: 0.16 }
            ].forEach(n => playTone(ctx, 'triangle', n.f, null, n.t, n.d, n.g));
            playTone(ctx, 'sine', 2093.0, null, 0.28, 0.58, 0.11);
        }
    }

    function playWrongSound(mode) {
        if (mode === 'custom_wav') {
            const wrongAudio = document.getElementById('wrongAudio');
            if (wrongAudio) {
                wrongAudio.currentTime = 0;
                const p = wrongAudio.play();
                if (p && typeof p.catch === 'function') p.catch(() => playWrongSound('gameshow'));
                return;
            }
        }
        const ctx = getAudioContext();
        if (!ctx) return;
        if (mode === 'wahwah') {
            playTone(ctx, 'sawtooth', 310, 260, 0.0, 0.24, 0.16, 700);
            playTone(ctx, 'sawtooth', 260, 180, 0.26, 0.52, 0.18, 600);
        } else if (mode === 'bonk') {
            playTone(ctx, 'sine', 220, 110, 0.0, 0.26, 0.28, 500);
        } else {
            // gameshow
            playTone(ctx, 'sawtooth', 260, 240, 0.0, 0.18, 0.22, 750);
            playTone(ctx, 'sawtooth', 215, 165, 0.20, 0.42, 0.24, 750);
        }
    }

    function testSelectedSound(type) {
        getAudioContext();
        if (type === 'correct') {
            playCorrectSound(document.getElementById('correctSoundSelect').value);
        } else {
            playWrongSound(document.getElementById('wrongSoundSelect').value);
        }
    }

    function playSound(type) {
        if (!soundOn) return;
        if (type === 'correct') {
            playCorrectSound(document.getElementById('correctSoundSelect').value);
        } else {
            playWrongSound(document.getElementById('wrongSoundSelect').value);
        }
    }

    document.getElementById('soundEnabled').addEventListener('change', function() {
        soundOn = this.checked;
        document.getElementById('soundToggleBtn').textContent = soundOn ? '🔊' : '🔇';
    });

    // ====== KHO LƯU GÓI CÂU HỎI (localStorage) ======
    function getSavedPacks() {
        try {
            const raw = localStorage.getItem(STORAGE_KEY);
            return raw ? JSON.parse(raw) : [];
        } catch (e) { return []; }
    }

    function setSavedPacks(packs) {
        try {
            localStorage.setItem(STORAGE_KEY, JSON.stringify(packs));
        } catch (e) {
            setStatus('⚠️ Không thể lưu vào bộ nhớ trình duyệt (có thể đã đầy dung lượng).', 'error');
        }
    }

    function renderPackList() {
        const listEl = document.getElementById('packList');
        const packs = getSavedPacks();
        if (!packs.length) {
            listEl.innerHTML = '<div class="empty-pack">Chưa có gói nào được lưu. Thầy hãy tải file đề Word rồi bấm "💾 Lưu gói hiện tại".</div>';
            return;
        }
        listEl.innerHTML = packs.map((p, i) =>
            '<div class="pack-item">' +
            '<div class="pack-info"><strong>' + escapeHtml(p.name) + '</strong><small>' + p.questions.length + ' câu hỏi • Lưu lúc ' + escapeHtml(p.savedAt) + '</small></div>' +
            '<div class="pack-actions">' +
            '<button type="button" class="btn btn-success btn-sm" onclick="loadAndPlayPack(' + i + ')">▶ Chơi ngay</button>' +
            '<button type="button" class="btn btn-secondary btn-sm" onclick="loadPackToPreview(' + i + ')">👁 Xem</button>' +
            '<button type="button" class="btn btn-danger btn-sm" onclick="deletePack(' + i + ')">🗑 Xóa</button>' +
            '</div></div>'
        ).join('');
    }

    function escapeHtml(str) {
        return String(str).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;');
    }

    function saveCurrentPack() {
        if (!baseQuestions.length) {
            setStatus('⚠️ Chưa có câu hỏi nào để lưu. Thầy vui lòng tải file Word hoặc bấm Dùng thử câu mẫu trước!', 'error');
            return;
        }
        const nameInput = document.getElementById('packNameInput');
        let name = nameInput.value.trim();
        if (!name) name = 'Gói đề ' + (getSavedPacks().length + 1) + ' (' + baseQuestions.length + ' câu)';
        const packs = getSavedPacks();
        const nowStr = new Date().toLocaleString('vi-VN', { hour: '2-digit', minute: '2-digit', day: '2-digit', month: '2-digit' });
        const existingIdx = packs.findIndex(p => p.name.toLowerCase() === name.toLowerCase());
        const packData = { name: name, questions: baseQuestions, savedAt: nowStr };
        if (existingIdx >= 0) packs[existingIdx] = packData;
        else packs.unshift(packData);
        setSavedPacks(packs);
        nameInput.value = '';
        renderPackList();
        setStatus('✅ Đã lưu gói "' + name + '" (' + baseQuestions.length + ' câu) vào kho!', 'success');
    }

    function loadPackToPreview(index) {
        const packs = getSavedPacks();
        if (!packs[index]) return;
        baseQuestions = packs[index].questions;
        setStatus('📂 Đã nạp gói "' + packs[index].name + '" (' + baseQuestions.length + ' câu).', 'success');
        renderPreview();
    }

    function loadAndPlayPack(index) {
        const packs = getSavedPacks();
        if (!packs[index]) return;
        baseQuestions = packs[index].questions;
        startGame();
    }

    function deletePack(index) {
        const packs = getSavedPacks();
        if (!packs[index]) return;
        const removed = packs.splice(index, 1)[0];
        setSavedPacks(packs);
        renderPackList();
        setStatus('🗑 Đã xóa gói "' + removed.name + '" khỏi kho.', '');
    }

    // ====== ĐỌC FILE WORD (.docx) ======
    document.getElementById('wordInput').addEventListener('change', async function(event) {
        const file = event.target.files[0];
        if (!file) return;
        setStatus('⏳ Đang đọc file "' + file.name + '"...', '');
        const cleanFileName = file.name.replace(/\.docx$/i, '');
        document.getElementById('packNameInput').value = cleanFileName;
        try {
            if (typeof JSZip === 'undefined') {
                setStatus('❌ Chưa tải được thư viện JSZip. Kiểm tra Internet và nhấn F5!', 'error');
                return;
            }
            const zip = await JSZip.loadAsync(await file.arrayBuffer());
            const docXmlFile = zip.file('word/document.xml');
            if (!docXmlFile) {
                setStatus('❌ File không phải .docx chuẩn (có thể là file .doc cũ đổi đuôi). Hãy mở bằng Word → Save As → Word Document (.docx)!', 'error');
                return;
            }
            parseWordXmlToQuestions(await docXmlFile.async('text'), file.name);
        } catch (err) {
            setStatus('❌ Lỗi đọc file Word: ' + (err && err.message ? err.message : err), 'error');
        } finally {
            event.target.value = '';
        }
    });

    function extractRunText(rNode) {
        let out = '';
        const children = rNode.childNodes;
        for (let i = 0; i < children.length; i++) {
            const name = children[i].nodeName;
            if (name === 'w:t') out += children[i].textContent;
            else if (name === 'w:tab') out += ' ';
            else if (name === 'w:br' || name === 'w:cr') out += '\n';
        }
        return out;
    }

    function parseWordXmlToQuestions(xmlString, fileName) {
        const xmlDoc = new DOMParser().parseFromString(xmlString, 'application/xml');
        const paragraphs = xmlDoc.getElementsByTagName('w:p');
        const lines = [];

        for (let p = 0; p < paragraphs.length; p++) {
            const runs = paragraphs[p].getElementsByTagName('w:r');
            let lineStr = '';
            for (let r = 0; r < runs.length; r++) {
                const rNode = runs[r];
                const rPr = rNode.getElementsByTagName('w:rPr')[0];
                let isU = false, isC = false, isB = false;
                if (rPr) {
                    const u = rPr.getElementsByTagName('w:u')[0];
                    if (u && (u.getAttribute('w:val') || 'single') !== 'none') isU = true;
                    const c = rPr.getElementsByTagName('w:color')[0];
                    if (c) {
                        const cv = (c.getAttribute('w:val') || '').toLowerCase();
                        if (cv && cv !== 'auto' && cv !== '000000' && cv !== '000' && cv !== 'ffffff') isC = true;
                    }
                    const b = rPr.getElementsByTagName('w:b')[0];
                    if (b && b.getAttribute('w:val') !== '0' && b.getAttribute('w:val') !== 'false') isB = true;
                }
                const txt = extractRunText(rNode);
                if (txt) {
                    let pre = '', suf = '';
                    if (isU) { pre += '[U]'; suf = '[/U]' + suf; }
                    if (isC) { pre += '[C]'; suf = '[/C]' + suf; }
                    if (isB) { pre += '[B]'; suf = '[/B]' + suf; }
                    lineStr += pre + txt + suf;
                }
            }
            lineStr.split('\n').forEach(sub => {
                const clean = sub.replace(/\s+/g, ' ').trim();
                if (clean) lines.push(clean);
            });
        }

        let fullText = lines.join('\n');
        fullText = fullText.replace(/(?:^|\n)\s*(?:\[[UCB]\]\s*)*(?:Câu|Bài)?\s*\d+\s*(?:\[\/[UCB]\]\s*)*[:.)]/gi, '\n###Q###\n');
        const rawBlocks = fullText.split('###Q###').map(b => b.trim()).filter(Boolean);
        const parsed = [];
        let missingKeyCount = 0;

        rawBlocks.forEach(block => {
            const norm = block.replace(/(?:^|\s)((?:\[[UCB]\]\s*)*)([A-D])\s*((?:\[\/[UCB]\]\s*)*)[:.)]/g, '\n###OPT###$1');
            const parts = norm.split('\n###OPT###');
            if (parts.length >= 3) {
                const qText = parts[0].replace(/\[\/?[UCB]\]/g, '').replace(/\s+/g, ' ').trim();
                const opts = [];
                for (let i = 1; i < parts.length; i++) {
                    const raw = parts[i].trim();
                    opts.push({
                        text: raw.replace(/\[\/?[UCB]\]/g, '').replace(/\s+/g, ' ').trim(),
                        hasU: raw.includes('[U]'),
                        hasC: raw.includes('[C]'),
                        hasB: raw.includes('[B]')
                    });
                }
                let ans = opts.findIndex(o => o.hasU);
                if (ans === -1) {
                    const ci = opts.map((o, i) => o.hasC ? i : -1).filter(i => i !== -1);
                    if (ci.length === 1) ans = ci[0];
                }
                if (ans === -1) {
                    const bi = opts.map((o, i) => o.hasB ? i : -1).filter(i => i !== -1);
                    if (bi.length === 1) ans = bi[0];
                }
                let missingKey = false;
                if (ans === -1) { ans = 0; missingKey = true; missingKeyCount++; }
                if (qText && opts.length >= 2) {
                    parsed.push({ question: qText, options: opts.slice(0, 4).map(o => o.text), answer: ans, missingKey });
                }
            }
        });

        if (!parsed.length) {
            const sample = lines.slice(0, 5).map(l => l.replace(/\[\/?[UCB]\]/g, '')).join('\n');
            setStatus('⚠️ Đã đọc "' + fileName + '" (' + lines.length + ' dòng) nhưng không tách được câu hỏi.\n5 dòng đầu đọc được:\n' + sample, 'error');
            return;
        }

        setStatus(
            missingKeyCount > 0
                ? '✅ Đã nhận ' + parsed.length + ' câu (' + missingKeyCount + ' câu chưa rõ đáp án đúng, tạm gán A). Nhấn "💾 Lưu gói hiện tại" để cất vào kho!'
                : '✅ Đã nhận thành công ' + parsed.length + ' câu hỏi từ "' + fileName + '"! Nhấn "💾 Lưu gói hiện tại" để cất vào kho!',
            'success'
        );
        baseQuestions = parsed;
        renderPreview();
    }

    function renderPreview() {
        const previewDiv = document.getElementById('previewContainer');
        const letters = ['A', 'B', 'C', 'D'];
        previewDiv.innerHTML = '<h4 style="margin-bottom:10px;color:#14532d;">✅ Đã nhận diện ' + baseQuestions.length + ' câu hỏi:</h4>' +
            baseQuestions.map((q, i) =>
                '<div class="preview-item ' + (q.missingKey ? 'warn-item' : '') + '">' +
                '<div><strong>Câu ' + (i + 1) + ':</strong> ' + escapeHtml(q.question) + '</div>' +
                '<div style="margin-top:6px;font-size:0.95rem;color:#475569;">Đáp án: <span class="correct-tag">' + (letters[q.answer] || 'A') + '. ' + escapeHtml(q.options[q.answer] || '') + '</span>' +
                (q.missingKey ? '<span class="warn-tag">⚠️ Chưa rõ key, tạm chọn A</span>' : '') +
                '</div></div>'
            ).join('');
        previewDiv.style.display = 'block';
        document.getElementById('qCount').textContent = baseQuestions.length;
        document.getElementById('startBtn').style.display = 'inline-flex';
    }

    function loadSampleQuestions() {
        baseQuestions = [
            { question: 'Cơ quan nào của thực vật thực hiện chức năng chính là quang hợp?', options: ['Rễ cây', 'Thân cây', 'Lá cây', 'Hoa'], answer: 2, missingKey: false },
            { question: 'Đơn vị cơ bản cấu tạo nên mọi cơ thể sinh vật là gì?', options: ['Tế bào', 'Mô', 'Cơ quan', 'Hệ cơ quan'], answer: 0, missingKey: false },
            { question: 'Nhóm sinh vật nào sau đây thuộc giới Nguyên sinh?', options: ['Vi khuẩn E.coli', 'Trùng roi xanh', 'Nấm rơm', 'Cây dương xỉ'], answer: 1, missingKey: false },
            { question: 'Bào quan nào là "nhà máy năng lượng" của tế bào nhân thực?', options: ['Lục lạp', 'Không bào', 'Bộ máy Golgi', 'Ti thể'], answer: 3, missingKey: false },
            { question: 'Bậc phân loại nào là thấp nhất và cơ bản nhất?', options: ['Chi (Giống)', 'Họ', 'Loài', 'Bộ'], answer: 2, missingKey: false }
        ];
        document.getElementById('packNameInput').value = 'Bộ câu hỏi mẫu (5 câu)';
        setStatus('✅ Đã nạp 5 câu hỏi mẫu.', 'success');
        renderPreview();
    }

    function shuffleArray(arr) {
        for (let i = arr.length - 1; i > 0; i--) {
            const j = Math.floor(Math.random() * (i + 1));
            [arr[i], arr[j]] = [arr[j], arr[i]];
        }
        return arr;
    }

    function startGame() {
        if (!baseQuestions.length) return;
        clearTimeout(autoNextTimeout);
        soundOn = document.getElementById('soundEnabled').checked;
        document.getElementById('soundToggleBtn').textContent = soundOn ? '🔊' : '🔇';
        getAudioContext();
        const sq = document.getElementById('shuffleQuestions').checked;
        const so = document.getElementById('shuffleOptions').checked;
        questions = baseQuestions.map(q => {
            const opts = q.options.map((text, idx) => ({ text, isCorrect: idx === q.answer }));
            if (so) shuffleArray(opts);
            return { question: q.question, options: opts.map(o => o.text), answer: opts.findIndex(o => o.isCorrect) };
        });
        if (sq) shuffleArray(questions);
        currentQuestionIndex = 0; score = 0;
        document.getElementById('setupScreen').style.display = 'none';
        document.getElementById('resultScreen').style.display = 'none';
        document.getElementById('gameScreen').style.display = 'block';
        document.getElementById('totalIdx').textContent = questions.length;
        document.getElementById('scoreDisplay').textContent = 0;
        showQuestion();
    }

    function showQuestion() {
        clearInterval(timerInterval);
        clearTimeout(autoNextTimeout);
        document.getElementById('autoNextHint').textContent = '';
        timeLeft = getConfiguredTime();
        updateTimerUI();
        document.getElementById('nextBtn').style.display = 'none';
        const q = questions[currentQuestionIndex];
        document.getElementById('currentIdx').textContent = currentQuestionIndex + 1;
        document.getElementById('questionText').textContent = q.question;
        const box = document.getElementById('optionsContainer');
        box.innerHTML = '';
        ['A', 'B', 'C', 'D'].forEach((lt, idx) => {
            if (q.options[idx] === undefined) return;
            const btn = document.createElement('button');
            btn.type = 'button'; btn.className = 'option-btn opt-' + idx;
            btn.innerHTML = '<span class="opt-letter">' + lt + '</span> <span>' + escapeHtml(q.options[idx]) + '</span>';
            btn.onclick = () => selectAnswer(idx, btn);
            box.appendChild(btn);
        });
        timerInterval = setInterval(() => {
            timeLeft--;
            updateTimerUI();
            if (timeLeft <= 0) { clearInterval(timerInterval); handleTimeOut(); }
        }, 1000);
    }

    function scheduleAutoNext() {
        clearTimeout(autoNextTimeout);
        const autoNext = document.getElementById('autoNextEnabled').checked;
        document.getElementById('nextBtn').style.display = 'inline-flex';
        if (autoNext) {
            const delayMs = getAutoNextDelayMs();
            const secLabel = (delayMs / 1000).toFixed(1).replace(/\.0$/, '');
            document.getElementById('autoNextHint').textContent = '⏩ Tự chuyển câu sau ' + secLabel + ' giây...';
            autoNextTimeout = setTimeout(() => { nextQuestion(); }, delayMs);
        } else {
            document.getElementById('autoNextHint').textContent = '';
        }
    }

    function selectAnswer(idx, btn) {
        clearInterval(timerInterval);
        const q = questions[currentQuestionIndex];
        const all = document.querySelectorAll('.option-btn');
        all.forEach(b => b.disabled = true);
        if (idx === q.answer) {
            btn.classList.add('correct-ans');
            score++;
            document.getElementById('scoreDisplay').textContent = score;
            playSound('correct');
        } else {
            btn.classList.add('wrong-ans');
            if (all[q.answer]) all[q.answer].classList.add('correct-ans');
            playSound('wrong');
        }
        scheduleAutoNext();
    }

    function handleTimeOut() {
        const q = questions[currentQuestionIndex];
        document.querySelectorAll('.option-btn').forEach((b, i) => {
            b.disabled = true;
            b.classList.add(i === q.answer ? 'correct-ans' : 'wrong-ans');
        });
        playSound('wrong');
        scheduleAutoNext();
    }

    function nextQuestion() {
        clearTimeout(autoNextTimeout);
        currentQuestionIndex++;
        if (currentQuestionIndex < questions.length) showQuestion();
        else showResult();
    }

    function showResult() {
        clearInterval(timerInterval);
        clearTimeout(autoNextTimeout);
        document.getElementById('gameScreen').style.display = 'none';
        document.getElementById('resultScreen').style.display = 'block';
        document.getElementById('finalScore').textContent = score + '/' + questions.length;
        const r = score / questions.length;
        document.getElementById('feedbackText').textContent =
            r === 1 ? '🌟 Xuất sắc! Đúng tuyệt đối!' :
            r >= 0.7 ? '👏 Rất tốt! Nắm vững kiến thức!' :
            r >= 0.5 ? '👍 Khá tốt! Ôn thêm một chút nhé!' :
            '💪 Cố gắng hơn ở lượt sau nhé!';
    }

    function resetToHome() {
        clearInterval(timerInterval);
        clearTimeout(autoNextTimeout);
        document.getElementById('gameScreen').style.display = 'none';
        document.getElementById('resultScreen').style.display = 'none';
        document.getElementById('setupScreen').style.display = 'block';
    }

    loadSoundPrefs();
    renderPackList();
</script>
</body>
</html>
'''

with open('index-v6.html', 'w', encoding='utf-8') as f:
    f.write(html_v6)

print("Đã xuất file index-v6.html thành công!")

