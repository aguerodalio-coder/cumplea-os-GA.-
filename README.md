[Uploading index (4).html…]()
# cumplea-os-GA.-<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>The Latveria Times — Edición Especial Diciembre 2026</title>
  <meta name="description" content="Edición Especial de Diciembre 2026 • Acreditación Oficial y Cronograma." />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;900&family=Inter:wght@400;500;600;700&family=Space+Mono:wght@400;700&family=UnifrakturMaguntia&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-void: #040705;
      --bg-paper: #08100c;
      --bg-card: #0c1711;
      --bg-card-hover: #102018;
      --neon-green: #00ff88;
      --emerald: #10b981;
      --emerald-dim: rgba(16, 185, 129, 0.22);
      --emerald-border: rgba(16, 185, 129, 0.38);
      --silver: #e2e8f0;
      --muted: #94a3b8;
      --navy-accent: #0038A8;
      --crimson-accent: #D52B1E;
      --gold-accent: #fbbf24;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      background-color: var(--bg-void);
      color: var(--silver);
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      line-height: 1.55;
      overflow-x: hidden;
      min-height: 100vh;
    }

    body::before {
      content: "";
      position: fixed;
      inset: 0;
      background:
        radial-gradient(circle at 50% 0%, rgba(16, 185, 129, 0.13) 0%, transparent 55%),
        radial-gradient(circle at 15% 80%, rgba(0, 255, 136, 0.06) 0%, transparent 45%);
      pointer-events: none;
      z-index: 0;
    }

    /* Floating Audio Control */
    .audio-pill {
      position: fixed;
      top: 12px;
      right: 12px;
      z-index: 1100;
      background: rgba(6, 22, 14, 0.94);
      border: 1.5px solid var(--neon-green);
      color: var(--neon-green);
      font-family: 'Space Mono', monospace;
      font-size: 0.75rem;
      font-weight: 700;
      padding: 8px 13px;
      border-radius: 999px;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 7px;
      box-shadow: 0 0 18px rgba(0, 255, 136, 0.32);
      backdrop-filter: blur(8px);
      transition: all 0.2s ease;
    }

    .audio-pill:hover {
      transform: scale(1.03);
      box-shadow: 0 0 26px rgba(0, 255, 136, 0.55);
    }

    .audio-pill.active {
      background: rgba(0, 255, 136, 0.18);
    }

    /* Opening Curtain Overlay */
    #curtain {
      position: fixed;
      inset: 0;
      z-index: 1000;
      background: radial-gradient(circle at center, #081710 0%, #030604 75%, #000000 100%);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 24px;
      transition: opacity 0.85s ease, visibility 0.85s ease;
    }

    #curtain.hidden {
      opacity: 0;
      visibility: hidden;
      pointer-events: none;
    }

    #smokeCanvas {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      opacity: 0.75;
    }

    .curtain-content {
      position: relative;
      z-index: 2;
      max-width: 560px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 18px;
    }

    .curtain-kicker {
      font-family: 'Space Mono', monospace;
      font-size: 0.75rem;
      letter-spacing: 0.22em;
      text-transform: uppercase;
      color: var(--neon-green);
      border: 1px solid var(--emerald-border);
      background: rgba(16, 185, 129, 0.08);
      padding: 6px 14px;
      border-radius: 4px;
      box-shadow: 0 0 16px rgba(0, 255, 136, 0.15);
    }

    .curtain-title {
      font-family: 'UnifrakturMaguntia', serif;
      font-size: clamp(2.6rem, 8vw, 4.3rem);
      color: #f8fafc;
      text-shadow: 0 0 25px rgba(0, 255, 136, 0.45), 0 2px 4px rgba(0, 0, 0, 0.9);
      line-height: 1.08;
    }

    .curtain-rule {
      width: 180px;
      height: 4px;
      background: linear-gradient(90deg, var(--navy-accent) 0%, var(--navy-accent) 50%, var(--crimson-accent) 50%, var(--crimson-accent) 100%);
      border-radius: 2px;
      box-shadow: 0 0 12px rgba(16, 185, 129, 0.3);
    }

    .curtain-quote {
      font-family: 'Cinzel', serif;
      font-size: clamp(1.05rem, 3.4vw, 1.3rem);
      font-weight: 600;
      color: #d1fae5;
      font-style: italic;
      max-width: 460px;
      text-shadow: 0 0 18px rgba(16, 185, 129, 0.35);
    }

    .btn-enter {
      margin-top: 10px;
      background: linear-gradient(135deg, #059669 0%, #10b981 50%, #00ff88 100%);
      color: #02120a;
      font-family: 'Cinzel', serif;
      font-weight: 900;
      font-size: 1rem;
      letter-spacing: 0.14em;
      padding: 15px 34px;
      border: none;
      border-radius: 6px;
      cursor: pointer;
      box-shadow: 0 0 28px rgba(0, 255, 136, 0.45), inset 0 1px 0 rgba(255, 255, 255, 0.45);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .btn-enter:hover {
      transform: translateY(-2px) scale(1.02);
      box-shadow: 0 0 38px rgba(0, 255, 136, 0.7);
    }

    .curtain-hint {
      font-family: 'Space Mono', monospace;
      font-size: 0.72rem;
      color: #a7f3d0;
    }

    /* Main Newspaper Container */
    .newspaper-wrap {
      position: relative;
      z-index: 1;
      max-width: 820px;
      margin: 0 auto;
      padding: 46px 14px 60px;
    }

    .broadsheet {
      background: linear-gradient(180deg, rgba(8, 16, 12, 0.96) 0%, rgba(5, 10, 8, 0.98) 100%);
      border: 1px solid var(--emerald-border);
      box-shadow: 0 0 45px rgba(0, 255, 136, 0.08), 0 20px 50px rgba(0, 0, 0, 0.85);
      border-radius: 10px;
      padding: 22px 18px 28px;
    }

    @media (min-width: 640px) {
      .broadsheet {
        padding: 32px 32px 36px;
      }
    }

    /* Returning VIP Banner at Top */
    #returningVipSection {
      display: none;
      margin-bottom: 24px;
      background: linear-gradient(145deg, rgba(6, 28, 18, 0.95), rgba(10, 20, 15, 0.98));
      border: 2px solid var(--neon-green);
      border-radius: 10px;
      padding: 18px;
      box-shadow: 0 0 28px rgba(0, 255, 136, 0.22);
    }

    .returning-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 12px;
      border-bottom: 1px solid var(--emerald-border);
      padding-bottom: 10px;
    }

    .returning-badge {
      font-family: 'Space Mono', monospace;
      font-size: 0.75rem;
      font-weight: 700;
      color: #02120a;
      background: var(--neon-green);
      padding: 4px 10px;
      border-radius: 4px;
      letter-spacing: 0.08em;
    }

    /* Masthead */
    .masthead {
      text-align: center;
      padding-bottom: 14px;
    }

    .masthead-meta {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 6px;
      font-family: 'Space Mono', monospace;
      font-size: 0.7rem;
      color: var(--muted);
      border-top: 1px solid var(--emerald-border);
      border-bottom: 1px solid var(--emerald-border);
      padding: 6px 4px;
      margin-bottom: 14px;
      text-transform: uppercase;
      letter-spacing: 0.06em;
    }

    .masthead-title {
      font-family: 'UnifrakturMaguntia', serif;
      font-size: clamp(2.4rem, 7.5vw, 4.1rem);
      color: #f8fafc;
      text-shadow: 0 0 22px rgba(16, 185, 129, 0.45);
      line-height: 1.05;
      margin-bottom: 10px;
    }

    .double-rule {
      display: flex;
      flex-direction: column;
      gap: 3px;
      margin: 10px 0 14px;
    }

    .rule-navy {
      height: 3px;
      background: var(--navy-accent);
      box-shadow: 0 0 8px rgba(0, 56, 168, 0.5);
    }

    .rule-crimson {
      height: 3px;
      background: var(--crimson-accent);
      box-shadow: 0 0 8px rgba(213, 43, 30, 0.5);
    }

    .editorial-quote {
      font-family: 'Cinzel', serif;
      font-size: 0.98rem;
      font-style: italic;
      color: #a7f3d0;
      margin: 8px auto 12px;
      max-width: 620px;
    }

    .ticker-bar {
      background: rgba(16, 185, 129, 0.1);
      border: 1px solid var(--emerald-border);
      border-radius: 5px;
      padding: 8px 12px;
      font-family: 'Space Mono', monospace;
      font-size: 0.76rem;
      color: var(--neon-green);
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 8px;
      text-align: center;
    }

    /* Headline */
    .headline-block {
      text-align: center;
      margin: 20px 0;
    }

    .headline-main {
      font-family: 'Cinzel', serif;
      font-weight: 900;
      font-size: clamp(1.45rem, 4.5vw, 2.2rem);
      letter-spacing: 0.04em;
      text-transform: uppercase;
      background: linear-gradient(180deg, #ffffff 0%, #cbd5e1 60%, #6ee7b7 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      line-height: 1.2;
      margin-bottom: 10px;
    }

    .headline-sub {
      font-size: 0.96rem;
      color: #cbd5e1;
      max-width: 650px;
      margin: 0 auto;
    }

    /* Quick 5-Second Plain Summary (Concise, without venue names or meta-hints) */
    .quick-summary {
      background: linear-gradient(135deg, rgba(16, 185, 129, 0.12) 0%, rgba(12, 23, 17, 0.95) 100%);
      border: 1px solid var(--neon-green);
      border-radius: 8px;
      padding: 15px 16px;
      margin: 20px 0;
      box-shadow: 0 0 20px rgba(0, 255, 136, 0.1);
    }

    .quick-summary-title {
      font-family: 'Space Mono', monospace;
      font-size: 0.78rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--neon-green);
      margin-bottom: 10px;
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .quick-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 8px;
    }

    @media (min-width: 640px) {
      .quick-grid {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    .quick-item {
      background: rgba(4, 7, 5, 0.65);
      border: 1px solid rgba(16, 185, 129, 0.25);
      border-radius: 6px;
      padding: 10px 12px;
      font-size: 0.85rem;
    }

    .quick-item strong {
      display: block;
      color: #f8fafc;
      font-family: 'Cinzel', serif;
      font-size: 0.88rem;
      margin-bottom: 3px;
    }

    .quick-item span {
      color: #cbd5e1;
      font-size: 0.82rem;
    }

    /* Accordions (YouTube, Teasers, Chronicles) */
    .accordion {
      border: 1px solid var(--emerald-border);
      background: var(--bg-card);
      border-radius: 8px;
      margin-bottom: 12px;
      overflow: hidden;
      transition: border-color 0.2s ease, box-shadow 0.2s ease;
    }

    .accordion:hover {
      border-color: var(--emerald);
    }

    .accordion-header {
      width: 100%;
      background: transparent;
      border: none;
      color: var(--silver);
      padding: 14px 16px;
      text-align: left;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      font-family: inherit;
    }

    .accordion-title-group {
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .accordion-tag {
      font-family: 'Space Mono', monospace;
      font-size: 0.72rem;
      color: var(--neon-green);
      letter-spacing: 0.08em;
      text-transform: uppercase;
    }

    .accordion-title {
      font-family: 'Cinzel', serif;
      font-weight: 700;
      font-size: 1.02rem;
      color: #f8fafc;
    }

    .accordion-right {
      display: flex;
      align-items: center;
      gap: 10px;
      flex-shrink: 0;
    }

    .countdown-pill {
      font-family: 'Space Mono', monospace;
      font-size: 0.72rem;
      background: rgba(0, 255, 136, 0.1);
      border: 1px solid rgba(0, 255, 136, 0.35);
      color: var(--neon-green);
      padding: 4px 8px;
      border-radius: 4px;
      white-space: nowrap;
    }

    .accordion-icon {
      font-family: 'Space Mono', monospace;
      color: var(--neon-green);
      font-size: 1.1rem;
      transition: transform 0.25s ease;
    }

    .accordion.open .accordion-icon {
      transform: rotate(45deg);
    }

    .accordion-body {
      display: none;
      padding: 0 16px 16px;
      border-top: 1px solid rgba(16, 185, 129, 0.16);
      font-size: 0.9rem;
      color: #cbd5e1;
    }

    .accordion.open .accordion-body {
      display: block;
      padding-top: 14px;
    }

    /* Video Wrapper */
    .video-container {
      position: relative;
      width: 100%;
      padding-bottom: 56.25%;
      border-radius: 6px;
      overflow: hidden;
      border: 1px solid var(--emerald-border);
      background: #000;
      margin-bottom: 10px;
    }

    .video-container iframe {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      border: 0;
    }

    /* Event Action Row inside Cards */
    .event-meta-box {
      background: rgba(4, 7, 5, 0.65);
      border: 1px solid rgba(16, 185, 129, 0.22);
      border-radius: 6px;
      padding: 11px 12px;
      margin-top: 10px;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .venue-line {
      font-family: 'Space Mono', monospace;
      font-size: 0.78rem;
      color: #e2e8f0;
    }

    .btn-row-compact {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
      margin-top: 4px;
    }

    .btn-mini {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      font-family: 'Space Mono', monospace;
      font-size: 0.72rem;
      padding: 6px 10px;
      border-radius: 4px;
      border: 1px solid var(--emerald-border);
      background: rgba(16, 185, 129, 0.1);
      color: var(--neon-green);
      text-decoration: none;
      cursor: pointer;
      transition: all 0.18s ease;
    }

    .btn-mini:hover {
      background: rgba(16, 185, 129, 0.22);
      border-color: var(--neon-green);
    }

    .btn-mini-subtle {
      font-size: 0.68rem;
      padding: 5px 9px;
      color: #cbd5e1;
      border-color: rgba(148, 163, 184, 0.35);
      background: rgba(15, 23, 42, 0.6);
    }

    .btn-mini-subtle:hover {
      color: #fff;
      border-color: var(--emerald);
    }

    /* Section Headings */
    .section-divider {
      margin: 26px 0 14px;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .section-divider h2 {
      font-family: 'Cinzel', serif;
      font-size: 1.08rem;
      font-weight: 800;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--neon-green);
      white-space: nowrap;
    }

    .section-divider::after {
      content: "";
      flex: 1;
      height: 1px;
      background: linear-gradient(90deg, var(--emerald-border), transparent);
    }

    /* Accreditation Form */
    .form-box {
      background: linear-gradient(180deg, rgba(10, 22, 16, 0.96) 0%, rgba(6, 13, 10, 0.99) 100%);
      border: 1px solid var(--emerald);
      border-radius: 10px;
      padding: 20px 16px;
      margin-top: 24px;
      box-shadow: 0 0 30px rgba(0, 255, 136, 0.1);
    }

    @media (min-width: 640px) {
      .form-box {
        padding: 26px 24px;
      }
    }

    .form-header {
      text-align: center;
      margin-bottom: 18px;
    }

    .form-header h2 {
      font-family: 'Cinzel', serif;
      font-size: 1.35rem;
      color: #f8fafc;
      margin-bottom: 4px;
    }

    .form-header p {
      font-size: 0.85rem;
      color: var(--muted);
    }

    .step-card {
      background: rgba(4, 7, 5, 0.6);
      border: 1px solid rgba(16, 185, 129, 0.25);
      border-radius: 8px;
      padding: 15px;
      margin-bottom: 14px;
    }

    .step-badge {
      display: inline-block;
      font-family: 'Space Mono', monospace;
      font-size: 0.72rem;
      font-weight: 700;
      color: var(--neon-green);
      text-transform: uppercase;
      letter-spacing: 0.08em;
      margin-bottom: 10px;
    }

    .form-grid-2 {
      display: grid;
      grid-template-columns: 1fr;
      gap: 12px;
    }

    @media (min-width: 600px) {
      .form-grid-2 {
        grid-template-columns: 1fr 1fr;
      }
    }

    .field-group {
      display: flex;
      flex-direction: column;
      gap: 5px;
      margin-bottom: 10px;
    }

    .field-group:last-child {
      margin-bottom: 0;
    }

    label.field-label {
      font-size: 0.83rem;
      font-weight: 600;
      color: #e2e8f0;
    }

    .field-hint {
      font-size: 0.73rem;
      color: var(--muted);
    }

    input[type="text"],
    input[type="tel"],
    input[type="number"],
    input[type="url"],
    select {
      width: 100%;
      background: #060d09;
      border: 1px solid var(--emerald-border);
      color: #f8fafc;
      padding: 11px 12px;
      border-radius: 6px;
      font-family: inherit;
      font-size: 0.92rem;
      outline: none;
      transition: border-color 0.2s ease, box-shadow 0.2s ease;
    }

    input:focus,
    select:focus {
      border-color: var(--neon-green);
      box-shadow: 0 0 12px rgba(0, 255, 136, 0.2);
    }

    .check-card {
      display: flex;
      align-items: flex-start;
      gap: 10px;
      background: rgba(12, 23, 17, 0.85);
      border: 1px solid rgba(16, 185, 129, 0.24);
      padding: 11px 12px;
      border-radius: 6px;
      cursor: pointer;
      margin-bottom: 8px;
      transition: border-color 0.2s ease;
    }

    .check-card:hover {
      border-color: var(--emerald);
    }

    .check-card input[type="checkbox"] {
      accent-color: var(--neon-green);
      width: 18px;
      height: 18px;
      margin-top: 2px;
      flex-shrink: 0;
      cursor: pointer;
    }

    .check-text strong {
      display: block;
      font-size: 0.9rem;
      color: #f8fafc;
    }

    .check-text span {
      display: block;
      font-size: 0.78rem;
      color: var(--muted);
    }

    /* Dynamic Sub-options inside Days */
    .sub-panel {
      display: none;
      margin: -2px 0 10px 14px;
      padding: 12px;
      border-left: 2px solid var(--neon-green);
      background: rgba(0, 255, 136, 0.05);
      border-radius: 0 6px 6px 0;
    }

    .sub-panel.visible {
      display: block;
    }

    .radio-row {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-top: 6px;
    }

    .radio-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: 0.83rem;
      color: #e2e8f0;
      cursor: pointer;
      background: rgba(4, 7, 5, 0.7);
      border: 1px solid rgba(16, 185, 129, 0.28);
      padding: 6px 11px;
      border-radius: 999px;
    }

    .radio-pill input[type="radio"] {
      accent-color: var(--neon-green);
    }

    /* Companion (+1) Nested Card */
    .companion-panel {
      display: none;
      margin-top: 10px;
      padding: 14px;
      border: 1px dashed var(--neon-green);
      background: rgba(6, 22, 14, 0.85);
      border-radius: 8px;
    }

    .companion-panel.visible {
      display: block;
    }

    .btn-submit {
      width: 100%;
      margin-top: 8px;
      background: linear-gradient(135deg, #059669 0%, #10b981 50%, #00ff88 100%);
      color: #02120a;
      font-family: 'Cinzel', serif;
      font-weight: 900;
      font-size: 1.02rem;
      letter-spacing: 0.1em;
      padding: 15px 20px;
      border: none;
      border-radius: 6px;
      cursor: pointer;
      box-shadow: 0 0 24px rgba(0, 255, 136, 0.35);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .btn-submit:hover {
      transform: translateY(-1px);
      box-shadow: 0 0 34px rgba(0, 255, 136, 0.55);
    }

    /* Generated VIP Credential Output */
    .vip-output {
      display: none;
      margin-top: 20px;
      padding-top: 18px;
      border-top: 1px solid var(--emerald-border);
    }

    .vip-output.visible {
      display: block;
    }

    .vip-card-preview {
      width: 100%;
      border-radius: 8px;
      border: 1px solid var(--neon-green);
      box-shadow: 0 0 25px rgba(0, 255, 136, 0.22);
      display: block;
      margin-bottom: 10px;
    }

    .whatsapp-callout {
      background: rgba(0, 255, 136, 0.12);
      border: 1px solid var(--neon-green);
      border-radius: 8px;
      padding: 14px;
      margin: 16px 0 10px;
      text-align: center;
    }

    .whatsapp-callout p {
      font-size: 0.9rem;
      font-weight: 600;
      color: #ecfdf5;
      margin-bottom: 10px;
    }

    .btn-whatsapp {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      width: 100%;
      background: #25D366;
      color: #03150a;
      font-weight: 800;
      font-size: 0.96rem;
      padding: 14px 18px;
      border-radius: 6px;
      text-decoration: none;
      box-shadow: 0 0 20px rgba(37, 211, 102, 0.4);
      transition: transform 0.18s ease, box-shadow 0.18s ease;
    }

    .btn-whatsapp:hover {
      transform: translateY(-1px);
      box-shadow: 0 0 28px rgba(37, 211, 102, 0.65);
    }

    /* Post-Credits Pure Black Section */
    .post-credits {
      margin-top: 28px;
      background: #000000;
      border: 1px solid #1e293b;
      border-radius: 8px;
      padding: 24px 18px;
      text-align: center;
    }

    .post-credits-locked {
      font-family: 'Space Mono', monospace;
      font-size: 0.78rem;
      color: #94a3b8;
      letter-spacing: 0.08em;
    }

    .post-credits-unlocked {
      display: none;
    }

    .post-credits-unlocked.visible {
      display: block;
      animation: fadeIn 0.8s ease;
    }

    .doom-return-title {
      font-family: 'Cinzel', serif;
      font-weight: 900;
      font-size: clamp(1.3rem, 4vw, 1.8rem);
      letter-spacing: 0.18em;
      color: var(--neon-green);
      text-shadow: 0 0 20px rgba(0, 255, 136, 0.55);
      margin-bottom: 8px;
    }

    /* Footer & Host Mode */
    .footer-bar {
      margin-top: 22px;
      text-align: center;
      font-family: 'Space Mono', monospace;
      font-size: 0.72rem;
      color: #64748b;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 8px;
    }

    .host-trigger {
      background: transparent;
      border: 1px solid rgba(100, 116, 139, 0.3);
      color: #64748b;
      font-family: 'Space Mono', monospace;
      font-size: 0.68rem;
      padding: 4px 10px;
      border-radius: 4px;
      cursor: pointer;
    }

    .host-trigger:hover {
      color: var(--neon-green);
      border-color: var(--emerald-border);
    }

    #hostPanel {
      display: none;
      width: 100%;
      margin-top: 16px;
      background: #030806;
      border: 1px solid var(--gold-accent);
      border-radius: 8px;
      padding: 16px;
      text-align: left;
    }

    #hostPanel.visible {
      display: block;
    }

    .host-venue-block {
      background: rgba(12, 23, 17, 0.8);
      border: 1px solid rgba(251, 191, 36, 0.25);
      border-radius: 6px;
      padding: 10px;
      margin-bottom: 10px;
    }

    .host-venue-block label {
      display: block;
      font-size: 0.74rem;
      color: var(--gold-accent);
      margin-bottom: 4px;
      font-weight: 700;
    }

    .host-venue-block input {
      margin-bottom: 6px;
      padding: 8px 10px;
      font-size: 0.82rem;
    }

    .toast {
      position: fixed;
      bottom: 18px;
      left: 50%;
      transform: translateX(-50%) translateY(20px);
      background: #064e3b;
      border: 1px solid var(--neon-green);
      color: #ecfdf5;
      font-family: 'Space Mono', monospace;
      font-size: 0.78rem;
      padding: 10px 16px;
      border-radius: 6px;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.7);
      opacity: 0;
      pointer-events: none;
      transition: all 0.25s ease;
      z-index: 1200;
    }

    .toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body>

  <!-- Floating Audio Toggle -->
  <button id="audioToggle" class="audio-pill" type="button" onclick="toggleAudio()">
    <span id="audioIcon">🔇</span>
    <span id="audioLabel">ACTIVAR SONIDO</span>
  </button>

  <!-- Opening Curtain -->
  <div id="curtain">
    <canvas id="smokeCanvas"></canvas>
    <div class="curtain-content">
      <div class="curtain-kicker">Edición Especial • Diciembre 2026</div>
      <h1 class="curtain-title">The Latveria Times</h1>
      <div class="curtain-rule"></div>
      <p class="curtain-quote">«Hay líneas temporales que solo tienen sentido cuando nos volvemos a juntar.»</p>
      <button class="btn-enter" type="button" onclick="openEdition()">ABRIR EDICIÓN</button>
      <div class="curtain-hint">🔊 Subí el volumen para la atmósfera cinematográfica</div>
    </div>
  </div>

  <!-- Main Broadsheet -->
  <main class="newspaper-wrap">
    <article class="broadsheet">

      <!-- Returning VIP Banner at Top -->
      <section id="returningVipSection">
        <div class="returning-header">
          <span class="returning-badge">★ TU CREDENCIAL VIP ACTIVA</span>
          <span style="font-family:'Space Mono',monospace;font-size:0.72rem;color:#94a3b8;">Ubicaciones desbloqueadas para tu noche</span>
        </div>
        <div id="returningCardsContainer"></div>
        <div class="btn-row-compact" id="returningVenuesLinks" style="margin-top:10px;"></div>
      </section>

      <!-- Masthead -->
      <header class="masthead">
        <div class="masthead-meta">
          <span>ASUNCIÓN • CONVERGENCIA 2026</span>
          <span>EDICIÓN DE COLECCIÓN</span>
          <span>ACREDITACIÓN HASTA MIÉ 02/12</span>
        </div>
        <h1 class="masthead-title">The Latveria Times</h1>
        <div class="double-rule">
          <div class="rule-navy"></div>
          <div class="rule-crimson"></div>
        </div>
        <p class="editorial-quote">«Gilberto siempre fue el más listo donde estuviera...»</p>
        <div class="ticker-bar">
          <span>⚡ «Algo se acerca... algo que tal vez no podamos detener.»</span>
          <span>•</span>
          <span>DICIEMBRE 2026 • ASUNCIÓN</span>
        </div>
      </header>

      <!-- Main Headline -->
      <section class="headline-block">
        <h2 class="headline-main">TRES JORNADAS. UNA SOLA CONVERGENCIA.</h2>
        <p class="headline-sub">El guion cinematográfico de diciembre sirve de excusa perfecta para reunir a toda la mesa en tres capítulos seguidos y un cierre clasificado.</p>
      </section>

      <!-- Quick 5-Second Plain Summary (Concise & non-explicit) -->
      <section class="quick-summary" aria-label="Resumen rápido de fechas">
        <div class="quick-summary-title">📌 Resumen rápido (en 5 segundos)</div>
        <div class="quick-grid">
          <div class="quick-item">
            <strong>Jueves 03/12 • Fútbol</strong>
            <span>Tradición no más: partido o tercer tiempo.</span>
          </div>
          <div class="quick-item">
            <strong>Viernes 04/12 • Previa</strong>
            <span>Brindis de arranque • 21:00 hs.</span>
          </div>
          <div class="quick-item">
            <strong>Sábado 05/12 • Central</strong>
            <span>Festejo principal • Tolerancia 21:00 hs.</span>
          </div>
          <div class="quick-item">
            <strong>Domingo 06/12 • After</strong>
            <span>Cierre en misterio 🕵️‍♂️.</span>
          </div>
        </div>
      </section>

      <!-- Official YouTube Countdown Accordion -->
      <div class="accordion" id="acc-trailer">
        <button class="accordion-header" type="button" onclick="toggleAccordion('acc-trailer')">
          <div class="accordion-title-group">
            <span class="accordion-tag">Transmisión Oficial • Estreno 18 Dic 2026</span>
            <span class="accordion-title">▶ Avengers: Doomsday Clock (Cuenta Regresiva)</span>
          </div>
          <div class="accordion-right">
            <span class="accordion-icon">+</span>
          </div>
        </button>
        <div class="accordion-body">
          <div class="video-container">
            <iframe
              src="https://www.youtube.com/embed/f17J3AXVK5w?rel=0"
              title="Avengers: Doomsday Clock"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen>
            </iframe>
          </div>
          <div class="btn-row-compact">
            <a class="btn-mini" href="https://www.youtube.com/live/f17J3AXVK5w?si=ZMwR5p2AHTr-YSIi" target="_blank" rel="noopener">↗ Abrir transmisión directo en YouTube</a>
          </div>
        </div>
      </div>

      <!-- 3 Event Chapters -->
      <div class="section-divider">
        <h2>Cronograma de Capítulos</h2>
      </div>

      <!-- Chapter 1: Thursday -->
      <div class="accordion" id="acc-jue">
        <button class="accordion-header" type="button" onclick="toggleAccordion('acc-jue')">
          <div class="accordion-title-group">
            <span class="accordion-tag">Capítulo I • Jueves 03 de Diciembre</span>
            <span class="accordion-title">La Cancha — Duelo de Casacas & Tercer Tiempo</span>
          </div>
          <div class="accordion-right">
            <span class="countdown-pill" id="cd-jue">--d --h --m</span>
            <span class="accordion-icon">+</span>
          </div>
        </button>
        <div class="accordion-body">
          <p>Arrancamos moviendo las piernas como marca la costumbre: <strong>el fútbol es tradición no más</strong>, así que podés anotarte para jugar el partido o caer directo al tercer tiempo.</p>
          <p style="margin-top:8px;"><strong>Temática de equipos (Duelo de Casacas):</strong><br>
          • <b>Equipo Latveria:</b> Remera negra u oscura.<br>
          • <b>Equipo Vengadores:</b> Remera blanca, azul o roja.</p>
          <div class="event-meta-box" id="meta-jue"></div>
        </div>
      </div>

      <!-- Chapter 2: Friday -->
      <div class="accordion" id="acc-vie">
        <button class="accordion-header" type="button" onclick="toggleAccordion('acc-vie')">
          <div class="accordion-title-group">
            <span class="accordion-tag">Capítulo II • Viernes 04 de Diciembre</span>
            <span class="accordion-title">Previa de Cumpleaños — Primera Ronda</span>
          </div>
          <div class="accordion-right">
            <span class="countdown-pill" id="cd-vie">--d --h --m</span>
            <span class="accordion-icon">+</span>
          </div>
        </button>
        <div class="accordion-body">
          <p>El día exacto del cumpleaños se recibe con la primera ronda oficial. Ideal para arrancar tranquilo y calentar motores para el sábado.</p>
          <div class="event-meta-box" id="meta-vie"></div>
        </div>
      </div>

      <!-- Chapter 3: Saturday -->
      <div class="accordion" id="acc-sab">
        <button class="accordion-header" type="button" onclick="toggleAccordion('acc-sab')">
          <div class="accordion-title-group">
            <span class="accordion-tag">Capítulo III • Sábado 05 de Diciembre</span>
            <span class="accordion-title">Festejo Central — La Convergencia</span>
          </div>
          <div class="accordion-right">
            <span class="countdown-pill" id="cd-sab">--d --h --m</span>
            <span class="accordion-icon">+</span>
          </div>
        </button>
        <div class="accordion-body">
          <p>La convergencia principal de las líneas temporales. Se solicita puntualidad con <strong>tolerancia hasta las 21:00 hs</strong> para asegurar la mesa completa.</p>
          <p style="margin-top:8px;"><strong>Sugerencia sutil de etiqueta:</strong> Hombres con pantalón largo y, en lo posible, tonos oscuros a tono con la edición.</p>
          <div class="event-meta-box" id="meta-sab"></div>
        </div>
      </div>

      <!-- Collapsible Chronicles -->
      <div class="section-divider">
        <h2>Crónicas de la Edición</h2>
      </div>

      <div class="accordion" id="acc-cron1">
        <button class="accordion-header" type="button" onclick="toggleAccordion('acc-cron1')">
          <div class="accordion-title-group">
            <span class="accordion-tag">Archivo I • Ruta & Tradición</span>
            <span class="accordion-title">El Punto de Encuentro & El Partido del Jueves</span>
          </div>
          <div class="accordion-right"><span class="accordion-icon">+</span></div>
        </button>
        <div class="accordion-body">
          <p>El encuentro del jueves en la cancha se mantiene como ritual clásico del grupo —sin presión competitiva, pura tradición— antes de pasar a las mesas del viernes y sábado.</p>
        </div>
      </div>

      <div class="accordion" id="acc-cron2">
        <button class="accordion-header" type="button" onclick="toggleAccordion('acc-cron2')">
          <div class="accordion-title-group">
            <span class="accordion-tag">Archivo II • Multiverso & Calendario</span>
            <span class="accordion-title">«Al principio éramos seis...» y el Respaldo del Calendario</span>
          </div>
          <div class="accordion-right"><span class="accordion-icon">+</span></div>
        </button>
        <div class="accordion-body">
          <p>Desde aquella primera mesa reducida hasta las distintas facultades, canchas y grupos que se fueron sumando con los años, todas las variantes convergen este fin de semana (con el plus de que lunes 07 y martes 08 de diciembre son feriado).</p>
        </div>
      </div>

      <div class="accordion" id="acc-cron3">
        <button class="accordion-header" type="button" onclick="toggleAccordion('acc-cron3')">
          <div class="accordion-title-group">
            <span class="accordion-tag">Archivo III • Edición Limitada</span>
            <span class="accordion-title">Sobre la Etiqueta y el Sello Temporal</span>
          </div>
          <div class="accordion-right"><span class="accordion-icon">+</span></div>
        </button>
        <div class="accordion-body">
          <p>Para la noche del sábado sugerimos pantalón largo para los muchachos y prendas en tonos oscuros. Además, al completar tu acreditación abajo podés reservar discretamente tu <strong>sello temporal (tatuaje) de edición limitada</strong> para la jornada.</p>
        </div>
      </div>

      <!-- Step-by-Step Accreditation Form -->
      <section class="form-box" id="accreditationSection">
        <div class="form-header">
          <h2>Acreditación Oficial de Invitados</h2>
          <p>Completá los 3 pasos para generar tu Credencial VIP y confirmar tu lugar.</p>
        </div>

        <form id="rsvpForm" onsubmit="handleAccreditation(event)">
          <!-- Step 1 -->
          <div class="step-card">
            <span class="step-badge">Paso 1 de 3 • Tus Datos</span>
            <div class="field-group">
              <label class="field-label" for="guestName">Nombre y Apellido (Obligatorio) *</label>
              <input
                type="text"
                id="guestName"
                placeholder="Ej: Juan Pérez"
                required
                oninput="syncNameAndValidate(this)"
              />
              <span class="field-hint">Ingresá ambos datos (nombre y apellido).</span>
            </div>
            <div class="form-grid-2" style="margin-top:10px;">
              <div class="field-group">
                <label class="field-label" for="guestGender">Género *</label>
                <select id="guestGender" required>
                  <option value="">-- Seleccionar --</option>
                  <option value="M">Masculino</option>
                  <option value="F">Femenino</option>
                </select>
              </div>
              <div class="field-group">
                <label class="field-label" for="guestOrigin">Línea Temporal de Origen *</label>
                <select id="guestOrigin" required>
                  <option value="">-- ¿De dónde nos conocemos? --</option>
                  <option value="Facultad">Facultad</option>
                  <option value="Colegio">Colegio</option>
                  <option value="Fútbol">Fútbol</option>
                  <option value="Trabajo">Trabajo</option>
                  <option value="Trinidad / Barrio">Trinidad / Barrio</option>
                  <option value="Otro universo">Otro universo</option>
                </select>
              </div>
            </div>
          </div>

          <!-- Step 2 -->
          <div class="step-card">
            <span class="step-badge">Paso 2 de 3 • Qué Días Vas</span>

            <!-- Thursday -->
            <label class="check-card">
              <input type="checkbox" id="dayJue" onchange="toggleSubPanel('jueSub', this.checked)" />
              <div class="check-text">
                <strong>Jueves 03/12 — Fútbol (tradición no más)</strong>
                <span>Duelo de Casacas + Tercer tiempo</span>
              </div>
            </label>
            <div class="sub-panel" id="jueSub">
              <div style="font-size:0.8rem;color:#a7f3d0;font-weight:600;">¿Cómo te sumás el jueves?</div>
              <div class="radio-row">
                <label class="radio-pill">
                  <input type="radio" name="jueMode" value="Juego el partido" checked />
                  <span>⚽ Juego el partido</span>
                </label>
                <label class="radio-pill">
                  <input type="radio" name="jueMode" value="Voy directo al tercer tiempo" />
                  <span>🍻 Voy directo al tercer tiempo</span>
                </label>
              </div>
            </div>

            <!-- Friday -->
            <label class="check-card">
              <input type="checkbox" id="dayVie" />
              <div class="check-text">
                <strong>Viernes 04/12 — Previa de Cumpleaños</strong>
                <span>21:00 hs • Primera ronda</span>
              </div>
            </label>

            <!-- Saturday -->
            <label class="check-card">
              <input type="checkbox" id="daySab" onchange="toggleSubPanel('sabSub', this.checked)" />
              <div class="check-text">
                <strong>Sábado 05/12 — Festejo Central</strong>
                <span>Tolerancia hasta las 21:00 hs</span>
              </div>
            </label>
            <div class="sub-panel" id="sabSub">
              <div style="font-size:0.8rem;color:#a7f3d0;font-weight:600;">Para organizar la mesa al arrancar el sábado:</div>
              <div class="radio-row">
                <label class="radio-pill">
                  <input type="radio" name="sabMode" value="Ceno en el local" checked />
                  <span>🍽️ Ceno en el local</span>
                </label>
                <label class="radio-pill">
                  <input type="radio" name="sabMode" value="Voy directo a tomar" />
                  <span>🥃 Voy directo a tomar</span>
                </label>
              </div>
            </div>

            <!-- Sunday After (Mystery + Full ID fields) -->
            <label class="check-card">
              <input type="checkbox" id="dayDom" onchange="toggleAfterPanel(this.checked)" />
              <div class="check-text">
                <strong>Domingo 06/12 — After (Ubicación en misterio 🕵️‍♂️)</strong>
                <span>Coordenadas clasificadas • Requiere datos completos de identidad</span>
              </div>
            </label>
            <div class="sub-panel" id="domSub">
              <div style="font-family:'Space Mono',monospace;font-size:0.75rem;color:var(--neon-green);font-weight:700;margin-bottom:8px;">
                🕵️‍♂️ REGISTRO CLASIFICADO PARA EL AFTER
              </div>
              <p style="font-size:0.78rem;color:#cbd5e1;margin-bottom:10px;">
                Como la sede del After es bajo secreto de Estado, completá tus datos completos para quedar habilitado:
              </p>
              <div class="field-group">
                <label class="field-label" for="afterFullName">Nombre y Apellido Completo *</label>
                <input
                  type="text"
                  id="afterFullName"
                  placeholder="Ej: Juan Carlos Pérez Gómez"
                  oninput="validateFullNameInput(this)"
                />
              </div>
              <div class="form-grid-2" style="margin-top:8px;">
                <div class="field-group">
                  <label class="field-label" for="afterCedula">Número de Cédula (C.I.) *</label>
                  <input
                    type="text"
                    id="afterCedula"
                    placeholder="Ej: 4.567.890"
                  />
                </div>
                <div class="field-group">
                  <label class="field-label" for="afterAge">Edad *</label>
                  <input
                    type="number"
                    id="afterAge"
                    min="18"
                    max="99"
                    placeholder="Ej: 26"
                  />
                </div>
              </div>
            </div>

            <!-- Companion (+1) Trigger -->
            <label class="check-card" style="margin-top:12px;border-style:dashed;">
              <input type="checkbox" id="hasCompanion" onchange="toggleCompanion(this.checked)" />
              <div class="check-text">
                <strong>¿Vas con acompañante (+1)?</strong>
                <span>Desplegar para solicitar sus datos y asignarle su propio héroe</span>
              </div>
            </label>

            <!-- Companion Nested Form (Phone ONLY requested here for guests/+1) -->
            <div class="companion-panel" id="companionPanel">
              <div style="font-family:'Space Mono',monospace;font-size:0.75rem;color:var(--neon-green);font-weight:700;margin-bottom:10px;">
                +1 • DATOS DEL ACOMPAÑANTE
              </div>
              <div class="form-grid-2">
                <div class="field-group">
                  <label class="field-label" for="compName">Nombre y Apellido (+1) *</label>
                  <input
                    type="text"
                    id="compName"
                    placeholder="Ej: María Gómez"
                    oninput="validateFullNameInput(this)"
                  />
                </div>
                <div class="field-group">
                  <label class="field-label" for="compPhone">Teléfono / WhatsApp (+1) *</label>
                  <input
                    type="tel"
                    id="compPhone"
                    placeholder="Ej: 0971 654 321"
                  />
                  <span class="field-hint">Registro del número del invitado acompañante.</span>
                </div>
              </div>
              <div class="form-grid-2" style="margin-top:8px;">
                <div class="field-group">
                  <label class="field-label" for="compGender">Género (+1) *</label>
                  <select id="compGender">
                    <option value="">-- Seleccionar --</option>
                    <option value="M">Masculino</option>
                    <option value="F">Femenino</option>
                  </select>
                </div>
                <div class="field-group">
                  <label class="field-label" for="compDrink">Preferencia de bebida (+1) *</label>
                  <select id="compDrink">
                    <option value="">-- Elegir preferencia --</option>
                    <option value="Cerveza">Cerveza</option>
                    <option value="Fernet">Fernet</option>
                    <option value="Ambos (Cerveza y Fernet)">Ambos (Cerveza y Fernet)</option>
                    <option value="Otra bebida / Sin alcohol">Otra bebida / Sin alcohol</option>
                  </select>
                </div>
              </div>

              <!-- Companion After ID Fields (shown if both +1 and After are checked) -->
              <div id="compAfterFields" style="display:none;margin-top:10px;padding-top:10px;border-top:1px dashed rgba(0,255,136,0.35);">
                <div style="font-size:0.76rem;color:#a7f3d0;font-weight:600;margin-bottom:6px;">
                  🕵️‍♂️ Datos de tu +1 para el After del Domingo:
                </div>
                <div class="form-grid-2">
                  <div class="field-group">
                    <label class="field-label" for="compCedula">Cédula (+1) *</label>
                    <input type="text" id="compCedula" placeholder="Ej: 5.123.456" />
                  </div>
                  <div class="field-group">
                    <label class="field-label" for="compAge">Edad (+1) *</label>
                    <input type="number" id="compAge" min="18" max="99" placeholder="Ej: 25" />
                  </div>
                </div>
              </div>

              <label class="check-card" style="margin-top:8px;margin-bottom:0;">
                <input type="checkbox" id="compTattoo" />
                <div class="check-text">
                  <strong>Reservar sello temporal de edición limitada para mi +1</strong>
                  <span>Tatuaje temporal conmemorativo</span>
                </div>
              </label>
            </div>
          </div>

          <!-- Step 3 -->
          <div class="step-card">
            <span class="step-badge">Paso 3 de 3 • Tu Bebida y Pase</span>
            <div class="field-group">
              <label class="field-label" for="guestDrink">¿Qué tomás principalmente en la mesa? *</label>
              <select id="guestDrink" required>
                <option value="">-- Elegir preferencia --</option>
                <option value="Cerveza">Cerveza</option>
                <option value="Fernet">Fernet</option>
                <option value="Ambos (Cerveza y Fernet)">Ambos (Cerveza y Fernet)</option>
                <option value="Otra bebida / Sin alcohol">Otra bebida / Sin alcohol</option>
              </select>
            </div>

            <label class="check-card" style="margin-top:10px;">
              <input type="checkbox" id="guestTattoo" />
              <div class="check-text">
                <strong>Quiero reservar mi sello temporal de edición limitada</strong>
                <span>Tatuaje temporal temático para la noche</span>
              </div>
            </label>

            <div class="field-group" style="margin-top:10px;">
              <label class="field-label" for="guestSong">Tema musical que no puede faltar (opcional)</label>
              <input type="text" id="guestSong" placeholder="Ej: Algún tema para la previa o el after..." />
            </div>
          </div>

          <button class="btn-submit" type="submit">VALIDAR ACREDITACIÓN</button>
        </form>

        <!-- Generated VIP Pass Output -->
        <div class="vip-output" id="vipOutput">
          <div style="text-align:center;margin-bottom:12px;">
            <span class="returning-badge">✓ ACREDITACIÓN GENERADA • UBICACIONES REVELADAS</span>
          </div>

          <div id="generatedCardsList"></div>

          <!-- Direct Venue Links revealed upon confirmation -->
          <div class="event-meta-box" id="confirmedVenuesBox" style="margin-bottom:14px;"></div>

          <!-- Clear Callout for WhatsApp -->
          <div class="whatsapp-callout">
            <p>📲 ¡Listo tu pase! Ahora tocá el botón de abajo para mandárselo a Gilberto y quedar anotado</p>
            <a id="whatsappBtn" class="btn-whatsapp" href="#" target="_blank" rel="noopener">
              Enviar mi Credencial por WhatsApp
            </a>
            <div style="margin-top:10px;display:flex;justify-content:center;">
              <button class="btn-mini btn-mini-subtle" type="button" onclick="copyWhatsappMessage()">📋 Copiar mensaje (por si abrís desde PC)</button>
            </div>
          </div>
        </div>
      </section>

      <!-- Post-Credits Scene (Mystery After) -->
      <section class="post-credits" id="postCreditsSection">
        <div class="post-credits-locked" id="postCreditsLocked">
          🔒 ESCENA POST-CRÉDITOS CLASIFICADA • COMPLETÁ TU ACREDITACIÓN PARA DESBLOQUEAR
        </div>
        <div class="post-credits-unlocked" id="postCreditsUnlocked">
          <div class="doom-return-title">DOOM REGRESARÁ.</div>
          <p id="postCreditsAfterText" style="font-family:'Space Mono',monospace;font-size:0.82rem;color:#cbd5e1;max-width:540px;margin:0 auto;"></p>
          <div class="btn-row-compact" id="postCreditsAfterActions" style="justify-content:center;margin-top:10px;"></div>
        </div>
      </section>

      <!-- Footer & Discreet Host Access -->
      <footer class="footer-bar">
        <span>THE LATVERIA TIMES • EDICIÓN ESPECIAL DE DICIEMBRE 2026</span>
        <button class="host-trigger" type="button" onclick="promptHostMode()">Acceso Anfitrión</button>

        <div id="hostPanel">
          <div style="font-family:'Space Mono',monospace;font-size:0.8rem;color:var(--gold-accent);font-weight:700;margin-bottom:8px;">
            🔑 PANEL DE ANFITRIÓN DESBLOQUEADO (CÓDIGO 123456)
          </div>
          <p style="font-size:0.78rem;color:#cbd5e1;margin-bottom:12px;">
            Editá las ubicaciones de cada jornada y generá un enlace actualizado para compartir:
          </p>

          <div class="host-venue-block">
            <label>⚽ Jueves 03/12 — La Cancha</label>
            <input type="text" id="hostJueName" placeholder="Nombre o estado de la cancha" />
            <input type="url" id="hostJueUrl" placeholder="Link de Google Maps (opcional)" />
          </div>

          <div class="host-venue-block">
            <label>🍻 Viernes 04/12 — Previa</label>
            <input type="text" id="hostVieName" placeholder="Nombre del local" />
            <input type="url" id="hostVieUrl" placeholder="Link de Google Maps" />
          </div>

          <div class="host-venue-block">
            <label>🔥 Sábado 05/12 — Festejo Central</label>
            <input type="text" id="hostSabName" placeholder="Nombre del local y zona" />
            <input type="url" id="hostSabUrl" placeholder="Link de Google Maps" />
          </div>

          <div class="host-venue-block">
            <label>🕵️‍♂️ Domingo 06/12 — After</label>
            <input type="text" id="hostDomName" placeholder="Texto o ubicación del After" />
            <input type="url" id="hostDomUrl" placeholder="Link de Google Maps (opcional)" />
          </div>

          <div class="btn-row-compact" style="margin-top:10px;">
            <button class="btn-mini" type="button" onclick="saveHostVenues()">💾 Guardar ubicaciones</button>
            <button class="btn-mini" type="button" onclick="copyShareableConfigLink()">🔗 Copiar link con ubicaciones nuevas</button>
            <button class="btn-mini btn-mini-subtle" type="button" onclick="resetLocalAccreditation()">🔄 Reiniciar mi prueba</button>
            <button class="btn-mini btn-mini-subtle" type="button" onclick="restoreDefaultVenues()">↩️ Restaurar originales</button>
          </div>
        </div>
      </footer>

    </article>
  </main>

  <div class="toast" id="toast">Listo</div>

  <script>
    // ==========================================
    // 1. OFFICIAL CONFIRMED HEROES (33 TOTAL)
    // ==========================================
    const HEROES_M = [
      "Steve Rogers / Capitán América",
      "Sam Wilson / Capitán América",
      "Thor",
      "Loki",
      "Scott Lang / Ant-Man",
      "Shang-Chi",
      "Joaquin Torres / Falcon",
      "Bucky Barnes / Soldado del Invierno",
      "John Walker / U.S. Agent",
      "Alexei Shostakov / Red Guardian",
      "Bob Reynolds / Sentry",
      "Reed Richards / Mr. Fantástico",
      "Johnny Storm / Antorcha Humana",
      "Ben Grimm / La Mole",
      "M'Baku",
      "Namor",
      "Attuma",
      "Charles Xavier / Profesor X",
      "Erik Lehnsherr / Magneto",
      "Scott Summers / Cíclope",
      "Hank McCoy / Bestia",
      "Kurt Wagner / Rondador Nocturno",
      "Remy LeBeau / Gambito"
    ];

    const HEROES_F = [
      "Sue Storm / Mujer Invisible",
      "Shuri / Pantera Negra",
      "Yelena Belova",
      "Ava Starr / Ghost",
      "Raven Darkhölme / Mystique",
      "Peggy Carter",
      "Namora",
      "Cassie Lang / Stature",
      "Kate Bishop",
      "Love"
    ];

    const STORAGE_KEY = "latveria_rsvp_2026_v3";
    const VENUES_STORAGE_KEY = "latveria_venues_2026_v3";
    const HOST_CODE = "123456";
    let isHostUnlocked = false;
    let lastWhatsappText = "";

    const DEFAULT_VENUES = {
      jueName: "Ubicación de cancha por confirmar",
      jueUrl: "",
      vieName: "Bar Monaco",
      vieUrl: "https://share.google/4S24vltgrxGXW6At8P",
      sabName: "Ferretería Pacífico (Zona Las Mercedes)",
      sabUrl: "https://share.google/Sqt6pO9FnKOa1VdhLP",
      domName: "Ubicación en misterio (se revela a los sobrevivientes)",
      domUrl: ""
    };

    let venues = loadVenues();

    function loadVenues() {
      try {
        const params = new URLSearchParams(window.location.search);
        const cfg = params.get("cfg");
        if (cfg) {
          const decoded = JSON.parse(decodeURIComponent(escape(atob(cfg))));
          return { ...DEFAULT_VENUES, ...decoded };
        }
      } catch (e) {
        console.warn("No se pudo leer cfg de URL:", e);
      }

      try {
        const saved = localStorage.getItem(VENUES_STORAGE_KEY);
        if (saved) {
          return { ...DEFAULT_VENUES, ...JSON.parse(saved) };
        }
      } catch (e) {}

      return { ...DEFAULT_VENUES };
    }

    function renderAllVenuesUI() {
      // Chapter I (Jueves)
      const metaJue = document.getElementById("meta-jue");
      if (metaJue) {
        const copyStr = venues.jueUrl ? `${venues.jueName} — ${venues.jueUrl}` : `Fútbol Jueves 03/12 — ${venues.jueName}`;
        metaJue.innerHTML = `
          <div class="venue-line">📍 <strong>Sede:</strong> ${escapeHtml(venues.jueName)} (21:00 hs aprox.)</div>
          <div class="btn-row-compact">
            ${venues.jueUrl ? `<a class="btn-mini" href="${escapeAttr(venues.jueUrl)}" target="_blank" rel="noopener">🗺️ Ver en Google Maps</a>` : ""}
            <button class="btn-mini btn-mini-subtle" type="button" onclick="copyText('${escapeJs(copyStr)}', 'Dato de cancha copiado')">📋 Copiar dirección</button>
            <button class="btn-mini btn-mini-subtle" type="button" onclick="downloadICS('jue')">📅 Agendar</button>
          </div>
        `;
      }

      // Chapter II (Viernes)
      const metaVie = document.getElementById("meta-vie");
      if (metaVie) {
        const copyStr = venues.vieUrl ? `${venues.vieName} — ${venues.vieUrl}` : venues.vieName;
        metaVie.innerHTML = `
          <div class="venue-line">📍 <strong>Lugar:</strong> ${escapeHtml(venues.vieName)} • Desde las 21:00 hs</div>
          <div class="btn-row-compact">
            ${venues.vieUrl ? `<a class="btn-mini" href="${escapeAttr(venues.vieUrl)}" target="_blank" rel="noopener">🗺️ Ver en Google Maps</a>` : ""}
            <button class="btn-mini btn-mini-subtle" type="button" onclick="copyText('${escapeJs(copyStr)}', 'Dirección de previa copiada')">📋 Copiar dirección</button>
            <button class="btn-mini btn-mini-subtle" type="button" onclick="downloadICS('vie')">📅 Agendar</button>
          </div>
        `;
      }

      // Chapter III (Sábado)
      const metaSab = document.getElementById("meta-sab");
      if (metaSab) {
        const copyStr = venues.sabUrl ? `${venues.sabName} — ${venues.sabUrl}` : venues.sabName;
        metaSab.innerHTML = `
          <div class="venue-line">📍 <strong>Lugar:</strong> ${escapeHtml(venues.sabName)} • 21:00 hs</div>
          <div class="btn-row-compact">
            ${venues.sabUrl ? `<a class="btn-mini" href="${escapeAttr(venues.sabUrl)}" target="_blank" rel="noopener">🗺️ Ver en Google Maps</a>` : ""}
            <button class="btn-mini btn-mini-subtle" type="button" onclick="copyText('${escapeJs(copyStr)}', 'Dirección del festejo central copiada')">📋 Copiar dirección</button>
            <button class="btn-mini btn-mini-subtle" type="button" onclick="downloadICS('sab')">📅 Agendar (con doble alerta)</button>
          </div>
        `;
      }

      // Post-Credits After Text
      const afterText = document.getElementById("postCreditsAfterText");
      const afterActions = document.getElementById("postCreditsAfterActions");
      if (afterText) {
        afterText.innerHTML = `<strong>AFTER (DOMINGO 06/12):</strong> ${escapeHtml(venues.domName)} 🕵️‍♂️`;
      }
      if (afterActions) {
        afterActions.innerHTML = venues.domUrl
          ? `<a class="btn-mini" href="${escapeAttr(venues.domUrl)}" target="_blank" rel="noopener">🗺️ Coordenadas del After</a>`
          : "";
      }

      // Returning VIP Venue Links & Confirmed Venues Box
      const linksHtml = `
        <div class="venue-line" style="margin-bottom:6px;">📍 <strong>Coordenadas desbloqueadas:</strong></div>
        <div class="venue-line" style="font-size:0.74rem;color:#cbd5e1;">• <b>Jue 03/12:</b> ${escapeHtml(venues.jueName)}</div>
        <div class="venue-line" style="font-size:0.74rem;color:#cbd5e1;">• <b>Vie 04/12:</b> ${escapeHtml(venues.vieName)}</div>
        <div class="venue-line" style="font-size:0.74rem;color:#cbd5e1;">• <b>Sáb 05/12:</b> ${escapeHtml(venues.sabName)}</div>
        <div class="venue-line" style="font-size:0.74rem;color:#a7f3d0;">• <b>Dom 06/12 (After):</b> ${escapeHtml(venues.domName)}</div>
        <div class="btn-row-compact" style="margin-top:8px;">
          ${venues.jueUrl ? `<a class="btn-mini" href="${escapeAttr(venues.jueUrl)}" target="_blank" rel="noopener">📍 Maps Jue 03</a>` : ""}
          ${venues.vieUrl ? `<a class="btn-mini" href="${escapeAttr(venues.vieUrl)}" target="_blank" rel="noopener">📍 Maps Vie 04</a>` : ""}
          <button class="btn-mini btn-mini-subtle" type="button" onclick="copyText('${escapeJs(venues.vieName + (venues.vieUrl ? ' — ' + venues.vieUrl : ''))}', 'Dirección Vie 04 copiada')">📋 Copiar Vie 04</button>
          ${venues.sabUrl ? `<a class="btn-mini" href="${escapeAttr(venues.sabUrl)}" target="_blank" rel="noopener">📍 Maps Sáb 05</a>` : ""}
          <button class="btn-mini btn-mini-subtle" type="button" onclick="copyText('${escapeJs(venues.sabName + (venues.sabUrl ? ' — ' + venues.sabUrl : ''))}', 'Dirección Sáb 05 copiada')">📋 Copiar Sáb 05</button>
          ${venues.domUrl ? `<a class="btn-mini" href="${escapeAttr(venues.domUrl)}" target="_blank" rel="noopener">📍 Maps After</a>` : ""}
        </div>
      `;

      const confirmedBox = document.getElementById("confirmedVenuesBox");
      if (confirmedBox) confirmedBox.innerHTML = linksHtml;

      const retLinks = document.getElementById("returningVenuesLinks");
      if (retLinks) retLinks.innerHTML = linksHtml;
    }

    function escapeHtml(str) {
      return String(str || "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    function escapeAttr(str) {
      return String(str || "").replace(/"/g, "&quot;");
    }

    function escapeJs(str) {
      return String(str || "").replace(/\\/g, "\\\\").replace(/'/g, "\\'");
    }

    // ==========================================
    // 2. AMBIENT EMERALD SMOKE CANVAS
    // ==========================================
    (function initSmoke() {
      const canvas = document.getElementById("smokeCanvas");
      if (!canvas) return;
      const ctx = canvas.getContext("2d");
      let w, h;
      const particles = [];

      function resize() {
        w = canvas.width = window.innerWidth;
        h = canvas.height = window.innerHeight;
      }
      window.addEventListener("resize", resize);
      resize();

      for (let i = 0; i < 28; i++) {
        particles.push({
          x: Math.random() * w,
          y: Math.random() * h,
          r: 70 + Math.random() * 140,
          vx: (Math.random() - 0.5) * 0.45,
          vy: -0.2 - Math.random() * 0.45,
          alpha: 0.04 + Math.random() * 0.08
        });
      }

      function draw() {
        ctx.clearRect(0, 0, w, h);
        for (const p of particles) {
          p.x += p.vx;
          p.y += p.vy;
          if (p.y + p.r < 0) {
            p.y = h + p.r;
            p.x = Math.random() * w;
          }
          if (p.x < -p.r) p.x = w + p.r;
          if (p.x > w + p.r) p.x = -p.r;

          const grad = ctx.createRadialGradient(p.x, p.y, 0, p.x, p.y, p.r);
          grad.addColorStop(0, `rgba(16, 185, 129, ${p.alpha})`);
          grad.addColorStop(0.55, `rgba(0, 255, 136, ${p.alpha * 0.45})`);
          grad.addColorStop(1, "rgba(0, 0, 0, 0)");
          ctx.fillStyle = grad;
          ctx.beginPath();
          ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
          ctx.fill();
        }
        requestAnimationFrame(draw);
      }
      draw();
    })();

    // ==========================================
    // 3. AUDIBLE CINEMATIC WEB AUDIO (MOBILE + PC OPTIMIZED)
    // ==========================================
    let audioCtx = null;
    let isPlayingAudio = false;
    let masterGain = null;
    let pulseInterval = null;

    function playIntroSwell() {
      if (!audioCtx || !masterGain) return;
      const now = audioCtx.currentTime;
      const chord = [146.83, 220.0, 349.23];
      chord.forEach(freq => {
        const osc = audioCtx.createOscillator();
        const g = audioCtx.createGain();
        osc.type = "triangle";
        osc.frequency.setValueAtTime(freq, now);
        g.gain.setValueAtTime(0.001, now);
        g.gain.linearRampToValueAtTime(0.22, now + 0.35);
        g.gain.exponentialRampToValueAtTime(0.001, now + 2.4);
        osc.connect(g);
        g.connect(masterGain);
        osc.start(now);
        osc.stop(now + 2.5);
      });
    }

    function startCinematicAudio() {
      try {
        const AudioContext = window.AudioContext || window.webkitAudioContext;
        if (!AudioContext) return;

        if (!audioCtx) {
          audioCtx = new AudioContext();
          masterGain = audioCtx.createGain();
          masterGain.gain.setValueAtTime(0.45, audioCtx.currentTime);
          masterGain.connect(audioCtx.destination);

          const freqs = [110.0, 146.83, 174.61, 220.0];
          freqs.forEach((f, idx) => {
            const osc = audioCtx.createOscillator();
            const filter = audioCtx.createBiquadFilter();
            const oscGain = audioCtx.createGain();

            osc.type = idx % 2 === 0 ? "sawtooth" : "triangle";
            osc.frequency.setValueAtTime(f, audioCtx.currentTime);

            filter.type = "lowpass";
            filter.frequency.setValueAtTime(480 + idx * 110, audioCtx.currentTime);

            oscGain.gain.setValueAtTime(idx === 0 ? 0.16 : 0.11, audioCtx.currentTime);

            osc.connect(filter);
            filter.connect(oscGain);
            oscGain.connect(masterGain);
            osc.start();
          });

          pulseInterval = setInterval(() => {
            if (!isPlayingAudio || !audioCtx) return;
            const now = audioCtx.currentTime;

            const thump = audioCtx.createOscillator();
            const thumpGain = audioCtx.createGain();
            thump.type = "sine";
            thump.frequency.setValueAtTime(135, now);
            thump.frequency.exponentialRampToValueAtTime(62, now + 0.35);
            thumpGain.gain.setValueAtTime(0.28, now);
            thumpGain.gain.exponentialRampToValueAtTime(0.001, now + 0.4);
            thump.connect(thumpGain);
            thumpGain.connect(masterGain);
            thump.start(now);
            thump.stop(now + 0.45);

            const ping = audioCtx.createOscillator();
            const pingGain = audioCtx.createGain();
            ping.type = "sine";
            ping.frequency.setValueAtTime(587.33, now);
            pingGain.gain.setValueAtTime(0.06, now);
            pingGain.gain.exponentialRampToValueAtTime(0.0008, now + 0.25);
            ping.connect(pingGain);
            pingGain.connect(masterGain);
            ping.start(now);
            ping.stop(now + 0.3);
          }, 2000);
        }

        if (audioCtx.state === "suspended") {
          audioCtx.resume();
        }
        masterGain.gain.setValueAtTime(0.45, audioCtx.currentTime);
        isPlayingAudio = true;
        playIntroSwell();
        updateAudioUI();
      } catch (e) {
        console.warn("Audio no disponible:", e);
      }
    }

    function toggleAudio() {
      if (!audioCtx) {
        startCinematicAudio();
        return;
      }
      if (isPlayingAudio) {
        masterGain.gain.setTargetAtTime(0.0001, audioCtx.currentTime, 0.2);
        isPlayingAudio = false;
      } else {
        if (audioCtx.state === "suspended") audioCtx.resume();
        masterGain.gain.setTargetAtTime(0.45, audioCtx.currentTime, 0.2);
        isPlayingAudio = true;
        playIntroSwell();
      }
      updateAudioUI();
    }

    function updateAudioUI() {
      const btn = document.getElementById("audioToggle");
      const icon = document.getElementById("audioIcon");
      const label = document.getElementById("audioLabel");
      if (isPlayingAudio) {
        btn.classList.add("active");
        icon.textContent = "🔊";
        label.textContent = "SONIDO: ON";
      } else {
        btn.classList.remove("active");
        icon.textContent = "🔇";
        label.textContent = "ACTIVAR SONIDO";
      }
    }

    function openEdition() {
      document.getElementById("curtain").classList.add("hidden");
      startCinematicAudio();
    }

    // ==========================================
    // 4. ACCORDIONS, DYNAMIC PANELS & CLIPBOARD
    // ==========================================
    function toggleAccordion(id) {
      const el = document.getElementById(id);
      if (el) el.classList.toggle("open");
    }

    function toggleSubPanel(id, show) {
      const el = document.getElementById(id);
      if (el) el.classList.toggle("visible", show);
    }

    function toggleAfterPanel(show) {
      toggleSubPanel("domSub", show);
      const afterFullName = document.getElementById("afterFullName");
      const afterCedula = document.getElementById("afterCedula");
      const afterAge = document.getElementById("afterAge");

      afterFullName.required = show;
      afterCedula.required = show;
      afterAge.required = show;

      if (show) {
        const mainName = document.getElementById("guestName").value.trim();
        if (!afterFullName.value.trim() && mainName) {
          afterFullName.value = mainName;
        }
        validateFullNameInput(afterFullName);
      } else {
        afterFullName.setCustomValidity("");
      }

      updateCompanionAfterVisibility();
    }

    function toggleCompanion(show) {
      const panel = document.getElementById("companionPanel");
      panel.classList.toggle("visible", show);
      const compNameEl = document.getElementById("compName");
      const compPhoneEl = document.getElementById("compPhone");
      compNameEl.required = show;
      compPhoneEl.required = show;
      document.getElementById("compGender").required = show;
      document.getElementById("compDrink").required = show;
      if (!show) {
        compNameEl.setCustomValidity("");
      } else {
        validateFullNameInput(compNameEl);
      }
      updateCompanionAfterVisibility();
    }

    function updateCompanionAfterVisibility() {
      const hasComp = document.getElementById("hasCompanion").checked;
      const hasDom = document.getElementById("dayDom").checked;
      const box = document.getElementById("compAfterFields");
      const compCedula = document.getElementById("compCedula");
      const compAge = document.getElementById("compAge");

      const showBoth = hasComp && hasDom;
      box.style.display = showBoth ? "block" : "none";
      compCedula.required = showBoth;
      compAge.required = showBoth;
    }

    function showToast(msg) {
      const t = document.getElementById("toast");
      t.textContent = msg;
      t.classList.add("show");
      setTimeout(() => t.classList.remove("show"), 2700);
    }

    function copyText(text, toastMsg = "Copiado al portapapeles") {
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(text).then(() => showToast(toastMsg));
      } else {
        const ta = document.createElement("textarea");
        ta.value = text;
        document.body.appendChild(ta);
        ta.select();
        document.execCommand("copy");
        document.body.removeChild(ta);
        showToast(toastMsg);
      }
    }

    function copyWhatsappMessage() {
      if (lastWhatsappText) {
        copyText(lastWhatsappText, "Mensaje copiado • Pegalo en el chat de Gilberto");
      }
    }

    // ==========================================
    // 5. LIVE COUNTDOWNS FOR EACH CHAPTER
    // ==========================================
    function updateCountdowns() {
      const targets = {
        "cd-jue": new Date("2026-12-03T21:00:00-03:00").getTime(),
        "cd-vie": new Date("2026-12-04T21:00:00-03:00").getTime(),
        "cd-sab": new Date("2026-12-05T21:00:00-03:00").getTime()
      };
      const now = Date.now();

      for (const [id, target] of Object.entries(targets)) {
        const el = document.getElementById(id);
        if (!el) continue;
        const diff = target - now;
        if (diff <= 0) {
          el.textContent = "EN CURSO";
          continue;
        }
        const d = Math.floor(diff / (1000 * 60 * 60 * 24));
        const h = Math.floor((diff / (1000 * 60 * 60)) % 24);
        const m = Math.floor((diff / (1000 * 60)) % 60);
        const s = Math.floor((diff / 1000) % 60);
        el.textContent = `${d}d ${String(h).padStart(2, "0")}h ${String(m).padStart(2, "0")}m ${String(s).padStart(2, "0")}s`;
      }
    }
    setInterval(updateCountdowns, 1000);
    updateCountdowns();

    // ==========================================
    // 6. .ICS CALENDAR GENERATOR
    // ==========================================
    function downloadICS(dayKey) {
      let ics = "";
      let filename = "evento-latveria.ics";

      if (dayKey === "jue") {
        filename = "jueves-03-futbol-latveria.ics";
        ics = [
          "BEGIN:VCALENDAR",
          "VERSION:2.0",
          "PRODID:-//The Latveria Times//ES",
          "BEGIN:VEVENT",
          "DTSTART:20261204T000000Z",
          "DTEND:20261204T023000Z",
          "SUMMARY:Fútbol (Tradición) — Duelo de Casacas",
          `DESCRIPTION:Equipo Latveria (remera oscura) vs Equipo Vengadores (remera blanca, azul o roja) + Tercer Tiempo. ${venues.jueUrl}`,
          `LOCATION:${venues.jueName}`,
          "END:VEVENT",
          "END:VCALENDAR"
        ].join("\r\n");
      } else if (dayKey === "vie") {
        filename = "viernes-04-previa-latveria.ics";
        ics = [
          "BEGIN:VCALENDAR",
          "VERSION:2.0",
          "PRODID:-//The Latveria Times//ES",
          "BEGIN:VEVENT",
          "DTSTART:20261205T000000Z",
          "DTEND:20261205T040000Z",
          `SUMMARY:Previa de Cumpleaños — ${venues.vieName}`,
          `DESCRIPTION:Brindis oficial de arranque. Maps: ${venues.vieUrl}`,
          `LOCATION:${venues.vieName}`,
          "END:VEVENT",
          "END:VCALENDAR"
        ].join("\r\n");
      } else if (dayKey === "sab") {
        filename = "sabado-05-festejo-central.ics";
        ics = [
          "BEGIN:VCALENDAR",
          "VERSION:2.0",
          "PRODID:-//The Latveria Times//ES",
          "BEGIN:VEVENT",
          "DTSTART:20261206T000000Z",
          "DTEND:20261206T050000Z",
          `SUMMARY:Festejo Central — ${venues.sabName}`,
          `DESCRIPTION:Tolerancia hasta las 21:00 hs. Etiqueta sutil: pantalón largo y tonos oscuros. Maps: ${venues.sabUrl}`,
          `LOCATION:${venues.sabName}`,
          "BEGIN:VALARM",
          "TRIGGER:-PT90M",
          "ACTION:DISPLAY",
          "DESCRIPTION:Recordatorio 19:30 hs: Preparar vestimenta oscura / pantalón largo.",
          "END:VALARM",
          "BEGIN:VALARM",
          "TRIGGER:-PT30M",
          "ACTION:DISPLAY",
          "DESCRIPTION:Recordatorio 20:30 hs: Saliendo hacia el festejo central (tolerancia hasta 21:00 hs).",
          "END:VALARM",
          "END:VEVENT",
          "END:VCALENDAR"
        ].join("\r\n");
      }

      const blob = new Blob([ics], { type: "text/calendar;charset=utf-8" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast("Evento descargado para tu calendario");
    }

    // ==========================================
    // 7. FULL NAME VALIDATION & HERO ASSIGNMENT
    // ==========================================
    function hasFullName(val) {
      const words = val
        .trim()
        .split(/\s+/)
        .filter(w => w.replace(/[^a-zA-ZáéíóúÁÉÍÓÚñÑüÜ]/g, "").length >= 2);
      return words.length >= 2;
    }

    function validateFullNameInput(inputEl) {
      if (!inputEl.required && inputEl.value.trim() === "") {
        inputEl.setCustomValidity("");
        return;
      }
      if (!hasFullName(inputEl.value)) {
        inputEl.setCustomValidity("Por favor ingresá nombre y apellido completos (ej: Juan Pérez).");
      } else {
        inputEl.setCustomValidity("");
      }
    }

    function syncNameAndValidate(inputEl) {
      validateFullNameInput(inputEl);
      const afterNameEl = document.getElementById("afterFullName");
      if (afterNameEl && !afterNameEl.dataset.edited) {
        afterNameEl.value = inputEl.value;
        validateFullNameInput(afterNameEl);
      }
    }

    document.addEventListener("DOMContentLoaded", () => {
      const afterNameEl = document.getElementById("afterFullName");
      if (afterNameEl) {
        afterNameEl.addEventListener("input", () => {
          afterNameEl.dataset.edited = "1";
        });
      }
    });

    function getInitials(fullName) {
      const parts = fullName.trim().split(/\s+/).filter(Boolean);
      if (parts.length === 0) return "XX";
      if (parts.length === 1) return parts[0].substring(0, 2).toUpperCase();
      return (parts[0][0] + parts[parts.length - 1][0]).toUpperCase();
    }

    function hashString(str) {
      let h = 2166136261;
      const clean = str.trim().toLowerCase();
      for (let i = 0; i < clean.length; i++) {
        h ^= clean.charCodeAt(i);
        h = Math.imul(h, 16777619);
      }
      return h >>> 0;
    }

    function pickHero(gender, fullName, excludeHero = null) {
      const baseList = gender === "F" ? [...HEROES_F] : [...HEROES_M];
      let seed = hashString(fullName) ^ (Date.now() & 0xffff);
      function nextRand() {
        seed = (seed * 1664525 + 1013904223) >>> 0;
        return seed / 4294967296;
      }
      for (let i = baseList.length - 1; i > 0; i--) {
        const j = Math.floor(nextRand() * (i + 1));
        [baseList[i], baseList[j]] = [baseList[j], baseList[i]];
      }
      const filtered = excludeHero ? baseList.filter(h => h !== excludeHero) : baseList;
      return filtered[0] || baseList[0];
    }

    // ==========================================
    // 8. VIP CREDENTIAL PNG GENERATOR (HTML5 CANVAS)
    // ==========================================
    function renderCredentialCanvas(passData) {
      const canvas = document.createElement("canvas");
      canvas.width = 880;
      canvas.height = 555;
      const ctx = canvas.getContext("2d");

      const bgGrad = ctx.createLinearGradient(0, 0, 880, 555);
      bgGrad.addColorStop(0, "#050b08");
      bgGrad.addColorStop(0.5, "#0a1912");
      bgGrad.addColorStop(1, "#040806");
      ctx.fillStyle = bgGrad;
      ctx.fillRect(0, 0, 880, 555);

      ctx.strokeStyle = "rgba(16, 185, 129, 0.08)";
      ctx.lineWidth = 1;
      for (let x = 0; x < 880; x += 40) {
        ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, 555); ctx.stroke();
      }
      for (let y = 0; y < 555; y += 40) {
        ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(880, y); ctx.stroke();
      }

      ctx.strokeStyle = "#00ff88";
      ctx.lineWidth = 4;
      ctx.strokeRect(16, 16, 848, 523);

      ctx.strokeStyle = "rgba(16, 185, 129, 0.45)";
      ctx.lineWidth = 1.5;
      ctx.strokeRect(26, 26, 828, 503);

      ctx.fillStyle = "#0038A8";
      ctx.fillRect(26, 26, 414, 6);
      ctx.fillStyle = "#D52B1E";
      ctx.fillRect(440, 26, 414, 6);

      ctx.fillStyle = "#00ff88";
      ctx.font = "bold 17px 'Space Mono', monospace";
      ctx.fillText("THE LATVERIA TIMES • CREDENCIAL OFICIAL DE ACCESO", 46, 66);

      ctx.fillStyle = "#94a3b8";
      ctx.font = "15px 'Space Mono', monospace";
      ctx.fillText(passData.roleLabel, 46, 90);

      ctx.fillStyle = "rgba(0, 255, 136, 0.1)";
      ctx.fillRect(46, 108, 788, 76);
      ctx.strokeStyle = "#10b981";
      ctx.lineWidth = 1.5;
      ctx.strokeRect(46, 108, 788, 76);

      ctx.fillStyle = "#00ff88";
      ctx.font = "bold 25px 'Space Mono', monospace";
      ctx.fillText(`${passData.expediente} • ${passData.hero.toUpperCase()}`, 64, 154);

      ctx.fillStyle = "#f8fafc";
      ctx.font = "bold 23px 'Inter', sans-serif";
      ctx.fillText(passData.name.toUpperCase(), 46, 220);

      ctx.fillStyle = "#a7f3d0";
      ctx.font = "15px 'Space Mono', monospace";
      ctx.fillText(`ORIGEN: ${passData.origin}  |  BEBIDA: ${passData.drink}`, 46, 248);

      let stampY = 286;
      ctx.fillStyle = "#e2e8f0";
      ctx.font = "bold 15px 'Space Mono', monospace";
      ctx.fillText(`JORNADAS: ${passData.daysSummary}`, 46, stampY);
      stampY += 30;

      if (passData.allThree) {
        ctx.fillStyle = "rgba(251, 191, 36, 0.18)";
        ctx.fillRect(46, stampY - 19, 440, 26);
        ctx.strokeStyle = "#fbbf24";
        ctx.strokeRect(46, stampY - 19, 440, 26);
        ctx.fillStyle = "#fbbf24";
        ctx.font = "bold 14px 'Space Mono', monospace";
        ctx.fillText("★ INSIGNIA: ASISTENCIA COMPLETA (3/3) ★", 58, stampY - 1);
        stampY += 32;
      }

      if (passData.hasJue) {
        ctx.fillStyle = "rgba(16, 185, 129, 0.18)";
        ctx.fillRect(46, stampY - 19, 560, 26);
        ctx.fillStyle = "#00ff88";
        ctx.font = "bold 13.5px 'Space Mono', monospace";
        ctx.fillText(`⚽ CONVOCADO LISTA FÚTBOL (JUE 03/12 • ${passData.jueMode})`, 58, stampY - 1);
        stampY += 32;
      }

      if (passData.hasSab) {
        ctx.fillStyle = "rgba(16, 185, 129, 0.14)";
        ctx.fillRect(46, stampY - 19, 620, 26);
        ctx.fillStyle = "#6ee7b7";
        ctx.font = "bold 13.5px 'Space Mono', monospace";
        ctx.fillText(`⏱ ACCESO ANTES DE LAS 21:00 • PRIMERA RONDA (${passData.sabMode})`, 58, stampY - 1);
        stampY += 32;
      }

      if (passData.hasDom) {
        ctx.fillStyle = "rgba(168, 85, 247, 0.2)";
        ctx.fillRect(46, stampY - 19, 520, 26);
        ctx.fillStyle = "#e9d5ff";
        ctx.font = "bold 13.5px 'Space Mono', monospace";
        ctx.fillText("🕵️‍♂️ PASE CLASIFICADO: AFTER DOMINGO 06/12", 58, stampY - 1);
        stampY += 32;
      }

      if (passData.tattoo) {
        ctx.fillStyle = "#f472b6";
        ctx.font = "bold 13.5px 'Space Mono', monospace";
        ctx.fillText("🖋 SELLO TEMPORAL DE EDICIÓN LIMITADA RESERVADO", 46, stampY);
      }

      ctx.strokeStyle = "rgba(16, 185, 129, 0.35)";
      ctx.beginPath();
      ctx.moveTo(46, 444);
      ctx.lineTo(834, 444);
      ctx.stroke();

      ctx.fillStyle = "#cbd5e1";
      ctx.font = "12.5px 'Space Mono', monospace";
      ctx.fillText(`VIE 04/12: ${venues.vieName}${venues.vieUrl ? ' (' + venues.vieUrl.replace('https://', '') + ')' : ''}`, 46, 468);
      ctx.fillText(`SÁB 05/12: ${venues.sabName}${venues.sabUrl ? ' (' + venues.sabUrl.replace('https://', '') + ')' : ''}`, 46, 490);
      ctx.fillStyle = "#94a3b8";
      ctx.fillText(`JUE 03/12: ${venues.jueName} | DOM 06/12: ${venues.domName}`, 46, 512);

      return canvas.toDataURL("image/png");
    }

    function buildCardDOM(passData) {
      const dataUrl = renderCredentialCanvas(passData);
      const wrapper = document.createElement("div");
      wrapper.style.marginBottom = "16px";

      const img = document.createElement("img");
      img.src = dataUrl;
      img.alt = `Credencial VIP ${passData.expediente}`;
      img.className = "vip-card-preview";

      const btnRow = document.createElement("div");
      btnRow.className = "btn-row-compact";

      const dlBtn = document.createElement("a");
      dlBtn.href = dataUrl;
      dlBtn.download = `Credencial-${passData.expediente}-${passData.name.replace(/\s+/g, "_")}.png`;
      dlBtn.className = "btn-mini";
      dlBtn.textContent = `⬇️ Descargar Credencial (${passData.expediente})`;

      btnRow.appendChild(dlBtn);
      wrapper.appendChild(img);
      wrapper.appendChild(btnRow);
      return wrapper;
    }

    // ==========================================
    // 9. FORM SUBMISSION & PERSISTENCE
    // ==========================================
    function handleAccreditation(e) {
      e.preventDefault();

      const existing = localStorage.getItem(STORAGE_KEY);
      if (existing && !isHostUnlocked) {
        showToast("Ya tenés una credencial emitida en este dispositivo");
        renderSavedState(JSON.parse(existing));
        return;
      }

      const nameInput = document.getElementById("guestName");
      const name = nameInput.value.trim().replace(/\s+/g, " ");
      if (!hasFullName(name)) {
        validateFullNameInput(nameInput);
        nameInput.reportValidity();
        nameInput.focus();
        showToast("Es obligatorio poner nombre y apellido (ej: Juan Pérez)");
        return;
      }

      const gender = document.getElementById("guestGender").value;
      const origin = document.getElementById("guestOrigin").value;
      const drink = document.getElementById("guestDrink").value;
      const tattoo = document.getElementById("guestTattoo").checked;
      const song = document.getElementById("guestSong").value.trim();

      const hasJue = document.getElementById("dayJue").checked;
      const hasVie = document.getElementById("dayVie").checked;
      const hasSab = document.getElementById("daySab").checked;
      const hasDom = document.getElementById("dayDom").checked;

      if (!hasJue && !hasVie && !hasSab && !hasDom) {
        showToast("Marcá al menos un día para acreditar");
        return;
      }

      const jueMode = document.querySelector('input[name="jueMode"]:checked')?.value || "Juego el partido";
      const sabMode = document.querySelector('input[name="sabMode"]:checked')?.value || "Ceno en el local";

      let afterFullName = "";
      let afterCedula = "";
      let afterAge = "";
      if (hasDom) {
        const afterNameInput = document.getElementById("afterFullName");
        afterFullName = afterNameInput.value.trim().replace(/\s+/g, " ");
        afterCedula = document.getElementById("afterCedula").value.trim();
        afterAge = document.getElementById("afterAge").value.trim();

        if (!hasFullName(afterFullName)) {
          validateFullNameInput(afterNameInput);
          afterNameInput.reportValidity();
          afterNameInput.focus();
          showToast("Completá tu nombre y apellido completo para el After");
          return;
        }
        if (!afterCedula || !afterAge) {
          showToast("Completá tu cédula y edad para el After del domingo");
          return;
        }
      }

      const daysList = [];
      if (hasJue) daysList.push(`Jue 03/12 (${jueMode})`);
      if (hasVie) daysList.push("Vie 04/12 (Previa)");
      if (hasSab) daysList.push(`Sáb 05/12 (${sabMode})`);
      if (hasDom) daysList.push("Dom 06/12 (After)");

      const allThree = hasJue && hasVie && hasSab;
      const init1 = getInitials(name);
      const exp1 = `${init1}01`;
      const hero1 = pickHero(gender, name);

      const primaryPass = {
        roleLabel: "INVITADO TITULAR • CONVERGENCIA DICIEMBRE 2026",
        expediente: exp1,
        hero: hero1,
        name,
        gender,
        origin,
        drink,
        tattoo,
        hasJue,
        jueMode,
        hasVie,
        hasSab,
        sabMode,
        hasDom,
        allThree,
        daysSummary: daysList.join(" + ")
      };

      const passes = [primaryPass];

      // Companion (+1)
      const hasComp = document.getElementById("hasCompanion").checked;
      let compPass = null;
      if (hasComp) {
        const compNameInput = document.getElementById("compName");
        const cName = compNameInput.value.trim().replace(/\s+/g, " ");
        const cPhone = document.getElementById("compPhone").value.trim();
        const cGender = document.getElementById("compGender").value;
        const cDrink = document.getElementById("compDrink").value;
        const cTattoo = document.getElementById("compTattoo").checked;
        const cCedula = document.getElementById("compCedula").value.trim();
        const cAge = document.getElementById("compAge").value.trim();

        if (!hasFullName(cName)) {
          validateFullNameInput(compNameInput);
          compNameInput.reportValidity();
          compNameInput.focus();
          showToast("Ingresá nombre y apellido completos de tu acompañante (+1)");
          return;
        }

        if (!cPhone || !cGender || !cDrink) {
          showToast("Completá nombre, teléfono y datos de tu acompañante (+1)");
          return;
        }

        if (hasDom && (!cCedula || !cAge)) {
          showToast("Completá cédula y edad de tu acompañante (+1) para el After");
          return;
        }

        const init2 = getInitials(cName);
        const exp2 = init2 === init1 ? `${init2}02` : `${init2}01`;
        const hero2 = pickHero(cGender, cName, hero1);

        compPass = {
          roleLabel: "ACOMPAÑANTE (+1) • CONVERGENCIA DICIEMBRE 2026",
          expediente: exp2,
          hero: hero2,
          name: cName,
          phone: cPhone,
          gender: cGender,
          origin: `Acompañante de ${name}`,
          drink: cDrink,
          tattoo: cTattoo,
          cedula: cCedula,
          age: cAge,
          hasJue,
          jueMode,
          hasVie,
          hasSab,
          sabMode,
          hasDom,
          allThree,
          daysSummary: daysList.join(" + ")
        };
        passes.push(compPass);
      }

      // Build WhatsApp Message (Phone only included for companion +1)
      const lines = [
        `*THE LATVERIA TIMES — ACREDITACIÓN CONFIRMADA*`,
        ``,
        `👤 *Titular:* ${name}`,
        `🪪 *Expediente:* ${exp1} • *${hero1}*`,
        `🌀 *Origen:* ${origin}`,
        `📅 *Jornadas:* ${daysList.join(", ")}`,
        `🥂 *Bebida:* ${drink}`,
        `🖋 *Sello temporal (tatuaje):* ${tattoo ? "Sí, reservado" : "No"}`
      ];

      if (hasJue) {
        lines.push(`⚽ *Lista Fútbol (Jue 03/12):* Anotado (${jueMode})`);
      }

      if (hasDom) {
        lines.push(
          ``,
          `🕵️‍♂️ *Registro After (Dom 06/12):*`,
          `• Nombre completo: ${afterFullName}`,
          `• Cédula (C.I.): ${afterCedula}`,
          `• Edad: ${afterAge} años`
        );
      }

      if (compPass) {
        lines.push(
          ``,
          `👥 *Acompañante (+1):* ${compPass.name}`,
          `📱 *Teléfono (+1):* ${compPass.phone}`,
          `🪪 *Expediente (+1):* ${compPass.expediente} • *${compPass.hero}*`,
          `🥂 *Bebida (+1):* ${compPass.drink}`,
          `🖋 *Sello temporal (+1):* ${compPass.tattoo ? "Sí, reservado" : "No"}`
        );
        if (hasDom) {
          lines.push(`• After (+1): C.I. ${compPass.cedula} • ${compPass.age} años`);
        }
      }

      if (song) {
        lines.push(``, `🎵 *Tema sugerido:* ${song}`);
      }

      lines.push(
        ``,
        `📍 *Ubicaciones:*`,
        `• Jue 03/12: ${venues.jueName}${venues.jueUrl ? ' — ' + venues.jueUrl : ''}`,
        `• Vie 04/12: ${venues.vieName}${venues.vieUrl ? ' — ' + venues.vieUrl : ''}`,
        `• Sáb 05/12: ${venues.sabName}${venues.sabUrl ? ' — ' + venues.sabUrl : ''}`,
        `• Dom 06/12 (After): ${venues.domName}${venues.domUrl ? ' — ' + venues.domUrl : ''}`
      );

      const waText = lines.join("\n");
      const record = { passes, waText };

      localStorage.setItem(STORAGE_KEY, JSON.stringify(record));
      renderSavedState(record, true);
    }

    function renderSavedState(record, justCreated = false) {
      lastWhatsappText = record.waText;
      const waUrl = `https://wa.me/595984356209?text=${encodeURIComponent(record.waText)}`;

      const list = document.getElementById("generatedCardsList");
      list.innerHTML = "";
      record.passes.forEach(p => list.appendChild(buildCardDOM(p)));

      document.getElementById("whatsappBtn").href = waUrl;
      document.getElementById("vipOutput").classList.add("visible");

      // Unlock Post-Credits Scene
      document.getElementById("postCreditsLocked").style.display = "none";
      document.getElementById("postCreditsUnlocked").classList.add("visible");

      // Render Top Returning VIP Section
      const retSection = document.getElementById("returningVipSection");
      const retContainer = document.getElementById("returningCardsContainer");
      retContainer.innerHTML = "";
      record.passes.forEach(p => retContainer.appendChild(buildCardDOM(p)));
      retSection.style.display = "block";

      renderAllVenuesUI();

      if (justCreated) {
        document.getElementById("vipOutput").scrollIntoView({ behavior: "smooth", block: "start" });
      }
    }

    // ==========================================
    // 10. HOST MODE (CODE: 123456) & EDITABLE VENUES
    // ==========================================
    function promptHostMode() {
      if (isHostUnlocked) {
        document.getElementById("hostPanel").classList.toggle("visible");
        populateHostInputs();
        return;
      }
      const code = prompt("Ingresá el código de anfitrión:");
      if (code === HOST_CODE) {
        isHostUnlocked = true;
        document.getElementById("hostPanel").classList.add("visible");
        populateHostInputs();
        showToast("Modo Anfitrión activado");
      } else if (code !== null) {
        showToast("Código incorrecto");
      }
    }

    function populateHostInputs() {
      document.getElementById("hostJueName").value = venues.jueName || "";
      document.getElementById("hostJueUrl").value = venues.jueUrl || "";
      document.getElementById("hostVieName").value = venues.vieName || "";
      document.getElementById("hostVieUrl").value = venues.vieUrl || "";
      document.getElementById("hostSabName").value = venues.sabName || "";
      document.getElementById("hostSabUrl").value = venues.sabUrl || "";
      document.getElementById("hostDomName").value = venues.domName || "";
      document.getElementById("hostDomUrl").value = venues.domUrl || "";
    }

    function saveHostVenues() {
      venues = {
        jueName: document.getElementById("hostJueName").value.trim() || DEFAULT_VENUES.jueName,
        jueUrl: document.getElementById("hostJueUrl").value.trim(),
        vieName: document.getElementById("hostVieName").value.trim() || DEFAULT_VENUES.vieName,
        vieUrl: document.getElementById("hostVieUrl").value.trim(),
        sabName: document.getElementById("hostSabName").value.trim() || DEFAULT_VENUES.sabName,
        sabUrl: document.getElementById("hostSabUrl").value.trim(),
        domName: document.getElementById("hostDomName").value.trim() || DEFAULT_VENUES.domName,
        domUrl: document.getElementById("hostDomUrl").value.trim()
      };
      localStorage.setItem(VENUES_STORAGE_KEY, JSON.stringify(venues));
      renderAllVenuesUI();

      const saved = localStorage.getItem(STORAGE_KEY);
      if (saved) {
        try {
          renderSavedState(JSON.parse(saved), false);
        } catch (e) {}
      }
      showToast("Ubicaciones guardadas y aplicadas en la web");
    }

    function copyShareableConfigLink() {
      saveHostVenues();
      const encoded = btoa(unescape(encodeURIComponent(JSON.stringify(venues))));
      const baseUrl = window.location.origin + window.location.pathname;
      const shareUrl = `${baseUrl}?cfg=${encodeURIComponent(encoded)}`;
      copyText(shareUrl, "Enlace con ubicaciones actualizadas copiado");
    }

    function restoreDefaultVenues() {
      localStorage.removeItem(VENUES_STORAGE_KEY);
      venues = { ...DEFAULT_VENUES };
      populateHostInputs();
      renderAllVenuesUI();
      showToast("Ubicaciones originales restauradas");
    }

    function resetLocalAccreditation() {
      localStorage.removeItem(STORAGE_KEY);
      document.getElementById("vipOutput").classList.remove("visible");
      document.getElementById("returningVipSection").style.display = "none";
      document.getElementById("postCreditsLocked").style.display = "block";
      document.getElementById("postCreditsUnlocked").classList.remove("visible");
      document.getElementById("rsvpForm").reset();
      document.getElementById("guestName").setCustomValidity("");
      document.getElementById("compName").setCustomValidity("");
      const afterNameEl = document.getElementById("afterFullName");
      afterNameEl.setCustomValidity("");
      delete afterNameEl.dataset.edited;
      toggleSubPanel("jueSub", false);
      toggleSubPanel("sabSub", false);
      toggleAfterPanel(false);
      toggleCompanion(false);
      showToast("Acreditación reiniciada • Podés probar de nuevo");
    }

    // Initialize on load
    window.addEventListener("DOMContentLoaded", () => {
      renderAllVenuesUI();
      const saved = localStorage.getItem(STORAGE_KEY);
      if (saved) {
        try {
          renderSavedState(JSON.parse(saved), false);
        } catch (e) {
          localStorage.removeItem(STORAGE_KEY);
        }
      }
    });
  </script>
</body>
</html>
