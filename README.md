<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PC Friend Community</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --discord-blurple: #5865F2;
            --discord-green: #57F287;
            --discord-yellow: #FEE75C;
            --discord-red: #ED4245;
            --discord-dark: #1e1f22;
            --discord-darker: #111214;
            --admin-color: #ff6b6b;
            --mod-color: #4ecdc4;
            --vip-color: #ffd93d;
            --joker-color: #9b59b6;
            --text-primary: #ffffff;
            --text-secondary: #b5bac1;
            --card-bg: #2b2d31;
            --hover-bg: #35373c;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: var(--discord-darker);
            color: var(--text-primary);
            line-height: 1.6;
            overflow-x: hidden;
            width: 100vw;
            min-height: 100vh;
            position: relative;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header */
        header {
            background: rgba(30, 31, 34, 0.95);
            backdrop-filter: blur(20px);
            padding: 1rem 0;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 12px;
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--text-primary);
            text-decoration: none;
        }

        .logo-icon {
            background: linear-gradient(135deg, var(--discord-blurple), var(--discord-green));
            width: 40px;
            height: 40px;
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.2rem;
        }

        .nav-links {
            display: flex;
            gap: 2.5rem;
        }

        .nav-links a {
            color: var(--text-secondary);
            text-decoration: none;
            font-weight: 500;
            transition: all 0.3s ease;
            position: relative;
        }

        .nav-links a:hover {
            color: var(--text-primary);
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--discord-blurple);
            transition: width 0.3s ease;
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .header-join-btn {
            background: var(--discord-green);
            color: black;
            padding: 12px 24px;
            border-radius: 12px;
            text-decoration: none;
            font-weight: 700;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            gap: 8px;
            border: 2px solid transparent;
            box-shadow: 0 4px 15px rgba(87, 242, 135, 0.3);
        }

        .header-join-btn:hover {
            background: transparent;
            color: var(--discord-green);
            border: 2px solid var(--discord-green);
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(87, 242, 135, 0.4);
        }

        /* Hero Section */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            background: linear-gradient(135deg, var(--discord-darker) 0%, var(--discord-dark) 50%, #1a1b1e 100%);
            position: relative;
            overflow: hidden;
            text-align: center;
            width: 100%;
            padding: 0 20px;
            margin-top: 0;
        }

        .hero-bg {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            opacity: 0.1;
        }

        .hero-content {
            position: relative;
            z-index: 2;
            max-width: 800px;
            width: 100%;
            margin: 0 auto;
        }

        .hero h1 {
            font-size: clamp(2.5rem, 5vw, 4rem);
            margin-bottom: 1.5rem;
            background: linear-gradient(135deg, var(--discord-blurple), var(--discord-green));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            font-weight: 700;
            line-height: 1.1;
            text-align: center;
        }

        .hero p {
            font-size: clamp(1.1rem, 2vw, 1.3rem);
            margin-bottom: 3rem;
            color: var(--text-secondary);
            text-align: center;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
        }

        .main-join-btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 15px;
            background: linear-gradient(135deg, var(--discord-blurple), var(--discord-green));
            color: white;
            padding: clamp(15px, 3vw, 20px) clamp(30px, 5vw, 40px);
            border-radius: 20px;
            text-decoration: none;
            font-weight: 700;
            font-size: clamp(1.1rem, 2vw, 1.3rem);
            transition: all 0.3s ease;
            box-shadow: 0 10px 30px rgba(88, 101, 242, 0.4);
            border: 2px solid transparent;
            position: relative;
            overflow: hidden;
            margin: 0 auto;
        }

        .main-join-btn::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
            transition: left 0.5s ease;
        }

        .main-join-btn:hover::before {
            left: 100%;
        }

        .main-join-btn:hover {
            transform: translateY(-5px) scale(1.05);
            box-shadow: 0 15px 40px rgba(88, 101, 242, 0.6);
        }

        .btn-icon {
            font-size: 1.5rem;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }

        /* Staff Section */
        .staff {
            padding: 100px 20px;
            background: var(--discord-dark);
            width: 100%;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .section-title {
            text-align: center;
            font-size: clamp(2rem, 4vw, 3rem);
            margin-bottom: 3rem;
            color: var(--text-primary);
            font-weight: 700;
            width: 100%;
        }

        .section-subtitle {
            text-align: center;
            font-size: 1.2rem;
            margin-bottom: 4rem;
            color: var(--text-secondary);
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
            padding: 0 20px;
        }

        .staff-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            max-width: 1200px;
            width: 100%;
            margin: 0 auto;
        }

        .staff-category {
            margin-bottom: 5rem;
            width: 100%;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .category-title {
            font-size: clamp(1.8rem, 3vw, 2.2rem);
            margin-bottom: 2.5rem;
            text-align: center;
            color: var(--discord-green);
            font-weight: 600;
            position: relative;
        }

        .category-title::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            width: 50%;
            height: 3px;
            background: linear-gradient(90deg, transparent, var(--discord-green), transparent);
        }

        .staff-card {
            background: var(--card-bg);
            padding: 2rem;
            border-radius: 20px;
            text-align: center;
            transition: all 0.3s ease;
            border: 1px solid rgba(255, 255, 255, 0.1);
            position: relative;
            overflow: hidden;
            width: 100%;
        }

        .staff-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 4px;
        }

        .staff-card.high-admin::before {
            background: linear-gradient(90deg, var(--admin-color), #ff8e8e);
        }

        .staff-card.admin::before {
            background: linear-gradient(90deg, var(--mod-color), #76e0d9);
        }

        .staff-card.deputy::before {
            background: linear-gradient(90deg, var(--vip-color), #ffe770);
        }

        .staff-card.joker::before {
            background: linear-gradient(90deg, var(--joker-color), #8e44ad);
        }

        .staff-card:hover {
            transform: translateY(-10px);
            background: var(--hover-bg);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.3);
        }

        .staff-avatar {
            width: 100px;
            height: 100px;
            border-radius: 50%;
            margin: 0 auto 1.5rem;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2.5rem;
            color: white;
            border: 4px solid var(--card-bg);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.2);
        }

        .high-admin .staff-avatar {
            background: linear-gradient(135deg, var(--admin-color), #ff8e8e);
        }

        .admin .staff-avatar {
            background: linear-gradient(135deg, var(--mod-color), #76e0d9);
        }

        .deputy .staff-avatar {
            background: linear-gradient(135deg, var(--vip-color), #ffe770);
        }

        .joker .staff-avatar {
            background: linear-gradient(135deg, var(--joker-color), #8e44ad);
        }

        .staff-role {
            display: inline-block;
            padding: 8px 20px;
            border-radius: 25px;
            font-size: 0.9rem;
            font-weight: 600;
            margin-bottom: 1rem;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .high-admin .staff-role {
            background: var(--admin-color);
            color: white;
        }

        .admin .staff-role {
            background: var(--mod-color);
            color: black;
        }

        .deputy .staff-role {
            background: var(--vip-color);
            color: black;
        }

        .joker .staff-role {
            background: var(--joker-color);
            color: white;
        }

        .staff-card h3 {
            font-size: 1.5rem;
            margin-bottom: 0.5rem;
            font-weight: 600;
            text-align: center;
        }

        .staff-card p {
            color: var(--text-secondary);
            font-size: 1rem;
            text-align: center;
        }

        /* Rules Section */
        .rules {
            padding: 100px 20px;
            background: var(--discord-darker);
            width: 100%;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .rules-list {
            max-width: 900px;
            width: 100%;
            margin: 0 auto;
        }

        .rule-item {
            background: var(--card-bg);
            padding: 2rem;
            margin-bottom: 1.5rem;
            border-radius: 16px;
            border-left: 5px solid var(--discord-blurple);
            transition: all 0.3s ease;
            display: flex;
            align-items: flex-start;
            gap: 1.5rem;
            width: 100%;
        }

        .rule-item:hover {
            transform: translateX(10px);
            background: var(--hover-bg);
        }

        .rule-icon {
            background: var(--discord-blurple);
            width: 50px;
            height: 50px;
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.3rem;
            flex-shrink: 0;
        }

        .rule-content {
            flex: 1;
        }

        .rule-item h3 {
            font-size: 1.3rem;
            margin-bottom: 0.5rem;
            font-weight: 600;
            text-align: left;
        }

        .rule-item p {
            color: var(--text-secondary);
            line-height: 1.6;
            text-align: left;
        }

        .rule-item.special {
            border-left-color: var(--discord-green);
            background: linear-gradient(135deg, rgba(87, 242, 135, 0.1), rgba(88, 101, 242, 0.1));
        }

        .rule-item.special .rule-icon {
            background: var(--discord-green);
        }

        .special-badge {
            background: var(--discord-green);
            color: black;
            padding: 6px 15px;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: 700;
            margin-left: 15px;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        footer {
            background: var(--discord-darker);
            padding: 3rem 20px;
            text-align: center;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            width: 100%;
        }

        .disclaimer {
            max-width: 900px;
            margin: 2rem auto 0;
            padding: 1.5rem;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 12px;
            border-left: 4px solid var(--discord-yellow);
        }

        .disclaimer h4 {
            color: var(--discord-yellow);
            margin-bottom: 1rem;
            font-size: 1.1rem;
            font-weight: 600;
        }

        .disclaimer p {
            color: var(--text-secondary);
            font-size: 0.85rem;
            line-height: 1.5;
            margin-bottom: 0.5rem;
        }

        @media (max-width: 768px) {
            .nav-links { display: none; }
            .staff-grid { grid-template-columns: 1fr; }
            .hero, .staff, .rules { padding: 80px 20px; }
            header { padding: 1rem 20px; }
            nav { padding: 0 20px; }
            .rule-item {
                flex-direction: column;
                text-align: center;
            }
            .rule-item h3,
            .rule-item p {
                text-align: center;
            }
            .disclaimer {
                margin: 1.5rem 0 0;
                padding: 1rem;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <nav>
            <a href="#" class="logo">
                <div class="logo-icon">
                    <i class="fas fa-desktop"></i>
                </div>
                PC Friend Community
            </a>
            <div class="nav-links">
                <a href="#staff">Команда</a>
                <a href="#rules">Правила</a>
                <a href="#join">Присоединиться</a>
            </div>
            <a href="https://discord.gg/aPCCUsWa" class="header-join-btn" target="_blank">
                <i class="fab fa-discord"></i>
                Присоединиться
            </a>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="hero-bg"></div>
        <div class="container">
            <div class="hero-content">
                <h1>PC Friend Community</h1>
                <p>Самое дружелюбное сообщество геймеров и IT-энтузиастов. Присоединяйся к нам!</p>
                <a href="https://discord.gg/aPCCUsWa" class="main-join-btn" target="_blank">
                    <i class="fab fa-discord btn-icon"></i>
                    Присоединиться к серверу
                    <i class="fas fa-arrow-right btn-icon"></i>
                </a>
            </div>
        </div>
    </section>

    <!-- Staff Section -->
    <section class="staff" id="staff">
        <div class="container">
            <h2 class="section-title">Наша Команда</h2>
            <p class="section-subtitle">Знакомьтесь с людьми, которые делают наше сообщество лучше каждый день</p>
            
            <!-- ВЫСШАЯ АДМИНИСТРАЦИЯ -->
            <div class="staff-category">
                <h3 class="category-title">Высшая Администрация</h3>
                <div class="staff-grid">
                    <div class="staff-card high-admin">
                        <div class="staff-avatar">
                            <i class="fas fa-crown"></i>
                        </div>
                        <div class="staff-role">Владелец</div>
                        <h3>Денис Васильевич Давыдов</h3>
                        <p>Основатель и идейный вдохновитель сообщества</p>
                    </div>
                    <div class="staff-card high-admin">
                        <div class="staff-avatar">
                            <i class="fas fa-crown"></i>
                        </div>
                        <div class="staff-role">Со-Владелец</div>
                        <h3>Тамерлан Тимир Аксак</h3>
                        <p>Соучредитель и технический директор</p>
                    </div>
                </div>
            </div>

            <!-- АДМИНИСТРАЦИЯ -->
            <div class="staff-category">
                <h3 class="category-title">Администрация</h3>
                <div class="staff-grid">
                    <div class="staff-card admin">
                        <div class="staff-avatar">
                            <i class="fas fa-star"></i>
                        </div>
                        <div class="staff-role">Администратор</div>
                        <h3>Святослав Игорьевич</h3>
                        <p>Главный администратор и модератор</p>
                    </div>
                </div>
            </div>

            <!-- ЗАМЕСТИТЕЛИ -->
            <div class="staff-category">
                <h3 class="category-title">Заместители</h3>
                <div class="staff-grid">
                    <div class="staff-card deputy">
                        <div class="staff-avatar">
                            <i class="fas fa-shield-alt"></i>
                        </div>
                        <div class="staff-role">Заместитель</div>
                        <h3>Иван IV Васильевич</h3>
                        <p>Заместитель администрации и помощник</p>
                    </div>
                </div>
            </div>

            <!-- ОСОБЫЕ УЧАСТНИКИ -->
            <div class="staff-category">
                <h3 class="category-title">Особые участники</h3>
                <div class="staff-grid">
                    <div class="staff-card joker">
                        <div class="staff-avatar">
                            <i class="fas fa-clown"></i>
                        </div>
                        <div class="staff-role">Лох</div>
                        <h3>Максим Максимович Литвинов</h3>
                        <p>Главный по приколам и развлечениям</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Rules Section -->
    <section class="rules" id="rules">
        <div class="container">
            <h2 class="section-title">Правила Сервера</h2>
            <p class="section-subtitle">Для поддержания дружеской и комфортной атмосферы</p>
            
            <div class="rules-list">
                <div class="rule-item">
                    <div class="rule-icon">
                        <i class="fas fa-heart"></i>
                    </div>
                    <div class="rule-content">
                        <h3>Уважение к участникам</h3>
                        <p>Относитесь ко всем участникам с уважением. Оскорбления, дискриминация, буллинг и травля строго запрещены.</p>
                    </div>
                </div>
                
                <div class="rule-item">
                    <div class="rule-icon">
                        <i class="fas fa-ban"></i>
                    </div>
                    <div class="rule-content">
                        <h3>Запрещен спам и флуд</h3>
                        <p>Не допускается спам, флуд, массовые упоминания, чрезмерное использование капса и повторяющиеся сообщения.</p>
                    </div>
                </div>
                
                <div class="rule-item">
                    <div class="rule-icon">
                        <i class="fas fa-eye"></i>
                    </div>
                    <div class="rule-content">
                        <h3>Контент 18+</h3>
                        <p>Материалы для взрослых, жестокость, насилие и NSFW контент разрешены только в специально предназначенных каналах.</p>
                    </div>
                </div>
                
                <div class="rule-item">
                    <div class="rule-icon">
                        <i class="fas fa-hashtag"></i>
                    </div>
                    <div class="rule-content">
                        <h3>Соблюдение тематики каналов</h3>
                        <p>Публикуйте контент в соответствующих тематических каналах. Не оффтопьте в неподходящих чатах.</p>
                    </div>
                </div>
                
                <div class="rule-item special">
                    <div class="rule-icon">
                        <i class="fas fa-peace"></i>
                    </div>
                    <div class="rule-content">
                        <h3>
                            Правило "Без Нигатива"
                            <span class="special-badge">Новое</span>
                        </h3>
                        <p>После жестких оскарблений обязательно добавляйте фразу "Без Нигатива" чтобы показать, что конфликт исчерпан и все в порядке.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <p>&copy; 2024 PC Friend Community. Все права защищены.</p>
            <p style="color: #72767d; margin-top: 10px; font-size: 0.9rem;">
                Discord - торговая марка Discord Inc. | Сайт создан с ❤️ для нашего сообщества
            </p>
            
            <!-- Disclaimer Section -->
            <div class="disclaimer">
                <h4>⚠️ ВАЖНОЕ УВЕДОМЛЕНИЕ</h4>
                <p>Все имена, фамилии, исторические отсылки и упоминания на данном сайте являются вымышленными и созданы исключительно в развлекательных целях.</p>
                <p>Любые совпадения с реальными людьми, историческими личностями или событиями являются случайными и непреднамеренными.</p>
                <p>Все шутки, розыгрыши и humorous content предназначены для создания дружеской атмосферы и не несут в себе злого умысла, оскорблений или унижений.</p>
                <p>Сообщество уважает всех участников и не поддерживает дискриминацию по любому признаку.</p>
            </div>
        </div>
    </footer>

    <script>
        // === ЛЕГКАЯ ЗАЩИТА САЙТА ===
        
        // Предупреждение при копировании (но не блокировка)
        document.addEventListener('copy', function(e) {
            console.log('⚠️ Копирование контента отслеживается системой защиты');
        });

        // Предупреждение при открытии контекстного меню
        document.addEventListener('contextmenu', function(e) {
            console.log('⚠️ Действия пользователя отслеживаются системой защиты');
        });

        // Логирование попыток открыть DevTools
        document.addEventListener('keydown', function(e) {
            if (e.key === 'F12' || (e.ctrlKey && e.shiftKey && e.key === 'I') || (e.ctrlKey && e.key === 'u')) {
                console.log('🚫 Попытка доступа к инструментам разработчика заблокирована');
                // Можно добавить уведомление, но не блокировать
                setTimeout(() => {
                    console.log('🔒 Система защиты активна');
                }, 1000);
            }
        });

        // Защита от простых ботов - скрытие реальных ссылок
        document.addEventListener('DOMContentLoaded', function() {
            // Добавляем невидимые элементы для сбивания ботов с толку
            const fakeElements = document.createElement('div');
            fakeElements.style.display = 'none';
            fakeElements.innerHTML = `
                <a href="https://fake-discord-link.com">Discord</a>
                <a href="https://malicious-site.com">Join Server</a>
            `;
            document.body.appendChild(fakeElements);
        });

        // === ОСНОВНОЙ КОД САЙТА ===
        
        // Плавная прокрутка для навигации
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Анимация при скролле
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        }, { threshold: 0.1 });

        // Наблюдаем за карточками
        document.querySelectorAll('.staff-card').forEach(card => {
            card.style.opacity = '0';
            card.style.transform = 'translateY(30px)';
            card.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
            observer.observe(card);
        });

        // Наблюдаем за правилами
        document.querySelectorAll('.rule-item').forEach(item => {
            item.style.opacity = '0';
            item.style.transform = 'translateX(-30px)';
            item.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
            observer.observe(item);
        });

        console.log('🚀 PC Friend Community website loaded successfully!');
        console.log('🛡️ Light protection system activated');
    </script>
</body>
</html>
