# username.github.io-
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>中衡网络- 全球市场调研专家</title>
    <style>
        :root {
            --bg-primary: #0a0e14;
            --bg-secondary: #11161e;
            --bg-card: #181f2a;
            --bg-elevated: #1e2736;
            --text-primary: #e8ecf1;
            --text-secondary: #b0b8c4;
            --text-muted: #6b7380;
            --accent: #00c2a8;
            --accent-hover: #00dbba;
            --accent-glow: rgba(0, 194, 168, 0.25);
            --border-subtle: rgba(255, 255, 255, 0.06);
            --border-medium: rgba(255, 255, 255, 0.1);
            --radius-sm: 8px;
            --radius-md: 14px;
            --radius-lg: 20px;
            --radius-xl: 28px;
            --font-display: 'Inter', 'PingFang SC', 'Noto Sans SC', 'Segoe UI', system-ui, -apple-system, sans-serif;
            --font-body: 'Inter', 'PingFang SC', 'Noto Sans SC', 'Segoe UI', system-ui, -apple-system, sans-serif;
            --shadow-card: 0 1px 2px rgba(0, 0, 0, 0.3), 0 8px 32px rgba(0, 0, 0, 0.4);
            --shadow-glow: 0 0 60px rgba(0, 194, 168, 0.12);
            --transition-fast: 0.2s cubic-bezier(0.4, 0, 0.2, 1);
            --transition-smooth: 0.35s cubic-bezier(0.4, 0, 0.2, 1);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
            font-size: 16px;
        }

        body {
            font-family: var(--font-body);
            background-color: var(--bg-primary);
            color: var(--text-primary);
            line-height: 1.6;
            overflow-x: hidden;
            -webkit-font-smoothing: antialiased;
            -moz-osx-font-smoothing: grayscale;
        }

        /* ========== 顶部导航栏 ========== */
        .navbar {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            z-index: 1000;
            padding: 16px 0;
            transition: all var(--transition-smooth);
            background: transparent;
        }
        .navbar.scrolled {
            background: rgba(10, 14, 20, 0.85);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border-bottom: 1px solid var(--border-subtle);
            padding: 10px 0;
            box-shadow: 0 4px 30px rgba(0, 0, 0, 0.5);
        }
        .navbar-inner {
            max-width: 1320px;
            margin: 0 auto;
            padding: 0 32px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 24px;
        }
        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
            text-decoration: none;
            color: var(--text-primary);
            font-weight: 700;
            font-size: 1.35rem;
            letter-spacing: -0.02em;
            white-space: nowrap;
            flex-shrink: 0;
        }
        .logo-icon {
            width: 38px;
            height: 38px;
            border-radius: var(--radius-sm);
            background: linear-gradient(135deg, #00c2a8, #00a68f);
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 900;
            font-size: 1.1rem;
            color: #0a0e14;
            letter-spacing: -0.03em;
            flex-shrink: 0;
            box-shadow: 0 0 24px rgba(0, 194, 168, 0.3);
        }
        .logo-text {
            display: flex;
            flex-direction: column;
            line-height: 1.15;
        }
        .logo-zh {
            font-size: 1.2rem;
            font-weight: 700;
            letter-spacing: 0.03em;
        }
        .logo-en {
            font-size: 0.7rem;
            font-weight: 500;
            color: var(--text-secondary);
            letter-spacing: 0.06em;
            text-transform: uppercase;
        }
        .nav-links {
            display: flex;
            align-items: center;
            gap: 28px;
            list-style: none;
            flex-shrink: 0;
        }
        .nav-links a {
            text-decoration: none;
            color: var(--text-secondary);
            font-size: 0.9rem;
            font-weight: 500;
            transition: color var(--transition-fast);
            letter-spacing: 0.01em;
            white-space: nowrap;
        }
        .nav-links a:hover {
            color: #fff;
        }
        /* 语言切换器 */
        .lang-switcher {
            position: relative;
            flex-shrink: 0;
        }
        .lang-btn {
            display: flex;
            align-items: center;
            gap: 7px;
            background: var(--bg-elevated);
            border: 1px solid var(--border-medium);
            color: var(--text-primary);
            padding: 9px 15px;
            border-radius: 30px;
            cursor: pointer;
            font-size: 0.85rem;
            font-weight: 500;
            transition: all var(--transition-fast);
            white-space: nowrap;
            font-family: var(--font-body);
            letter-spacing: 0.02em;
        }
        .lang-btn:hover {
            border-color: var(--accent);
            box-shadow: 0 0 20px var(--accent-glow);
            background: var(--bg-card);
        }
        .lang-btn .globe-icon {
            font-size: 1rem;
        }
        .lang-btn .arrow-icon {
            font-size: 0.6rem;
            transition: transform var(--transition-fast);
            margin-left: 2px;
        }
        .lang-switcher.open .lang-btn .arrow-icon {
            transform: rotate(180deg);
        }
        .lang-dropdown {
            position: absolute;
            top: calc(100% + 8px);
            right: 0;
            background: var(--bg-elevated);
            border: 1px solid var(--border-medium);
            border-radius: var(--radius-md);
            padding: 6px 0;
            list-style: none;
            min-width: 170px;
            opacity: 0;
            visibility: hidden;
            transform: translateY(-8px);
            transition: all var(--transition-smooth);
            box-shadow: var(--shadow-card);
            z-index: 1001;
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
        }
        .lang-switcher.open .lang-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }
        .lang-dropdown li button {
            width: 100%;
            text-align: left;
            padding: 10px 18px;
            background: none;
            border: none;
            color: var(--text-secondary);
            cursor: pointer;
            font-size: 0.88rem;
            transition: all var(--transition-fast);
            font-family: var(--font-body);
            letter-spacing: 0.02em;
            white-space: nowrap;
        }
        .lang-dropdown li button:hover {
            color: #fff;
            background: rgba(255, 255, 255, 0.04);
        }
        .lang-dropdown li button.active {
            color: var(--accent);
            font-weight: 600;
        }
        .lang-dropdown li button.active::before {
            content: '✓ ';
            font-weight: 700;
        }
        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            color: var(--text-primary);
            font-size: 1.6rem;
            cursor: pointer;
            padding: 6px;
            line-height: 1;
        }
        @media (max-width: 1024px) {
            .nav-links {
                gap: 16px;
            }
            .nav-links a {
                font-size: 0.82rem;
            }
            .logo-zh {
                font-size: 1.05rem;
            }
            .logo-en {
                font-size: 0.65rem;
            }
        }
        @media (max-width: 768px) {
            .nav-links {
                display: none;
                position: absolute;
                top: 100%;
                left: 0;
                right: 0;
                background: rgba(10, 14, 20, 0.95);
                backdrop-filter: blur(20px);
                -webkit-backdrop-filter: blur(20px);
                flex-direction: column;
                padding: 20px 32px;
                gap: 12px;
                border-bottom: 1px solid var(--border-subtle);
                box-shadow: 0 20px 40px rgba(0, 0, 0, 0.6);
            }
            .nav-links.show {
                display: flex;
            }
            .mobile-menu-btn {
                display: block;
            }
            .navbar-inner {
                padding: 0 20px;
            }
            .lang-btn span.lang-label {
                display: none;
            }
            .lang-btn {
                padding: 9px 12px;
                gap: 4px;
            }
        }

        /* ========== HERO 区域 ========== */
        .hero {
            position: relative;
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 140px 32px 100px;
            overflow: hidden;
            background: var(--bg-primary);
        }
        .hero-bg-glow {
            position: absolute;
            width: 800px;
            height: 800px;
            border-radius: 50%;
            filter: blur(180px);
            opacity: 0.35;
            pointer-events: none;
            z-index: 0;
        }
        .hero-bg-glow.glow-1 {
            background: rgba(0, 194, 168, 0.3);
            top: -15%;
            right: -10%;
        }
        .hero-bg-glow.glow-2 {
            background: rgba(80, 160, 220, 0.2);
            bottom: -20%;
            left: -8%;
            width: 600px;
            height: 600px;
        }
        .hero-grid-pattern {
            position: absolute;
            inset: 0;
            background-image:
                linear-gradient(rgba(255, 255, 255, 0.015) 1px, transparent 1px),
                linear-gradient(90deg, rgba(255, 255, 255, 0.015) 1px, transparent 1px);
            background-size: 60px 60px;
            pointer-events: none;
            z-index: 0;
            mask-image: radial-gradient(ellipse at center, black 40%, transparent 75%);
            -webkit-mask-image: radial-gradient(ellipse at center, black 40%, transparent 75%);
        }
        .hero-content {
            position: relative;
            z-index: 2;
            max-width: 900px;
            text-align: center;
        }
        .hero-badge {
            display: inline-block;
            padding: 8px 20px;
            border-radius: 30px;
            background: rgba(0, 194, 168, 0.1);
            border: 1px solid rgba(0, 194, 168, 0.25);
            color: var(--accent);
            font-size: 0.85rem;
            font-weight: 600;
            letter-spacing: 0.05em;
            margin-bottom: 28px;
            text-transform: uppercase;
        }
        .hero-title {
            font-family: var(--font-display);
            font-size: clamp(2.6rem, 5.5vw, 4.4rem);
            font-weight: 800;
            line-height: 1.12;
            letter-spacing: -0.03em;
            margin-bottom: 22px;
            color: #fff;
        }
        .hero-title .accent {
            color: var(--accent);
            position: relative;
        }
        .hero-subtitle {
            font-size: clamp(1.05rem, 1.6vw, 1.25rem);
            color: var(--text-secondary);
            max-width: 620px;
            margin: 0 auto 40px;
            line-height: 1.7;
            font-weight: 400;
        }
        .hero-cta-group {
            display: flex;
            gap: 16px;
            flex-wrap: wrap;
            justify-content: center;
        }
        .btn {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            padding: 14px 30px;
            border-radius: 40px;
            font-weight: 600;
            font-size: 0.95rem;
            text-decoration: none;
            cursor: pointer;
            border: none;
            transition: all var(--transition-smooth);
            letter-spacing: 0.02em;
            font-family: var(--font-body);
            white-space: nowrap;
        }
        .btn-primary {
            background: var(--accent);
            color: #0a0e14;
            box-shadow: 0 8px 32px rgba(0, 194, 168, 0.3);
        }
        .btn-primary:hover {
            background: var(--accent-hover);
            box-shadow: 0 12px 40px rgba(0, 194, 168, 0.45);
            transform: translateY(-2px);
        }
        .btn-outline {
            background: transparent;
            border: 1.5px solid var(--border-medium);
            color: #fff;
        }
        .btn-outline:hover {
            border-color: var(--accent);
            background: rgba(0, 194, 168, 0.06);
            box-shadow: 0 0 24px var(--accent-glow);
        }
        .hero-stats {
            display: flex;
            gap: 40px;
            justify-content: center;
            margin-top: 60px;
            flex-wrap: wrap;
        }
        .hero-stat {
            text-align: center;
        }
        .hero-stat-number {
            font-size: 2.2rem;
            font-weight: 800;
            color: #fff;
            letter-spacing: -0.02em;
            line-height: 1;
        }
        .hero-stat-number .plus {
            color: var(--accent);
        }
        .hero-stat-label {
            font-size: 0.85rem;
            color: var(--text-muted);
            margin-top: 6px;
            letter-spacing: 0.03em;
            text-transform: uppercase;
        }
        @media (max-width: 768px) {
            .hero {
                padding: 120px 20px 80px;
                min-height: auto;
            }
            .hero-stats {
                gap: 24px;
                margin-top: 40px;
            }
            .hero-stat-number {
                font-size: 1.6rem;
            }
            .hero-stat-label {
                font-size: 0.75rem;
            }
        }

        /* ========== 通用区域样式 ========== */
        .section {
            padding: 100px 32px;
            position: relative;
        }
        .section-inner {
            max-width: 1280px;
            margin: 0 auto;
        }
        .section-label {
            text-transform: uppercase;
            letter-spacing: 0.08em;
            font-size: 0.8rem;
            font-weight: 700;
            color: var(--accent);
            margin-bottom: 12px;
        }
        .section-title {
            font-family: var(--font-display);
            font-size: clamp(1.8rem, 3vw, 2.6rem);
            font-weight: 700;
            letter-spacing: -0.02em;
            margin-bottom: 16px;
            color: #fff;
            line-height: 1.2;
        }
        .section-desc {
            color: var(--text-secondary);
            font-size: 1.05rem;
            max-width: 600px;
            line-height: 1.7;
        }
        @media (max-width: 768px) {
            .section {
                padding: 64px 20px;
            }
        }

        /* ========== 服务卡片 ========== */
        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
            margin-top: 48px;
        }
        .service-card {
            background: var(--bg-card);
            border: 1px solid var(--border-subtle);
            border-radius: var(--radius-lg);
            padding: 32px 28px;
            transition: all var(--transition-smooth);
            cursor: default;
            position: relative;
            overflow: hidden;
        }
        .service-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 3px;
            background: linear-gradient(90deg, transparent, var(--accent), transparent);
            opacity: 0;
            transition: opacity var(--transition-smooth);
        }
        .service-card:hover {
            border-color: var(--border-medium);
            box-shadow: var(--shadow-card), var(--shadow-glow);
            transform: translateY(-4px);
            background: var(--bg-elevated);
        }
        .service-card:hover::before {
            opacity: 1;
        }
        .service-icon {
            width: 50px;
            height: 50px;
            border-radius: var(--radius-sm);
            background: rgba(0, 194, 168, 0.1);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            margin-bottom: 18px;
        }
        .service-card h3 {
            font-size: 1.2rem;
            font-weight: 700;
            margin-bottom: 8px;
            color: #fff;
            letter-spacing: -0.01em;
        }
        .service-card p {
            font-size: 0.9rem;
            color: var(--text-secondary);
            line-height: 1.6;
        }

        /* ========== 关于我们 ========== */
        .about-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: center;
            margin-top: 48px;
        }
        .about-visual {
            position: relative;
            background: var(--bg-card);
            border-radius: var(--radius-xl);
            aspect-ratio: 1 / 1;
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
            border: 1px solid var(--border-subtle);
        }
        .about-visual-inner {
            text-align: center;
            z-index: 1;
            padding: 40px;
        }
        .about-visual-glow {
            position: absolute;
            width: 300px;
            height: 300px;
            border-radius: 50%;
            background: rgba(0, 194, 168, 0.15);
            filter: blur(100px);
            pointer-events: none;
        }
        .about-big-number {
            font-size: 5rem;
            font-weight: 900;
            color: #fff;
            letter-spacing: -0.04em;
            line-height: 1;
        }
        .about-big-label {
            color: var(--text-secondary);
            font-size: 1rem;
            letter-spacing: 0.05em;
            text-transform: uppercase;
            margin-top: 8px;
        }
        .about-text h3 {
            font-size: 1.5rem;
            font-weight: 700;
            margin-bottom: 14px;
            color: #fff;
        }
        .about-text p {
            color: var(--text-secondary);
            line-height: 1.75;
            margin-bottom: 12px;
            font-size: 0.95rem;
        }
        .about-text .highlight-box {
            background: var(--bg-card);
            border-left: 3px solid var(--accent);
            padding: 16px 20px;
            border-radius: 0 var(--radius-sm) var(--radius-sm) 0;
            margin-top: 20px;
            font-weight: 600;
            color: #fff;
            font-size: 0.95rem;
        }
        @media (max-width: 768px) {
            .about-row {
                grid-template-columns: 1fr;
                gap: 32px;
            }
            .about-visual {
                aspect-ratio: 1.4 / 1;
            }
            .about-big-number {
                font-size: 3.5rem;
            }
        }

        /* ========== 行业覆盖 ========== */
        .industries-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 14px;
            margin-top: 48px;
        }
        .industry-tag {
            background: var(--bg-card);
            border: 1px solid var(--border-subtle);
            border-radius: 40px;
            padding: 14px 20px;
            text-align: center;
            font-weight: 600;
            font-size: 0.9rem;
            color: var(--text-primary);
            transition: all var(--transition-fast);
            cursor: default;
            letter-spacing: 0.02em;
        }
        .industry-tag:hover {
            border-color: var(--accent);
            box-shadow: 0 0 28px var(--accent-glow);
            color: #fff;
            background: var(--bg-elevated);
        }

        /* ========== CTA 横幅 ========== */
        .cta-banner {
            background: var(--bg-card);
            border: 1px solid var(--border-subtle);
            border-radius: var(--radius-xl);
            padding: 56px 48px;
            text-align: center;
            position: relative;
            overflow: hidden;
            margin-top: 48px;
        }
        .cta-banner::before {
            content: '';
            position: absolute;
            width: 400px;
            height: 400px;
            border-radius: 50%;
            background: rgba(0, 194, 168, 0.08);
            filter: blur(120px);
            top: -40%;
            left: 50%;
            transform: translateX(-50%);
            pointer-events: none;
        }
        .cta-banner h3 {
            font-size: 1.8rem;
            font-weight: 700;
            color: #fff;
            position: relative;
            z-index: 1;
        }
        .cta-banner p {
            color: var(--text-secondary);
            margin: 12px 0 24px;
            position: relative;
            z-index: 1;
        }
        .cta-banner .btn {
            position: relative;
            z-index: 1;
        }
        @media (max-width: 768px) {
            .cta-banner {
                padding: 36px 24px;
            }
            .cta-banner h3 {
                font-size: 1.4rem;
            }
        }

        /* ========== 页脚 ========== */
        .footer {
            background: var(--bg-secondary);
            border-top: 1px solid var(--border-subtle);
            padding: 60px 32px 30px;
        }
        .footer-inner {
            max-width: 1280px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 1.5fr 1fr 1fr 1fr;
            gap: 40px;
        }
        .footer-col h4 {
            color: #fff;
            font-weight: 700;
            margin-bottom: 16px;
            font-size: 0.95rem;
            letter-spacing: 0.03em;
            text-transform: uppercase;
        }
        .footer-col ul {
            list-style: none;
        }
        .footer-col ul li {
            margin-bottom: 8px;
        }
        .footer-col ul li a {
            color: var(--text-muted);
            text-decoration: none;
            font-size: 0.88rem;
            transition: color var(--transition-fast);
        }
        .footer-col ul li a:hover {
            color: var(--accent);
        }
        .footer-bottom {
            max-width: 1280px;
            margin: 40px auto 0;
            padding-top: 24px;
            border-top: 1px solid var(--border-subtle);
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 16px;
            font-size: 0.82rem;
            color: var(--text-muted);
        }
        @media (max-width: 768px) {
            .footer-inner {
                grid-template-columns: 1fr 1fr;
                gap: 28px;
            }
            .footer-bottom {
                flex-direction: column;
                text-align: center;
            }
        }
        @media (max-width: 480px) {
            .footer-inner {
                grid-template-columns: 1fr;
            }
        }

        /* ========== 动画 ========== */
        .fade-in-up {
            opacity: 0;
            transform: translateY(30px);
            transition: opacity 0.7s ease, transform 0.7s ease;
        }
        .fade-in-up.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* 滚动条 */
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: var(--bg-primary);
        }
        ::-webkit-scrollbar-thumb {
            background: var(--border-medium);
            border-radius: 3px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: var(--text-muted);
        }
    </style>
