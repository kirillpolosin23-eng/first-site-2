<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ПФК ЦСКА — Официальный сайт</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Arial', sans-serif;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            background-color: #f4f4f4;
            color: #333;
            line-height: 1.6;
            background-image: radial-gradient(circle, rgba(0,51,102,0.03) 1px, transparent 1px);
            background-size: 20px 20px;
        }

        header {
            background-color: #003366;
            color: white;
            padding: 30px 0;
            text-align: center;
            border-bottom: 5px solid #cc0000;
            position: relative;
            overflow: hidden;
        }

        header::before,
        header::after {
            content: "❀ ❁ ✿";
            position: absolute;
            font-size: 2rem;
            color: rgba(255, 255, 255, 0.2);
            letter-spacing: 15px;
        }

        header::before { top: 10px; left: 20px; }
        header::after { bottom: 10px; right: 20px; }

        header h1 {
            font-size: 2.5rem;
            letter-spacing: 2px;
        }

        header p {
            font-size: 1.1rem;
            opacity: 0.9;
        }

        nav {
            background-color: #cc0000;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        nav ul {
            list-style: none;
            display: flex;
            justify-content: center;
            padding: 10px;
            flex-wrap: wrap;
        }

        nav ul li { margin: 5px 15px; }

        nav ul li a {
            color: white;
            text-decoration: none;
            font-weight: bold;
            text-transform: uppercase;
            font-size: 0.9rem;
            transition: opacity 0.3s;
            padding: 5px 10px;
            border-radius: 4px;
        }

        nav ul li a:hover { background-color: rgba(255,255,255,0.2); }

        main {
            max-width: 1100px;
            margin: 30px auto;
            padding: 0 20px;
        }

        section { scroll-margin-top: 70px; }

        h2 {
            color: #003366;
            margin-bottom: 15px;
            border-left: 5px solid #cc0000;
            padding-left: 10px;
        }

        /* Матчи и билеты */
        .matches-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .match-card {
            background: white;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
            border-top: 4px solid #cc0000;
            position: relative;
        }

        .match-date {
            font-size: 0.85rem;
            color: #777;
            margin-bottom: 5px;
        }

        .match-teams {
            font-size: 1.3rem;
            font-weight: bold;
            color: #003366;
            margin-bottom: 10px;
        }

        .match-tournament {
            font-size: 0.9rem;
            color: #cc0000;
            margin-bottom: 10px;
            font-weight: bold;
        }

        /* Форма покупки билетов */
        .ticket-form {
            background: white;
            padding: 25px;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
            max-width: 600px;
            margin-bottom: 40px;
        }

        .ticket-form label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
            color: #003366;
        }

        .ticket-form select,
        .ticket-form input {
            width: 100%;
            padding: 10px;
            margin-bottom: 15px;
            border: 1px solid #ccc;
            border-radius: 4px;
            font-family: inherit;
        }

        .btn {
            display: inline-block;
            padding: 10px 20px;
            background-color: #003366;
            color: white;
            text-decoration: none;
            border-radius: 4px;
            font-size: 0.95rem;
            border: none;
            cursor: pointer;
            transition: background-color 0.3s;
        }

        .btn:hover { background-color: #cc0000; }

        #ticket-message {
            margin-top: 15px;
            color: #008000;
            font-weight: bold;
            display: none;
        }

        /* Остальные стили (новости, состав, результаты, подвал) */
        .news-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-bottom: 40px;
        }

        .news-card {
            background: white;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
            border-top: 4px solid #003366;
            position: relative;
        }

        .news-card::after {
            content: "✿";
            position: absolute;
            top: 10px; right: 15px;
            font-size: 1.2rem;
            color: #cc0000;
            opacity: 0.4;
        }

        .news-card h3 { color: #cc0000; margin-bottom: 10px; }
        .news-date { font-size: 0.85rem; color: #777; margin-bottom: 10px; }

        table {
            width: 100%;
            border-collapse: collapse;
            background: white;
            margin-bottom: 40px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        th, td {
            padding: 12px 15px;
            text-align: left;
            border-bottom: 1px solid #ddd;
        }

        th { background-color: #003366; color: white; text-transform: uppercase; font-size: 0.9rem; }
        tr:hover { background-color: #f9f9f9; }

        .squad-list {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            list-style: none;
            margin-bottom: 40px;
        }

        .squad-list li {
            background: white;
            padding: 10px 20px;
            border-radius: 5px;
            border-left: 4px solid #cc0000;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
        }

        .squad-list li span { font-weight: bold; color: #003366; margin-right: 5px; }

        .contact-form {
            background: white;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
            max-width: 500px;
            margin-bottom: 30px;
        }

        .contact-form input, .contact-form textarea {
            width: 100%;
            padding: 10px;
            margin-bottom: 10px;
            border: 1px solid #ccc;
            border-radius: 4px;
            font-family: inherit;
        }

        #form-message { margin-top: 10px; color: #008000; font-weight: bold; display: none; }

        .up-btn {
            position: fixed;
            bottom: 20px; right: 20px;
            background-color: #cc0000;
            color: white;
            border: none;
            padding: 12px 16px;
            border-radius: 50%;
            cursor: pointer;
            font-size: 1.2rem;
            box-shadow: 0 2px 8px rgba(0,0,0,0.3);
            text-decoration: none;
            z-index: 200;
        }

        .up-btn:hover { background-color: #003366; }

        footer {
            background-color: #003366;
            color: white;
            text-align: center;
            padding: 25px;
            margin-top: 40px;
            border-top: 5px solid #cc0000;
        }

        footer::before {
            content: "❀ ❁ ✿ ❀";
            display: block;
            font-size: 1.2rem;
            color: rgba(255, 255, 255, 0.3);
            margin-bottom: 10px;
            letter-spacing: 10px;
        }
    </style>
</head>
<body>

    <header>
        <h1>ПФК ЦСКА</h1>
        <p>Москва · Основан в 1911 году</p>
    </header>

    <nav>
        <ul>
            <li><a href="#matches">Билеты и матчи</a></li>
            <li><a href="#news">Новости</a></li>
            <li><a href="#squad">Состав</a></li>
            <li><a href="#results">Результаты</a></li>
            <li><a href="#contacts">Контакты</a></li>
        </ul>
    </nav>

    <main>
        <!-- НОВЫЙ РАЗДЕЛ: Матчи и билеты -->
        <section id="matches">
            <h2>Предстоящие матчи</h2>
            <div class="matches-grid">
                <div class="match-card">
                    <p class="match-date">18 мая 2024, 19:00</p>
                    <p class="match-tournament">РПЛ · Тур 28</p>
                    <p class="match-teams">ЦСКА — Локомотив</p>
                    <p>Стадион: «ВЭБ Арена»</p>
                </div>
                <div class="match-card">
                    <p class="match-date">25 мая 2024, 16:30</p>
                    <p class="match-tournament">РПЛ · Тур 29</p>
                    <p class="match-teams">ЦСКА — Краснодар</p>
                    <p>Стадион: «ВЭБ Арена»</p>
                </div>
                <div class="match-card">
                    <p class="match-date">1 июня 2024, 18:00</p>
                    <p class="match-tournament">Кубок России · Финал</p>
                    <p class="match-teams">ЦСКА — Зенит</p>
                    <p>Стадион: «Лужники»</p>
                </div>
            </div>

            <h2>Купить билеты</h2>
            <form class="ticket-form" id="buy-form">
                <label for="match">Выберите матч:</label>
                <select id="match" required>
                    <option value="">— Выберите матч —</option>
                    <option value="1">18 мая · ЦСКА — Локомотив (1500 ₽)</option>
                    <option value="2">25 мая · ЦСКА — Краснодар (1800 ₽)</option>
                    <option value="3">1 июня · ЦСКА — Зенит (2500 ₽)</option>
                </select>

                <label for="sector">Сектор:</label>
                <select id="sector" required>
                    <option value="">— Выберите сектор —</option>
                    <option value="A">Сектор A (Центральный)</option>
                    <option value="B">Сектор B (Боковой)</option>
                    <option value="C">Сектор C (За воротами)</option>
                </select>

                <label for="count">Количество билетов:</label>
                <input type="number" id="count" min="1" max="10" value="1" required>

                <button type="submit" class="btn">Купить билеты</button>
                <p id="ticket-message"></p>
            </form>
        </section>

        <!-- Новости -->
        <section id="news">
            <h2>Последние новости</h2>
            <div class="news-grid">
                <article class="news-card">
                    <p class="news-date">12 мая 2024</p>
                    <h3>Победа в дерби!</h3>
                    <p>ЦСКА обыграл «Спартак» со счётом 2:1 в захватывающем матче на «ВЭБ Арене».</p>
                    <button class="btn" onclick="alert('ЦСКА 2:1 Спартак. Голы: Чалов (34), Обляков (67).')">Читать далее</button>
                </article>
                <article class="news-card">
                    <p class="news-date">8 мая 2024</p>
                    <h3>Новый контракт</h3>
                    <p>Клуб продлил соглашение с полузащитником Максимом Мухиным до 2026 года.</p>
                    <button class="btn" onclick="alert('Максим Мухин подписал контракт до 2026 года.')">Читать далее</button>
                </article>
                <article class="news-card">
                    <p class="news-date">5 мая 2024</p>
                    <h3>Тренировка перед матчем</h3>
                    <p>Команда провела открытую тренировку на базе в Ватутинках.</p>
                    <button class="btn" onclick="alert('Игроки пообщались с болельщиками и раздали автографы.')">Читать далее</button>
                </article>
            </div>
        </section>

        <!-- Состав -->
        <section id="squad">
            <h2>Основной состав</h2>
            <ul class="squad-list">
                <li><span>#1</span> Игорь Акинфеев (Вратарь)</li>
                <li><span>#2</span> Кирилл Набабкин (Защитник)</li>
                <li><span>#3</span> Илья Агапов (Защитник)</li>
                <li><span>#7</span> Матвей Кисляк (Полузащитник)</li>
                <li><span>#10</span> Иван Обляков (Полузащитник)</li>
                <li><span>#9</span> Фёдор Чалов (Нападающий)</li>
                <li><span>#11</span> Тамерлан Мусаев (Нападающий)</li>
            </ul>
        </section>

        <!-- Результаты -->
        <section id="results">
            <h2>Последние результаты</h2>
            <table>
                <thead>
                    <tr>
                        <th>Дата</th>
                        <th>Турнир</th>
                        <th>Соперник</th>
                        <th>Счёт</th>
                    </tr>
                </thead>
                <tbody>
                    <tr><td>12.05.2024</td><td>РПЛ</td><td>Спартак</td><td>2:1 (В)</td></tr>
                    <tr><td>05.05.2024</td><td>РПЛ</td><td>Зенит</td><td>1:1 (Н)</td></tr>
                    <tr><td>28.04.2024</td><td>Кубок России</td><td>Ростов</td><td>3:0 (В)</td></tr>
                    <tr><td>21.04.2024</td><td>РПЛ</td><td>Динамо</td><td>0:2 (П)</td></tr>
                </tbody>
            </table>
        </section>

        <!-- Контакты -->
        <section id="contacts">
            <h2>Контакты</h2>
            <p>Стадион: «ВЭБ Арена», Москва, ул. 3-я Песчаная, д. 2А</p>
            <p>Телефон: +7 (495) 000-00-00</p>
            <p>Email: info@cskа.ru</p>

            <form class="contact-form" onsubmit="event.preventDefault(); document.getElementById('form-message').style.display = 'block'; this.reset();">
                <input type="text" placeholder="Ваше имя" required>
                <input type="email" placeholder="Ваш email" required>
                <textarea placeholder="Ваше сообщение" required></textarea>
                <button type="submit" class="btn">Отправить сообщение</button>
                <p id="form-message">Спасибо! Ваше сообщение отправлено.</p>
            </form>
        </section>
    </main>

    <a href="#" class="up-btn" title="Наверх">↑</a>

    <footer>
        <p>&copy; 2024 ПФК ЦСКА. Все права защищены.</p>
    </footer>

    <script>
        // Логика покупки билетов
        const form = document.getElementById('buy-form');
        const msg = document.getElementById('ticket-message');

        const prices = {
            '1': 1500,
            '2': 1800,
            '3': 2500
        };

        const matchNames = {
            '1': 'ЦСКА — Локомотив (18 мая)',
            '2': 'ЦСКА — Краснодар (25 мая)',
            '3': 'ЦСКА — Зенит (1 июня)'
        };

        form.addEventListener('submit', function(e) {
            e.preventDefault();

            const match = document.getElementById('match').value;
            const sector = document.getElementById('sector').value;
            const count = parseInt(document.getElementById('count').value);

            if (!match || !sector) {
                alert('Пожалуйста, выберите матч и сектор.');
                return;
            }

            const total = prices[match] * count;

            msg.style.display = 'block';
            msg.innerHTML = `✅ Билеты успешно забронированы!<br>
                             Матч: ${matchNames[match]}<br>
                             Сектор: ${sector}<br>
                             Количество билетов: ${count}<br>
                             Итого к оплате: <b>${total} ₽</b>`;

            form.reset();
        });
    </script>
</body>
</html>
