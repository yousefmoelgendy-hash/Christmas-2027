# Christmas-2027
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>ليلة كريسماس ميور2027</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Amiri:ital,wght@0,700;1,700&family=Cairo:wght@400;600;700;800&family=Cormorant+Garamond:wght@400;600;700&family=Great+Vibes&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-deep: #060d1f;
            --bg-mid: #0d1d3a;
            --bg-warm: #1a1026;
            --gold: #f5c976;
            --gold-soft: #ffe7b3;
            --crimson: #c03047;
            --crimson-dark: #861d2f;
            --pine: #1e4d3b;
            --ice: #eef4ff;
            --muted: #b8c7e0;
            --card-bg: rgba(14, 26, 52, 0.72);
            --card-border: rgba(245, 201, 118, 0.28);
            --shadow: 0 20px 50px rgba(0, 0, 0, 0.55);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            -webkit-tap-highlight-color: transparent;
        }

        html, body {
            width: 100%;
            min-height: 100%;
            overflow-x: hidden;
            font-family: 'Cairo', sans-serif;
            background: radial-gradient(circle at top center, #14284e 0%, var(--bg-deep) 55%, var(--bg-warm) 100%);
            color: var(--ice);
        }

        body {
            display: flex;
            flex-direction: column;
            min-height: 100dvh;
            position: relative;
        }

        #snowCanvas, #fireworksCanvas {
            position: fixed;
            inset: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
        }

        #snowCanvas { z-index: 1; }
        #fireworksCanvas { z-index: 2; opacity: 0; transition: opacity 0.8s ease; }
        #fireworksCanvas.active { opacity: 1; }

        /* Top Bar */
        .topbar {
            position: sticky;
            top: 0;
            z-index: 30;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
            padding: 12px 16px;
            background: linear-gradient(180deg, rgba(6, 13, 31, 0.92) 0%, rgba(6, 13, 31, 0.45) 100%);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid rgba(245, 201, 118, 0.14);
        }

        .brand {
            display: flex;
            align-items: center;
            gap: 8px;
            font-weight: 800;
            font-size: 0.92rem;
            color: var(--gold-soft);
            white-space: nowrap;
        }

        .stage-dots {
            display: flex;
            align-items: center;
            gap: 6px;
            flex-wrap: nowrap;
            overflow-x: auto;
            padding: 2px 4px;
            scrollbar-width: none;
        }
        .stage-dots::-webkit-scrollbar { display: none; }

        .dot-btn {
            width: 10px;
            height: 10px;
            border-radius: 999px;
            border: 1px solid rgba(245, 201, 118, 0.55);
            background: rgba(255, 255, 255, 0.1);
            cursor: pointer;
            transition: all 0.25s ease;
            flex-shrink: 0;
        }
        .dot-btn.active {
            width: 24px;
            background: var(--gold);
            border-color: var(--gold);
            box-shadow: 0 0 10px rgba(245, 201, 118, 0.7);
        }
        .dot-btn.done {
            background: rgba(245, 201, 118, 0.48);
        }

        .audio-btn {
            background: rgba(245, 201, 118, 0.14);
            border: 1px solid rgba(245, 201, 118, 0.45);
            color: var(--gold-soft);
            padding: 6px 12px;
            border-radius: 999px;
            font-family: 'Cairo', sans-serif;
            font-size: 0.78rem;
            font-weight: 700;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 5px;
            white-space: nowrap;
            transition: all 0.2s ease;
        }
        .audio-btn:hover { background: rgba(245, 201, 118, 0.26); }

        /* Main Stage Wrapper */
        .app-main {
            position: relative;
            z-index: 10;
            flex: 1;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 18px 14px 32px;
            width: 100%;
        }

        .stage {
            display: none;
            width: 100%;
            max-width: 680px;
            margin: 0 auto;
            animation: fadeUp 0.55s cubic-bezier(0.22, 1, 0.36, 1) forwards;
        }
        .stage.active { display: block; }

        @keyframes fadeUp {
            from { opacity: 0; transform: translateY(18px) scale(0.98); }
            to { opacity: 1; transform: translateY(0) scale(1); }
        }

        .panel {
            background: var(--card-bg);
            border: 1px solid var(--card-border);
            border-radius: 26px;
            padding: 26px 20px;
            backdrop-filter: blur(14px);
            box-shadow: var(--shadow);
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .panel::before {
            content: '';
            position: absolute;
            top: 0;
            left: 15%;
            right: 15%;
            height: 2px;
            background: linear-gradient(90deg, transparent, var(--gold), transparent);
            opacity: 0.8;
        }

        .eyebrow {
            display: inline-block;
            font-size: 0.78rem;
            font-weight: 700;
            color: var(--gold);
            background: rgba(245, 201, 118, 0.12);
            border: 1px solid rgba(245, 201, 118, 0.3);
            padding: 4px 12px;
            border-radius: 999px;
            margin-bottom: 10px;
        }

        h1, h2 {
            font-family: 'Amiri', serif;
            color: var(--gold-soft);
            line-height: 1.3;
        }
        h1 { font-size: clamp(1.9rem, 5vw, 2.55rem); margin-bottom: 8px; }
        h2 { font-size: clamp(1.55rem, 4vw, 2.05rem); margin-bottom: 8px; }

        .subtitle {
            color: var(--muted);
            font-size: 0.94rem;
            line-height: 1.75;
            max-width: 520px;
            margin: 0 auto 18px;
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--gold) 0%, #e0a54b 100%);
            color: #16100a;
            border: none;
            padding: 12px 26px;
            border-radius: 999px;
            font-family: 'Cairo', sans-serif;
            font-size: 0.96rem;
            font-weight: 800;
            cursor: pointer;
            box-shadow: 0 10px 24px rgba(245, 201, 118, 0.3);
            transition: transform 0.2s ease, box-shadow 0.2s ease;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }
        .btn-primary:hover { transform: translateY(-2px); box-shadow: 0 14px 28px rgba(245, 201, 118, 0.42); }
        .btn-primary:disabled { opacity: 0.45; cursor: not-allowed; transform: none; }

        .btn-secondary {
            background: rgba(255, 255, 255, 0.08);
            color: var(--ice);
            border: 1px solid rgba(255, 255, 255, 0.2);
            padding: 10px 18px;
            border-radius: 999px;
            font-family: 'Cairo', sans-serif;
            font-size: 0.88rem;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.2s ease;
        }
        .btn-secondary:hover { background: rgba(255, 255, 255, 0.16); }

        .nav-actions {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            flex-wrap: wrap;
            margin-top: 20px;
        }

        /* STAGE 1: Constellation Tree */
        .constellation-box {
            position: relative;
            width: 100%;
            max-width: 360px;
            height: 300px;
            margin: 10px auto 16px;
            border-radius: 20px;
            background: radial-gradient(circle at 50% 45%, rgba(30, 77, 59, 0.26) 0%, rgba(6, 13, 31, 0.65) 70%);
            border: 1px solid rgba(245, 201, 118, 0.22);
            overflow: hidden;
        }

        .constellation-svg {
            width: 100%;
            height: 100%;
            display: block;
        }

        .tree-line {
            stroke: var(--gold);
            stroke-width: 2.5;
            stroke-linecap: round;
            stroke-dasharray: 220;
            stroke-dashoffset: 220;
            transition: stroke-dashoffset 0.7s ease;
            filter: drop-shadow(0 0 6px rgba(245, 201, 118, 0.8));
        }
        .tree-line.lit { stroke-dashoffset: 0; }

        .star-node {
            position: absolute;
            width: 44px;
            height: 44px;
            transform: translate(-50%, -50%);
            border-radius: 50%;
            border: 2px solid rgba(245, 201, 118, 0.55);
            background: radial-gradient(circle, rgba(245, 201, 118, 0.28), rgba(6, 13, 31, 0.75));
            color: var(--gold-soft);
            font-size: 1.25rem;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.28s ease;
            animation: pulseStar 2s infinite ease-in-out;
        }
        .star-node.lit {
            background: radial-gradient(circle, #fff3cc, var(--gold));
            color: #1d1305;
            border-color: #fff;
            box-shadow: 0 0 22px rgba(245, 201, 118, 0.95);
            animation: none;
            transform: translate(-50%, -50%) scale(1.12);
        }
        @keyframes pulseStar {
            0%, 100% { box-shadow: 0 0 6px rgba(245, 201, 118, 0.35); }
            50% { box-shadow: 0 0 18px rgba(245, 201, 118, 0.85); }
        }

        .tree-core-glow {
            position: absolute;
            inset: 0;
            background: radial-gradient(circle at 50% 45%, rgba(245, 201, 118, 0.25), transparent 62%);
            opacity: 0;
            transition: opacity 0.8s ease;
            pointer-events: none;
        }
        .tree-core-glow.lit { opacity: 1; }

        /* STAGE 2: 2026 Wrapped Stories */
        .story-frame {
            max-width: 390px;
            margin: 0 auto;
            border-radius: 24px;
            padding: 18px 18px 24px;
            min-height: 360px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            position: relative;
            overflow: hidden;
            cursor: pointer;
            box-shadow: 0 18px 40px rgba(0, 0, 0, 0.45);
            transition: background 0.5s ease;
            border: 1px solid rgba(255, 255, 255, 0.22);
        }
        .story-bars {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 6px;
            margin-bottom: 18px;
        }
        .story-bar {
            height: 4px;
            border-radius: 999px;
            background: rgba(255, 255, 255, 0.28);
            overflow: hidden;
        }
        .story-bar-fill {
            height: 100%;
            width: 0%;
            background: #fff;
            transition: width 0.35s ease;
        }
        .story-bar.done .story-bar-fill,
        .story-bar.active .story-bar-fill { width: 100%; }

        .story-emoji { font-size: 3.4rem; margin-bottom: 10px; }
        .story-stat {
            font-size: 2.35rem;
            font-weight: 800;
            color: var(--gold-soft);
            margin: 6px 0;
        }
        .story-title { font-family: 'Amiri', serif; font-size: 1.55rem; margin-bottom: 8px; }
        .story-text { font-size: 0.96rem; line-height: 1.75; color: #f6f8fc; }
        .story-controls {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 18px;
            gap: 8px;
        }

        /* STAGE 3: Mini Game */
        .game-hud {
            display: flex;
            justify-content: space-around;
            gap: 10px;
            margin-bottom: 12px;
        }
        .hud-pill {
            background: rgba(255, 255, 255, 0.08);
            border: 1px solid rgba(245, 201, 118, 0.3);
            padding: 6px 16px;
            border-radius: 999px;
            font-weight: 800;
            font-size: 0.92rem;
            color: var(--gold-soft);
        }
        .game-wrap {
            position: relative;
            max-width: 420px;
            margin: 0 auto;
            border-radius: 20px;
            overflow: hidden;
            border: 1px solid rgba(245, 201, 118, 0.35);
            background: linear-gradient(180deg, #0b1834 0%, #182b4d 72%, #e9f1ff 100%);
        }
        #gameCanvas {
            display: block;
            width: 100%;
            height: 300px;
            touch-action: none;
            cursor: ew-resize;
        }
        .game-overlay {
            position: absolute;
            inset: 0;
            background: rgba(6, 13, 31, 0.78);
            backdrop-filter: blur(4px);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 18px;
            gap: 12px;
        }
        .game-overlay.hidden { display: none; }
        .game-touch-bar {
            display: flex;
            justify-content: center;
            gap: 18px;
            margin-top: 10px;
        }

        /* STAGE 4: 4 Gift Boxes + Pop-up Letter Modal */
        .gifts-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 14px;
            max-width: 440px;
            margin: 18px auto 10px;
        }
        .gift-modal {
            position: fixed;
            inset: 0;
            z-index: 130;
            background: rgba(6, 10, 22, 0.78);
            backdrop-filter: blur(8px);
            display: none;
            align-items: center;
            justify-content: center;
            padding: 18px;
        }
        .gift-modal.show {
            display: flex;
            animation: fadeInModal 0.25s ease;
        }
        @keyframes fadeInModal {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        .gift-paper {
            width: 100%;
            max-width: 420px;
            background: linear-gradient(165deg, #fffaf0 0%, #f5ebd4 100%);
            color: #2b1d17;
            border: 2px solid var(--gold);
            border-radius: 22px;
            padding: 28px 22px 22px;
            text-align: center;
            position: relative;
            box-shadow: 0 24px 60px rgba(0, 0, 0, 0.65), 0 0 0 6px rgba(245, 201, 118, 0.14);
            animation: paperPop 0.35s cubic-bezier(0.22, 1, 0.36, 1);
        }
        .gift-paper::before {
            content: '';
            position: absolute;
            inset: 9px;
            border: 1px dashed rgba(134, 29, 47, 0.35);
            border-radius: 15px;
            pointer-events: none;
        }
        @keyframes paperPop {
            from { opacity: 0; transform: translateY(20px) scale(0.92); }
            to { opacity: 1; transform: translateY(0) scale(1); }
        }
        .gift-paper-icon {
            font-size: 2.6rem;
            margin-bottom: 6px;
            position: relative;
            z-index: 1;
        }
        .gift-paper-title {
            font-family: 'Amiri', serif;
            font-size: 1.6rem;
            font-weight: 700;
            color: #7d192b;
            margin-bottom: 10px;
            position: relative;
            z-index: 1;
        }
        .gift-paper-text {
            font-family: 'Cairo', sans-serif;
            font-size: 1rem;
            font-weight: 600;
            line-height: 1.9;
            color: #2e1f19;
            white-space: pre-line;
            margin-bottom: 18px;
            position: relative;
            z-index: 1;
        }
        .gift-paper-close {
            background: linear-gradient(135deg, #861d2f 0%, #c03047 100%);
            color: #fff8f0;
            border: none;
            padding: 9px 26px;
            border-radius: 999px;
            font-family: 'Cairo', sans-serif;
            font-size: 0.9rem;
            font-weight: 700;
            cursor: pointer;
            position: relative;
            z-index: 1;
            box-shadow: 0 8px 20px rgba(134, 29, 47, 0.35);
            transition: transform 0.2s ease;
        }
        .gift-paper-close:hover { transform: scale(1.04); }
        .gift-box {
            background: linear-gradient(145deg, var(--crimson) 0%, var(--crimson-dark) 100%);
            border: 2px solid var(--gold);
            border-radius: 18px;
            padding: 20px 10px;
            cursor: pointer;
            position: relative;
            transition: transform 0.25s ease, box-shadow 0.25s ease, background 0.3s ease;
            min-height: 122px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            gap: 6px;
        }
        .gift-box:hover { transform: translateY(-4px); box-shadow: 0 12px 24px rgba(192, 48, 71, 0.45); }
        .gift-box.opened {
            background: linear-gradient(145deg, #1b4332 0%, #102a20 100%);
            border-color: rgba(245, 201, 118, 0.75);
        }
        .gift-icon { font-size: 2.1rem; }
        .gift-label { font-size: 0.82rem; font-weight: 700; color: var(--gold-soft); }
        .gift-reveal {
            margin-top: 12px;
            padding: 16px;
            border-radius: 16px;
            background: rgba(245, 201, 118, 0.12);
            border: 1px dashed var(--gold);
            min-height: 76px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            gap: 4px;
        }
        .gift-reveal-title { color: var(--gold); font-weight: 800; font-size: 1rem; }
        .gift-reveal-text { color: var(--ice); font-size: 0.92rem; line-height: 1.65; }

        /* STAGE 5: 3D Flip Polaroids */
        .polaroid-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 14px;
            margin: 14px 0;
        }
        @media (max-width: 440px) {
            .polaroid-grid { grid-template-columns: 1fr; max-width: 280px; margin: 14px auto; }
        }
        .flip-card {
            perspective: 1000px;
            height: 320px;
            cursor: pointer;
        }
        @media (max-width: 440px) {
            .flip-card { height: 350px; }
        }
        .polaroid-art img {
            width: 100%;
            height: 100%;
            object-fit: contain;
            background: #141010;
            border-radius: 8px;
            display: block;
        }
        .flip-inner {
            position: relative;
            width: 100%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.3, 1.3, 0.5, 1);
            transform-style: preserve-3d;
        }
        .flip-card.flipped .flip-inner { transform: rotateY(180deg); }
        .flip-front, .flip-back {
            position: absolute;
            inset: 0;
            backface-visibility: hidden;
            border-radius: 12px;
            padding: 10px 10px 14px;
            box-shadow: 0 10px 24px rgba(0, 0, 0, 0.35);
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }
        .flip-front {
            background: #f9f6ee;
            color: #241d17;
        }
        .polaroid-art {
            flex: 1;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2.9rem;
            margin-bottom: 8px;
            position: relative;
            overflow: hidden;
        }
        .polaroid-tag {
            position: absolute;
            bottom: 6px;
            left: 6px;
            background: rgba(0, 0, 0, 0.5);
            color: #fff;
            font-size: 0.66rem;
            padding: 2px 7px;
            border-radius: 999px;
        }
        .polaroid-cap {
            font-family: 'Amiri', serif;
            font-size: 1rem;
            font-weight: 700;
            color: #3a2323;
        }
        .flip-back {
            background: linear-gradient(145deg, #21162c 0%, #16243d 100%);
            border: 1px solid var(--gold);
            color: var(--ice);
            transform: rotateY(180deg);
            align-items: center;
            justify-content: center;
            padding: 16px;
            line-height: 1.75;
            font-size: 0.92rem;
        }

        /* STAGE 6: Reason Generator */
        .reason-card {
            max-width: 440px;
            margin: 14px auto;
            min-height: 185px;
            background: linear-gradient(145deg, rgba(192, 48, 71, 0.25), rgba(30, 77, 59, 0.35));
            border: 1.5px solid var(--gold);
            border-radius: 22px;
            padding: 26px 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            gap: 10px;
            transition: transform 0.25s ease, opacity 0.25s ease;
        }
        .reason-card.pop { transform: scale(0.95); opacity: 0.4; }
        .reason-num {
            font-size: 0.8rem;
            font-weight: 800;
            color: var(--gold);
            background: rgba(6, 13, 31, 0.55);
            padding: 3px 12px;
            border-radius: 999px;
        }
        .reason-text {
            font-family: 'Amiri', serif;
            font-size: 1.45rem;
            line-height: 1.55;
            color: #fff6e0;
        }

        /* STAGE 7: 2027 Capsule Ticket */
        .wish-chips {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 8px;
            margin: 12px 0 14px;
        }
        .wish-chip {
            background: rgba(255, 255, 255, 0.08);
            border: 1px solid rgba(245, 201, 118, 0.35);
            color: var(--ice);
            padding: 8px 14px;
            border-radius: 999px;
            font-family: 'Cairo', sans-serif;
            font-size: 0.84rem;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.2s ease;
        }
        .wish-chip.selected {
            background: var(--gold);
            color: #1c1306;
            border-color: var(--gold);
            box-shadow: 0 0 14px rgba(245, 201, 118, 0.45);
        }
        .wish-input {
            width: 100%;
            max-width: 440px;
            padding: 11px 14px;
            border-radius: 14px;
            border: 1px solid rgba(245, 201, 118, 0.38);
            background: rgba(6, 13, 31, 0.65);
            color: #fff;
            font-family: 'Cairo', sans-serif;
            font-size: 0.9rem;
            outline: none;
            margin-bottom: 14px;
            text-align: center;
        }
        .wish-input::placeholder { color: #8da1c4; }

        .ticket {
            display: none;
            max-width: 450px;
            margin: 16px auto 4px;
            border-radius: 20px;
            background: linear-gradient(135deg, #2b1420 0%, #10243d 100%);
            border: 2px solid var(--gold);
            padding: 18px 20px;
            text-align: right;
            position: relative;
            box-shadow: 0 16px 36px rgba(0, 0, 0, 0.5);
        }
        .ticket.show { display: block; animation: fadeUp 0.45s ease; }
        .ticket-head {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px dashed rgba(245, 201, 118, 0.5);
            padding-bottom: 8px;
            margin-bottom: 10px;
        }
        .ticket-title { color: var(--gold); font-weight: 800; font-size: 0.95rem; }
        .ticket-list { list-style: none; display: flex; flex-direction: column; gap: 6px; font-size: 0.9rem; }
        .ticket-custom {
            margin-top: 10px;
            padding: 8px 10px;
            border-radius: 10px;
            background: rgba(245, 201, 118, 0.12);
            color: var(--gold-soft);
            font-size: 0.88rem;
        }

        /* STAGE 8: Finale Letter */
        .letter-box {
            max-width: 520px;
            margin: 12px auto 18px;
            background: rgba(8, 16, 36, 0.72);
            border: 1px solid rgba(245, 201, 118, 0.45);
            border-radius: 20px;
            padding: 22px 20px;
            text-align: right;
            line-height: 1.95;
            font-size: 0.98rem;
            color: #f4f7ff;
        }
        .letter-sign {
            margin-top: 18px;
            padding-top: 14px;
            border-top: 1px dashed rgba(245, 201, 118, 0.38);
            display: flex;
            align-items: center;
            justify-content: flex-end;
            gap: 10px;
            font-family: 'Amiri', serif;
            font-size: 1.65rem;
            font-weight: 700;
            color: var(--gold-soft);
            text-shadow: 0 0 18px rgba(245, 201, 118, 0.55);
        }
        .letter-sign .sig-heart {
            display: inline-block;
            font-size: 1.45rem;
            filter: drop-shadow(0 0 10px rgba(255, 75, 110, 0.7));
            animation: heartBeat 1.4s infinite ease-in-out;
        }
        @keyframes heartBeat {
            0%, 100% { transform: scale(1); }
            25% { transform: scale(1.18); }
            45% { transform: scale(0.98); }
            65% { transform: scale(1.14); }
        }
        .toast {
            position: fixed;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%) translateY(80px);
            background: rgba(245, 201, 118, 0.95);
            color: #16100a;
            padding: 9px 18px;
            border-radius: 999px;
            font-weight: 800;
            font-size: 0.86rem;
            z-index: 60;
            transition: transform 0.3s ease;
            box-shadow: 0 10px 24px rgba(0, 0, 0, 0.4);
            pointer-events: none;
        }
        .toast.show { transform: translateX(-50%) translateY(0); }

        @media (max-width: 500px) {
            .brand span.brand-label { display: none; }
            .panel { padding: 22px 15px; }
        }

        /* Pre-Launch Countdown Lock & Happy New Year Celebration */
        .lock-overlay, .hny-overlay {
            position: fixed;
            inset: 0;
            z-index: 120;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 24px 18px;
            text-align: center;
            background: radial-gradient(circle at 50% 42%, #4a0b15 0%, #24040a 52%, #0e0104 100%);
            transition: opacity 0.9s ease, visibility 0.9s ease;
            overflow: hidden;
        }
        .lock-overlay.hidden, .hny-overlay.hidden {
            opacity: 0;
            visibility: hidden;
            pointer-events: none;
        }
        .hny-overlay { z-index: 110; }
        #lockSnowCanvas, #hnyCanvas {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
        }
        .lock-content, .hny-content {
            position: relative;
            z-index: 2;
            max-width: 520px;
            width: 100%;
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        .lock-year {
            font-family: 'Cormorant Garamond', serif;
            font-size: clamp(3.8rem, 13vw, 5.6rem);
            font-weight: 600;
            letter-spacing: 0.08em;
            color: #fff6f0;
            line-height: 0.95;
            text-shadow: 0 6px 26px rgba(255, 220, 200, 0.25);
            user-select: none;
            cursor: default;
        }
        .lock-sub {
            font-family: 'Cormorant Garamond', serif;
            font-size: 0.92rem;
            letter-spacing: 0.34em;
            color: rgba(255, 240, 232, 0.8);
            margin-top: 8px;
            text-transform: uppercase;
        }
        .lock-script {
            font-family: 'Great Vibes', cursive;
            font-size: clamp(3.2rem, 11vw, 4.6rem);
            color: #fff8f3;
            margin: 6px 0 26px;
            text-shadow: 0 4px 22px rgba(245, 201, 118, 0.28);
            line-height: 1.05;
        }
        .lock-timer {
            display: flex;
            align-items: flex-start;
            justify-content: center;
            gap: clamp(10px, 3vw, 22px);
            direction: ltr;
            margin-bottom: 26px;
        }
        .lock-unit {
            display: flex;
            flex-direction: column;
            align-items: center;
            min-width: 58px;
        }
        .lock-num {
            font-family: 'Cormorant Garamond', serif;
            font-size: clamp(2.1rem, 7vw, 3.1rem);
            font-weight: 600;
            color: #fff;
            line-height: 1;
            font-variant-numeric: tabular-nums;
        }
        .lock-label {
            font-family: 'Cormorant Garamond', serif;
            font-size: 0.72rem;
            letter-spacing: 0.16em;
            color: rgba(255, 236, 228, 0.72);
            margin-top: 6px;
            text-transform: uppercase;
        }
        .lock-colon {
            font-family: 'Cormorant Garamond', serif;
            font-size: clamp(1.7rem, 5vw, 2.4rem);
            color: rgba(255, 236, 228, 0.45);
            line-height: 1.05;
        }
        .lock-caption {
            font-family: 'Cormorant Garamond', serif;
            font-size: clamp(1.05rem, 3.5vw, 1.3rem);
            color: rgba(255, 240, 232, 0.88);
            margin-bottom: 18px;
        }
        .lock-preview-btn {
            margin-top: 12px;
            background: rgba(255, 255, 255, 0.08);
            border: 1px dashed rgba(245, 201, 118, 0.55);
            color: #ffe7b3;
            padding: 7px 16px;
            border-radius: 999px;
            font-family: 'Cairo', sans-serif;
            font-size: 0.78rem;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.25s ease;
        }
        .lock-preview-btn:hover {
            background: rgba(245, 201, 118, 0.2);
            border-color: var(--gold);
        }

        /* Happy New Year slow reveal */
        .hny-script-wrap {
            direction: ltr;
            overflow: hidden;
            display: inline-block;
            padding: 8px 18px;
        }
        .hny-line {
            font-family: 'Great Vibes', cursive;
            font-size: clamp(3.6rem, 15vw, 6.2rem);
            line-height: 1.06;
            color: #fff8f2;
            text-shadow: 0 0 28px rgba(245, 201, 118, 0.45), 0 4px 16px rgba(0, 0, 0, 0.45);
            white-space: nowrap;
            clip-path: inset(0 100% 0 0);
            opacity: 0;
        }
        .hny-overlay.play .hny-line.line-1 {
            animation: writeReveal 1.9s cubic-bezier(0.32, 0.08, 0.28, 1) 0.35s forwards;
        }
        .hny-overlay.play .hny-line.line-2 {
            animation: writeReveal 2.2s cubic-bezier(0.32, 0.08, 0.28, 1) 2.05s forwards;
        }
        @keyframes writeReveal {
            0% { clip-path: inset(0 100% 0 0); opacity: 0.15; }
            10% { opacity: 1; }
            100% { clip-path: inset(0 0 0 0); opacity: 1; }
        }
        .hny-ar-sub {
            font-family: 'Amiri', serif;
            font-size: clamp(1.2rem, 4vw, 1.55rem);
            color: #ffe2a4;
            margin-top: 14px;
            opacity: 0;
            transform: translateY(10px);
            transition: opacity 0.9s ease, transform 0.9s ease;
        }
        .hny-enter-btn {
            margin-top: 26px;
            opacity: 0;
            transform: translateY(12px);
            transition: opacity 0.9s ease, transform 0.9s ease;
        }
        .hny-overlay.ready .hny-ar-sub,
        .hny-overlay.ready .hny-enter-btn {
            opacity: 1;
            transform: translateY(0);
        }

        /* ===== 3D WEBGL STARGAZER LILY BOUQUET FINALE ===== */
        #bouquetFinale {
            position: fixed;
            inset: 0;
            z-index: 220;
            display: none;
            background: radial-gradient(circle at 50% 46%, rgba(168, 72, 122, 0.24) 0%, #140f1a 38%, #07060b 68%, #030305 100%);
            overflow: hidden;
            touch-action: none;
            user-select: none;
            -webkit-user-select: none;
        }
        #bouquetFinale.active { display: block; animation: bqFadeIn 0.55s ease; }
        @keyframes bqFadeIn { from { opacity: 0; } to { opacity: 1; } }

        #bqCanvas {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            display: block;
            cursor: grab;
        }
        #bqCanvas:active { cursor: grabbing; }

        #bqStartOverlay {
            position: absolute;
            inset: 0;
            z-index: 240;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            gap: 14px;
            background: radial-gradient(ellipse at 50% 45%, rgba(26,18,30,0.92) 0%, rgba(5,5,7,0.97) 70%);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            transition: opacity 0.65s ease, visibility 0.65s ease;
        }
        #bqStartOverlay.hidden { opacity: 0; visibility: hidden; pointer-events: none; }
        #bqStartBtn {
            appearance: none;
            border: 1px solid rgba(244,114,182,0.6);
            background: rgba(244,114,182,0.18);
            color: #fff6fa;
            padding: 15px 34px;
            border-radius: 999px;
            font-family: 'Cairo', sans-serif;
            font-size: 1.08rem;
            font-weight: 800;
            cursor: pointer;
            box-shadow: 0 0 38px rgba(244,114,182,0.34);
            transition: transform 0.2s ease, background 0.2s ease;
        }
        #bqStartBtn:hover { background: rgba(244,114,182,0.32); transform: scale(1.05); }
        #bqStartSub { font-size: 0.78rem; color: rgba(255,228,240,0.62); letter-spacing: 0.05em; }

        #bqBanner {
            position: absolute;
            top: 18px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 225;
            pointer-events: none;
            text-align: center;
            max-width: min(92vw, 560px);
            transition: opacity 0.6s ease;
        }
        #bqBanner.hidden { opacity: 0; }
        #bqBanner .bq-title {
            font-family: 'Amiri', serif;
            font-size: clamp(1.3rem, 3.8vw, 1.85rem);
            color: #fff6fa;
            text-shadow: 0 2px 24px rgba(244, 114, 182, 0.55), 0 0 6px rgba(0,0,0,0.9);
        }
        #bqBanner .bq-sub {
            margin-top: 2px;
            font-size: 0.7rem;
            letter-spacing: 0.14em;
            color: rgba(255, 224, 238, 0.65);
        }

        #bqHint {
            position: absolute;
            top: 14px;
            left: 16px;
            z-index: 226;
            font-size: 0.68rem;
            color: rgba(255,255,255,0.42);
            pointer-events: none;
            direction: ltr;
        }
        @media (max-width: 560px) { #bqHint { display: none; } }

        #bqHud {
            position: absolute;
            bottom: 16px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 230;
            display: flex;
            align-items: center;
            gap: 5px;
            flex-wrap: nowrap;
            padding: 5px 8px;
            background: rgba(14, 14, 20, 0.76);
            backdrop-filter: blur(18px);
            -webkit-backdrop-filter: blur(18px);
            border: 1px solid rgba(255, 255, 255, 0.14);
            border-radius: 999px;
            box-shadow: 0 12px 36px rgba(0,0,0,0.68);
            max-width: calc(100vw - 20px);
            overflow-x: auto;
            scrollbar-width: none;
            direction: ltr;
        }
        #bqHud::-webkit-scrollbar { display: none; }
        .bq-divider { width: 1px; height: 16px; background: rgba(255,255,255,0.16); flex-shrink: 0; margin: 0 2px; }
        .bq-btn {
            appearance: none;
            border: 1px solid transparent;
            background: transparent;
            color: rgba(245, 242, 247, 0.76);
            font-family: 'Cairo', sans-serif;
            font-size: 0.76rem;
            font-weight: 700;
            padding: 6px 11px;
            border-radius: 999px;
            cursor: pointer;
            white-space: nowrap;
            flex-shrink: 0;
            transition: background 0.18s ease, color 0.18s ease, border-color 0.18s ease;
        }
        .bq-btn:hover { background: rgba(255,255,255,0.1); color: #fff; }
        .bq-btn.active {
            background: rgba(244, 114, 182, 0.24);
            border-color: rgba(244, 114, 182, 0.55);
            color: #fff;
        }
        #bqBackBtn {
            position: absolute;
            top: 14px;
            right: 14px;
            z-index: 235;
            background: rgba(18, 18, 26, 0.72);
            border: 1px solid rgba(244,114,182,0.42);
            color: #ffe8f2;
            padding: 6px 13px;
            border-radius: 999px;
            font-family: 'Cairo', sans-serif;
            font-size: 0.76rem;
            font-weight: 700;
            cursor: pointer;
            backdrop-filter: blur(10px);
        }
        #bqBackBtn:hover { background: rgba(244,114,182,0.22); }
        #bqFallback {
            position: absolute;
            inset: 0;
            z-index: 250;
            display: none;
            align-items: center;
            justify-content: center;
            text-align: center;
            padding: 24px;
            color: #fff;
            background: #07060a;
        }

    </style>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