</head>
<body>

    <!-- ==================== 导航栏 ==================== -->
    <nav class="navbar" id="navbar">
        <div class="navbar-inner">
            <a href="#" class="logo" aria-label="中衡网络首页">
                <div class="logo-icon">ZH</div>
                <div class="logo-text">
                    <span class="logo-zh" data-i18n="nav.logoZh">中衡网络</span>
                    <span class="logo-en">ZH Global Insight</span>
                </div>
            </a>
            <ul class="nav-links" id="navLinks">
                <li><a href="#services" data-i18n="nav.services">服务</a></li>
                <li><a href="#about" data-i18n="nav.about">关于我们</a></li>
                <li><a href="#industries" data-i18n="nav.industries">行业覆盖</a></li>
                <li><a href="#contact" data-i18n="nav.contact">联系我们</a></li>
            </ul>
            <div class="lang-switcher" id="langSwitcher">
                <button class="lang-btn" id="langBtn" aria-label="切换语言">
                    <span class="globe-icon">🌐</span>
                    <span class="lang-label" id="currentLangLabel">中文</span>
                    <span class="arrow-icon">▾</span>
                </button>
                <ul class="lang-dropdown" id="langDropdown">
                    <li><button data-lang="zh" class="active">中文</button></li>
                    <li><button data-lang="en">English</button></li>
                    <li><button data-lang="es">Español</button></li>
                    <li><button data-lang="de">Deutsch</button></li>
                    <li><button data-lang="fr">Français</button></li>
                </ul>
            </div>
            <button class="mobile-menu-btn" id="mobileMenuBtn" aria-label="菜单">☰</button>
        </div>
    </nav>

    <!-- ==================== HERO ==================== -->
    <section class="hero" id="hero">
        <div class="hero-bg-glow glow-1"></div>
        <div class="hero-bg-glow glow-2"></div>
        <div class="hero-grid-pattern"></div>
        <div class="hero-content">
            <span class="hero-badge" data-i18n="hero.badge">全球市场调研 · 数据驱动决策</span>
            <h1 class="hero-title" data-i18n="hero.title">
                以<span class="accent">洞察</span>连接世界，<br>用数据定义未来
            </h1>
            <p class="hero-subtitle" data-i18n="hero.subtitle">
                中衡网络 ZH Global Insight 是一家全球领先的市场调研与战略咨询公司，致力于为跨国企业提供深度消费者洞察、竞争情报与市场准入策略。
            </p>
            <div class="hero-cta-group">
                <a href="#contact" class="btn btn-primary" data-i18n="hero.cta1">预约咨询</a>
                <a href="#services" class="btn btn-outline" data-i18n="hero.cta2">探索服务</a>
            </div>
            <div class="hero-stats">
                <div class="hero-stat">
                    <div class="hero-stat-number">50<span class="plus">+</span></div>
                    <div class="hero-stat-label" data-i18n="hero.stat1">覆盖国家</div>
                </div>
                <div class="hero-stat">
                    <div class="hero-stat-number">2,000<span class="plus">+</span></div>
                    <div class="hero-stat-label" data-i18n="hero.stat2">完成项目</div>
                </div>
                <div class="hero-stat">
                    <div class="hero-stat-number">98<span class="plus">%</span></div>
                    <div class="hero-stat-label" data-i18n="hero.stat3">客户满意度</div>
                </div>
                <div class="hero-stat">
                    <div class="hero-stat-number">15<span class="plus">+</span></div>
                    <div class="hero-stat-label" data-i18n="hero.stat4">年行业经验</div>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== 服务 ==================== -->
    <section class="section" id="services">
        <div class="section-inner fade-in-up">
            <div class="section-label" data-i18n="services.label">我们的服务</div>
            <h2 class="section-title" data-i18n="services.title">全方位市场调研解决方案</h2>
            <p class="section-desc" data-i18n="services.desc">从消费者洞察到竞争分析，我们提供端到端的调研服务，助力企业在全球市场中做出明智决策。</p>
            <div class="services-grid">
                <div class="service-card">
                    <div class="service-icon">📊</div>
                    <h3 data-i18n="services.card1.title">定量调研</h3>
                    <p data-i18n="services.card1.desc">大规模问卷调查、数据建模与统计分析，提供可信赖的量化洞察，支持关键商业决策。</p>
                </div>
                <div class="service-card">
                    <div class="service-icon">🎙️</div>
                    <h3 data-i18n="services.card2.title">定性研究</h3>
                    <p data-i18n="services.card2.desc">深度访谈、焦点小组与民族志研究，挖掘消费者真实动机与情感驱动力。</p>
                </div>
                <div class="service-card">
                    <div class="service-icon">🔍</div>
                    <h3 data-i18n="services.card3.title">竞争情报</h3>
                    <p data-i18n="services.card3.desc">竞品分析、市场监测与战略对标，帮助您在竞争中保持领先地位。</p>
                </div>
                <div class="service-card">
                    <div class="service-icon">🌍</div>
                    <h3 data-i18n="services.card4.title">跨国市场准入</h3>
                    <p data-i18n="services.card4.desc">覆盖50+国家的市场评估、政策解读与文化适配分析，降低国际化风险。</p>
                </div>
                <div class="service-card">
                    <div class="service-icon">🧠</div>
                    <h3 data-i18n="services.card5.title">品牌健康度追踪</h3>
                    <p data-i18n="services.card5.desc">持续监测品牌认知、偏好与忠诚度指标，为品牌策略优化提供数据支持。</p>
                </div>
                <div class="service-card">
                    <div class="service-icon">📈</div>
                    <h3 data-i18n="services.card6.title">趋势预测与前瞻</h3>
                    <p data-i18n="services.card6.desc">结合AI与专家研判，预测消费趋势与市场走向，抢占先机。</p>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== 关于我们 ==================== -->
    <section class="section" id="about" style="background: var(--bg-secondary);">
        <div class="section-inner fade-in-up">
            <div class="section-label" data-i18n="about.label">关于中衡网络</div>
            <h2 class="section-title" data-i18n="about.title">全球视野，本土智慧</h2>
            <div class="about-row">
                <div class="about-visual">
                    <div class="about-visual-glow"></div>
                    <div class="about-visual-inner">
                        <div class="about-big-number">50+</div>
                        <div class="about-big-label" data-i18n="about.countries">覆盖国家与地区</div>
                        <p style="color:var(--text-secondary);font-size:0.9rem;margin-top:8px;" data-i18n="about.globalNetwork">全球调研网络</p>
                    </div>
                </div>
                <div class="about-text">
                    <h3 data-i18n="about.heading">植根中国，服务全球</h3>
                    <p data-i18n="about.p1">中衡网络（ZH Global Insight）成立于2010年，总部位于上海，在纽约、伦敦、新加坡、柏林设有分支机构。我们汇聚了来自全球顶尖咨询公司与学术机构的专业人才，致力于为 Fortune 500 企业与高增长初创公司提供世界级的市场调研服务。</p>
                    <p data-i18n="about.p2">我们的方法论融合了传统调研的严谨性与前沿技术（AI/ML）的高效性，确保每一项洞察都经得起推敲。无论是新市场进入策略、产品概念测试，还是品牌价值评估，中衡网络都能提供定制化的解决方案。</p>
                    <div class="highlight-box" data-i18n="about.highlight">
                        "我们的使命：让每一个商业决策都有据可依。"
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== 行业覆盖 ==================== -->
    <section class="section" id="industries">
        <div class="section-inner fade-in-up">
            <div class="section-label" data-i18n="industries.label">行业覆盖</div>
            <h2 class="section-title" data-i18n="industries.title">深耕多元行业，精准把握脉搏</h2>
            <p class="section-desc" data-i18n="industries.desc">我们的专业团队拥有跨行业的深厚积累，为各领域客户提供针对性洞察。</p>
            <div class="industries-grid">
                <span class="industry-tag" data-i18n="industries.tag1">消费电子</span>
                <span class="industry-tag" data-i18n="industries.tag2">汽车与出行</span>
                <span class="industry-tag" data-i18n="industries.tag3">医疗健康</span>
                <span class="industry-tag" data-i18n="industries.tag4">快消品 (FMCG)</span>
                <span class="industry-tag" data-i18n="industries.tag5">金融服务</span>
                <span class="industry-tag" data-i18n="industries.tag6">科技与互联网</span>
                <span class="industry-tag" data-i18n="industries.tag7">奢侈品与零售</span>
                <span class="industry-tag" data-i18n="industries.tag8">教育与培训</span>
                <span class="industry-tag" data-i18n="industries.tag9">能源与可持续</span>
                <span class="industry-tag" data-i18n="industries.tag10">媒体与娱乐</span>
            </div>
        </div>
    </section>

    <!-- ==================== CTA ==================== -->
    <section class="section" id="contact" style="background: var(--bg-secondary);">
        <div class="section-inner fade-in-up">
            <div class="cta-banner">
                <h3 data-i18n="cta.title">准备好开启您的全球洞察之旅了吗？</h3>
                <p data-i18n="cta.desc">立即联系我们，获取免费初步咨询与定制化调研方案。</p>
                <a href="mailto:info@zhglobalinsight.com" class="btn btn-primary" data-i18n="cta.btn">联系我们的专家团队</a>
            </div>
        </div>
    </section>

    <!-- ==================== 页脚 ==================== -->
    <footer class="footer">
        <div class="footer-inner">
            <div class="footer-col">
                <h4>ZH Global Insight</h4>
                <p style="color:var(--text-muted);font-size:0.88rem;line-height:1.7;" data-i18n="footer.desc">
                    中衡网络 — 以精准洞察驱动全球商业增长。您的可信赖市场调研合作伙伴。
                </p>
            </div>
            <div class="footer-col">
                <h4 data-i18n="footer.services">服务</h4>
                <ul>
                    <li><a href="#services" data-i18n="footer.s1">定量调研</a></li>
                    <li><a href="#services" data-i18n="footer.s2">定性研究</a></li>
                    <li><a href="#services" data-i18n="footer.s3">竞争情报</a></li>
                    <li><a href="#services" data-i18n="footer.s4">市场准入</a></li>
                </ul>
            </div>
            <div class="footer-col">
                <h4 data-i18n="footer.company">公司</h4>
                <ul>
                    <li><a href="#about" data-i18n="footer.c1">关于我们</a></li>
                    <li><a href="#contact" data-i18n="footer.c2">联系我们</a></li>
                    <li><a href="#" data-i18n="footer.c3">职业机会</a></li>
                    <li><a href="#" data-i18n="footer.c4">新闻中心</a></li>
                </ul>
            </div>
            <div class="footer-col">
                <h4 data-i18n="footer.contact">联系方式</h4>
                <ul>
                    <li><a href="mailto:info@zhglobalinsight.com">info@zhglobalinsight.com</a></li>
                    <li><span style="color:var(--text-muted);font-size:0.88rem;">+86 21 6008 8800</span></li>
                    <li><span style="color:var(--text-muted);font-size:0.88rem;" data-i18n="footer.address">上海市静安区南京西路1788号</span></li>
                </ul>
            </div>
        </div>
        <div class="footer-bottom">
            <span>© 2026 ZH Global Insight. <span data-i18n="footer.rights">保留所有权利。</span></span>
            <span style="display:flex;gap:16px;flex-wrap:wrap;">
                <a href="#" style="color:var(--text-muted);text-decoration:none;font-size:0.82rem;" data-i18n="footer.privacy">隐私政策</a>
                <a href="#" style="color:var(--text-muted);text-decoration:none;font-size:0.82rem;" data-i18n="footer.terms">使用条款</a>
            </span>
        </div>
    </footer>

    <!-- ==================== 多语言数据 ==================== -->
    <script>
        const i18nData = {
            zh: {
                'nav.logoZh': '中衡网络',
                'nav.services': '服务',
                'nav.about': '关于我们',
                'nav.industries': '行业覆盖',
                'nav.contact': '联系我们',
                'hero.badge': '全球市场调研 · 数据驱动决策',
                'hero.title': '以<span class="accent">洞察</span>连接世界，<br>用数据定义未来',
                'hero.subtitle': '中衡网络 ZH Global Insight 是一家全球领先的市场调研与战略咨询公司，致力于为跨国企业提供深度消费者洞察、竞争情报与市场准入策略。',
                'hero.cta1': '预约咨询',
                'hero.cta2': '探索服务',
                'hero.stat1': '覆盖国家',
                'hero.stat2': '完成项目',
                'hero.stat3': '客户满意度',
                'hero.stat4': '年行业经验',
                'services.label': '我们的服务',
                'services.title': '全方位市场调研解决方案',
                'services.desc': '从消费者洞察到竞争分析，我们提供端到端的调研服务，助力企业在全球市场中做出明智决策。',
                'services.card1.title': '定量调研',
                'services.card1.desc': '大规模问卷调查、数据建模与统计分析，提供可信赖的量化洞察，支持关键商业决策。',
                'services.card2.title': '定性研究',
                'services.card2.desc': '深度访谈、焦点小组与民族志研究，挖掘消费者真实动机与情感驱动力。',
                'services.card3.title': '竞争情报',
                'services.card3.desc': '竞品分析、市场监测与战略对标，帮助您在竞争中保持领先地位。',
                'services.card4.title': '跨国市场准入',
                'services.card4.desc': '覆盖50+国家的市场评估、政策解读与文化适配分析，降低国际化风险。',
                'services.card5.title': '品牌健康度追踪',
                'services.card5.desc': '持续监测品牌认知、偏好与忠诚度指标，为品牌策略优化提供数据支持。',
                'services.card6.title': '趋势预测与前瞻',
                'services.card6.desc': '结合AI与专家研判，预测消费趋势与市场走向，抢占先机。',
                'about.label': '关于中衡网络',
                'about.title': '全球视野，本土智慧',
                'about.countries': '覆盖国家与地区',
                'about.globalNetwork': '全球调研网络',
                'about.heading': '植根中国，服务全球',
                'about.p1': '中衡网络（ZH Global Insight）成立于2010年，总部位于上海，在纽约、伦敦、新加坡、柏林设有分支机构。我们汇聚了来自全球顶尖咨询公司与学术机构的专业人才，致力于为 Fortune 500 企业与高增长初创公司提供世界级的市场调研服务。',
                'about.p2': '我们的方法论融合了传统调研的严谨性与前沿技术（AI/ML）的高效性，确保每一项洞察都经得起推敲。无论是新市场进入策略、产品概念测试，还是品牌价值评估，中衡网络都能提供定制化的解决方案。',
                'about.highlight': '"我们的使命：让每一个商业决策都有据可依。"',
                'industries.label': '行业覆盖',
                'industries.title': '深耕多元行业，精准把握脉搏',
                'industries.desc': '我们的专业团队拥有跨行业的深厚积累，为各领域客户提供针对性洞察。',
                'industries.tag1': '消费电子',
                'industries.tag2': '汽车与出行',
                'industries.tag3': '医疗健康',
                'industries.tag4': '快消品 (FMCG)',
                'industries.tag5': '金融服务',
                'industries.tag6': '科技与互联网',
                'industries.tag7': '奢侈品与零售',
                'industries.tag8': '教育与培训',
                'industries.tag9': '能源与可持续',
                'industries.tag10': '媒体与娱乐',
                'cta.title': '准备好开启您的全球洞察之旅了吗？',
                'cta.desc': '立即联系我们，获取免费初步咨询与定制化调研方案。',
                'cta.btn': '联系我们的专家团队',
                'footer.desc': '中衡网络 — 以精准洞察驱动全球商业增长。您的可信赖市场调研合作伙伴。',
                'footer.services': '服务',
                'footer.s1': '定量调研',
                'footer.s2': '定性研究',
                'footer.s3': '竞争情报',
                'footer.s4': '市场准入',
                'footer.company': '公司',
                'footer.c1': '关于我们',
                'footer.c2': '联系我们',
                'footer.c3': '职业机会',
                'footer.c4': '新闻中心',
                'footer.contact': '联系方式',
                'footer.address': '上海市静安区南京西路1788号',
                'footer.rights': '保留所有权利。',
                'footer.privacy': '隐私政策',
                'footer.terms': '使用条款',
            },
            en: {
                'nav.logoZh': '中衡网络',
                'nav.services': 'Services',
                'nav.about': 'About Us',
                'nav.industries': 'Industries',
                'nav.contact': 'Contact',
                'hero.badge': 'Global Market Research · Data-Driven Decisions',
                'hero.title': 'Connect the World with <span class="accent">Insight</span>,<br>Define the Future with Data',
                'hero.subtitle': 'ZH Global Insight is a leading global market research and strategic consulting firm, dedicated to providing multinational enterprises with deep consumer insights, competitive intelligence, and market entry strategies.',
                'hero.cta1': 'Book a Consultation',
                'hero.cta2': 'Explore Services',
                'hero.stat1': 'Countries Covered',
                'hero.stat2': 'Projects Completed',
                'hero.stat3': 'Client Satisfaction',
                'hero.stat4': 'Years of Experience',
                'services.label': 'Our Services',
                'services.title': 'Comprehensive Market Research Solutions',
                'services.desc': 'From consumer insights to competitive analysis, we provide end-to-end research services to help businesses make informed decisions in the global marketplace.',
                'services.card1.title': 'Quantitative Research',
                'services.card1.desc': 'Large-scale surveys, data modeling, and statistical analysis delivering reliable quantitative insights for critical business decisions.',
                'services.card2.title': 'Qualitative Research',
                'services.card2.desc': 'In-depth interviews, focus groups, and ethnographic studies uncovering real consumer motivations and emotional drivers.',
                'services.card3.title': 'Competitive Intelligence',
                'services.card3.desc': 'Competitor analysis, market monitoring, and strategic benchmarking to keep you ahead of the competition.',
                'services.card4.title': 'Cross-Border Market Entry',
                'services.card4.desc': 'Market assessment, policy interpretation, and cultural adaptation analysis across 50+ countries to reduce internationalization risks.',
                'services.card5.title': 'Brand Health Tracking',
                'services.card5.desc': 'Continuous monitoring of brand awareness, preference, and loyalty metrics to support brand strategy optimization.',
                'services.card6.title': 'Trend Forecasting & Foresight',
                'services.card6.desc': 'Combining AI with expert judgment to predict consumer trends and market directions, seizing first-mover advantage.',
                'about.label': 'About ZH Global Insight',
                'about.title': 'Global Vision, Local Wisdom',
                'about.countries': 'Countries & Regions',
                'about.globalNetwork': 'Global Research Network',
                'about.heading': 'Rooted in China, Serving the World',
                'about.p1': 'Founded in 2010 and headquartered in Shanghai, ZH Global Insight has offices in New York, London, Singapore, and Berlin. We bring together top talent from leading consulting firms and academic institutions worldwide, dedicated to delivering world-class market research services to Fortune 500 companies and high-growth startups.',
                'about.p2': 'Our methodology combines the rigor of traditional research with the efficiency of cutting-edge technologies (AI/ML), ensuring every insight stands up to scrutiny. Whether it\'s new market entry strategy, product concept testing, or brand valuation, ZH Global Insight provides tailored solutions.',
                'about.highlight': '"Our mission: To ensure every business decision is evidence-based."',
                'industries.label': 'Industries Covered',
                'industries.title': 'Deep Expertise Across Diverse Sectors',
                'industries.desc': 'Our professional team possesses deep cross-industry expertise, delivering targeted insights for clients across various sectors.',
                'industries.tag1': 'Consumer Electronics',
                'industries.tag2': 'Automotive & Mobility',
                'industries.tag3': 'Healthcare',
                'industries.tag4': 'FMCG',
                'industries.tag5': 'Financial Services',
                'industries.tag6': 'Tech & Internet',
                'industries.tag7': 'Luxury & Retail',
                'industries.tag8': 'Education & Training',
                'industries.tag9': 'Energy & Sustainability',
                'industries.tag10': 'Media & Entertainment',
                'cta.title': 'Ready to Embark on Your Global Insight Journey?',
                'cta.desc': 'Contact us today for a free initial consultation and a customized research proposal.',
                'cta.btn': 'Contact Our Expert Team',
                'footer.desc': 'ZH Global Insight — Driving global business growth with precise insights. Your trusted market research partner.',
                'footer.services': 'Services',
                'footer.s1': 'Quantitative Research',
                'footer.s2': 'Qualitative Research',
                'footer.s3': 'Competitive Intelligence',
                'footer.s4': 'Market Entry',
                'footer.company': 'Company',
                'footer.c1': 'About Us',
                'footer.c2': 'Contact',
                'footer.c3': 'Careers',
                'footer.c4': 'Newsroom',
                'footer.contact': 'Contact',
                'footer.address': '1788 Nanjing West Road, Jing\'an District, Shanghai',
                'footer.rights': 'All rights reserved.',
                'footer.privacy': 'Privacy Policy',
                'footer.terms': 'Terms of Use',
            },
            es: {
                'nav.logoZh': '中衡网络',
                'nav.services': 'Servicios',
                'nav.about': 'Sobre Nosotros',
                'nav.industries': 'Industrias',
                'nav.contact': 'Contacto',
                'hero.badge': 'Investigación de Mercado Global · Decisiones Basadas en Datos',
                'hero.title': 'Conecta el Mundo con <span class="accent">Insight</span>,<br>Define el Futuro con Datos',
                'hero.subtitle': 'ZH Global Insight es una firma líder en investigación de mercado y consultoría estratégica, dedicada a proporcionar a las empresas multinacionales conocimientos profundos del consumidor, inteligencia competitiva y estrategias de entrada al mercado.',
                'hero.cta1': 'Solicitar Consulta',
                'hero.cta2': 'Explorar Servicios',
                'hero.stat1': 'Países Cubiertos',
                'hero.stat2': 'Proyectos Completados',
                'hero.stat3': 'Satisfacción del Cliente',
                'hero.stat4': 'Años de Experiencia',
                'services.label': 'Nuestros Servicios',
                'services.title': 'Soluciones Integrales de Investigación de Mercado',
                'services.desc': 'Desde conocimientos del consumidor hasta análisis competitivo, ofrecemos servicios de investigación de extremo a extremo para ayudar a las empresas a tomar decisiones informadas.',
                'services.card1.title': 'Investigación Cuantitativa',
                'services.card1.desc': 'Encuestas a gran escala, modelado de datos y análisis estadístico que ofrecen información cuantitativa fiable.',
                'services.card2.title': 'Investigación Cualitativa',
                'services.card2.desc': 'Entrevistas en profundidad, grupos focales y estudios etnográficos que descubren las motivaciones reales del consumidor.',
                'services.card3.title': 'Inteligencia Competitiva',
                'services.card3.desc': 'Análisis de competidores, monitoreo de mercado y benchmarking estratégico para mantenerse a la vanguardia.',
                'services.card4.title': 'Entrada a Mercados Internacionales',
                'services.card4.desc': 'Evaluación de mercado, interpretación de políticas y análisis de adaptación cultural en más de 50 países.',
                'services.card5.title': 'Seguimiento de Salud de Marca',
                'services.card5.desc': 'Monitoreo continuo de indicadores de reconocimiento, preferencia y lealtad de marca.',
                'services.card6.title': 'Pronóstico de Tendencias',
                'services.card6.desc': 'Combinación de IA con juicio experto para predecir tendencias de consumo y direcciones del mercado.',
                'about.label': 'Sobre ZH Global Insight',
                'about.title': 'Visión Global, Sabiduría Local',
                'about.countries': 'Países y Regiones',
                'about.globalNetwork': 'Red Global de Investigación',
                'about.heading': 'Arraigados en China, Sirviendo al Mundo',
                'about.p1': 'Fundada en 2010 con sede en Shanghái, ZH Global Insight tiene oficinas en Nueva York, Londres, Singapur y Berlín. Reunimos a los mejores talentos de firmas de consultoría e instituciones académicas líderes a nivel mundial.',
                'about.p2': 'Nuestra metodología combina el rigor de la investigación tradicional con la eficiencia de tecnologías de vanguardia (IA/ML), asegurando que cada insight resista el escrutinio.',
                'about.highlight': '"Nuestra misión: Asegurar que cada decisión empresarial esté basada en evidencia."',
                'industries.label': 'Industrias Cubiertas',
                'industries.title': 'Experiencia Profunda en Sectores Diversos',
                'industries.desc': 'Nuestro equipo posee una profunda experiencia intersectorial, ofreciendo conocimientos específicos para diversos sectores.',
                'industries.tag1': 'Electrónica de Consumo',
                'industries.tag2': 'Automoción y Movilidad',
                'industries.tag3': 'Salud',
                'industries.tag4': 'Bienes de Consumo (FMCG)',
                'industries.tag5': 'Servicios Financieros',
                'industries.tag6': 'Tecnología e Internet',
                'industries.tag7': 'Lujo y Retail',
                'industries.tag8': 'Educación y Formación',
                'industries.tag9': 'Energía y Sostenibilidad',
                'industries.tag10': 'Medios y Entretenimiento',
                'cta.title': '¿Listo para Emprender su Viaje de Insight Global?',
                'cta.desc': 'Contáctenos hoy para una consulta inicial gratuita y una propuesta de investigación personalizada.',
                'cta.btn': 'Contacte a Nuestro Equipo Experto',
                'footer.desc': 'ZH Global Insight — Impulsando el crecimiento empresarial global con insights precisos. Su socio de confianza en investigación de mercado.',
                'footer.services': 'Servicios',
                'footer.s1': 'Investigación Cuantitativa',
                'footer.s2': 'Investigación Cualitativa',
                'footer.s3': 'Inteligencia Competitiva',
                'footer.s4': 'Entrada al Mercado',
                'footer.company': 'Empresa',
                'footer.c1': 'Sobre Nosotros',
                'footer.c2': 'Contacto',
                'footer.c3': 'Carreras',
                'footer.c4': 'Sala de Prensa',
                'footer.contact': 'Contacto',
                'footer.address': '1788 Nanjing West Road, Distrito Jing\'an, Shanghái',
                'footer.rights': 'Todos los derechos reservados.',
                'footer.privacy': 'Política de Privacidad',
                'footer.terms': 'Términos de Uso',
            },
            de: {
                'nav.logoZh': '中衡网络',
                'nav.services': 'Leistungen',
                'nav.about': 'Über uns',
                'nav.industries': 'Branchen',
                'nav.contact': 'Kontakt',
                'hero.badge': 'Globale Marktforschung · Datengestützte Entscheidungen',
                'hero.title': 'Die Welt mit <span class="accent">Insight</span> verbinden,<br>die Zukunft mit Daten gestalten',
                'hero.subtitle': 'ZH Global Insight ist ein führendes globales Marktforschungs- und Strategieberatungsunternehmen, das multinationale Unternehmen mit tiefgehenden Verbraucherkenntnissen, Wettbewerbsinformationen und Markteintrittsstrategien unterstützt.',
                'hero.cta1': 'Beratung Buchen',
                'hero.cta2': 'Leistungen Entdecken',
                'hero.stat1': 'Abgedeckte Länder',
                'hero.stat2': 'Abgeschlossene Projekte',
                'hero.stat3': 'Kundenzufriedenheit',
                'hero.stat4': 'Jahre Erfahrung',
                'services.label': 'Unsere Leistungen',
                'services.title': 'Umfassende Marktforschungslösungen',
                'services.desc': 'Von Verbraucherkenntnissen bis zur Wettbewerbsanalyse bieten wir End-to-End-Forschungsdienstleistungen für fundierte Entscheidungen.',
                'services.card1.title': 'Quantitative Forschung',
                'services.card1.desc': 'Groß angelegte Umfragen, Datenmodellierung und statistische Analysen für zuverlässige quantitative Erkenntnisse.',
                'services.card2.title': 'Qualitative Forschung',
                'services.card2.desc': 'Tiefeninterviews, Fokusgruppen und ethnografische Studien zur Aufdeckung echter Verbrauchermotivationen.',
                'services.card3.title': 'Wettbewerbsanalyse',
                'services.card3.desc': 'Konkurrenzanalyse, Marktbeobachtung und strategisches Benchmarking für Ihren Vorsprung.',
                'services.card4.title': 'Internationaler Markteintritt',
                'services.card4.desc': 'Marktbewertung, Politikinterpretation und kulturelle Anpassungsanalyse in über 50 Ländern.',
                'services.card5.title': 'Markengesundheits-Tracking',
                'services.card5.desc': 'Kontinuierliche Überwachung von Markenbekanntheit, Präferenz und Loyalitätskennzahlen.',
                'services.card6.title': 'Trendprognose & Vorschau',
                'services.card6.desc': 'Kombination von KI mit Expertenurteil zur Vorhersage von Verbrauchertrends und Marktrichtungen.',
                'about.label': 'Über ZH Global Insight',
                'about.title': 'Globale Vision, Lokale Weisheit',
                'about.countries': 'Länder & Regionen',
                'about.globalNetwork': 'Globales Forschungsnetzwerk',
                'about.heading': 'Verwurzelt in China, weltweit tätig',
                'about.p1': 'Gegründet 2010 mit Hauptsitz in Shanghai, unterhält ZH Global Insight Büros in New York, London, Singapur und Berlin. Wir vereinen Top-Talente aus führenden Beratungsfirmen und akademischen Einrichtungen weltweit.',
                'about.p2': 'Unsere Methodik verbindet die Strenge traditioneller Forschung mit der Effizienz modernster Technologien (KI/ML).',
                'about.highlight': '"Unsere Mission: Sicherzustellen, dass jede Geschäftsentscheidung evidenzbasiert ist."',
                'industries.label': 'Abgedeckte Branchen',
                'industries.title': 'Tiefgehende Expertise in verschiedenen Sektoren',
                'industries.desc': 'Unser Team verfügt über umfassende branchenübergreifende Expertise und liefert gezielte Erkenntnisse.',
                'industries.tag1': 'Unterhaltungselektronik',
                'industries.tag2': 'Automobil & Mobilität',
                'industries.tag3': 'Gesundheitswesen',
                'industries.tag4': 'Konsumgüter (FMCG)',
                'industries.tag5': 'Finanzdienstleistungen',
                'industries.tag6': 'Technologie & Internet',
                'industries.tag7': 'Luxus & Einzelhandel',
                'industries.tag8': 'Bildung & Training',
                'industries.tag9': 'Energie & Nachhaltigkeit',
                'industries.tag10': 'Medien & Unterhaltung',
                'cta.title': 'Bereit für Ihre globale Insight-Reise?',
                'cta.desc': 'Kontaktieren Sie uns noch heute für eine kostenlose Erstberatung und einen maßgeschneiderten Forschungsvorschlag.',
                'cta.btn': 'Unser Expertenteam Kontaktieren',
                'footer.desc': 'ZH Global Insight — Globales Geschäftswachstum durch präzise Insights. Ihr vertrauenswürdiger Marktforschungspartner.',
                'footer.services': 'Leistungen',
                'footer.s1': 'Quantitative Forschung',
                'footer.s2': 'Qualitative Forschung',
                'footer.s3': 'Wettbewerbsanalyse',
                'footer.s4': 'Markteintritt',
                'footer.company': 'Unternehmen',
                'footer.c1': 'Über uns',
                'footer.c2': 'Kontakt',
                'footer.c3': 'Karriere',
                'footer.c4': 'Newsroom',
                'footer.contact': 'Kontakt',
                'footer.address': '1788 Nanjing West Road, Bezirk Jing\'an, Shanghai',
                'footer.rights': 'Alle Rechte vorbehalten.',
                'footer.privacy': 'Datenschutzerklärung',
                'footer.terms': 'Nutzungsbedingungen',
            },
            fr: {
                'nav.logoZh': '中衡网络',
                'nav.services': 'Services',
                'nav.about': 'À Propos',
                'nav.industries': 'Industries',
                'nav.contact': 'Contact',
                'hero.badge': 'Étude de Marché Mondiale · Décisions Basées sur les Données',
                'hero.title': 'Connecter le Monde avec <span class="accent">Insight</span>,<br>Définir l\'Avenir avec les Données',
                'hero.subtitle': 'ZH Global Insight est un cabinet de conseil en études de marché et stratégie de premier plan, dédié à fournir aux entreprises multinationales des insights consommateurs approfondis, de l\'intelligence concurrentielle et des stratégies d\'entrée sur le marché.',
                'hero.cta1': 'Réserver une Consultation',
                'hero.cta2': 'Explorer les Services',
                'hero.stat1': 'Pays Couverts',
                'hero.stat2': 'Projets Réalisés',
                'hero.stat3': 'Satisfaction Client',
                'hero.stat4': 'Années d\'Expérience',
                'services.label': 'Nos Services',
                'services.title': 'Solutions Complètes d\'Études de Marché',
                'services.desc': 'Des insights consommateurs à l\'analyse concurrentielle, nous fournissons des services de recherche de bout en bout pour des décisions éclairées.',
                'services.card1.title': 'Recherche Quantitative',
                'services.card1.desc': 'Enquêtes à grande échelle, modélisation de données et analyses statistiques pour des insights quantitatifs fiables.',
                'services.card2.title': 'Recherche Qualitative',
                'services.card2.desc': 'Entretiens approfondis, groupes de discussion et études ethnographiques révélant les motivations réelles des consommateurs.',
                'services.card3.title': 'Intelligence Concurrentielle',
                'services.card3.desc': 'Analyse des concurrents, veille de marché et benchmarking stratégique pour garder une longueur d\'avance.',
                'services.card4.title': 'Entrée sur les Marchés Internationaux',
                'services.card4.desc': 'Évaluation de marché, interprétation des politiques et analyse d\'adaptation culturelle dans plus de 50 pays.',
                'services.card5.title': 'Suivi de la Santé de Marque',
                'services.card5.desc': 'Surveillance continue des indicateurs de notoriété, de préférence et de fidélité à la marque.',
                'services.card6.title': 'Prévision des Tendances',
                'services.card6.desc': 'Combinaison de l\'IA et du jugement d\'experts pour prédire les tendances de consommation et les orientations du marché.',
                'about.label': 'À Propos de ZH Global Insight',
                'about.title': 'Vision Globale, Sagesse Locale',
                'about.countries': 'Pays et Régions',
                'about.globalNetwork': 'Réseau Mondial de Recherche',
                'about.heading': 'Enraciné en Chine, au Service du Monde',
                'about.p1': 'Fondé en 2010 et basé à Shanghai, ZH Global Insight dispose de bureaux à New York, Londres, Singapour et Berlin. Nous réunissons les meilleurs talents issus de cabinets de conseil et d\'institutions académiques de premier plan.',
                'about.p2': 'Notre méthodologie allie la rigueur de la recherche traditionnelle à l\'efficacité des technologies de pointe (IA/ML).',
                'about.highlight': '"Notre mission : Garantir que chaque décision commerciale soit fondée sur des preuves."',
                'industries.label': 'Industries Couvertes',
                'industries.title': 'Expertise Approfondie dans Divers Secteurs',
                'industries.desc': 'Notre équipe possède une expertise intersectorielle approfondie, offrant des insights ciblés pour divers secteurs.',
                'industries.tag1': 'Électronique Grand Public',
                'industries.tag2': 'Automobile & Mobilité',
                'industries.tag3': 'Santé',
                'industries.tag4': 'Biens de Consommation (FMCG)',
                'industries.tag5': 'Services Financiers',
                'industries.tag6': 'Tech & Internet',
                'industries.tag7': 'Luxe & Retail',
                'industries.tag8': 'Éducation & Formation',
                'industries.tag9': 'Énergie & Durabilité',
                'industries.tag10': 'Médias & Divertissement',
                'cta.title': 'Prêt à Commencer Votre Voyage d\'Insight Global ?',
                'cta.desc': 'Contactez-nous dès aujourd\'hui pour une consultation initiale gratuite et une proposition de recherche personnalisée.',
                'cta.btn': 'Contacter Notre Équipe d\'Experts',
                'footer.desc': 'ZH Global Insight — Stimuler la croissance des entreprises à l\'échelle mondiale grâce à des insights précis. Votre partenaire de confiance en études de marché.',
                'footer.services': 'Services',
                'footer.s1': 'Recherche Quantitative',
                'footer.s2': 'Recherche Qualitative',
                'footer.s3': 'Intelligence Concurrentielle',
                'footer.s4': 'Entrée sur le Marché',
                'footer.company': 'Entreprise',
                'footer.c1': 'À Propos',
                'footer.c2': 'Contact',
                'footer.c3': 'Carrières',
                'footer.c4': 'Salle de Presse',
                'footer.contact': 'Contact',
                'footer.address': '1788 Nanjing West Road, District de Jing\'an, Shanghai',
                'footer.rights': 'Tous droits réservés.',
                'footer.privacy': 'Politique de Confidentialité',
                'footer.terms': 'Conditions d\'Utilisation',
            },
        };

        let currentLang = 'zh';

        // 获取翻译文本
        function t(key) {
            const langData = i18nData[currentLang];
            if (langData && langData[key] !== undefined) {
                return langData[key];
            }
            // 回退到中文
            if (i18nData['zh'] && i18nData['zh'][key] !== undefined) {
                return i18nData['zh'][key];
            }
            return key;
        }

        // 更新页面文本
        function updatePageText() {
            document.querySelectorAll('[data-i18n]').forEach(el => {
                const key = el.getAttribute('data-i18n');
                const translated = t(key);
                // 对于 hero.title，需要保留 HTML 中的 span 标签
                if (key === 'hero.title') {
                    el.innerHTML = translated;
                } else {
                    el.textContent = translated;
                }
            });
            // 更新语言标签
            document.getElementById('currentLangLabel').textContent = getLangLabel(currentLang);
            // 更新下拉菜单激活状态
            document.querySelectorAll('#langDropdown button').forEach(btn => {
                btn.classList.remove('active');
                if (btn.getAttribute('data-lang') === currentLang) {
                    btn.classList.add('active');
                }
            });
            // 更新 document title
            document.title = t('nav.logoZh') + ' | ZH Global Insight - ' + getLangSlogan();
            // 更新 html lang 属性
            document.documentElement.lang = currentLang === 'zh' ? 'zh-CN' : currentLang;
        }

        function getLangLabel(lang) {
            const labels = { zh: '中文', en: 'English', es: 'Español', de: 'Deutsch', fr: 'Français' };
            return labels[lang] || '中文';
        }

        function getLangSlogan() {
            const slogans = {
                zh: '全球市场调研专家',
                en: 'Global Market Research Expert',
                es: 'Experto en Investigación de Mercado Global',
                de: 'Globaler Marktforschungsexperte',
                fr: 'Expert en Études de Marché Mondiales',
            };
            return slogans[currentLang] || slogans['zh'];
        }

        function switchLanguage(lang) {
            if (i18nData[lang]) {
                currentLang = lang;
                updatePageText();
                // 关闭下拉菜单
                document.getElementById('langSwitcher').classList.remove('open');
                // 存储语言偏好
                try {
                    localStorage.setItem('zhgi_lang', lang);
                } catch (e) { /* ignore */ }
            }
        }

        // 初始化
        function initI18n() {
            // 尝试从 localStorage 加载语言偏好
            try {
                const savedLang = localStorage.getItem('zhgi_lang');
                if (savedLang && i18nData[savedLang]) {
                    currentLang = savedLang;
                }
            } catch (e) { /* ignore */ }
            updatePageText();
        }

        // ========== 事件监听 ==========
        document.addEventListener('DOMContentLoaded', () => {
            initI18n();

            // 语言切换器
            const langSwitcher = document.getElementById('langSwitcher');
            const langBtn = document.getElementById('langBtn');

            langBtn.addEventListener('click', (e) => {
                e.stopPropagation();
                langSwitcher.classList.toggle('open');
            });

            document.getElementById('langDropdown').addEventListener('click', (e) => {
                const btn = e.target.closest('button');
                if (btn && btn.getAttribute('data-lang')) {
                    switchLanguage(btn.getAttribute('data-lang'));
                }
            });

            document.addEventListener('click', (e) => {
                if (!langSwitcher.contains(e.target)) {
                    langSwitcher.classList.remove('open');
                }
            });

            // 移动端菜单
            const mobileMenuBtn = document.getElementById('mobileMenuBtn');
            const navLinks = document.getElementById('navLinks');
            mobileMenuBtn.addEventListener('click', () => {
                navLinks.classList.toggle('show');
            });
            // 点击导航链接关闭菜单
            navLinks.querySelectorAll('a').forEach(link => {
                link.addEventListener('click', () => {
                    navLinks.classList.remove('show');
                });
            });

            // 导航栏滚动效果
            const navbar = document.getElementById('navbar');
            let lastScrollY = 0;
            function handleScroll() {
                const scrollY = window.scrollY;
                if (scrollY > 50) {
                    navbar.classList.add('scrolled');
                } else {
                    navbar.classList.remove('scrolled');
                }
                lastScrollY = scrollY;
                // 滚动动画触发
                document.querySelectorAll('.fade-in-up').forEach(el => {
                    const rect = el.getBoundingClientRect();
                    if (rect.top < window.innerHeight * 0.85) {
                        el.classList.add('visible');
                    }
                });
            }
            window.addEventListener('scroll', handleScroll, { passive: true });
            handleScroll(); // 初始检查

            // 键盘导航 - ESC 关闭菜单和下拉
            document.addEventListener('keydown', (e) => {
                if (e.key === 'Escape') {
                    langSwitcher.classList.remove('open');
                    navLinks.classList.remove('show');
                }
            });
        });
    </script>
</body>
</html>
