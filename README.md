<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SBTI性格测试 - 2026年爆火网络人格测试</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        /* 全局样式重置与变量定义 */
        :root {
            --primary: #6366f1;
            --primary-dark: #4f46e5;
            --secondary: #8b5cf6;
            --accent: #ec4899;
            --light: #f8fafc;
            --dark: #1e293b;
            --gray: #64748b;
            --light-gray: #e2e8f0;
            --success: #10b981;
            --warning: #f59e0b;
            --danger: #ef4444;
            --shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
            --shadow-lg: 0 20px 40px rgba(0, 0, 0, 0.15);
            --radius: 16px;
            --transition: all 0.3s ease;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            line-height: 1.6;
            color: var(--dark);
            background: linear-gradient(135deg, #f8fafc 0%, #f1f5f9 100%);
            min-height: 100vh;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* 导航栏样式 */
        .navbar {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid rgba(0, 0, 0, 0.1);
            z-index: 1000;
            padding: 1rem 0;
        }

        .navbar .container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-family: 'Poppins', sans-serif;
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--dark);
            text-decoration: none;
        }

        .logo span {
            color: var(--primary);
        }

        .nav-links {
            display: flex;
            gap: 2rem;
        }

        .nav-links a {
            color: var(--gray);
            text-decoration: none;
            font-weight: 500;
            transition: var(--transition);
            position: relative;
        }

        .nav-links a:hover {
            color: var(--primary);
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--primary);
            transition: var(--transition);
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .theme-toggle {
            background: none;
            border: none;
            font-size: 1.2rem;
            color: var(--gray);
            cursor: pointer;
            padding: 0.5rem;
            border-radius: 50%;
            transition: var(--transition);
        }

        .theme-toggle:hover {
            background: var(--light-gray);
            color: var(--primary);
        }

        /* 英雄区样式 */
        .hero {
            padding: 120px 0 80px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: url("data:image/svg+xml,%3Csvg width='100' height='100' viewBox='0 0 100 100' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M11 18c3.866 0 7-3.134 7-7s-3.134-7-7-7-7 3.134-7 7 3.134 7 7 7zm48 25c3.866 0 7-3.134 7-7s-3.134-7-7-7-7 3.134-7 7 3.134 7 7 7zm-43-7c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zm63 31c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zM34 90c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zm56-76c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zM12 86c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm28-65c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm23-11c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zm-6 60c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm29 22c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zM32 63c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zm57-13c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zm-9-21c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2zM60 91c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2zM35 41c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2zM12 60c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2z' fill='%23ffffff' fill-opacity='0.05' fill-rule='evenodd'/%3E%3C/svg%3E");
        }

        .hero .container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
            position: relative;
            z-index: 1;
        }

        .hero-content h1 {
            font-size: 3.5rem;
            font-weight: 800;
            line-height: 1.2;
            margin-bottom: 1rem;
        }

        .highlight {
            background: linear-gradient(90deg, #fbbf24, #ec4899);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            animation: shine 3s infinite;
        }

        @keyframes shine {
            0%, 100% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
        }

        .subtitle {
            font-size: 1.5rem;
            color: rgba(255, 255, 255, 0.9);
            margin-bottom: 1.5rem;
        }

        .description {
            font-size: 1.1rem;
            color: rgba(255, 255, 255, 0.8);
            margin-bottom: 2rem;
            line-height: 1.8;
        }

        .cta-button {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            background: white;
            color: var(--primary);
            padding: 1rem 2rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            font-size: 1.1rem;
            transition: var(--transition);
            box-shadow: var(--shadow);
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: var(--shadow-lg);
            background: var(--light);
        }

        .stats {
            display: flex;
            gap: 2rem;
            margin-top: 3rem;
        }

        .stat {
            text-align: center;
        }

        .stat .number {
            display: block;
            font-size: 2rem;
            font-weight: 700;
            color: white;
        }

        .stat .label {
            font-size: 0.9rem;
            color: rgba(255, 255, 255, 0.7);
        }

        .hero-image {
            position: relative;
            height: 400px;
        }

        .floating-cards {
            position: relative;
            width: 100%;
            height: 100%;
        }

        /* 测试区域样式 */
        .test-section {
            padding: 80px 0;
            background: white;
        }

        h2 {
            font-size: 2.5rem;
            font-weight: 700;
            text-align: center;
            margin-bottom: 1rem;
            color: var(--dark);
        }

        .section-subtitle {
            text-align: center;
            color: var(--gray);
            margin-bottom: 3rem;
            font-size: 1.1rem;
        }

        .progress-container {
            max-width: 600px;
            margin: 0 auto 3rem;
        }

        .progress-bar {
            height: 8px;
            background: var(--light-gray);
            border-radius: 4px;
            overflow: hidden;
            margin-bottom: 1rem;
        }

        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, var(--primary), var(--secondary));
            width: 8.33%;
            transition: width 0.5s ease;
            border-radius: 4px;
        }

        .progress-text {
            text-align: right;
            color: var(--gray);
            font-weight: 500;
        }

        .question-container {
            max-width: 800px;
            margin: 0 auto 3rem;
            background: white;
            padding: 2.5rem;
            border-radius: var(--radius);
            box-shadow: var(--shadow);
        }

        .question-title {
            font-size: 1.5rem;
            font-weight: 600;
            margin-bottom: 2rem;
            color: var(--dark);
        }

        .options-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 1rem;
        }

        .option-btn {
            padding: 1.5rem;
            border: 2px solid var(--light-gray);
            border-radius: var(--radius);
            background: white;
            text-align: left;
            cursor: pointer;
            transition: var(--transition);
            font-size: 1rem;
            color: var(--dark);
        }

        .option-btn:hover {
            border-color: var(--primary);
            transform: translateY(-2px);
            box-shadow: var(--shadow);
        }

        .option-btn.selected {
            border-color: var(--primary);
            background: linear-gradient(135deg, rgba(99, 102, 241, 0.1), rgba(139, 92, 246, 0.1));
            color: var(--primary);
        }

        .navigation-buttons {
            display: flex;
            justify-content: center;
            gap: 1rem;
            max-width: 800px;
            margin: 0 auto;
        }

        .nav-btn {
            padding: 1rem 2rem;
            border: none;
            border-radius: 50px;
            font-weight: 600;
            font-size: 1rem;
            cursor: pointer;
            transition: var(--transition);
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .prev-btn {
            background: var(--light-gray);
            color: var(--gray);
        }

        .next-btn, .submit-btn {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
        }

        .nav-btn:hover:not(:disabled) {
            transform: translateY(-2px);
            box-shadow: var(--shadow);
        }

        .nav-btn:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }

        /* 关于区域样式 */
        .about-section {
            padding: 80px 0;
            background: linear-gradient(135deg, #f8fafc 0%, #f1f5f9 100%);
        }

        .about-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
            margin-top: 3rem;
        }

        .about-text p {
            margin-bottom: 1.5rem;
            font-size: 1.1rem;
            line-height: 1.8;
            color: var(--dark);
        }

        .features {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 1.5rem;
            margin-top: 2rem;
        }

        .feature {
            text-align: center;
            padding: 1.5rem;
            background: white;
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            transition: var(--transition);
        }

        .feature:hover {
            transform: translateY(-5px);
            box-shadow: var(--shadow-lg);
        }

        .feature i {
            font-size: 2rem;
            color: var(--primary);
            margin-bottom: 1rem;
        }

        .feature h4 {
            margin-bottom: 0.5rem;
            color: var(--dark);
        }

        .feature p {
            color: var(--gray);
            font-size: 0.9rem;
        }

        .about-image {
            display: flex;
            justify-content: center;
        }

        .image-placeholder {
            width: 300px;
            height: 300px;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 6rem;
            box-shadow: var(--shadow-lg);
        }

        /* 结果区域样式 */
        .results-section {
            padding: 80px 0;
            background: white;
        }

        .results-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.5rem;
            margin-top: 3rem;
        }

        .personality-card {
            background: white;
            border-radius: var(--radius);
            padding: 2rem;
            box-shadow: var(--shadow);
            transition: var(--transition);
            text-align: center;
        }

        .personality-card:hover {
            transform: translateY(-5px);
            box-shadow: var(--shadow-lg);
        }

        .personality-icon {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }

        .personality-name {
            font-size: 1.5rem;
            font-weight: 700;
            margin-bottom: 0.5rem;
            color: var(--dark);
        }

        .personality-title {
            color: var(--primary);
            font-weight: 600;
            margin-bottom: 1rem;
        }

        .personality-desc {
            color: var(--gray);
            font-size: 0.9rem;
            line-height: 1.6;
        }

        /* 弹窗样式 */
        .result-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.8);
            z-index: 2000;
            align-items: center;
            justify-content: center;
            backdrop-filter: blur(5px);
        }

        .modal-content {
            background: white;
            border-radius: var(--radius);
            max-width: 600px;
            width: 90%;
            max-height: 90vh;
            overflow-y: auto;
            position: relative;
            animation: modalSlideIn 0.3s ease;
        }

        @keyframes modalSlideIn {
            from {
                opacity: 0;
                transform: translateY(-50px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .close-modal {
            position: absolute;
            top: 1rem;
            right: 1rem;
            background: none;
            border: none;
            font-size: 1.5rem;
            color: var(--gray);
            cursor: pointer;
            padding: 0.5rem;
            border-radius: 50%;
            transition: var(--transition);
        }

        .close-modal:hover {
            background: var(--light-gray);
            color: var(--dark);
        }

        .modal-body {
            padding: 3rem 2rem 2rem;
        }

        .result-content {
            text-align: center;
        }

        .result-icon {
            font-size: 4rem;
            margin-bottom: 1.5rem;
            color: var(--primary);
        }

        .result-type {
            font-size: 2.5rem;
            font-weight: 800;
            margin-bottom: 0.5rem;
            background: linear-gradient(90deg, var(--primary), var(--accent));
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        .result-title {
            font-size: 1.2rem;
            color: var(--primary);
            margin-bottom: 1.5rem;
            font-weight: 600;
        }

        .result-description {
            color: var(--dark);
            line-height: 1.8;
            margin-bottom: 2rem;
        }

        .result-stats {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 1rem;
            margin-bottom: 2rem;
        }

        .stat-item {
            background: var(--light);
            padding: 1rem;
            border-radius: var(--radius);
        }

        .stat-label {
            display: block;
            color: var(--gray);
            font-size: 0.9rem;
            margin-bottom: 0.5rem;
        }

        .stat-value {
            display: block;
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--dark);
        }

        .modal-footer {
            padding: 1.5rem 2rem;
            background: var(--light);
            border-bottom-left-radius: var(--radius);
            border-bottom-right-radius: var(--radius);
            display: flex;
            gap: 1rem;
            justify-content: center;
        }

        .share-btn, .retry-btn {
            padding: 0.8rem 2rem;
            border: none;
            border-radius: 50px;
            font-weight: 600;
            cursor: pointer;
            transition: var(--transition);
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .share-btn {
            background: var(--primary);
            color: white;
        }

        .retry-btn {
            background: var(--light-gray);
            color: var(--dark);
        }

        .share-btn:hover {
            background: var(--primary-dark);
            transform: translateY(-2px);
        }

        .retry-btn:hover {
            background: var(--gray);
            color: white;
        }

        /* 页脚样式 */
        footer {
            background: var(--dark);
            color: white;
            padding: 3rem 0;
            text-align: center;
        }

        .footer-logo {
            font-family: 'Poppins', sans-serif;
            font-size: 2rem;
            font-weight: 700;
            margin-bottom: 1rem;
        }

        .footer-logo span {
            color: var(--primary);
        }

        footer p {
            color: rgba(255, 255, 255, 0.7);
            margin-bottom: 0.5rem;
        }

        .copyright {
            font-size: 0.9rem;
            margin-top: 2rem;
            color: rgba(255, 255, 255, 0.5);
        }

        /* 响应式设计 */
        @media (max-width: 768px) {
            .hero .container {
                grid-template-columns: 1fr;
                text-align: center;
            }

            .hero-content h1 {
                font-size: 2.5rem;
            }

            .stats {
                justify-content: center;
                flex-wrap: wrap;
            }

            .about-content {
                grid-template-columns: 1fr;
            }

            .features {
                grid-template-columns: 1fr;
            }

            .navigation-buttons {
                flex-direction: column;
                align-items: center;
            }

            .nav-btn {
                width: 100%;
                justify-content: center;
            }

            .results-grid {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (max-width: 480px) {
            .results-grid {
                grid-template-columns: 1fr;
            }

            .nav-links {
                display: none;
            }
        }
    </style>
</head>
<body>
    <!-- 导航栏 -->
    <nav class="navbar">
        <div class="container">
            <a href="#" class="logo">SBTI<span>TEST</span></a>
            <div class="nav-links">
                <a href="#home">首页</a>
                <a href="#test">开始测试</a>
                <a href="#about">关于SBTI</a>
                <a href="#results">人格类型</a>
            </div>
            <button class="theme-toggle">
                <i class="fas fa-moon"></i>
            </button>
        </div>
    </nav>
    <!-- 主要内容区域 -->
    <main>
        <!-- 首页英雄区 -->
        <section id="home" class="hero">
            <div class="container">
                <div class="hero-content">
                    <h1>发现你的<span class="highlight">网络人格</span></h1>
                    <p class="subtitle">2026年最火爆的SBTI性格测试</p>
                    <p class="description">测测你是"尤物"、"吗喽"、"死者"还是"草者"？<br>用最幽默的方式了解最真实的自己</p>
                    <a href="#test" class="cta-button">开始测试 <i class="fas fa-arrow-right"></i></a>
                    <div class="stats">
                        <div class="stat">
                            <span class="number">2,500,000+</span>
                            <span class="label">已测试用户</span>
                        </div>
                        <div class="stat">
                            <span class="number">16</span>
                            <span class="label">人格类型</span>
                        </div>
                        <div class="stat">
                            <span class="number">98%</span>
                            <span class="label">准确率</span>
                        </div>
                    </div>
                </div>
                <div class="hero-image">
                    <div class="floating-cards">
                        <!-- 浮动卡片将在JS中动态生成 -->
                    </div>
                </div>
            </div>
        </section>
        <!-- 测试区域 -->
        <section id="test" class="test-section">
            <div class="container">
                <h2>SBTI性格测试</h2>
                <p class="section-subtitle">回答以下问题，发现你的网络人格</p>
                
                <div class="progress-container">
                    <div class="progress-bar">
                        <div class="progress-fill" id="progressFill"></div>
                    </div>
                    <div class="progress-text">
                        <span id="currentQuestion">1</span> / <span id="totalQuestions">12</span>
                    </div>
                </div>
                <div class="question-container" id="questionContainer">
                    <!-- 问题将在这里动态加载 -->
                </div>
                <div class="navigation-buttons">
                    <button class="nav-btn prev-btn" id="prevBtn" disabled>
                        <i class="fas fa-chevron-left"></i> 上一题
                    </button>
                    <button class="nav-btn next-btn" id="nextBtn">
                        下一题 <i class="fas fa-chevron-right"></i>
                    </button>
                    <button class="nav-btn submit-btn" id="submitBtn" style="display: none;">
                        查看结果 <i class="fas fa-chart-bar"></i>
                    </button>
                </div>
            </div>
        </section>
        <!-- 关于SBTI -->
        <section id="about" class="about-section">
            <div class="container">
                <h2>什么是SBTI？</h2>
                <div class="about-content">
                    <div class="about-text">
                        <p><strong>SBTI（Silly Big Personality Test）</strong>是2026年4月突然爆火的纯娱乐恶搞人格测试，它用幽默、自嘲的方式打破了传统MBTI的严肃氛围。</p>
                        <p>不同于专业心理学工具，SBTI的问题充满网络梗和抽象提问，测试结果包括"尤物"、"吗喽"、"死者"、"草者"等标签，精准戳中当代年轻人的精神状态。</p>
                        <div class="features">
                            <div class="feature">
                                <i class="fas fa-laugh-beam"></i>
                                <h4>娱乐至上</h4>
                                <p>纯娱乐性质，轻松愉快</p>
                            </div>
                            <div class="feature">
                                <i class="fas fa-bolt"></i>
                                <h4>快速测试</h4>
                                <p>只需3-5分钟完成</p>
                            </div>
                            <div class="feature">
                                <i class="fas fa-share-alt"></i>
                                <h4>社交分享</h4>
                                <p>一键分享测试结果</p>
                            </div>
                        </div>
                    </div>
                    <div class="about-image">
                        <div class="image-placeholder">
                            <i class="fas fa-user-astronaut"></i>
                        </div>
                    </div>
                </div>
            </div>
        </section>
        <!-- 结果展示区 -->
        <section id="results" class="results-section">
            <div class="container">
                <h2>SBTI人格类型</h2>
                <p class="section-subtitle">探索16种独特的网络人格</p>
                
                <div class="results-grid" id="resultsGrid">
                    <!-- 人格类型卡片将在这里动态生成 -->
                </div>
            </div>
        </section>
        <!-- 测试结果弹窗 -->
        <div class="result-modal" id="resultModal">
            <div class="modal-content">
                <button class="close-modal" id="closeModal">
                    <i class="fas fa-times"></i>
                </button>
                <div class="modal-body" id="modalBody">
                    <!-- 测试结果将在这里显示 -->
                </div>
                <div class="modal-footer">
                    <button class="share-btn" id="shareBtn">
                        <i class="fas fa-share-alt"></i> 分享结果
                    </button>
                    <button class="retry-btn" id="retryBtn">
                        <i class="fas fa-redo"></i> 重新测试
                    </button>
                </div>
            </div>
        </div>
    </main>
    <!-- 页脚 -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-logo">SBTI<span>TEST</span></div>
                <p>2026年最火爆的网络人格测试平台</p>
                <p class="copyright">© 2026 SBTI性格测试. 仅供娱乐，非专业心理学工具.</p>
            </div>
        </div>
    </footer>
    <script>
        // SBTI测试数据
        const sbtiQuestions = [
            {
                id: 1,
                question: "朋友约你周末出去玩，但你更想在家躺平，你会？",
                options: [
                    { text: "果断拒绝，我的床需要我", value: "I" },
                    { text: "勉强答应，但全程玩手机", value: "E" },
                    { text: "先答应再临时放鸽子", value: "P" },
                    { text: "精心策划活动让大家开心", value: "J" }
                ]
            },
            {
                id: 2,
                question: "刷到一条离谱的短视频，你的第一反应是？",
                options: [
                    { text: "点个赞然后划走", value: "S" },
                    { text: "思考这视频背后的社会意义", value: "N" },
                    { text: "保存下来发给朋友一起笑", value: "F" },
                    { text: "分析视频为什么能火", value: "T" }
                ]
            },
            {
                id: 3,
                question: "早上醒来发现今天是周一，你会？",
                options: [
                    { text: "立刻起床，新的一周要加油", value: "J" },
                    { text: "再睡5分钟...就5分钟", value: "P" },
                    { text: "发朋友圈吐槽周一", value: "E" },
                    { text: "默默思考人生的意义", value: "I" }
                ]
            },
            {
                id: 4,
                question: "看到别人在社交平台晒幸福，你会？",
                options: [
                    { text: "真心点赞祝福", value: "F" },
                    { text: "分析ta是不是在装", value: "T" },
                    { text: "立刻关掉APP", value: "I" },
                    { text: "自己也发一条更幸福的", value: "E" }
                ]
            },
            {
                id: 5,
                question: "遇到工作难题，你的解决方式是？",
                options: [
                    { text: "先百度一下", value: "S" },
                    { text: "脑补各种可能性", value: "N" },
                    { text: "找同事帮忙", value: "E" },
                    { text: "自己默默研究", value: "I" }
                ]
            },
            {
                id: 6,
                question: "朋友找你借钱，你会？",
                options: [
                    { text: "直接转账不问原因", value: "F" },
                    { text: "先问清楚用途再决定", value: "T" },
                    { text: "假装没看到消息", value: "I" },
                    { text: "约出来当面聊", value: "E" }
                ]
            },
            {
                id: 7,
                question: "周末计划被打乱，你会？",
                options: [
                    { text: "重新制定完美计划", value: "J" },
                    { text: "随遇而安，怎么都行", value: "P" },
                    { text: "有点烦躁但不说", value: "I" },
                    { text: "立刻找朋友吐槽", value: "E" }
                ]
            },
            {
                id: 8,
                question: "看到热搜上的社会新闻，你会？",
                options: [
                    { text: "关注具体事实细节", value: "S" },
                    { text: "思考背后的深层原因", value: "N" },
                    { text: "为当事人感到难过", value: "F" },
                    { text: "分析事件的影响", value: "T" }
                ]
            },
            {
                id: 9,
                question: "被领导批评后，你的反应是？",
                options: [
                    { text: "反思自己哪里做错了", value: "T" },
                    { text: "心情低落一整天", value: "F" },
                    { text: "找同事倾诉", value: "E" },
                    { text: "默默消化情绪", value: "I" }
                ]
            },
            {
                id: 10,
                question: "看到别人排队买网红产品，你会？",
                options: [
                    { text: "好奇是什么也去排队", value: "E" },
                    { text: "觉得浪费时间没必要", value: "I" },
                    { text: "观察排队人群的行为", value: "S" },
                    { text: "思考网红经济现象", value: "N" }
                ]
            },
            {
                id: 11,
                question: "做决定时，你更倾向于？",
                options: [
                    { text: "凭直觉和感觉", value: "F" },
                    { text: "理性分析利弊", value: "T" },
                    { text: "参考他人意见", value: "E" },
                    { text: "听从内心声音", value: "I" }
                ]
            },
            {
                id: 12,
                question: "对于未来，你的态度是？",
                options: [
                    { text: "有明确的规划和目标", value: "J" },
                    { text: "走一步看一步", value: "P" },
                    { text: "充满期待和想象", value: "N" },
                    { text: "关注当下的生活", value: "S" }
                ]
            }
        ];

        // SBTI人格类型定义
        const personalityTypes = [
            {
                type: "尤物",
                title: "优雅迷人型",
                icon: "fas fa-crown",
                description: "天生自带魅力光环，无论走到哪里都是焦点。优雅从容，善于社交，总能让人感到舒适愉快。",
                traits: ["优雅", "迷人", "社交达人", "情商高"],
                color: "#ec4899"
            },
            {
                type: "吗喽",
                title: "憨厚可爱型",
                icon: "fas fa-paw",
                description: "像小猴子一样活泼可爱，总是充满活力。心地善良，容易相处，是朋友圈里的开心果。",
                traits: ["可爱", "活泼", "善良", "乐观"],
                color: "#f59e0b"
            },
            {
                type: "死者",
                title: "深沉思考型",
                icon: "fas fa-brain",
                description: "外表平静如水，内心世界丰富。喜欢深度思考，对事物有独到见解，是团队中的智慧担当。",
                traits: ["深沉", "智慧", "内敛", "理性"],
                color: "#6366f1"
            },
            {
                type: "草者",
                title: "随性自由型",
                icon: "fas fa-leaf",
                description: "像小草一样随性生长，不受束缚。热爱自由，享受生活，总能发现生活中的小确幸。",
                traits: ["自由", "随性", "乐观", "热爱生活"],
                color: "#10b981"
            },
            {
                type: "卷王",
                title: "勤奋进取型",
                icon: "fas fa-trophy",
                description: "永远在努力，永远在进步。目标明确，执行力强，是同龄人中的佼佼者。",
                traits: ["勤奋", "进取", "自律", "目标导向"],
                color: "#8b5cf6"
            },
            {
                type: "摆子",
                title: "佛系躺平型",
                icon: "fas fa-cloud",
                description: "人生信条：能躺绝不坐，能坐绝不站。心态平和，与世无争，享受慢生活。",
                traits: ["佛系", "躺平", "平和", "随遇而安"],
                color: "#64748b"
            },
            {
                type: "戏精",
                title: "表演艺术家型",
                icon: "fas fa-theater-masks",
                description: "人生如戏，全靠演技。善于表达，情感丰富，总能给生活增添戏剧性。",
                traits: ["戏剧性", "表达力强", "情感丰富", "有趣"],
                color: "#ef4444"
            },
            {
                type: "杠精",
                title: "批判思考型",
                icon: "fas fa-comment-dots",
                description: "善于发现问题，喜欢深入探讨。逻辑清晰，思维敏捷，是团队中的质量把关者。",
                traits: ["批判性", "逻辑强", "严谨", "爱思考"],
                color: "#475569"
            },
            {
                type: "社牛",
                title: "社交恐怖分子型",
                icon: "fas fa-users",
                description: "社交场合的王者，从不怯场。朋友遍天下，走到哪聊到哪，是人群中的气氛担当。",
                traits: ["外向", "自信", "善于交际", "领导力"],
                color: "#f97316"
            },
            {
                type: "社恐",
                title: "安静观察者型",
                icon: "fas fa-user-secret",
                description: "喜欢独处，享受安静。观察力敏锐，内心世界丰富，是很好的倾听者。",
                traits: ["内向", "安静", "观察力强", "专注"],
                color: "#6b7280"
            },
            {
                type: "吃货",
                title: "美食鉴赏家型",
                icon: "fas fa-utensils",
                description: "人生苦短，及时行乐。对美食有独到见解，总能发现隐藏的美味，是朋友的美食向导。",
                traits: ["热爱美食", "乐观", "享受生活", "分享欲强"],
                color: "#d97706"
            },
            {
                type: "夜猫子",
                title: "夜间思想家型",
                icon: "fas fa-moon",
                description: "夜晚灵感爆棚，思维活跃。喜欢在安静的黑夜中思考、创作，是夜间的思想者。",
                traits: ["夜间活跃", "创造力强", "独立思考", "灵感丰富"],
                color: "#1e40af"
            },
            {
                type: "早鸟",
                title: "清晨活力型",
                icon: "fas fa-sun",
                description: "一日之计在于晨。早起达人，充满活力，总能高效利用早上的黄金时间。",
                traits: ["早起", "高效", "自律", "积极"],
                color: "#fbbf24"
            },
            {
                type: "网瘾",
                title: "数字原住民型",
                icon: "fas fa-gamepad",
                description: "生长在数字时代，精通各种网络文化。信息获取快，适应能力强，是网络世界的原住民。",
                traits: ["网络精通", "适应力强", "信息敏感", "潮流跟随者"],
                color: "#7c3aed"
            },
            {
                type: "老干部",
                title: "传统稳重型",
                icon: "fas fa-book",
                description: "作风稳重，思想传统。重视规则和秩序，是团队中的稳定器和经验传承者。",
                traits: ["稳重", "传统", "守规则", "有责任感"],
                color: "#374151"
            },
            {
                type: "文艺",
                title: "艺术灵魂型",
                icon: "fas fa-palette",
                description: "拥有敏感的艺术灵魂，善于发现生活中的美。情感细腻，表达独特，是艺术的追求者。",
                traits: ["艺术感强", "情感细腻", "审美独特", "创造力强"],
                color: "#be185d"
            }
        ];

        // 全局状态
        let currentQuestionIndex = 0;
        let userAnswers = new Array(sbtiQuestions.length).fill(null);
        let selectedPersonality = null;

        // DOM元素
        const questionContainer = document.getElementById('questionContainer');
        const progressFill = document.getElementById('progressFill');
        const currentQuestionEl = document.getElementById('currentQuestion');
        const totalQuestionsEl = document.getElementById('totalQuestions');
        const prevBtn = document.getElementById('prevBtn');
        const nextBtn = document.getElementById('nextBtn');
        const submitBtn = document.getElementById('submitBtn');
        const resultModal = document.getElementById('resultModal');
        const modalBody = document.getElementById('modalBody');
        const closeModal = document.getElementById('closeModal');
        const shareBtn = document.getElementById('shareBtn');
        const retryBtn = document.getElementById('retryBtn');
        const resultsGrid = document.getElementById('resultsGrid');

        // 初始化
        function init() {
            totalQuestionsEl.textContent = sbtiQuestions.length;
            loadQuestion(currentQuestionIndex);
            updateProgress();
            updateNavigationButtons();
            generatePersonalityCards();
            setupEventListeners();
            generateFloatingCards();
        }

        // 生成浮动卡片
        function generateFloatingCards() {
            const floatingCards = document.querySelector('.floating-cards');
            if (!floatingCards) return;

            const cards = ['尤物', '吗喽', '死者', '草者', '卷王', '摆子'];
            const colors = ['#ec4899', '#f59e0b', '#6366f1', '#10b981', '#8b5cf6', '#64748b'];
            const icons = ['fa-crown', 'fa-paw', 'fa-brain', 'fa-leaf', 'fa-trophy', 'fa-cloud'];

            cards.forEach((card, index) => {
                const cardEl = document.createElement('div');
                cardEl.className = 'floating-card';
                cardEl.innerHTML = `
                    <i class="fas ${icons[index]}"></i>
                    <span>${card}</span>
                `;
                cardEl.style.cssText = `
                    position: absolute;
                    background: white;
                    color: ${colors[index]};
                    padding: 1rem;
                    border-radius: 12px;
                    box-shadow: 0 10px 20px rgba(0,0,0,0.1);
                    display: flex;
                    flex-direction: column;
                    align-items: center;
                    gap: 0.5rem;
                    width: 80px;
                    animation: float ${3 + index * 0.5}s ease-in-out infinite;
                    top: ${20 + index * 50}px;
                    left: ${30 + index * 40}px;
                `;
                floatingCards.appendChild(cardEl);
            });

            // 添加浮动动画
            const style = document.createElement('style');
            style.textContent = `
                @keyframes float {
                    0%, 100% { transform: translateY(0) rotate(${Math.random() * 10 - 5}deg); }
                    50% { transform: translateY(-20px) rotate(${Math.random() * 10 - 5}deg); }
                }
            `;
            document.head.appendChild(style);
        }

        // 加载问题
        function loadQuestion(index) {
            const question = sbtiQuestions[index];
            
            const optionsHTML = question.options.map((option, optIndex) => {
                const isSelected = userAnswers[index] === option.value;
                return `
                    <button class="option-btn ${isSelected ? 'selected' : ''}" 
                            data-value="${option.value}"
                            data-index="${optIndex}">
                        ${option.text}
                    </button>
                `;
            }).join('');

            questionContainer.innerHTML = `
                <h3 class="question-title">${question.id}. ${question.question}</h3>
                <div class="options-grid">
                    ${optionsHTML}
                </div>
            `;

            // 添加选项点击事件
            document.querySelectorAll('.option-btn').forEach(btn => {
                btn.addEventListener('click', () => {
                    const value = btn.dataset.value;
                    userAnswers[index] = value;
                    loadQuestion(index); // 重新加载以更新选中状态
                    updateNavigationButtons();
                });
            });

            currentQuestionEl.textContent = index + 1;
        }

        // 更新进度条
        function updateProgress() {
            const progress = ((currentQuestionIndex + 1) / sbtiQuestions.length) * 100;
            progressFill.style.width = `${progress}%`;
        }

        // 更新导航按钮状态
        function updateNavigationButtons() {
            prevBtn.disabled = currentQuestionIndex === 0;
            
            const hasAnswer = userAnswers[currentQuestionIndex] !== null;
            nextBtn.disabled = !hasAnswer;
            
            // 显示/隐藏提交按钮
            const isLastQuestion = currentQuestionIndex === sbtiQuestions.length - 1;
            submitBtn.style.display = isLastQuestion && hasAnswer ? 'flex' : 'none';
            nextBtn.style.display = isLastQuestion ? 'none' : 'flex';
        }

        // 生成人格类型卡片
        function generatePersonalityCards() {
            resultsGrid.innerHTML = personalityTypes.map(personality => {
                return `
                    <div class="personality-card" data-type="${personality.type}">
                        <div class="personality-icon" style="color: ${personality.color}">
                            <i class="${personality.icon}"></i>
                        </div>
                        <h3 class="personality-name">${personality.type}</h3>
                        <p class="personality-title">${personality.title}</p>
                        <p class="personality-desc">${personality.description}</p>
                    </div>
                `;
            }).join('');
        }

        // 计算测试结果
        function calculateResult() {
            // 统计每个维度的得分
            const scores = {
                E: 0, I: 0,  // 外向/内向
                S: 0, N: 0,  // 实感/直觉
                T: 0, F: 0,  // 思考/情感
                J: 0, P: 0   // 判断/感知
            };

            userAnswers.forEach(answer => {
                if (answer && scores.hasOwnProperty(answer)) {
                    scores[answer]++;
                }
            });

            // 确定主导人格类型（基于最高得分）
            let maxScore = 0;
            let dominantType = '';
            
            for (const [type, score] of Object.entries(scores)) {
                if (score > maxScore) {
                    maxScore = score;
                    dominantType = type;
                }
            }

            // 根据主导类型选择相应的人格类型
            const typeMapping = {
                'E': '社牛',      // 外向
                'I': '社恐',      // 内向
                'S': '吃货',      // 实感
                'N': '文艺',      // 直觉
                'T': '杠精',      // 思考
                'F': '戏精',      // 情感
                'J': '卷王',      // 判断
                'P': '摆子'       // 感知
            };

            const resultType = typeMapping[dominantType] || '尤物';
            selectedPersonality = personalityTypes.find(p => p.type === resultType) || personalityTypes[0];
            
            return selectedPersonality;
        }

        // 显示结果弹窗
        function showResult() {
            const personality = calculateResult();
            
            // 生成随机统计数据
            const similarUsers = Math.floor(Math.random() * 500000) + 100000;
            const accuracy = Math.floor(Math.random() * 10) + 90; // 90-99%
            const popularity = Math.floor(Math.random() * 30) + 70; // 70-99%

            modalBody.innerHTML = `
                <div class="result-content">
                    <div class="result-icon">
                        <i class="${personality.icon}"></i>
                    </div>
                    <h2 class="result-type">${personality.type}</h2>
                    <p class="result-title">${personality.title}</p>
                    <p class="result-description">${personality.description}</p>
                    
                    <div class="result-stats">
                        <div class="stat-item">
                            <span class="stat-label">相似用户</span>
                            <span class="stat-value">${similarUsers.toLocaleString()}</span>
                        </div>
                        <div class="stat-item">
                            <span class="stat-label">测试准确率</span>
                            <span class="stat-value">${accuracy}%</span>
                        </div>
                        <div class="stat-item">
                            <span class="stat-label">人格特质</span>
                            <span class="stat-value">${personality.traits.slice(0, 2).join(' · ')}</span>
                        </div>
                        <div class="stat-item">
                            <span class="stat-label">社交欢迎度</span>
                            <span class="stat-value">${popularity}%</span>
                        </div>
                    </div>
                </div>
            `;

            resultModal.style.display = 'flex';
            document.body.style.overflow = 'hidden';
        }

        // 设置事件监听器
        function setupEventListeners() {
            // 导航按钮
            prevBtn.addEventListener('click', () => {
                if (currentQuestionIndex > 0) {
                    currentQuestionIndex--;
                    loadQuestion(currentQuestionIndex);
                    updateProgress();
                    updateNavigationButtons();
                }
            });

            nextBtn.addEventListener('click', () => {
                if (currentQuestionIndex < sbtiQuestions.length - 1 && userAnswers[currentQuestionIndex] !== null) {
                    currentQuestionIndex++;
                    loadQuestion(currentQuestionIndex);
                    updateProgress();
                    updateNavigationButtons();
                }
            });

            submitBtn.addEventListener('click', showResult);

            // 弹窗控制
            closeModal.addEventListener('click', () => {
                resultModal.style.display = 'none';
                document.body.style.overflow = 'auto';
            });

            // 点击弹窗外部关闭
            resultModal.addEventListener('click', (e) => {
                if (e.target === resultModal) {
                    resultModal.style.display = 'none';
                    document.body.style.overflow = 'auto';
                }
            });

            // 分享按钮
            shareBtn.addEventListener('click', () => {
                if (selectedPersonality) {
                    const shareText = `我刚测了2026年最火的SBTI性格测试，结果是「${selectedPersonality.type} - ${selectedPersonality.title}」！你也来测测吧！`;
                    const shareUrl = window.location.href;
                    
                    if (navigator.share) {
                        navigator.share({
                            title: '我的SBTI测试结果',
                            text: shareText,
                            url: shareUrl
                        });
                    } else {
                        // 复制到剪贴板
                        navigator.clipboard.writeText(`${shareText} ${shareUrl}`).then(() => {
                            alert('结果已复制到剪贴板！快去分享给朋友吧~');
                        });
                    }
                }
            });

            // 重新测试按钮
            retryBtn.addEventListener('click', () => {
                currentQuestionIndex = 0;
                userAnswers = new Array(sbtiQuestions.length).fill(null);
                selectedPersonality = null;
                
                loadQuestion(currentQuestionIndex);
                updateProgress();
                updateNavigationButtons();
                
                resultModal.style.display = 'none';
                document.body.style.overflow = 'auto';
                
                // 滚动到测试区域
                document.getElementById('test').scrollIntoView({ behavior: 'smooth' });
            });

            // 主题切换
            const themeToggle = document.querySelector('.theme-toggle');
            themeToggle.addEventListener('click', () => {
                document.body.classList.toggle('dark-theme');
                const icon = themeToggle.querySelector('i');
                if (document.body.classList.contains('dark-theme')) {
                    icon.className = 'fas fa-sun';
                    // 可以在这里添加深色主题样式
                } else {
                    icon.className = 'fas fa-moon';
                }
            });

            // 导航链接平滑滚动
            document.querySelectorAll('.nav-links a').forEach(link => {
                link.addEventListener('click', (e) => {
                    e.preventDefault();
                    const targetId = link.getAttribute('href');
                    const targetSection = document.querySelector(targetId);
                    if (targetSection) {
                        targetSection.scrollIntoView({ behavior: 'smooth' });
                    }
                });
            });
        }

        // 页面加载完成后初始化
        document.addEventListener('DOMContentLoaded', init);
    </script>
</body>
</html>