</head>
<body>
    <audio id="bgMusic" src="song.mp3" loop preload="auto"></audio>
    <!-- Pre-Launch Lock Screen: 2027 New Year Countdown -->
    <div class="lock-overlay" id="countdownLock" role="dialog" aria-label="العد التنازلي للكريسماس">
        <canvas id="lockSnowCanvas"></canvas>
        <div class="lock-content">
            <div class="lock-year" id="lockYearTrigger" title="اضغطي هنا">2027</div>
            <div class="lock-sub">NEW YEAR</div>
            <div class="lock-script">Countdown</div>
            <div class="lock-timer">
                <div class="lock-unit">
                    <span class="lock-num" id="cdDays">00</span>
                    <span class="lock-label">DAYS</span>
                </div>
                <span class="lock-colon">:</span>
                <div class="lock-unit">
                    <span class="lock-num" id="cdHours">00</span>
                    <span class="lock-label">HOURS</span>
                </div>
                <span class="lock-colon">:</span>
                <div class="lock-unit">
                    <span class="lock-num" id="cdMins">00</span>
                    <span class="lock-label">MINUTES</span>
                </div>
                <span class="lock-colon">:</span>
                <div class="lock-unit">
                    <span class="lock-num" id="cdSecs">00</span>
                    <span class="lock-label">SECONDS</span>
                </div>
            </div>
            <div class="lock-caption">Come back on the night of December 31, at 11:59 PM.</div>
        </div>
    </div>

    <!-- Animated Happy New Year Celebration Screen -->
    <div class="hny-overlay hidden" id="hnyScreen" aria-label="Happy New Year">
        <canvas id="hnyCanvas"></canvas>
        <div class="hny-content">
            <div class="hny-script-wrap">
                <div class="hny-line line-1">Happy</div>
                <div class="hny-line line-2">New Year</div>
            </div>
            <div class="hny-ar-sub">٢٠٢٧ • كل سنة وإنتي أحلى حاجة في حياتي يا ميور ❤️</div>
            <button type="button" class="btn-primary hny-enter-btn" id="enterJourneyBtn">ادخلي رحلتك ✨ ←</button>
        </div>
    </div>

    <canvas id="snowCanvas"></canvas>
    <canvas id="fireworksCanvas"></canvas>

    <header class="topbar">
        <div class="brand">
            <span>🎄</span>
            <span class="brand-label">كريسماس ميور 2027</span>
        </div>
        <nav class="stage-dots" id="stageDots" aria-label="التنقل بين المحطات"></nav>
        <button class="audio-btn" id="audioBtn" type="button">
            <span id="audioIcon">🎵</span>
            <span id="audioLabel">تشغيل الأغنية</span>
        </button>
    </header>

    <main class="app-main">
        <!-- STAGE 1: Constellation Tree Intro -->
        <section class="stage active" data-stage="0">
            <div class="panel">
                <span class="eyebrow">المحطة ١ من ٨ • مدخل النجوم</span>
                <h1 dir="ltr" style="font-family: 'Cormorant Garamond', serif; letter-spacing: 0.03em;">Always together</h1>
                <p class="subtitle">
                    هنحاول نعملك حاجه تليق بيكي هتشوفيها رغم الضغط اللي عندي❤️. المسي الخمس نجوم خليهم كلهم ينوروا ونبدأ ندخل بقا يمزه😉
                </p>

                <div class="constellation-box" id="constellationBox">
                    <div class="tree-core-glow" id="treeGlow"></div>
                    <svg class="constellation-svg" viewBox="0 0 360 300" aria-hidden="true">
                        <line id="line-0" class="tree-line" x1="180" y1="42" x2="110" y2="128"></line>
                        <line id="line-1" class="tree-line" x1="180" y1="42" x2="250" y2="128"></line>
                        <line id="line-2" class="tree-line" x1="110" y1="128" x2="68" y2="232"></line>
                        <line id="line-3" class="tree-line" x1="250" y1="128" x2="292" y2="232"></line>
                        <line id="line-4" class="tree-line" x1="68" y1="232" x2="292" y2="232"></line>
                    </svg>
                    <button type="button" class="star-node" style="left: 50%; top: 14%;" data-star="0" aria-label="النجمة الأولى">⭐</button>
                    <button type="button" class="star-node" style="left: 30.5%; top: 42.6%;" data-star="1" aria-label="النجمة الثانية">⭐</button>
                    <button type="button" class="star-node" style="left: 69.5%; top: 42.6%;" data-star="2" aria-label="النجمة الثالثة">⭐</button>
                    <button type="button" class="star-node" style="left: 19%; top: 77.3%;" data-star="3" aria-label="النجمة الرابعة">⭐</button>
                    <button type="button" class="star-node" style="left: 81%; top: 77.3%;" data-star="4" aria-label="النجمة الخامسة">⭐</button>
                </div>

                <p class="subtitle" id="starStatus" style="margin-bottom: 12px;">فاضل 5 نجوم عشان الشجرة تنور</p>

                <div class="nav-actions">
                    <button type="button" class="btn-primary" id="startJourneyBtn" disabled>ابدئي الرحلة ←</button>
                </div>
            </div>
        </section>

        <!-- STAGE 2: 2026 Wrapped Stories -->
        <section class="stage" data-stage="1">
            <div class="panel">
                <span class="eyebrow">المحطة ٢ من ٨ • ملخص السنة</span>
                <h2>2026 Wrapped ✨</h2>
                <p class="subtitle">ملخص سريع كده عن 2026 واحنا مع بعض 💕.</p>

                <div class="story-frame" id="storyFrame">
                    <div>
                        <div class="story-bars" id="storyBars"></div>
                        <div class="story-emoji" id="storyEmoji"></div>
                        <div class="story-title" id="storyTitle"></div>
                        <div class="story-stat" id="storyStat"></div>
                        <p class="story-text" id="storyText"></p>
                    </div>
                    <div class="story-controls">
                        <button type="button" class="btn-secondary" id="storyPrevBtn">السابق</button>
                        <span id="storyCounter" style="font-size:0.82rem; font-weight:700; opacity:0.9;">1 / 4</span>
                        <button type="button" class="btn-secondary" id="storyNextBtn">التالي</button>
                    </div>
                </div>

                <div class="nav-actions">
                    <button type="button" class="btn-secondary" data-nav="prev">→ رجوع</button>
                    <button type="button" class="btn-primary" id="toGameBtn" data-nav="next" style="display:none;">ادخلي علي اللعبه 😂←</button>
                </div>
            </div>
        </section>

        <!-- STAGE 3: Gift Catching Mini-Game -->
        <section class="stage" data-stage="2">
            <div class="panel">
                <span class="eyebrow">المحطة ٣ من ٨ • لعبة الكريسماس</span>
                <h2>جمّعي الهدايا في ١٥ ثانية 🎁</h2>
                <p class="subtitle">حركي الزلاجه بصباعك وجمعي الهدايا</p>

                <div class="game-hud">
                    <div class="hud-pill">النقاط: <span id="gameScore">0</span></div>
                    <div class="hud-pill">الوقت: <span id="gameTime">15</span> ث</div>
                </div>

                <div class="game-wrap">
                    <canvas id="gameCanvas" width="420" height="300"></canvas>
                    <div class="game-overlay" id="gameOverlay">
                        <div style="font-size: 2.5rem;" id="gameOverlayIcon">🛷</div>
                        <div style="font-weight: 800; font-size: 1.1rem; color: var(--gold-soft);" id="gameOverlayTitle">جاهزة للتحدي؟</div>
                        <p style="font-size: 0.88rem; color: var(--muted);" id="gameOverlayDesc">كل هدية بـ +10 نقاط والقلب بـ +20 نقطة</p>
                        <button type="button" class="btn-primary" id="startGameBtn">ابدئي اللعب</button>
                    </div>
                </div>

                <div class="nav-actions">
                    <button type="button" class="btn-secondary" data-nav="prev">→ رجوع</button>
                    <button type="button" class="btn-primary" id="toGiftsBtn" data-nav="next" style="display:none;">افتحي الهدايا 🎁 ←</button>
                </div>
            </div>
        </section>

        <!-- STAGE 4: 6 Interactive Gift Boxes -->
        <section class="stage" data-stage="3">
            <div class="panel">
                <span class="eyebrow">المحطة ٤ من ٨ • الهدايا بتاعتك</span>
                <h2>٤ هدايا مستخبية ليكي 🎄</h2>
                <p class="subtitle">افتحي اي بوكس وشوفي فيه اي (<span id="openedCount">0</span> / 4).</p>

                <div class="gifts-grid" id="giftsGrid"></div>

                <div class="nav-actions">
                    <button type="button" class="btn-secondary" data-nav="prev">→ رجوع</button>
                    <button type="button" class="btn-primary" data-nav="next">صورنا ←</button>
                </div>
            </div>
        </section>

        <!-- STAGE 5: 3D Flip Polaroid Album -->
        <section class="stage" data-stage="4">
            <div class="panel">
                <span class="eyebrow">المحطة ٥ من ٨ • صورنا</span>
                <h2>اغلى صور بينا</h2>
                <p class="subtitle">دوسي علي اي صوره واقري الكلام اللي في الضهر ❤️</p>

                <div class="polaroid-grid" id="polaroidGrid"></div>

                <div class="nav-actions">
                    <button type="button" class="btn-secondary" data-nav="prev">→ رجوع</button>
                    <button type="button" class="btn-primary" data-nav="next">اهم حاجه بقا ←</button>
                </div>
            </div>
        </section>

        <!-- STAGE 6: Why You? Reason Generator -->
        <section class="stage" data-stage="5">
            <div class="panel">
                <span class="eyebrow">المحطة ٦ من ٨ • ليه إنتي؟</span>
                <h2>١٢ سبب بيخلّوكي غير أي حد 💫</h2>
                <p class="subtitle">كل ما تدوسي على الزرار يطلعلك كارت جديد بكلام من القلب.</p>

                <div class="reason-card" id="reasonCard">
                    <span class="reason-num" id="reasonNum">سبب 1 من 12</span>
                    <div class="reason-text" id="reasonText"></div>
                </div>

                <button type="button" class="btn-secondary" id="nextReasonBtn">كمان سبب ✨</button>

                <div class="nav-actions">
                    <button type="button" class="btn-secondary" data-nav="prev">→ رجوع</button>
                    <button type="button" class="btn-primary" data-nav="next">بتتمني اي في ٢٠٢٧ ←</button>
                </div>
            </div>
        </section>

        <!-- STAGE 7: 2027 Time Capsule Ticket -->
        <section class="stage" data-stage="6">
            <div class="panel">
                <span class="eyebrow">المحطة ٧ من ٨ • تذكرة ٢٠٢٧</span>
                <h2>اختاري أمنياتك للسنة الجديدة 🎟️</h2>
                <p class="subtitle">اختاري الحاجات اللي نفسك نعملها سوا في ٢٠٢٧ واكتبي أمنيتك عشان تتطبعلك في تذكرة رسمية!</p>

                <div class="wish-chips" id="wishChips"></div>

                <input type="text" id="customWishInput" class="wish-input" maxlength="80" placeholder="اكتبي هنا أي أمنية أو خروجة في نفسك لـ ٢٠٢٧...">

                <div>
                    <button type="button" class="btn-primary" id="buildTicketBtn">اصنعي تذكرة ٢٠٢٧ ✨</button>
                </div>

                <div class="ticket" id="ticketPreview">
                    <div class="ticket-head">
                        <span class="ticket-title">🎫 تذكرة ٢٠٢٧ الرسمية — ميور</span>
                        <span style="font-size:0.78rem; color:var(--muted);">NO. 2027-01</span>
                    </div>
                    <ul class="ticket-list" id="ticketList"></ul>
                    <div class="ticket-custom" id="ticketCustom" style="display:none;"></div>
                    <div style="margin-top:10px; font-size:0.76rem; color:var(--muted); text-align:center;">
                        خديها اسكرين وابعتهالي متشغليش دماغك 😂😂
                    </div>
                </div>

                <div class="nav-actions">
                    <button type="button" class="btn-secondary" data-nav="prev">→ رجوع</button>
                    <button type="button" class="btn-primary" data-nav="next">الرسالة الأخيرة 🎆 ←</button>
                </div>
            </div>
        </section>

        <!-- STAGE 8: Cinematic Fireworks Finale -->
        <section class="stage" data-stage="7">
            <div class="panel">
                <span class="eyebrow">المحطة ٨ من ٨ • الخاتمة</span>
                <h2>كل سنة وانتي دايما معايا سنين عمري كلها 🎆</h2>
                <p class="subtitle" style="margin-bottom: 10px;">اضغطي في أي مكان على الشاشة عشان تطلّعي صواريخ اكتر😂</p>

                <div class="letter-box">
                    ميورر ي ميورررررر انا عمري ما اقطع حاجه معودك عليها برضه انتي عارفه مش انا اللي اعمل كد عاملهالك وانتي عارفه كد كد الفاينل بتاعي خلاص اشتغل حاولت اعمل حاجه مخدتش فيها وقتي بس مينفعش كنت معملهاش<br><br>
                    بصي بقا يبنتي ان شاء الله السنه دي تكون سعيده عليا وعليكي ونبقي من نصيب بعض ويارب يجعلنا خير لبعض وننسي اي حاجه زعلتنا من بعض السنه جديده بمشاكل جديده طبعا هتبقي بينا وطبعا هنعمل فيها ذكريات فيها كد كد انا وانتي مينفعش نكون غير لبعض خلاص وايدك اللي انا بحبها دي عمري ما اخليها لحد غيري اصلا ولا حضنك اللي هكون ان شاء الله في الحلال معايا انا بس ع العموم حبيت افرحك واعملك حاجه بسيطه كد ويارب تخليكي مبسوطه ويارب اشوفك اسعد انسانه في الدنيا ينن عيني بحبك يبطتي.❤️🫂<br><br>
                    Merry Christmas ي نصي التاني🫂
                    <div class="letter-sign"><span>— يوسف</span><span class="sig-heart">❤️</span></div>
                </div>

                <div class="nav-actions">
                    <button type="button" class="btn-primary" id="openBouquetBtn">آخر حاجة هتفاجئك 💐 ←</button>
                    <button type="button" class="btn-primary" id="restartBtn">عيدي الرحلة من الأول ↺</button>
                </div>
            </div>
        </section>
    </main>

    <div class="gift-modal" id="giftModal" role="dialog" aria-modal="true" aria-labelledby="giftPaperTitle">
        <div class="gift-paper">
            <div class="gift-paper-icon" id="giftPaperIcon">🎁</div>
            <div class="gift-paper-title" id="giftPaperTitle"></div>
            <div class="gift-paper-text" id="giftPaperText"></div>
            <button type="button" class="gift-paper-close" id="closeGiftModalBtn">تمام يحبي ❤️</button>
        </div>
    </div>

    <!-- Grand Finale: 3D WebGL Stargazer Lily Bouquet & Blue Morpho Butterfly -->
    <div id="bouquetFinale" aria-label="3D Flower Bouquet Surprise">
        <canvas id="bqCanvas"></canvas>
        <div id="bqStartOverlay">
            <button type="button" id="bqStartBtn">يلا بينا 😉❤️</button>
            <div id="bqStartSub">Tap to bloom ✨</div>
        </div>
        <div id="bqBanner" class="hidden">
            <div class="bq-title">ليكي إنتي بس يا ميور ❤️</div>
            <div class="bq-sub">STARGAZER LILY BOUQUET</div>
        </div>
        <div id="bqHint">Drag to rotate · Scroll to zoom</div>
        <button type="button" id="bqBackBtn">→ رجوع للرسالة</button>
        <div id="bqHud">
            <button type="button" class="bq-btn" id="bqReplay">↻ Replay</button>
            <button type="button" class="bq-btn active" id="bqCinema">▶ Cinema</button>
            <button type="button" class="bq-btn" id="bqZoom">⊕ Close-up</button>
            <button type="button" class="bq-btn" id="bqTile">▦ Mosaic</button>
            <span class="bq-divider"></span>
            <button type="button" class="bq-btn active" id="bqMusic">♪ On</button>
        </div>
        <div id="bqFallback">معلش المتصفح مش داعم عرض الـ 3D حالياً، جربي تفتحي من كروم أو سفاري.</div>
    </div>

    <div class="toast" id="toast"></div>

    <script>
        (function() {
            const TOTAL_STAGES = 8;
            let currentStage = 0;
            const visitedStages = new Set([0]);

            // Toast helper
            const toastEl = document.getElementById('toast');
            let toastTimer = null;
            function showToast(msg) {
                toastEl.textContent = msg;
                toastEl.classList.add('show');
                clearTimeout(toastTimer);
                toastTimer = setTimeout(() => toastEl.classList.remove('show'), 2200);
            }

            // Web Audio API Music Box (Gentle Winter Chime)
            let audioCtx = null;
            let musicPlaying = false;
            let musicInterval = null;
            const melody = [
                392, 523.25, 523.25, 587.33, 523.25, 493.88, 440, 440,
                440, 587.33, 587.33, 659.25, 587.33, 523.25, 493.88, 392,
                392, 659.25, 659.25, 698.46, 659.25, 587.33, 523.25, 440
            ];
            let noteIdx = 0;

            function ensureAudio() {
                if (!audioCtx) {
                    const AudioContext = window.AudioContext || window.webkitAudioContext;
                    if (AudioContext) audioCtx = new AudioContext();
                }
                if (audioCtx && audioCtx.state === 'suspended') {
                    audioCtx.resume().catch(() => {});
                }
            }

            function playChime(freq, duration = 0.55, vol = 0.045) {
                if (!audioCtx) return;
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.type = 'sine';
                osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
                gain.gain.setValueAtTime(0.0001, audioCtx.currentTime);
                gain.gain.exponentialRampToValueAtTime(vol, audioCtx.currentTime + 0.03);
                gain.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + duration);
                osc.connect(gain);
                gain.connect(audioCtx.destination);
                osc.start();
                osc.stop(audioCtx.currentTime + duration + 0.02);
            }

            const bgMusic = document.getElementById('bgMusic');
            const audioBtn = document.getElementById('audioBtn');
            const audioLabel = document.getElementById('audioLabel');
            const audioIcon = document.getElementById('audioIcon');

            function startMusic() {
                if (musicPlaying) return;
                ensureAudio();
                bgMusic.volume = 0.85;
                const playPromise = bgMusic.play();
                if (playPromise && typeof playPromise.then === 'function') {
                    playPromise.then(() => {
                        musicPlaying = true;
                        audioLabel.textContent = 'إيقاف الأغنية';
                        audioIcon.textContent = '🔊';
                    }).catch(() => {
                        // Fallback softly if autoplay blocked or song.mp3 missing in preview
                        musicPlaying = true;
                        audioLabel.textContent = 'إيقاف الموسيقى';
                        audioIcon.textContent = '🔊';
                        musicInterval = setInterval(() => {
                            playChime(melody[noteIdx % melody.length], 0.65, 0.04);
                            noteIdx++;
                        }, 430);
                    });
                } else {
                    musicPlaying = true;
                    audioLabel.textContent = 'إيقاف الأغنية';
                    audioIcon.textContent = '🔊';
                }
            }

            function stopMusic() {
                musicPlaying = false;
                bgMusic.pause();
                clearInterval(musicInterval);
                audioLabel.textContent = 'تشغيل الأغنية';
                audioIcon.textContent = '🎵';
            }

            audioBtn.addEventListener('click', () => {
                if (!musicPlaying) startMusic();
                else stopMusic();
            });

            // Stage Navigation
            const stages = Array.from(document.querySelectorAll('.stage'));
            const dotsWrap = document.getElementById('stageDots');
            const fwCanvas = document.getElementById('fireworksCanvas');

            function buildDots() {
                dotsWrap.innerHTML = '';
                for (let i = 0; i < TOTAL_STAGES; i++) {
                    const b = document.createElement('button');
                    b.type = 'button';
                    b.className = 'dot-btn' + (i === currentStage ? ' active' : (visitedStages.has(i) ? ' done' : ''));
                    b.title = `المحطة ${i + 1}`;
                    b.setAttribute('aria-label', `انتقال إلى المحطة ${i + 1}`);
                    b.addEventListener('click', () => goToStage(i));
                    dotsWrap.appendChild(b);
                }
            }

            function goToStage(idx) {
                if (idx < 0 || idx >= TOTAL_STAGES) return;
                if (currentStage === 2 && idx !== 2) stopGameLoop();
                currentStage = idx;
                visitedStages.add(idx);
                stages.forEach((s, i) => s.classList.toggle('active', i === idx));
                buildDots();
                fwCanvas.classList.toggle('active', idx === 7);
                if (idx === 7) launchFireworkBurst(3);
                window.scrollTo({ top: 0, behavior: 'smooth' });
            }

            document.querySelectorAll('[data-nav="next"]').forEach(btn => {
                btn.addEventListener('click', () => goToStage(currentStage + 1));
            });
            document.querySelectorAll('[data-nav="prev"]').forEach(btn => {
                btn.addEventListener('click', () => goToStage(currentStage - 1));
            });
            buildDots();

            // Snowfall Background
            const snowCanvas = document.getElementById('snowCanvas');
            const snowCtx = snowCanvas.getContext('2d');
            let snowflakes = [];

            function resizeSnow() {
                snowCanvas.width = window.innerWidth;
                snowCanvas.height = window.innerHeight;
                fwCanvas.width = window.innerWidth;
                fwCanvas.height = window.innerHeight;
                const count = Math.min(80, Math.floor(window.innerWidth / 14));
                snowflakes = Array.from({ length: count }, () => ({
                    x: Math.random() * snowCanvas.width,
                    y: Math.random() * snowCanvas.height,
                    r: Math.random() * 2.4 + 0.9,
                    vy: Math.random() * 0.8 + 0.35,
                    vx: (Math.random() - 0.5) * 0.4,
                    alpha: Math.random() * 0.65 + 0.25
                }));
            }
            window.addEventListener('resize', resizeSnow);
            resizeSnow();

            function drawSnow() {
                snowCtx.clearRect(0, 0, snowCanvas.width, snowCanvas.height);
                snowflakes.forEach(f => {
                    snowCtx.beginPath();
                    snowCtx.arc(f.x, f.y, f.r, 0, Math.PI * 2);
                    snowCtx.fillStyle = `rgba(240, 246, 255, ${f.alpha})`;
                    snowCtx.fill();
                    f.y += f.vy;
                    f.x += f.vx;
                    if (f.y > snowCanvas.height + 5) { f.y = -5; f.x = Math.random() * snowCanvas.width; }
                    if (f.x > snowCanvas.width + 5) f.x = -5;
                    if (f.x < -5) f.x = snowCanvas.width + 5;
                });
                requestAnimationFrame(drawSnow);
            }
            drawSnow();

            // STAGE 1: Constellation Tree
            const starNodes = Array.from(document.querySelectorAll('.star-node'));
            const litStars = new Set();
            const starStatus = document.getElementById('starStatus');
            const treeGlow = document.getElementById('treeGlow');
            const startJourneyBtn = document.getElementById('startJourneyBtn');
            const lineMap = [
                { id: 'line-0', req: [0, 1] },
                { id: 'line-1', req: [0, 2] },
                { id: 'line-2', req: [1, 3] },
                { id: 'line-3', req: [2, 4] },
                { id: 'line-4', req: [3, 4] }
            ];

            starNodes.forEach(btn => {
                btn.addEventListener('click', () => {
                    ensureAudio();
                    if (!musicPlaying) startMusic();
                    const id = Number(btn.dataset.star);
                    if (!litStars.has(id)) {
                        litStars.add(id);
                        btn.classList.add('lit');
                        playChime(523 + id * 85, 0.45, 0.06);
                    }
                    lineMap.forEach(l => {
                        if (litStars.has(l.req[0]) && litStars.has(l.req[1])) {
                            document.getElementById(l.id).classList.add('lit');
                        }
                    });
                    const left = 5 - litStars.size;
                    if (left > 0) {
                        starStatus.textContent = `شاطرة! فاضل ${left} ${left === 1 ? 'نجمة' : 'نجوم'} والشجرة تنور`;
                    } else {
                        starStatus.textContent = 'الشجرة نورت كلها! جاهزة تبدئي؟ 🎄✨';
                        treeGlow.classList.add('lit');
                        startJourneyBtn.disabled = false;
                        playChime(784, 0.9, 0.07);
                    }
                });
            });

            startJourneyBtn.addEventListener('click', () => goToStage(1));

            // STAGE 2: 2026 Wrapped Stories
            const stories = [
                {
                    bg: 'linear-gradient(155deg, #1b4332 0%, #0a1f1c 100%)',
                    emoji: '🫂',
                    title: 'أكتر حاجة ميزت السنة',
                    stat: '100% عدم التخلي عن بعض',
                    text: 'مهما بعدنا ومهما يحصل بينا بنرجع لبعض في الاخر ومش بنتخلي عن بعض لاخر العمر'
                },
                {
                    bg: 'linear-gradient(155deg, #6d1b2c 0%, #240c18 100%)',
                    emoji: '💬',
                    title: 'إحصائية خاصة بيكي',
                    stat: '∞ مرة',
                    text: 'عدد المرات اللي بتيجي فيها في بالي اول ما نعمل حاجه جديده او في حاجه بنجح فيها اول واحده بحب اشاركها فرحتي'
                },
                {
                    bg: 'linear-gradient(155deg, #1c315e 0%, #0c1630 100%)',
                    emoji: '❤️',
                    title: 'المبدأ في 2027 ان شاء الله',
                    stat: '',
                    text: 'مهما بينا اي منخليش حد يراكم من التاني كفايه حاجات السنين اللي فاتت ونخلي السنه دي لحد ما كويسه ومش معني كده مش هيحصل مشاكل اكيد هيحصل بس نعقل التصرف معاها💕'
                },
                {
                    bg: 'linear-gradient(155deg, #6b4b16 0%, #231807 100%)',
                    emoji: '⭐',
                    title: 'مكانك عندي',
                    stat: 'رقم ١',
                    text: 'مهما كنا مش قدام بعض دايما وبرغم ان كليتنا مش في نفس الحته وبعاد عن عيون بعض بس مكانك زي ما هو يست البنات🫂'
                }
            ];
            let storyIdx = 0;
            const visitedStories = new Set([0]);
            const toGameBtn = document.getElementById('toGameBtn');
            const storyFrame = document.getElementById('storyFrame');
            const storyBars = document.getElementById('storyBars');
            const storyEmoji = document.getElementById('storyEmoji');
            const storyTitle = document.getElementById('storyTitle');
            const storyStat = document.getElementById('storyStat');
            const storyText = document.getElementById('storyText');
            const storyCounter = document.getElementById('storyCounter');

            function renderStory() {
                const s = stories[storyIdx];
                visitedStories.add(storyIdx);
                storyFrame.style.background = s.bg;
                storyEmoji.textContent = s.emoji;
                storyTitle.textContent = s.title;
                if (s.stat) {
                    storyStat.style.display = 'block';
                    storyStat.textContent = s.stat;
                } else {
                    storyStat.style.display = 'none';
                    storyStat.textContent = '';
                }
                storyText.textContent = s.text;
                storyCounter.textContent = `${storyIdx + 1} / ${stories.length}`;
                storyBars.innerHTML = stories.map((_, i) => {
                    const cls = i < storyIdx ? 'done' : (i === storyIdx ? 'active' : '');
                    return `<div class="story-bar ${cls}"><div class="story-bar-fill"></div></div>`;
                }).join('');
                if (toGameBtn) {
                    toGameBtn.style.display = visitedStories.size >= stories.length ? 'inline-flex' : 'none';
                }
            }
            document.getElementById('storyNextBtn').addEventListener('click', (e) => {
                e.stopPropagation();
                storyIdx = (storyIdx + 1) % stories.length;
                renderStory();
            });
            document.getElementById('storyPrevBtn').addEventListener('click', (e) => {
                e.stopPropagation();
                storyIdx = (storyIdx - 1 + stories.length) % stories.length;
                renderStory();
            });
            storyFrame.addEventListener('click', () => {
                storyIdx = (storyIdx + 1) % stories.length;
                renderStory();
            });
            renderStory();

            // STAGE 3: Mini Game (Catch Gifts)
            const gameCanvas = document.getElementById('gameCanvas');
            const gCtx = gameCanvas.getContext('2d');
            const gameScoreEl = document.getElementById('gameScore');
            const gameTimeEl = document.getElementById('gameTime');
            const gameOverlay = document.getElementById('gameOverlay');
            const gameOverlayIcon = document.getElementById('gameOverlayIcon');
            const gameOverlayTitle = document.getElementById('gameOverlayTitle');
            const gameOverlayDesc = document.getElementById('gameOverlayDesc');
            const startGameBtn = document.getElementById('startGameBtn');

            let gameRunning = false;
            let gameScore = 0;
            let gameTime = 15;
            let playerX = 210;
            let items = [];
            let spawnTick = 0;
            let gameRaf = null;
            let gameTimerInterval = null;

            function stopGameLoop() {
                gameRunning = false;
                if (gameRaf) cancelAnimationFrame(gameRaf);
                if (gameTimerInterval) clearInterval(gameTimerInterval);
            }

            function drawGameFrame() {
                gCtx.clearRect(0, 0, gameCanvas.width, gameCanvas.height);

                // Snow ground
                gCtx.fillStyle = '#eef4ff';
                gCtx.beginPath();
                gCtx.roundRect(0, 268, gameCanvas.width, 40, [18, 18, 0, 0]);
                gCtx.fill();

                // Player sleigh
                gCtx.font = '38px serif';
                gCtx.textAlign = 'center';
                gCtx.fillText('🛷', playerX, 264);

                // Items
                gCtx.font = '28px serif';
                items.forEach(it => gCtx.fillText(it.icon, it.x, it.y));
            }

            function updateGame() {
                if (!gameRunning) return;
                spawnTick++;
                if (spawnTick % 26 === 0) {
                    const isHeart = Math.random() > 0.72;
                    items.push({
                        x: Math.random() * (gameCanvas.width - 50) + 25,
                        y: -10,
                        vy: Math.random() * 1.9 + 2.4,
                        icon: isHeart ? '❤️' : (Math.random() > 0.5 ? '🎁' : '🎄'),
                        pts: isHeart ? 20 : 10
                    });
                }

                items.forEach(it => it.y += it.vy);
                items = items.filter(it => {
                    if (it.y > 235 && it.y < 276 && Math.abs(it.x - playerX) < 38) {
                        gameScore += it.pts;
                        gameScoreEl.textContent = gameScore;
                        playChime(it.pts === 20 ? 880 : 660, 0.16, 0.045);
                        return false;
                    }
                    return it.y < 320;
                });

                drawGameFrame();
                gameRaf = requestAnimationFrame(updateGame);
            }

            function startGame() {
                ensureAudio();
                stopGameLoop();
                gameScore = 0;
                gameTime = 15;
                items = [];
                spawnTick = 0;
                playerX = 210;
                gameScoreEl.textContent = '0';
                gameTimeEl.textContent = '15';
                gameOverlay.classList.add('hidden');
                gameRunning = true;

                gameTimerInterval = setInterval(() => {
                    gameTime--;
                    gameTimeEl.textContent = gameTime;
                    if (gameTime <= 0) {
                        stopGameLoop();
                        gameOverlayIcon.textContent = '🎉';
                        gameOverlayTitle.textContent = `جبتي ${gameScore} نقطة!`;
                        gameOverlayDesc.textContent = 'عاش امزتي شوفي اللي جمعتيه بقا😂😉';
                        startGameBtn.textContent = 'العب تاني';
                        gameOverlay.classList.remove('hidden');
                        const toGiftsBtn = document.getElementById('toGiftsBtn');
                        if (toGiftsBtn) toGiftsBtn.style.display = 'inline-flex';
                    }
                }, 1000);

                updateGame();
            }

            function setPlayerFromClientX(clientX) {
                const rect = gameCanvas.getBoundingClientRect();
                const relX = ((clientX - rect.left) / rect.width) * gameCanvas.width;
                playerX = Math.max(30, Math.min(gameCanvas.width - 30, relX));
                if (!gameRunning) drawGameFrame();
            }

            gameCanvas.addEventListener('pointermove', (e) => setPlayerFromClientX(e.clientX));
            gameCanvas.addEventListener('pointerdown', (e) => setPlayerFromClientX(e.clientX));
            startGameBtn.addEventListener('click', startGame);
            drawGameFrame();

            // STAGE 4: 4 Gift Boxes with Pop-up Paper Modal
            const gifts = [
                {
                    icon: '☕',
                    label: 'خروجه',
                    title: 'خروجه',
                    text: 'وعد مني ليكي عندك خروجه لاي مكان عايزه خططي وشوفي واختاري المعاد والباقي كله عليا يحبي❤️\nانوي انتي بس وملكيش دعوه 😂❤️'
                },
                {
                    icon: '🤝',
                    label: 'وعد 2027',
                    title: 'وعد 2027',
                    text: 'وعد مني عمري ما هاذيكي تاني مهما حصل زي زمان ولا عمري اجي عليكي في حياتي تاني بمجرد انك مبينه حبك ليا🫂'
                },
                {
                    icon: '💌',
                    label: 'كلمه ليكي',
                    title: 'كلمه ليكي',
                    text: 'رفضك لاي حد عايز يتقدملك وانك مستنياني صدقيني دا حاجه كبيره اوي عندي ومخلياني شايفك اول حاجه في حياتي كلها والله. بحبك💕🫂'
                },
                {
                    icon: '✨',
                    label: 'اخر حاجه',
                    title: 'اخر حاجه',
                    text: 'اتمني اي حاجه مني وان شاء الله نعملهالك يبنتي وحته مني 😂❤️'
                }
            ];
            const openedGifts = new Set();
            const giftsGrid = document.getElementById('giftsGrid');
            const openedCount = document.getElementById('openedCount');
            const giftModal = document.getElementById('giftModal');
            const giftPaperIcon = document.getElementById('giftPaperIcon');
            const giftPaperTitle = document.getElementById('giftPaperTitle');
            const giftPaperText = document.getElementById('giftPaperText');
            const closeGiftModalBtn = document.getElementById('closeGiftModalBtn');

            function openGiftModal(g) {
                giftPaperIcon.textContent = g.icon;
                giftPaperTitle.textContent = g.title;
                giftPaperText.textContent = g.text;
                giftModal.classList.add('show');
            }
            function closeGiftModal() {
                giftModal.classList.remove('show');
            }
            closeGiftModalBtn.addEventListener('click', closeGiftModal);
            giftModal.addEventListener('click', (e) => {
                if (e.target === giftModal) closeGiftModal();
            });

            gifts.forEach((g, idx) => {
                const btn = document.createElement('button');
                btn.type = 'button';
                btn.className = 'gift-box';
                btn.innerHTML = `<span class="gift-icon">🎁</span><span class="gift-label">${g.label}</span>`;
                btn.addEventListener('click', () => {
                    ensureAudio();
                    openedGifts.add(idx);
                    btn.classList.add('opened');
                    btn.querySelector('.gift-icon').textContent = '🎊';
                    openedCount.textContent = openedGifts.size;
                    openGiftModal(g);
                    playChime(700 + idx * 55, 0.32, 0.055);
                });
                giftsGrid.appendChild(btn);
            });

            // STAGE 5: Polaroid 3D Flip Cards (Real Photos)
            const polaroids = [
                {
                    img: 'https://i.postimg.cc/JhdkHBpp/photo-2026-12-20-20-24-23.jpg',
                    cap: 'اول تريند بينا',
                    note: 'تقريبا كان اول تريند نعمله سوا ويومها رسمتي علي ايدي بليب جلاس 😂❤️'
                },
                {
                    img: 'https://i.postimg.cc/T2BBq7yY/photo-2026-12-20-20-24-28.jpg',
                    cap: 'اقرب حاجه لقلبي',
                    note: 'اول مره كنت امسك ايدك وكانت ومازلت اغلي حاجه عندي واقرب حاجه لقلبي وكان يوم 2/6/2024 💕'
                },
                {
                    img: 'https://i.postimg.cc/13vHMXWK/photo-2026-12-20-20-24-29.jpg',
                    cap: 'موقف بينا ❤️',
                    note: 'ايام طارق سرور وحلاوته والوقفه اللي كانت قبل الدرس اللي كانت بتصبرنا علي طارق والعيال اللي هناك 😂😂🫂'
                },
                {
                    img: 'https://i.postimg.cc/N0rHTjZr/photo-2026-12-20-20-22-06.jpg',
                    cap: 'ايام الاسناب 😂❤️',
                    note: 'الاستريكات بقا وكد علي الاسناب وكان الاسكور بينا كتير ولولا الزمن كان زمانه داخل في ال1000 وشويه دلوقتي 😂❤️'
                }
            ];
            const polaroidGrid = document.getElementById('polaroidGrid');
            polaroids.forEach(p => {
                const card = document.createElement('div');
                card.className = 'flip-card';
                card.innerHTML = `
                    <div class="flip-inner">
                        <div class="flip-front">
                            <div class="polaroid-art" style="background:#1c1614">
                                <img src="${p.img}" alt="${p.cap}" loading="lazy">
                                <span class="polaroid-tag">دوسي اقلبيها ↻</span>
                            </div>
                            <div class="polaroid-cap">${p.cap}</div>
                        </div>
                        <div class="flip-back">${p.note}</div>
                    </div>
                `;
                card.addEventListener('click', () => card.classList.toggle('flipped'));
                polaroidGrid.appendChild(card);
            });

            // STAGE 6: Reason Generator
            const reasons = [
                'لان مجرد كلامي معاكي وقت الخنقه بينسيني اي حاجه',
                'لإنك بتفهمي اللي في دماغي من غير ما أتكلم كتير.',
                'لإن وجودك بيخليني عايز أكون أحسن نسخة من نفسي.',
                'لان قلبك ابيض ومش بتزيفي مشاعرك ومش بتتصنعي الحب',
                'لإن الهزار معاكي ليه طعم ميتكررش مع أي حد تاني.',
                'لإن التفاصيل الصغيرة اللي بتلاحظيها بتفرحني جداً.',
                'لانك دايما مجرد ما تعرفي اني فيا اي مرض عمرك ما سيبتيني',
                'لان لما بكلمك قبل ما انام بنام مرتاح ومبسوط وبالي مستريح',
                'لإنك بتعرفي إمتى أبقى محتاجك جنبي بجد.',
                'لإن شكلك وانتي مبسوطة أحلى منظر ممكن أشوفه.',
                'لان برغم اي خلاف بينا في سبب بخلينا نرجع لبعض تاني',
                'ولانك ببساطه بنتي وحبيبتي وكل حاجه ليا ❤️🫂'
            ];
            let reasonIdx = 0;
            const reasonCard = document.getElementById('reasonCard');
            const reasonNum = document.getElementById('reasonNum');
            const reasonText = document.getElementById('reasonText');

            function renderReason() {
                reasonNum.textContent = `سبب ${reasonIdx + 1} من ${reasons.length}`;
                reasonText.textContent = reasons[reasonIdx];
            }
            document.getElementById('nextReasonBtn').addEventListener('click', () => {
                reasonCard.classList.add('pop');
                setTimeout(() => {
                    reasonIdx = (reasonIdx + 1) % reasons.length;
                    renderReason();
                    reasonCard.classList.remove('pop');
                }, 180);
            });
            renderReason();

            // STAGE 7: 2027 Capsule Ticket
            const wishOptions = [
                'يوم طويل سوا من غير استعجال',
                'نخرجوا في اسكندريه سوا',
                'نتصور صور أحلى وأكتر',
                'ندخل سينما ونتفرج علي فيلم بزوقك',
                'نبدأ السنه واحنا عمرنا ما نتخلي عن بعض'
            ];
            const selectedWishes = new Set([wishOptions[0], wishOptions[4]]);
            const wishChips = document.getElementById('wishChips');
            const customWishInput = document.getElementById('customWishInput');
            const ticketPreview = document.getElementById('ticketPreview');
            const ticketList = document.getElementById('ticketList');
            const ticketCustom = document.getElementById('ticketCustom');

            wishOptions.forEach(w => {
                const chip = document.createElement('button');
                chip.type = 'button';
                chip.className = 'wish-chip' + (selectedWishes.has(w) ? ' selected' : '');
                chip.textContent = w;
                chip.addEventListener('click', () => {
                    if (selectedWishes.has(w)) {
                        selectedWishes.delete(w);
                        chip.classList.remove('selected');
                    } else {
                        selectedWishes.add(w);
                        chip.classList.add('selected');
                    }
                });
                wishChips.appendChild(chip);
            });

            document.getElementById('buildTicketBtn').addEventListener('click', () => {
                if (selectedWishes.size === 0 && !customWishInput.value.trim()) {
                    showToast('اختاري أمنية واحدة على الأقل ✨');
                    return;
                }
                ticketList.innerHTML = Array.from(selectedWishes).map(w => `<li>✦ ${w}</li>`).join('');
                const customVal = customWishInput.value.trim();
                if (customVal) {
                    ticketCustom.style.display = 'block';
                    ticketCustom.textContent = `أمنيتك الخاصة: "${customVal}"`;
                } else {
                    ticketCustom.style.display = 'none';
                }
                ticketPreview.classList.add('show');
                showToast('تذكرة ٢٠٢٧ جاهزة! 🎟️');
            });

            // STAGE 8: Fireworks Canvas
            const fwCtx = fwCanvas.getContext('2d');
            let particles = [];
            const fwColors = ['#f5c976', '#ff6b81', '#7bed9f', '#70a1ff', '#ffeaa7'];

            function spawnFirework(x, y) {
                const color = fwColors[Math.floor(Math.random() * fwColors.length)];
                for (let i = 0; i < 34; i++) {
                    const angle = (Math.PI * 2 * i) / 34;
                    const speed = Math.random() * 3.4 + 1.4;
                    particles.push({
                        x, y,
                        vx: Math.cos(angle) * speed,
                        vy: Math.sin(angle) * speed,
                        life: 1,
                        decay: Math.random() * 0.015 + 0.012,
                        color
                    });
                }
            }

            function launchFireworkBurst(count = 2) {
                for (let i = 0; i < count; i++) {
                    setTimeout(() => {
                        spawnFirework(
                            Math.random() * fwCanvas.width * 0.7 + fwCanvas.width * 0.15,
                            Math.random() * fwCanvas.height * 0.45 + fwCanvas.height * 0.12
                        );
                    }, i * 320);
                }
            }

            function animateFireworks() {
                if (currentStage === 7) {
                    fwCtx.clearRect(0, 0, fwCanvas.width, fwCanvas.height);
                    particles.forEach(p => {
                        fwCtx.beginPath();
                        fwCtx.arc(p.x, p.y, 2.5, 0, Math.PI * 2);
                        fwCtx.fillStyle = p.color;
                        fwCtx.globalAlpha = Math.max(0, p.life);
                        fwCtx.fill();
                        p.x += p.vx;
                        p.y += p.vy;
                        p.vy += 0.035;
                        p.life -= p.decay;
                    });
                    fwCtx.globalAlpha = 1;
                    particles = particles.filter(p => p.life > 0);
                } else if (particles.length > 0) {
                    particles = [];
                    fwCtx.clearRect(0, 0, fwCanvas.width, fwCanvas.height);
                }
                requestAnimationFrame(animateFireworks);
            }
            animateFireworks();

            setInterval(() => {
                if (currentStage === 7) launchFireworkBurst(1);
            }, 2600);

// launchBurstBtn replaced by openBouquetBtn (3D Bouquet Finale)

            document.querySelector('[data-stage="7"]').addEventListener('click', (e) => {
                if (e.target.closest('button')) return;
                spawnFirework(e.clientX, e.clientY);
            });

            document.getElementById('restartBtn').addEventListener('click', () => goToStage(0));

            // ===== PRE-LAUNCH COUNTDOWN & HAPPY NEW YEAR CELEBRATION =====
            const TARGET_DATE = new Date('2026-12-31T23:59:00+02:00').getTime();
            const countdownLock = document.getElementById('countdownLock');
            const hnyScreen = document.getElementById('hnyScreen');
            const cdDays = document.getElementById('cdDays');
            const cdHours = document.getElementById('cdHours');
            const cdMins = document.getElementById('cdMins');
            const cdSecs = document.getElementById('cdSecs');
            const lockSnowCanvas = document.getElementById('lockSnowCanvas');
            const lockSnowCtx = lockSnowCanvas.getContext('2d');
            const hnyCanvas = document.getElementById('hnyCanvas');
            const hnyCtx = hnyCanvas.getContext('2d');

            let hnyActive = false;
            let hnyRockets = [];
            let hnyParticles = [];
            let hnyConfetti = [];
            let hnyRocketTimer = null;
            let hnyReadyTimer = null;
            let lockDots = [];

            function resizeIntroCanvases() {
                lockSnowCanvas.width = window.innerWidth;
                lockSnowCanvas.height = window.innerHeight;
                hnyCanvas.width = window.innerWidth;
                hnyCanvas.height = window.innerHeight;
                lockDots = Array.from({ length: 55 }, () => ({
                    x: Math.random() * lockSnowCanvas.width,
                    y: Math.random() * lockSnowCanvas.height,
                    r: Math.random() * 2.1 + 0.6,
                    vy: Math.random() * 0.45 + 0.15,
                    vx: (Math.random() - 0.5) * 0.25,
                    a: Math.random() * 0.5 + 0.18
                }));
            }
            window.addEventListener('resize', resizeIntroCanvases);
            resizeIntroCanvases();

            function drawLockSnow() {
                if (!countdownLock.classList.contains('hidden')) {
                    lockSnowCtx.clearRect(0, 0, lockSnowCanvas.width, lockSnowCanvas.height);
                    lockDots.forEach(d => {
                        lockSnowCtx.beginPath();
                        lockSnowCtx.arc(d.x, d.y, d.r, 0, Math.PI * 2);
                        lockSnowCtx.fillStyle = `rgba(255, 240, 232, ${d.a})`;
                        lockSnowCtx.fill();
                        d.y += d.vy;
                        d.x += d.vx;
                        if (d.y > lockSnowCanvas.height + 6) { d.y = -6; d.x = Math.random() * lockSnowCanvas.width; }
                    });
                }
                requestAnimationFrame(drawLockSnow);
            }
            drawLockSnow();

            function spawnHnyRocket() {
                const targetY = hnyCanvas.height * (0.14 + Math.random() * 0.34);
                const x = hnyCanvas.width * (0.14 + Math.random() * 0.72);
                hnyRockets.push({
                    x,
                    y: hnyCanvas.height + 10,
                    vy: -(Math.random() * 3.5 + 6.5),
                    targetY,
                    color: ['#ffe8b6', '#f5c976', '#ffffff', '#ff9aa2', '#ffd166'][Math.floor(Math.random() * 5)]
                });
            }

            function initConfetti() {
                const palette = ['#f5c976', '#fff5de', '#e0a54b', '#ffccd5', '#d9a7c7'];
                hnyConfetti = Array.from({ length: 75 }, () => ({
                    x: Math.random() * hnyCanvas.width,
                    y: Math.random() * -hnyCanvas.height,
                    w: Math.random() * 7 + 3,
                    h: Math.random() * 12 + 5,
                    vy: Math.random() * 1.8 + 1.1,
                    vx: (Math.random() - 0.5) * 0.9,
                    rot: Math.random() * Math.PI * 2,
                    vr: (Math.random() - 0.5) * 0.1,
                    color: palette[Math.floor(Math.random() * palette.length)]
                }));
            }

            function drawHnyLoop() {
                if (hnyActive) {
                    hnyCtx.clearRect(0, 0, hnyCanvas.width, hnyCanvas.height);

                    // Confetti ribbons
                    hnyConfetti.forEach(c => {
                        hnyCtx.save();
                        hnyCtx.translate(c.x, c.y);
                        hnyCtx.rotate(c.rot);
                        hnyCtx.fillStyle = c.color;
                        hnyCtx.globalAlpha = 0.85;
                        hnyCtx.fillRect(-c.w / 2, -c.h / 2, c.w, c.h);
                        hnyCtx.restore();
                        c.y += c.vy;
                        c.x += c.vx;
                        c.rot += c.vr;
                        if (c.y > hnyCanvas.height + 20) {
                            c.y = -15;
                            c.x = Math.random() * hnyCanvas.width;
                        }
                    });
                    hnyCtx.globalAlpha = 1;

                    // Rockets going up
                    hnyRockets.forEach(r => {
                        hnyCtx.beginPath();
                        hnyCtx.arc(r.x, r.y, 2.6, 0, Math.PI * 2);
                        hnyCtx.fillStyle = '#fff6dc';
                        hnyCtx.fill();
                        hnyCtx.beginPath();
                        hnyCtx.moveTo(r.x, r.y);
                        hnyCtx.lineTo(r.x, r.y + 18);
                        hnyCtx.strokeStyle = 'rgba(245, 201, 118, 0.55)';
                        hnyCtx.lineWidth = 1.6;
                        hnyCtx.stroke();
                        r.y += r.vy;
                        if (r.y <= r.targetY) {
                            for (let i = 0; i < 42; i++) {
                                const ang = (Math.PI * 2 * i) / 42 + Math.random() * 0.1;
                                const spd = Math.random() * 3.2 + 1.1;
                                hnyParticles.push({
                                    x: r.x,
                                    y: r.y,
                                    vx: Math.cos(ang) * spd,
                                    vy: Math.sin(ang) * spd,
                                    life: 1,
                                    decay: Math.random() * 0.013 + 0.01,
                                    color: r.color
                                });
                            }
                            r.done = true;
                        }
                    });
                    hnyRockets = hnyRockets.filter(r => !r.done);

                    // Firework sparks
                    hnyParticles.forEach(p => {
                        hnyCtx.beginPath();
                        hnyCtx.arc(p.x, p.y, 2.2, 0, Math.PI * 2);
                        hnyCtx.fillStyle = p.color;
                        hnyCtx.globalAlpha = Math.max(0, p.life);
                        hnyCtx.fill();
                        p.x += p.vx;
                        p.y += p.vy;
                        p.vy += 0.032;
                        p.life -= p.decay;
                    });
                    hnyCtx.globalAlpha = 1;
                    hnyParticles = hnyParticles.filter(p => p.life > 0);
                }
                requestAnimationFrame(drawHnyLoop);
            }
            drawHnyLoop();

            function triggerHappyNewYear() {
                ensureAudio();
                startMusic();
                countdownLock.classList.add('hidden');
                hnyScreen.classList.remove('hidden', 'play', 'ready');
                void hnyScreen.offsetWidth; // restart CSS handwriting animation
                hnyScreen.classList.add('play');

                hnyActive = true;
                hnyRockets = [];
                hnyParticles = [];
                initConfetti();
                spawnHnyRocket();
                setTimeout(spawnHnyRocket, 450);
                setTimeout(spawnHnyRocket, 950);
                clearInterval(hnyRocketTimer);
                hnyRocketTimer = setInterval(() => {
                    if (hnyActive) spawnHnyRocket();
                }, 1150);

                clearTimeout(hnyReadyTimer);
                hnyReadyTimer = setTimeout(() => {
                    hnyScreen.classList.add('ready');
                }, 4000);
            }

            function closeHappyNewYear() {
                hnyActive = false;
                clearInterval(hnyRocketTimer);
                clearTimeout(hnyReadyTimer);
                hnyScreen.classList.add('hidden');
                goToStage(0);
            }

            let unlockedOnce = false;
            function updateCountdown() {
                const now = Date.now();
                const diff = TARGET_DATE - now;
                if (diff <= 0) {
                    cdDays.textContent = '00';
                    cdHours.textContent = '00';
                    cdMins.textContent = '00';
                    cdSecs.textContent = '00';
                    if (!unlockedOnce) {
                        unlockedOnce = true;
                        triggerHappyNewYear();
                    }
                    return;
                }
                const d = Math.floor(diff / (1000 * 60 * 60 * 24));
                const h = Math.floor((diff / (1000 * 60 * 60)) % 24);
                const m = Math.floor((diff / (1000 * 60)) % 60);
                const s = Math.floor((diff / 1000) % 60);
                cdDays.textContent = String(d).padStart(2, '0');
                cdHours.textContent = String(h).padStart(2, '0');
                cdMins.textContent = String(m).padStart(2, '0');
                cdSecs.textContent = String(s).padStart(2, '0');
            }
            updateCountdown();
            setInterval(updateCountdown, 1000);

            // Secret bypass: ?preview=1 OR tap "2027" 5 times
            const urlParams = new URLSearchParams(window.location.search);
            if (urlParams.get('preview') === '1') {
                countdownLock.classList.add('hidden');
                unlockedOnce = true;
            }
            let yearTaps = 0;
            let yearTapTimer = null;
            document.getElementById('lockYearTrigger').addEventListener('click', () => {
                yearTaps++;
                clearTimeout(yearTapTimer);
                yearTapTimer = setTimeout(() => { yearTaps = 0; }, 2200);
                if (yearTaps >= 5) {
                    yearTaps = 0;
                    unlockedOnce = true;
                    triggerHappyNewYear();
                }
            });

            document.getElementById('enterJourneyBtn').addEventListener('click', closeHappyNewYear);
            // ===== GRAND FINALE: 3D WEBGL STARGAZER LILY BOUQUET & BUTTERFLY =====
            const bouquetFinale = document.getElementById('bouquetFinale');
            const openBouquetBtn = document.getElementById('openBouquetBtn');
            const bqStartOverlay = document.getElementById('bqStartOverlay');
            const bqStartBtn = document.getElementById('bqStartBtn');
            const bqBanner = document.getElementById('bqBanner');
            const bqBackBtn = document.getElementById('bqBackBtn');
            const bqFallback = document.getElementById('bqFallback');
            const bqReplayBtn = document.getElementById('bqReplay');
            const bqCinemaBtn = document.getElementById('bqCinema');
            const bqZoomBtn = document.getElementById('bqZoom');
            const bqTileBtn = document.getElementById('bqTile');
            const bqMusicBtn = document.getElementById('bqMusic');

            let bqInited = false;
            let bqRunning = false;
            let bqController = null;

            function syncBqMusicBtn() {
                if (musicPlaying) {
                    bqMusicBtn.textContent = '♪ On';
                    bqMusicBtn.classList.add('active');
                } else {
                    bqMusicBtn.textContent = '♪ Off';
                    bqMusicBtn.classList.remove('active');
                }
            }

            function initBouquet3D() {
                if (bqInited) return;
                if (typeof THREE === 'undefined') {
                    bqFallback.style.display = 'flex';
                    return;
                }
                bqInited = true;

                function bqRng(seed) {
                    let a = seed >>> 0;
                    return () => {
                        a |= 0; a = (a + 0x6D2B79F5) | 0;
                        let t = Math.imul(a ^ (a >>> 15), 1 | a);
                        t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
                        return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
                    };
                }
                const clamp = (v, lo, hi) => Math.max(lo, Math.min(hi, v));
                const lerp = (a, b, t) => a + (b - a) * t;
                const smoothstep = (e0, e1, x) => {
                    const t = clamp((x - e0) / (e1 - e0), 0, 1);
                    return t * t * (3 - 2 * t);
                };
                const mixC = (a, b, t) => [lerp(a[0], b[0], t), lerp(a[1], b[1], t), lerp(a[2], b[2], t)];
                const norm3 = (v) => { const l = Math.hypot(v[0], v[1], v[2]) || 1; return [v[0]/l, v[1]/l, v[2]/l]; };
                const cross3 = (a, b) => [a[1]*b[2]-a[2]*b[1], a[2]*b[0]-a[0]*b[2], a[0]*b[1]-a[1]*b[0]];
                function makeFrame(axis, spin = 0) {
                    const up = norm3(axis);
                    const ref = Math.abs(up[1]) < 0.9 ? [0, 1, 0] : [1, 0, 0];
                    const r0 = norm3(cross3(ref, up));
                    const f0 = cross3(up, r0);
                    const c = Math.cos(spin), s = Math.sin(spin);
                    return {
                        up,
                        right: [r0[0]*c + f0[0]*s, r0[1]*c + f0[1]*s, r0[2]*c + f0[2]*s],
                        fwd:   [-r0[0]*s + f0[0]*c, -r0[1]*s + f0[1]*c, -r0[2]*s + f0[2]*c]
                    };
                }
                const toW = (o, f, lx, ly, lz) => [
                    o[0] + f.right[0]*lx + f.up[0]*ly + f.fwd[0]*lz,
                    o[1] + f.right[1]*lx + f.up[1]*ly + f.fwd[1]*lz,
                    o[2] + f.right[2]*lx + f.up[2]*ly + f.fwd[2]*lz
                ];
                const dirW = (f, lx, ly, lz) => norm3([
                    f.right[0]*lx + f.up[0]*ly + f.fwd[0]*lz,
                    f.right[1]*lx + f.up[1]*ly + f.fwd[1]*lz,
                    f.right[2]*lx + f.up[2]*ly + f.fwd[2]*lz
                ]);

                const bqCanvas = document.getElementById('bqCanvas');
                const renderer = new THREE.WebGLRenderer({ canvas: bqCanvas, antialias: true, alpha: true, powerPreference: 'high-performance' });
                const dpr = Math.min(window.devicePixelRatio || 1, 2);
                renderer.setPixelRatio(dpr);
                renderer.setSize(window.innerWidth, window.innerHeight);

                const scene = new THREE.Scene();
                const camera = new THREE.PerspectiveCamera(38, window.innerWidth / window.innerHeight, 0.05, 50);

                const posArr = [], normArr = [], colArr = [], orderArr = [], seedArr = [], sizeArr = [];
                function pushPt(x, y, z, nx, ny, nz, r, g, b, order, seed, sz = 1.0) {
                    posArr.push(x, y, z);
                    normArr.push(nx, ny, nz);
                    colArr.push(clamp(r/255, 0, 1), clamp(g/255, 0, 1), clamp(b/255, 0, 1));
                    orderArr.push(order);
                    seedArr.push(seed);
                    sizeArr.push(sz);
                }

                const rng = bqRng(42026);
                const WAIST_Y = -0.36;

                // 1. Pleated mauve-pink tissue wrap
                const PAPER_DEEP = [88,56,78], PAPER_DARK = [130,88,118], PAPER_MID = [178,128,160], PAPER_LIGHT = [228,194,218], PAPER_PALE = [246,224,238];
                const layers = [
                    { scale: 1.00, topY: 0.62, botY: -1.16, folds: 9, amp: 0.068, phase: 0.0, hSteps: 96, aSteps: 200 },
                    { scale: 1.07, topY: 0.72, botY: -0.36, folds: 7, amp: 0.088, phase: 1.15, hSteps: 62, aSteps: 175 },
                    { scale: 1.12, topY: 0.78, botY: -0.05, folds: 11, amp: 0.072, phase: 2.35, hSteps: 42, aSteps: 155 }
                ];
                layers.forEach((L, li) => {
                    for (let ih = 0; ih < L.hSteps; ih++) {
                        const h = ih / (L.hSteps - 1);
                        const yBase = lerp(L.botY, L.topY, h);
                        let rBase;
                        if (yBase < WAIST_Y) {
                            const t = (WAIST_Y - yBase) / (WAIST_Y - (-1.16));
                            rBase = lerp(0.165, 0.34, Math.pow(t, 0.90));
                        } else {
                            const t = (yBase - WAIST_Y) / (0.78 - WAIST_Y);
                            rBase = lerp(0.165, 0.89 * L.scale, Math.pow(t, 0.82));
                        }
                        for (let ia = 0; ia < L.aSteps; ia++) {
                            const a = (ia / L.aSteps) * Math.PI * 2;
                            const backness = 0.5 - 0.5 * Math.sin(a);
                            if (li >= 1 && backness < 0.22 - (li === 1 ? 0.14 : 0.0)) continue;
                            const wedge = Math.abs(((a / (Math.PI * 2) * L.folds + L.phase) % 1) * 2 - 1);
                            const pleat = (wedge - 0.5) * L.amp * (0.18 + 0.95 * smoothstep(0.14, 0.96, h));
                            const softWave = Math.sin(a * 5 + li * 1.4) * 0.032 * smoothstep(0.3, 1, h);
                            const rad = rBase + pleat + softWave;
                            const frontDip = (li === 0 && Math.sin(a) > 0.35 && yBase > 0.20) ? 0.22 * Math.pow((Math.sin(a) - 0.35) / 0.65, 1.35) : 0;
                            const rimHeight = backness * 0.12 * smoothstep(0.3, 1, h) + (wedge - 0.5) * 0.055 * smoothstep(0.6, 1, h);
                            const y = yBase + rimHeight - frontDip;
                            const x = Math.cos(a) * rad, z = Math.sin(a) * rad * 0.93;
                            const nSlope = Math.sin((a * L.folds + L.phase) * Math.PI) * 0.55;
                            const nn = norm3([Math.cos(a) - Math.sin(a) * nSlope, (yBase < WAIST_Y) ? -0.35 : -0.18, Math.sin(a) + Math.cos(a) * nSlope]);
                            const waistAO = (1 - smoothstep(0, 0.16, Math.abs(yBase - WAIST_Y))) * 0.32;
                            const tCol = clamp(0.46 + (wedge - 0.5) * 0.36 + smoothstep(0.76, 1.0, h) * 0.34 + 0.14 * Math.sin(a) + 0.12 * Math.cos(a - 0.6) - waistAO + (rng() - 0.5) * 0.04, 0, 1);
                            const c = tCol < 0.3 ? mixC(PAPER_DEEP, PAPER_DARK, tCol / 0.3) : (tCol < 0.62 ? mixC(PAPER_DARK, PAPER_MID, (tCol - 0.3) / 0.32) : (tCol < 0.86 ? mixC(PAPER_MID, PAPER_LIGHT, (tCol - 0.62) / 0.24) : mixC(PAPER_LIGHT, PAPER_PALE, (tCol - 0.86) / 0.14)));
                            pushPt(x, y, z, nn[0], nn[1], nn[2], c[0], c[1], c[2], 0.01 + h * 0.20 + li * 0.03, rng(), 1.08);
                        }
                    }
                });

                // 2. Pearl-white silk ribbon & bow
                const RIB_DARK = [148,134,158], RIB_MID = [218,208,226], RIB_LIGHT = [254,248,255];
                for (let i = 0; i < 150; i++) {
                    const a = (i / 150) * Math.PI * 2, ca = Math.cos(a), sa = Math.sin(a);
                    for (let j = 0; j < 13; j++) {
                        const v = (j / 12) - 0.5, bump = 1 + 0.06 * (1 - 4 * v * v);
                        const t = clamp(0.42 + 0.36 * (1 - Math.abs(v) * 2) + Math.pow(Math.max(0, Math.cos(a - 0.85)), 2.0) * 0.35 + 0.18 * sa, 0, 1);
                        const c = t < 0.5 ? mixC(RIB_DARK, RIB_MID, t * 2) : mixC(RIB_MID, RIB_LIGHT, (t - 0.5) * 2);
                        pushPt(ca * 0.188 * bump, WAIST_Y + v * 0.115, sa * 0.180 * bump, ca, v * 0.45, sa, c[0], c[1], c[2], 0.18 + rng() * 0.03, rng(), 1.0);
                    }
                }
                const KNOT_Z = 0.215;
                for (let i = 0; i < 170; i++) {
                    const a = (i / 170) * Math.PI * 2, v = (rng() - 0.5) * 2, r = 0.052 * (0.72 + 0.28 * Math.cos(v * 1.4));
                    const t = clamp(0.4 + 0.4 * Math.sin(a) + 0.2 * (1 - Math.abs(v)), 0, 1);
                    const c = t < 0.5 ? mixC(RIB_DARK, RIB_MID, t * 2) : mixC(RIB_MID, RIB_LIGHT, (t - 0.5) * 2);
                    pushPt(Math.cos(a)*r*1.2, WAIST_Y + v*0.056, KNOT_Z + Math.sin(a)*r*0.72, Math.cos(a), v*0.5, 0.9, c[0], c[1], c[2], 0.21, rng(), 1.0);
                }
                for (const side of [-1, 1]) {
                    for (let i = 0; i < 64; i++) {
                        const u = i / 63, th = u * Math.PI, sT = Math.sin(th);
                        const cx = side * (0.042 + 0.26 * Math.pow(sT, 0.85));
                        const cy = WAIST_Y + 0.092 * Math.sin(th * 2 - 0.35) * (0.35 + 0.65 * sT);
                        const cz = KNOT_Z + 0.02 + 0.068 * sT;
                        for (let j = 0; j < 13; j++) {
                            const v = (j / 12) - 0.5;
                            const t = clamp(0.32 + 0.52 * Math.pow(sT, 1.4) * (1 - Math.abs(v) * 1.35) + 0.16 * (v + 0.5), 0, 1);
                            const c = t < 0.5 ? mixC(RIB_DARK, RIB_MID, t * 2) : mixC(RIB_MID, RIB_LIGHT, (t - 0.5) * 2);
                            pushPt(cx, cy + v * (0.088 + 0.066 * sT), cz + Math.cos(v * Math.PI) * 0.026 * sT, side * 0.32, v * 0.6, 0.88, c[0], c[1], c[2], 0.22 + u * 0.03, rng(), 0.96);
                        }
                    }
                    for (let i = 0; i < 70; i++) {
                        const u = i / 69;
                        const cx = side * (0.045 + 0.25 * Math.pow(u, 0.86) + 0.032 * Math.sin(u * 4.8));
                        const cy = WAIST_Y - 0.02 - 0.58 * u;
                        const cz = KNOT_Z + 0.02 + 0.058 * Math.sin(u * 2.9) - 0.04 * u;
                        const w = 0.062 + 0.03 * u;
                        for (let j = 0; j < 11; j++) {
                            const v = (j / 10) - 0.5;
                            const notch = u > 0.92 ? (1 - Math.abs(v) * 2) * 0.055 * smoothstep(0.92, 1, u) : 0;
                            const t = clamp(0.4 + 0.35 * Math.cos(u * 4.5) + 0.25 * (1 - Math.abs(v) * 2), 0, 1);
                            const c = t < 0.5 ? mixC(RIB_DARK, RIB_MID, t * 2) : mixC(RIB_MID, RIB_LIGHT, (t - 0.5) * 2);
                            pushPt(cx + v * w, cy + notch, cz + v * 0.02 * side, side * 0.2, 0.15, 0.96, c[0], c[1], c[2], 0.24 + u * 0.03, rng(), 0.96);
                        }
                    }
                }

                // 3. Emerald foliage & leaves
                const L_DARK = [16,40,24], L_MID = [46,90,50], L_LIGHT = [88,138,76];
                for (let i = 0; i < 1400; i++) {
                    const a = rng() * Math.PI * 2, rad = Math.sqrt(rng()) * 0.80;
                    const y = 0.26 + (1 - rad / 0.86) * 0.32 + (rng() - 0.5) * 0.09;
                    const c = mixC(L_DARK, L_MID, rng() * 0.72);
                    pushPt(Math.cos(a)*rad, y, Math.sin(a)*rad*0.90, Math.cos(a)*0.3, 0.9, Math.sin(a)*0.3, c[0], c[1], c[2], 0.24 + rng()*0.06, rng(), 1.35);
                }
                for (let li = 0; li < 22; li++) {
                    const a = (li / 22) * Math.PI * 2 + rng() * 0.16;
                    const basePos = [Math.cos(a)*0.36, 0.34 + rng()*0.12, Math.sin(a)*0.34];
                    const frame = makeFrame([Math.cos(a)*0.82, 0.62, Math.sin(a)*0.82], a);
                    const len = 0.42 + rng() * 0.16;
                    for (let s = 0; s < 20; s++) {
                        const st = s / 19, w = Math.sin(Math.pow(st, 0.65) * Math.PI) * 0.095;
                        for (let u = -4; u <= 4; u++) {
                            const ut = u / 4;
                            const wp = toW(basePos, frame, ut * w, st * len, Math.pow(st, 1.9) * 0.12 - ut * ut * 0.02);
                            const shade = clamp(0.2 + 0.55 * st + Math.exp(-Math.pow(ut / 0.16, 2)) * 0.22 + (1 - Math.abs(ut)) * 0.15, 0, 1);
                            const c = shade < 0.55 ? mixC(L_DARK, L_MID, shade / 0.55) : mixC(L_MID, L_LIGHT, (shade - 0.55) / 0.45);
                            pushPt(wp[0], wp[1], wp[2], frame.fwd[0], frame.fwd[1], frame.fwd[2], c[0], c[1], c[2], 0.30 + st*0.08, rng(), 0.96);
                        }
                    }
                }

                // 4. Pink garden roses
                const R_CORE = [126,36,68], R_MID = [212,108,146], R_BLUSH = [248,188,212], R_EDGE = [255,224,236];
                const roseSpecs = [
                    { p: [-0.36, 0.62, 0.26], sc: 1.05 }, { p: [0.36, 0.60, 0.26], sc: 1.02 },
                    { p: [0.00, 0.48, 0.48], sc: 1.08 }, { p: [-0.54, 0.46, -0.02], sc: 0.96 },
                    { p: [0.54, 0.46, -0.02], sc: 0.96 }, { p: [-0.20, 0.74, -0.28], sc: 1.00 },
                    { p: [0.24, 0.72, -0.24], sc: 1.00 }, { p: [0.00, 0.68, -0.02], sc: 1.02 },
                    { p: [-0.34, 0.50, 0.40], sc: 0.94 }, { p: [0.34, 0.50, 0.40], sc: 0.94 },
                    { p: [0.00, 0.58, -0.46], sc: 0.96 }, { p: [-0.36, 0.54, -0.34], sc: 0.92 }
                ];
                const GOLDEN = 2.3999632;
                roseSpecs.forEach((rs, rIdx) => {
                    const frame = makeFrame(norm3([rs.p[0]*0.68, 1.0, rs.p[2]*0.68 + 0.14]), rng() * Math.PI * 2);
                    for (let k = 0; k < 18; k++) {
                        const q = k / 17, pAng = GOLDEN * k, reach = (0.028 + 0.145 * q) * rs.sc, curl = 0.42 + 0.78 * q;
                        for (let is = 0; is < 9; is++) {
                            const s = is / 8;
                            for (let iu = 0; iu < 8; iu++) {
                                const u = (iu / 7) * 2 - 1;
                                const localA = pAng + u * (0.48 + 0.28 * q);
                                const r = reach * (0.50 + 0.58 * s) * (1 - u * u * 0.10);
                                const ly = (s * (0.11 - 0.028 * q) - Math.pow(s, 2.3) * 0.032 * curl) * rs.sc;
                                const wp = toW(rs.p, frame, Math.cos(localA)*r, ly, Math.sin(localA)*r);
                                const wn = dirW(frame, Math.cos(localA)*0.48, 0.80, Math.sin(localA)*0.48);
                                const t = clamp(q * 0.66 + s * 0.34, 0, 1);
                                const c = t < 0.42 ? mixC(R_CORE, R_MID, t/0.42) : (t < 0.8 ? mixC(R_MID, R_BLUSH, (t-0.42)/0.38) : mixC(R_BLUSH, R_EDGE, (t-0.8)/0.2));
                                pushPt(wp[0], wp[1], wp[2], wn[0], wn[1], wn[2], c[0], c[1], c[2], 0.34 + (rIdx / roseSpecs.length) * 0.14 + q * 0.08, rng(), 0.94);
                            }
                        }
                    }
                });

                // 5. Ultra-detailed hero Stargazer Lilies
                const Y_CRIMSON = [176,18,86], Y_ROSE = [232,78,148], Y_BLUSH = [250,180,214], Y_WHITE = [255,248,252];
                const Y_SPOT = [78,8,34], Y_STAR = [178,224,134], Y_FILAMENT = [232,244,216], Y_ANTHER = [176,62,24];
                const lilySpecs = [
                    { pos: [0.02, 0.72, 0.26], axis: [0.04, 0.66, 0.75], scale: 1.32, hero: true },
                    { pos: [-0.44, 0.66, 0.16], axis: [-0.56, 0.68, 0.48], scale: 1.12 },
                    { pos: [0.44, 0.64, 0.16], axis: [0.58, 0.66, 0.48], scale: 1.10 },
                    { pos: [-0.20, 0.88, -0.02], axis: [-0.26, 0.90, 0.28], scale: 1.08 },
                    { pos: [0.24, 0.86, -0.04], axis: [0.34, 0.88, 0.26], scale: 1.06 },
                    { pos: [-0.50, 0.54, -0.22], axis: [-0.70, 0.60, -0.32], scale: 0.98 },
                    { pos: [0.50, 0.54, -0.20], axis: [0.72, 0.58, -0.32], scale: 0.98 },
                    { pos: [0.00, 0.82, -0.34], axis: [0.00, 0.74, -0.66], scale: 1.02 }
                ];
                lilySpecs.forEach((ls, lIdx) => {
                    const axis = norm3(ls.axis);
                    const frame = makeFrame(axis, (lIdx * 0.9) + rng() * 0.4);
                    const P = ls.hero ? 40 : 22, U = ls.hero ? 22 : 13;
                    const len = 0.31 * ls.scale, maxW = 0.126 * ls.scale;
                    for (let k = 0; k < 6; k++) {
                        const inner = k % 2 === 1, theta = (k / 6) * Math.PI * 2 + (inner ? 0.03 : 0);
                        const ct = Math.cos(theta), st = Math.sin(theta);
                        for (let is = 0; is < P; is++) {
                            const s = is / (P - 1);
                            const w = Math.sin(Math.pow(s, 0.58) * Math.PI) * maxW * (1 - 0.12 * s) * (inner ? 1.05 : 0.96);
                            const radial = len * (0.03 + s * 0.97);
                            const archY = Math.sin(s * Math.PI * 0.72) * 0.115 * ls.scale - Math.pow(s, 2.25) * 0.165 * ls.scale;
                            for (let iu = 0; iu < U; iu++) {
                                const u = (iu / (U - 1)) * 2 - 1;
                                const ruffle = Math.sin(s * 18 + k * 2) * 0.012 * Math.pow(Math.abs(u), 2.1) * ls.scale;
                                const cup = -u * u * 0.025 * ls.scale * (1 - s * 0.45) + ruffle;
                                const wp = toW(ls.pos, frame, ct*radial - st*(u*w), archY + cup + (inner ? 0.008 : 0), st*radial + ct*(u*w));
                                const slopeU = -u * 0.55, slopeS = 0.45 - s * 1.15;
                                const wn = dirW(frame, ct*(slopeS*0.5+0.1) - st*slopeU, 0.85, st*(slopeS*0.5+0.1) + ct*slopeU);
                                let c = mixC(Y_CRIMSON, Y_ROSE, smoothstep(0.12, 0.62, s));
                                c = mixC(c, Y_CRIMSON, Math.exp(-Math.pow(u / 0.12, 2)) * 0.36 * (1 - smoothstep(0.75, 0.98, s)));
                                c = mixC(c, Y_BLUSH, clamp(smoothstep(0.46, 0.88, Math.abs(u))*0.72 + smoothstep(0.70, 0.96, s)*0.65, 0, 1));
                                c = mixC(c, Y_WHITE, clamp(smoothstep(0.66, 0.95, Math.abs(u))*0.96 + smoothstep(0.78, 0.99, s)*0.95, 0, 1));
                                if (s < 0.20 && Math.abs(u) < 0.28) c = mixC(Y_STAR, c, smoothstep(0.04, 0.20, s));
                                if (s > 0.13 && s < 0.68 && Math.abs(u) < 0.64) {
                                    const sp1 = Math.sin(u*42 + k*11 + s*8) * Math.sin(s*54 + lIdx*7);
                                    const sp2 = Math.cos(u*29 - s*37 + k*5) * Math.sin(s*41 + u*19);
                                    if (sp1 > 0.74 || sp2 > 0.84) c = mixC(c, Y_SPOT, 0.92 * (1 - smoothstep(0.50, 0.68, s)));
                                }
                                pushPt(wp[0], wp[1], wp[2], wn[0], wn[1], wn[2], c[0], c[1], c[2], 0.48 + (lIdx/lilySpecs.length)*0.42 + s*0.06, rng(), ls.hero ? 0.78 : 0.90);
                            }
                        }
                    }
                    for (let f = 0; f < 13; f++) {
                        const ft = f / 12, wp = toW(ls.pos, frame, 0.008*Math.sin(ft*3), ft*0.175*ls.scale, 0);
                        const col = ft > 0.86 ? [168,134,152] : Y_STAR;
                        pushPt(wp[0], wp[1], wp[2], axis[0], axis[1], axis[2], col[0], col[1], col[2], 0.90, rng(), ft > 0.86 ? 1.15 : 0.68);
                    }
                    for (let k = 0; k < 6; k++) {
                        const theta = (k / 6) * Math.PI * 2 + 0.25, ct = Math.cos(theta), st = Math.sin(theta);
                        for (let f = 0; f < 12; f++) {
                            const ft = f / 11, r = 0.014 + Math.pow(ft, 0.85) * 0.068 * ls.scale, wp = toW(ls.pos, frame, ct*r, ft*0.155*ls.scale, st*r);
                            pushPt(wp[0], wp[1], wp[2], axis[0], axis[1], axis[2], Y_FILAMENT[0], Y_FILAMENT[1], Y_FILAMENT[2], 0.90, rng(), 0.56);
                        }
                        const tip = toW(ls.pos, frame, ct*0.082*ls.scale, 0.156*ls.scale, st*0.082*ls.scale);
                        for (let a = 0; a < 16; a++) {
                            const ang = (a / 16) * Math.PI * 2, shade = 0.82 + 0.36 * rng();
                            pushPt(tip[0]+(rng()-0.5)*0.022, tip[1]+Math.sin(ang)*0.012, tip[2]+Math.cos(ang)*0.028, axis[0], axis[1], axis[2], Y_ANTHER[0]*shade, Y_ANTHER[1]*shade, Y_ANTHER[2]*shade, 0.92, rng(), 0.88);
                        }
                    }
                });

                const bGeo = new THREE.BufferGeometry();
                bGeo.setAttribute('position', new THREE.Float32BufferAttribute(posArr, 3));
                bGeo.setAttribute('aNormal', new THREE.Float32BufferAttribute(normArr, 3));
                bGeo.setAttribute('aColor', new THREE.Float32BufferAttribute(colArr, 3));
                bGeo.setAttribute('aOrder', new THREE.Float32BufferAttribute(orderArr, 1));
                bGeo.setAttribute('aSeed', new THREE.Float32BufferAttribute(seedArr, 1));
                bGeo.setAttribute('aSize', new THREE.Float32BufferAttribute(sizeArr, 1));

                const bMat = new THREE.ShaderMaterial({
                    uniforms: {
                        uTime: { value: 0 },
                        uProgress: { value: 0 },
                        uPointScale: { value: 1.0 },
                        uPixelRatio: { value: dpr }
                    },
                    vertexShader: `
                        attribute vec3 aNormal;
                        attribute vec3 aColor;
                        attribute float aOrder;
                        attribute float aSeed;
                        attribute float aSize;
                        uniform float uTime;
                        uniform float uProgress;
                        uniform float uPointScale;
                        uniform float uPixelRatio;
                        varying vec3 vColor;
                        varying float vAlpha;
                        void main() {
                            float reveal = smoothstep(aOrder - 0.14, aOrder + 0.06, uProgress);
                            float inv = 1.0 - reveal;
                            float swirl = inv * 2.7 + aSeed * 6.283185;
                            vec3 p = position;
                            p.x += cos(swirl) * inv * 0.56;
                            p.z += sin(swirl) * inv * 0.56;
                            p.y += inv * (0.28 + aSeed * 0.44) + sin(uTime * 1.15) * 0.012;
                            vec4 mvPosition = modelViewMatrix * vec4(p, 1.0);
                            gl_Position = projectionMatrix * mvPosition;
                            vec3 n = normalize(mat3(modelViewMatrix) * aNormal);
                            float ndl = clamp(dot(n, normalize(vec3(0.45, 0.72, 0.55))), -0.3, 1.0);
                            float rim = pow(clamp(1.0 - abs(n.z), 0.0, 1.0), 2.5) * 0.16;
                            vColor = aColor * (0.70 + 0.38 * ndl + rim);
                            vAlpha = reveal;
                            float baseSize = 18.5 * aSize * uPointScale * uPixelRatio;
                            gl_PointSize = clamp((baseSize / max(0.35, -mvPosition.z)) * (0.35 + 0.65 * reveal), 1.8, 22.0 * uPixelRatio);
                        }
                    `,
                    fragmentShader: `
                        varying vec3 vColor;
                        varying float vAlpha;
                        void main() {
                            if (vAlpha < 0.02) discard;
                            vec2 uv = gl_PointCoord;
                            float edge = max(abs(uv.x - 0.5), abs(uv.y - 0.5));
                            float bevel = 1.0 - smoothstep(0.40, 0.50, edge) * 0.14;
                            vec3 col = clamp(vColor * bevel + (1.0 - uv.y) * 0.05, 0.0, 1.0);
                            gl_FragColor = vec4(col, vAlpha);
                        }
                    `,
                    transparent: false,
                    depthTest: true,
                    depthWrite: true
                });
                const bouquetMesh = new THREE.Points(bGeo, bMat);
                scene.add(bouquetMesh);

                // 6. Iridescent Blue Morpho Butterfly (completed shader & flight!)
                const bfPos = [], bfCol = [], bfSide = [];
                const rngBf = bqRng(9973);
                for (const side of [-1, 1]) {
                    for (let i = 0; i < 32; i++) {
                        const u = i / 31;
                        const topEdge = u < 0.72 ? Math.sin(u / 0.72 * Math.PI * 0.85) * 0.15 : (1 - u) * 0.34;
                        const botEdge = u < 0.65 ? -Math.sin(u / 0.65 * Math.PI * 0.9) * 0.12 : -(1 - u) * 0.18;
                        for (let j = 0; j < 24; j++) {
                            const vt = j / 23, y = lerp(botEdge, topEdge, vt), x = u * 0.225;
                            const isBorder = u > 0.86 || vt < 0.07 || vt > 0.93;
                            const whiteDot = isBorder && (u > 0.92 && Math.sin(vt * 28) > 0.78);
                            let c;
                            if (whiteDot) c = [245, 250, 255];
                            else if (isBorder) c = [14, 18, 38];
                            else {
                                const glow = clamp(1.0 - Math.hypot(u - 0.35, vt - 0.5) * 1.15, 0, 1);
                                c = mixC([18, 108, 248], [132, 232, 255], Math.pow(glow, 0.9));
                            }
                            bfPos.push(x, y, (rngBf() - 0.5) * 0.004);
                            bfCol.push(c[0]/255, c[1]/255, c[2]/255);
                            bfSide.push(side);
                        }
                    }
                }
                for (let i = 0; i < 18; i++) {
                    bfPos.push(0, ((i / 17) * 2 - 1) * 0.09, 0);
                    bfCol.push(0.08, 0.10, 0.18);
                    bfSide.push(0);
                }
                const bfGeo = new THREE.BufferGeometry();
                bfGeo.setAttribute('position', new THREE.Float32BufferAttribute(bfPos, 3));
                bfGeo.setAttribute('aColor', new THREE.Float32BufferAttribute(bfCol, 3));
                bfGeo.setAttribute('aSide', new THREE.Float32BufferAttribute(bfSide, 1));
                const bfMat = new THREE.ShaderMaterial({
                    uniforms: { uFlap: { value: 0 }, uVisible: { value: 0 }, uPixelRatio: { value: dpr } },
                    vertexShader: `
                        attribute vec3 aColor;
                        attribute float aSide;
                        uniform float uFlap;
                        uniform float uVisible;
                        uniform float uPixelRatio;
                        varying vec3 vColor;
                        varying float vAlpha;
                        void main() {
                            vec3 p = position;
                            if (abs(aSide) > 0.5) {
                                float ang = 0.28 + uFlap;
                                float wingX = p.x;
                                p.x = aSide * wingX * cos(ang);
                                p.z += wingX * sin(ang);
                            }
                            vec4 mvPos = modelViewMatrix * vec4(p, 1.0);
                            gl_Position = projectionMatrix * mvPos;
                            vColor = aColor;
                            vAlpha = uVisible;
                            gl_PointSize = clamp((15.0 * uPixelRatio) / max(0.4, -mvPos.z), 2.0, 14.0 * uPixelRatio);
                        }
                    `,
                    fragmentShader: `
                        varying vec3 vColor;
                        varying float vAlpha;
                        void main() {
                            if (vAlpha < 0.02) discard;
                            gl_FragColor = vec4(vColor, vAlpha);
                        }
                    `,
                    transparent: true,
                    depthTest: true
                });
                const bfMesh = new THREE.Points(bfGeo, bfMat);
                scene.add(bfMesh);

                // 7. Ambient floating sparkles
                const spCount = 160, spPos = new Float32Array(spCount * 3);
                for (let i = 0; i < spCount; i++) {
                    spPos[i*3] = (rng() - 0.5) * 4.5;
                    spPos[i*3+1] = (rng() - 0.5) * 3.8;
                    spPos[i*3+2] = (rng() - 0.5) * 4.5;
                }
                const spGeo = new THREE.BufferGeometry();
                spGeo.setAttribute('position', new THREE.BufferAttribute(spPos, 3));
                const spMat = new THREE.PointsMaterial({ color: 0xffe8f4, size: 0.022, transparent: true, opacity: 0.52 });
                const sparkles = new THREE.Points(spGeo, spMat);
                scene.add(sparkles);

                // Shimmering stardust trail following the butterfly as it weaves the bouquet
                const TRAIL_MAX = 90;
                const trailPos = new Float32Array(TRAIL_MAX * 3);
                const trailAlpha = new Float32Array(TRAIL_MAX);
                for (let i = 0; i < TRAIL_MAX; i++) {
                    trailPos[i*3] = 0; trailPos[i*3+1] = -99; trailPos[i*3+2] = 0;
                    trailAlpha[i] = 0;
                }
                const trailGeo = new THREE.BufferGeometry();
                trailGeo.setAttribute('position', new THREE.BufferAttribute(trailPos, 3));
                trailGeo.setAttribute('aAlpha', new THREE.BufferAttribute(trailAlpha, 1));
                const trailMat = new THREE.ShaderMaterial({
                    uniforms: { uPixelRatio: { value: dpr } },
                    vertexShader: `
                        attribute float aAlpha;
                        uniform float uPixelRatio;
                        varying float vAlpha;
                        void main() {
                            vAlpha = aAlpha;
                            vec4 mvPos = modelViewMatrix * vec4(position, 1.0);
                            gl_Position = projectionMatrix * mvPos;
                            gl_PointSize = clamp((18.0 * aAlpha * uPixelRatio) / max(0.5, -mvPos.z), 0.0, 14.0 * uPixelRatio);
                        }
                    `,
                    fragmentShader: `
                        varying float vAlpha;
                        void main() {
                            if (vAlpha < 0.03) discard;
                            float d = length(gl_PointCoord - 0.5);
                            if (d > 0.5) discard;
                            float glow = smoothstep(0.5, 0.0, d);
                            vec3 col = mix(vec3(0.45, 0.85, 1.0), vec3(1.0, 0.72, 0.90), glow);
                            gl_FragColor = vec4(col, vAlpha * glow);
                        }
                    `,
                    transparent: true,
                    depthWrite: false,
                    blending: THREE.AdditiveBlending
                });
                const trailMesh = new THREE.Points(trailGeo, trailMat);
                scene.add(trailMesh);
                let trailHead = 0;

                // Responsive Camera & Orbit state (fits full bouquet on phones & desktops)
                function getAspect() { return window.innerWidth / Math.max(1, window.innerHeight); }
                function getDefaultDist() {
                    const a = getAspect();
                    if (a >= 1.1) return 3.55;
                    return clamp(3.55 / Math.max(0.56, a * 0.94), 3.65, 5.75);
                }
                function getCloseDist() {
                    const a = getAspect();
                    return a >= 1.1 ? 1.65 : clamp(1.65 / Math.max(0.62, a * 0.95), 2.1, 2.85);
                }
                function getBaseLookY() { return getAspect() < 0.85 ? -0.08 : -0.02; }

                let yaw = 0.12, pitch = 0.20, dist = getDefaultDist();
                let targetYaw = 0.12, targetPitch = 0.20, targetDist = getDefaultDist();
                let lookY = getBaseLookY(), targetLookY = getBaseLookY();
                let cinemaMode = true, closeupMode = false, mosaicBig = false;
                let bloomStart = performance.now();
                let dragging = false, lastX = 0, lastY = 0;

                bqCanvas.addEventListener('pointerdown', (e) => {
                    dragging = true;
                    lastX = e.clientX;
                    lastY = e.clientY;
                    cinemaMode = false;
                    bqCinemaBtn.classList.remove('active');
                });
                window.addEventListener('pointermove', (e) => {
                    if (!dragging || !bqRunning) return;
                    const dx = e.clientX - lastX, dy = e.clientY - lastY;
                    lastX = e.clientX; lastY = e.clientY;
                    targetYaw -= dx * 0.008;
                    targetPitch = clamp(targetPitch + dy * 0.006, -0.55, 1.05);
                });
                window.addEventListener('pointerup', () => { dragging = false; });
                bqCanvas.addEventListener('wheel', (e) => {
                    e.preventDefault();
                    targetDist = clamp(targetDist + e.deltaY * 0.0024, 1.25, 6.8);
                    closeupMode = targetDist < 1.8;
                    bqZoomBtn.classList.toggle('active', closeupMode);
                }, { passive: false });

                window.addEventListener('resize', () => {
                    if (!bqInited) return;
                    camera.aspect = window.innerWidth / window.innerHeight;
                    camera.updateProjectionMatrix();
                    renderer.setSize(window.innerWidth, window.innerHeight);
                    if (!closeupMode) {
                        targetDist = getDefaultDist();
                        targetLookY = getBaseLookY();
                    }
                });

                function animateBq() {
                    requestAnimationFrame(animateBq);
                    if (!bqRunning) return;
                    const now = performance.now();
                    const elapsed = (now - bloomStart) / 1000;

                    // Phase 1 (0 -> 0.8s): Butterfly enters alone & starts swirling
                    // Phase 2 (0.8 -> 6.0s): Butterfly spirals upward from bow to lilies, weaving the bouquet around it!
                    // Phase 3 (6.0s+): Full bouquet gently breathes while butterfly orbits above the hero lily
                    const weaveT = clamp((elapsed - 0.75) / 5.25, 0, 1.0);
                    const progress = weaveT * weaveT * (3 - 2 * weaveT) * 1.05;

                    bMat.uniforms.uTime.value = elapsed;
                    bMat.uniforms.uProgress.value = progress;

                    if (cinemaMode) {
                        targetYaw = Math.sin(elapsed * 0.22) * 0.62 + elapsed * 0.04;
                        if (elapsed > 10.5 && elapsed < 15.5) {
                            targetDist = getCloseDist();
                            targetPitch = 0.42;
                            targetLookY = 0.50;
                        } else {
                            targetDist = getDefaultDist();
                            targetPitch = 0.20;
                            targetLookY = getBaseLookY();
                        }
                    }

                    yaw = lerp(yaw, targetYaw, 0.06);
                    pitch = lerp(pitch, targetPitch, 0.06);
                    dist = lerp(dist, targetDist, 0.06);
                    lookY = lerp(lookY, targetLookY, 0.06);

                    camera.position.set(
                        Math.sin(yaw) * Math.cos(pitch) * dist,
                        lookY + Math.sin(pitch) * dist,
                        Math.cos(yaw) * Math.cos(pitch) * dist
                    );
                    camera.lookAt(0, lookY, 0);

                    // Butterfly-First Spiral Flight
                    const bfFadeIn = smoothstep(0.0, 0.55, elapsed);
                    bfMat.uniforms.uVisible.value = bfFadeIn;
                    const isWeaving = elapsed < 6.2;
                    bfMat.uniforms.uFlap.value = Math.sin(elapsed * (isWeaving ? 15.5 : 10.8)) * 0.85;

                    let bx, by, bz, bAng;
                    if (isWeaving) {
                        const s = clamp(elapsed / 6.2, 0, 1);
                        const eased = s * s * (3 - 2 * s);
                        bAng = elapsed * 2.55;
                        const spiralR = lerp(0.92, 0.54, eased);
                        bx = Math.cos(bAng) * spiralR;
                        by = lerp(-0.92, 0.94, eased) + Math.sin(elapsed * 4.2) * 0.08;
                        bz = Math.sin(bAng) * spiralR * 0.92 + 0.08;
                    } else {
                        const tPost = elapsed - 6.2;
                        bAng = 6.2 * 2.55 + tPost * 0.65;
                        bx = Math.cos(bAng) * 0.54;
                        by = 0.94 + Math.sin(tPost * 2.1) * 0.13;
                        bz = Math.sin(bAng) * 0.46 + 0.08;
                    }
                    bfMesh.position.set(bx, by, bz);
                    bfMesh.rotation.set(0.30, -bAng + Math.PI * 0.5, Math.sin(elapsed * 2.8) * 0.16);

                    // Emit shimmering stardust behind the butterfly
                    const pAttr = trailGeo.getAttribute('position');
                    const aAttr = trailGeo.getAttribute('aAlpha');
                    for (let i = 0; i < TRAIL_MAX; i++) {
                        aAttr.array[i] *= isWeaving ? 0.965 : 0.945;
                    }
                    pAttr.array[trailHead * 3] = bx + (Math.random() - 0.5) * 0.06;
                    pAttr.array[trailHead * 3 + 1] = by + (Math.random() - 0.5) * 0.06;
                    pAttr.array[trailHead * 3 + 2] = bz + (Math.random() - 0.5) * 0.06;
                    aAttr.array[trailHead] = isWeaving ? 0.95 : 0.6;
                    trailHead = (trailHead + 1) % TRAIL_MAX;
                    pAttr.needsUpdate = true;
                    aAttr.needsUpdate = true;

                    sparkles.rotation.y = elapsed * 0.03;
                    renderer.render(scene, camera);
                }
                animateBq();

                bqController = {
                    replay() {
                        bloomStart = performance.now();
                        const aAttr = trailGeo.getAttribute('aAlpha');
                        for (let i = 0; i < TRAIL_MAX; i++) aAttr.array[i] = 0;
                        aAttr.needsUpdate = true;
                    },
                    toggleCinema() {
                        cinemaMode = !cinemaMode;
                        bqCinemaBtn.classList.toggle('active', cinemaMode);
                        if (cinemaMode) { closeupMode = false; bqZoomBtn.classList.remove('active'); }
                    },
                    toggleZoom() {
                        closeupMode = !closeupMode;
                        cinemaMode = false;
                        bqCinemaBtn.classList.remove('active');
                        bqZoomBtn.classList.toggle('active', closeupMode);
                        targetDist = closeupMode ? getCloseDist() : getDefaultDist();
                        targetPitch = closeupMode ? 0.42 : 0.20;
                        targetLookY = closeupMode ? 0.50 : getBaseLookY();
                    },
                    toggleMosaic() {
                        mosaicBig = !mosaicBig;
                        bqTileBtn.classList.toggle('active', mosaicBig);
                        bMat.uniforms.uPointScale.value = mosaicBig ? 1.42 : 1.0;
                    }
                };
            }

            openBouquetBtn.addEventListener('click', () => {
                bouquetFinale.classList.add('active');
                bqStartOverlay.classList.remove('hidden');
                bqBanner.classList.add('hidden');
                bqRunning = true;
                syncBqMusicBtn();
                initBouquet3D();
                if (bqController) bqController.replay();
            });

            bqStartBtn.addEventListener('click', () => {
                ensureAudio();
                if (!musicPlaying) startMusic();
                syncBqMusicBtn();
                bqStartOverlay.classList.add('hidden');
                bqBanner.classList.remove('hidden');
                if (bqController) bqController.replay();
            });

            bqBackBtn.addEventListener('click', () => {
                bqRunning = false;
                bouquetFinale.classList.remove('active');
            });
            bqReplayBtn.addEventListener('click', () => { if (bqController) bqController.replay(); });
            bqCinemaBtn.addEventListener('click', () => { if (bqController) bqController.toggleCinema(); });
            bqZoomBtn.addEventListener('click', () => { if (bqController) bqController.toggleZoom(); });
            bqTileBtn.addEventListener('click', () => { if (bqController) bqController.toggleMosaic(); });
            bqMusicBtn.addEventListener('click', () => {
                if (!musicPlaying) startMusic(); else stopMusic();
                syncBqMusicBtn();
            });

            hnyScreen.addEventListener('click', (e) => {
                if (e.target.closest('button')) return;
                spawnHnyRocket();
            });

        })();
    </script>
</body>
</html>
