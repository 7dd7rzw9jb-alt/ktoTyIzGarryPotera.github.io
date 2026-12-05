<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Тест: Кто ты из Гарри Поттера? (Живая версия)</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            background-color: #1a1a1a;
            background-image: url('https://www.transparenttextures.com/patterns/stardust.png');
            font-family: 'Georgia', serif;
            color: #d4af37;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        .container {
            background-color: #f3e5ab;
            background-image: url('https://www.transparenttextures.com/patterns/aged-paper.png');
            width: 90%;
            max-width: 700px;
            padding: 30px;
            border-radius: 5px;
            box-shadow: 0 0 30px rgba(0,0,0,0.9);
            border: 4px double #5c4033;
            text-align: center;
        }

        h1 {
            font-size: 1.8em;
            margin-bottom: 20px;
            text-transform: uppercase;
            color: #740001;
            border-bottom: 2px solid #740001;
            padding-bottom: 10px;
        }

        .progress-bar {
            width: 100%;
            height: 10px;
            background-color: #ddd;
            margin-bottom: 20px;
            border-radius: 5px;
        }

        .progress-fill {
            height: 100%;
            background-color: #740001;
            width: 0%;
            transition: width 0.3s ease;
            border-radius: 5px;
        }

        .question-block {
            font-size: 1.3em;
            margin-bottom: 25px;
            color: #2c2c2c;
            min-height: 60px;
            font-weight: bold;
        }

        /* Контейнер для кнопок - гибкий */
        .options {
            display: flex;
            flex-direction: column;
            gap: 10px;
            align-items: center; /* Центрируем, если кнопок мало */
        }

        .options button {
            width: 100%;
            max-width: 500px; /* Ограничение ширины для красоты */
            padding: 15px;
            background: transparent;
            border: 2px solid #5c4033;
            color: #2c2c2c;
            font-family: 'Georgia', serif;
            font-size: 1.05em;
            cursor: pointer;
            transition: all 0.2s;
            text-align: center; /* Текст по центру */
            border-radius: 4px;
        }

        .options button:hover {
            background-color: #5c4033;
            color: #f3e5ab;
            transform: scale(1.02);
            box-shadow: 0 4px 8px rgba(0,0,0,0.2);
        }

        /* Специальный стиль для кнопок "Да/Нет" или коротких */
        .options.two-cols {
            flex-direction: row;
            justify-content: center;
            gap: 20px;
        }
        .options.two-cols button {
            width: 45%;
        }

        #result {
            display: none;
            animation: fadeIn 1s;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .character-img {
            width: 220px;
            height: 220px;
            object-fit: cover;
            border-radius: 50%;
            border: 5px solid #740001;
            outline: 2px solid #d4af37;
            margin: 20px auto;
            display: block;
            box-shadow: 0 0 20px rgba(0,0,0,0.5);
            background-color: #2c2c2c;
        }

        .character-name {
            font-size: 2em;
            font-weight: bold;
            color: #740001;
            margin: 10px 0;
        }

        .character-desc {
            font-style: italic;
            font-size: 1.1em;
            color: #333;
            line-height: 1.5;
            margin-bottom: 20px;
        }

        .restart-btn {
            margin-top: 20px;
            padding: 12px 25px;
            background: #740001;
            color: white;
            border: none;
            cursor: pointer;
            font-size: 1.1em;
            font-family: 'Georgia', serif;
        }

        .restart-btn:hover { background: #5c0001; }
    </style>
</head>
<body>

<div class="container">
    <div style="font-size: 40px; margin-bottom: 10px;">⚡🦉⚡</div>
    <h1>Кто ты в мире магии?</h1>

    <div class="progress-bar"><div class="progress-fill" id="progress"></div></div>

    <div id="quiz">
        <div class="question-block" id="question-text">Загрузка...</div>
        <div class="options" id="options-container"></div>
    </div>

    <div id="result">
        <img src="" alt="Персонаж" class="character-img" id="char-img">
        <div class="character-name" id="char-name"></div>
        <p class="character-desc" id="char-desc"></p>
        <button class="restart-btn" onclick="location.reload()">Пройти заново</button>
    </div>
</div>

<script>
    /* =====================================================
       ПЕРСОНАЖИ (12 штук)
       ===================================================== */
    const characters = {
        harry: { name: "Гарри Поттер", desc: "Храбрый лидер. Твоя сила — в любви и решимости.", house: "GRYFFINDOR", emoji: "⚡", colors: ["#9e0001", "#5c0001"], sources: ["img/harry.jpg"] },
        ron: { name: "Рон Уизли", desc: "Верный друг с юмором. Семья и преданность — всё.", house: "GRYFFINDOR", emoji: "🐀", colors: ["#9e0001", "#5c0001"], sources: ["img/ron.jpg"] },
        hermione: { name: "Гермиона Грейнджер", desc: "Блестящий ум. Правила важны, но друзья важнее.", house: "GRYFFINDOR", emoji: "📚", colors: ["#9e0001", "#5c0001"], sources: ["img/hermione.jpg"] },
        draco: { name: "Драко Малфой", desc: "Гордый аристократ. Под маской холода — страх.", house: "SLYTHERIN", emoji: "🐍", colors: ["#2a623d", "#14301c"], sources: ["img/draco.jpg"] },
        snape: { name: "Северус Снейп", desc: "Загадочный гений. Хранишь тайны глубоко.", house: "SLYTHERIN", emoji: "🧪", colors: ["#2a623d", "#14301c"], sources: ["img/snape.jpg"] },
        dobby: { name: "Добби", desc: "Свободный эльф! Предан, добр и храбр.", house: "FREE ELF", emoji: "🧦", colors: ["#8a6d4a", "#4a3b2a"], sources: ["img/dobby.jpg"] },
        mcgonagall: { name: "Минерва Макгонагалл", desc: "Строгая и справедливая. Дисциплина — принцип.", house: "GRYFFINDOR", emoji: "🐈", colors: ["#9e0001", "#5c0001"], sources: ["img/mcgonagall.jpg"] },
        hagrid: { name: "Рубеус Хагрид", desc: "Добрый гигант. Сердце больше Хогвартса.", house: "GRYFFINDOR", emoji: "☂️", colors: ["#9e0001", "#5c0001"], sources: ["img/hagrid.jpg"] },
        luna: { name: "Полумна Лавгуд", desc: "Мечтательница. Видишь то, что скрыто от других.", house: "RAVENCLAW", emoji: "🌙", colors: ["#222f5b", "#0e1a40"], sources: ["img/luna.jpg"] },
        neville: { name: "Невилл Долгопупс", desc: "Тихий герой. Смелость растет с тобой.", house: "GRYFFINDOR", emoji: "🌱", colors: ["#9e0001", "#5c0001"], sources: ["img/neville.jpg"] },
        bellatrix: { name: "Беллатрисса Лестрейндж", desc: "Безумная преданность. Эмоциональна и опасна.", house: "SLYTHERIN", emoji: "🔪", colors: ["#2a623d", "#14301c"], sources: ["img/bellatrix.jpg"] },
        voldemort: { name: "Лорд Волан-де-Морт", desc: "Жажда бессмертия и контроля. Всё ради величия.", house: "SLYTHERIN", emoji: "💀", colors: ["#1a1a1a", "#000000"], sources: ["img/voldemort.jpg"] }
    };

    /* ============ ВОПРОСЫ С РАЗНЫМ КОЛИЧЕСТВОМ ОТВЕТОВ ============ */
    // type: 'normal' (стандарт), 'yesno' (две кнопки рядом), 'emoji' (с иконками)
    const questions = [
        { 
            q: "Ты нашёл на полу кошелёк с золотом. Твои действия?", 
            type: "normal",
            a: [
                {t: "Отнесу учителю", v: "hermione"},
                {t: "Куплю сладостей всем друзьям!", v: "ron"},
                {t: "Спрячу, вдруг пригодится", v: "draco"},
                {t: "Проверю на проклятия", v: "snape"}
            ] 
        },
        { 
            q: "Любишь ли ты нарушать правила?", 
            type: "yesno", // Две кнопки рядом
            a: [
                {t: "Да, если надо! 🔥", v: "harry"},
                {t: "Нет, порядок важен 📏", v: "mcgonagall"}
            ] 
        },
        { 
            q: "Выбери заклинание, которое тебе ближе:", 
            type: "emoji",
            a: [
                {t: "⚡ Экспеллиармус (Обезоружить)", v: "harry"},
                {t: "📚 Вингардиум Левиоса (Парить)", v: "hermione"},
                {t: "🐍 Серпенсортия (Змеи)", v: "draco"},
                {t: "🧦 Свободус Максимус (Шутка)", v: "dobby"},
                {t: "💀 Авада Кедавра (Тьма)", v: "voldemort"}
            ] 
        },
        { 
            q: "Какое животное ты видишь в лесу?", 
            type: "normal",
            a: [
                {t: "Единорог ✨", v: "luna"},
                {t: "Паук 🕷️ (Беее!)", v: "ron"},
                {t: "Гиппогриф 🦅", v: "hagrid"},
                {t: "Кот 🐈", v: "mcgonagall"}
            ] 
        },
        { 
            q: "Твой идеальный вечер?", 
            type: "yesno",
            a: [
                {t: "Книги и тишина 🤫", v: "hermione"},
                {t: "Шумная компания 🍻", v: "ron"}
            ] 
        },
        { 
            q: "Что тебя бесит больше всего?", 
            type: "normal",
            a: [
                {t: "Несправедливость", v: "harry"},
                {t: "Глупость", v: "snape"},
                {t: "Когда трогают мои вещи", v: "draco"},
                {t: "Жестокость к животным", v: "hagrid"},
                {t: "Когда меня не слышат", v: "luna"}
            ] 
        },
        { 
            q: "Выбери артефакт:", 
            type: "emoji",
            a: [
                {t: "👓 Очки (видеть суть)", v: "harry"},
                {t: "🧣 Шарф (тепло друзей)", v: "ron"},
                {t: "⏳ Маховик времени", v: "hermione"},
                {t: "🗡️ Кинжал (сила)", v: "bellatrix"}
            ] 
        },
        { 
            q: "Ты готов умереть за друга?", 
            type: "yesno",
            a: [
                {t: "Да, без раздумий ❤️", v: "harry"},
                {t: "Я постараюсь выжить вместе с ним 🤝", v: "neville"}
            ] 
        },
        { 
            q: "Какой цвет тебе нравится?", 
            type: "normal",
            a: [
                {t: "Красный (Огонь)", v: "harry"},
                {t: "Зелёный (Тайна)", v: "snape"},
                {t: "Синий (Мечта)", v: "luna"},
                {t: "Чёрный (Власть)", v: "voldemort"},
                {t: "Золотой (Свобода)", v: "dobby"}
            ] 
        },
        { 
            q: "Твоя суперспособность в реальной жизни?", 
            type: "emoji",
            a: [
                {t: "🧠 Гениальный ум", v: "hermione"},
                {t: "💪 Невероятная сила", v: "hagrid"},
                {t: "🎭 Маска хамелеона", v: "snape"},
                {t: "😂 Заразительный смех", v: "ron"}
            ] 
        },
        { 
            q: "Как ты относишься к власти?", 
            type: "normal",
            a: [
                {t: "Хочу её", v: "voldemort"},
                {t: "Служу ей", v: "bellatrix"},
                {t: "Боюсь её", v: "draco"},
                {t: "Игнорирую её", v: "luna"},
                {t: "Защищаю от неё", v: "harry"}
            ] 
        },
        { 
            q: "Любишь ли ты риск?", 
            type: "yesno",
            a: [
                {t: "Обожаю! 🎢", v: "harry"},
                {t: "Только если рассчитал шансы 📊", v: "hermione"}
            ] 
        },
        { 
            q: "Что лежит у тебя в кармане?", 
            type: "emoji",
            a: [
                {t: "🍬 Сладости", v: "ron"},
                {t: "🔑 Ключи от всех дверей", v: "hagrid"},
                {t: "📝 Список дел", v: "hermione"},
                {t: "🧦 Запасной носок", v: "dobby"}
            ] 
        },
        { 
            q: "Твой враг говорит гадость. Ты?", 
            type: "normal",
            a: [
                {t: "Ударю заклинанием", v: "harry"},
                {t: "Отвечу ядовито", v: "snape"},
                {t: "Рассмеюсь ему в лицо", v: "bellatrix"},
                {t: "Промолчу, но запомню", v: "neville"},
                {t: "Пожалею его", v: "luna"}
            ] 
        },
        { 
            q: "Вера в судьбу?", 
            type: "yesno",
            a: [
                {t: "Я сам творец судьбы ✊", v: "harry"},
                {t: "Всё предначертано звёздами ✨", v: "luna"}
            ] 
        },
        { 
            q: "Выбери еду:", 
            type: "emoji",
            a: [
                {t: "🍗 Жареная курица", v: "ron"},
                {t: "🥗 Овощи (полезно)", v: "neville"},
                {t: "🍷 Вино (элегантно)", v: "draco"},
                {t: "🍪 Печенье (уютно)", v: "hagrid"}
            ] 
        },
        { 
            q: "Какое качество ты ценишь в людях?", 
            type: "normal",
            a: [
                {t: "Честность", v: "harry"},
                {t: "Ум", v: "hermione"},
                {t: "Преданность", v: "dobby"},
                {t: "Силу", v: "voldemort"},
                {t: "Искренность", v: "neville"}
            ] 
        },
        { 
            q: "Ты видишь призрака. Реакция?", 
            type: "yesno",
            a: [
                {t: "Поговорю с ним 👻", v: "luna"},
                {t: "Побегу! 🏃‍♂️", v: "ron"}
            ] 
        },
        { 
            q: "Финальный вопрос: Что для тебя магия?", 
            type: "emoji",
            a: [
                {t: "❤️ Любовь", v: "harry"},
                {t: "🧠 Наука", v: "hermione"},
                {t: "⚔️ Оружие", v: "bellatrix"},
                {t: "🕊️ Свобода", v: "dobby"},
                {t: "👑 Власть", v: "voldemort"}
            ] 
        },
        { 
            q: "Кто ты?", 
            type: "normal",
            a: [
                {t: "Тот, кто выбирает сам", v: "harry"},
                {t: "Тот, кто верит в чудо", v: "luna"},
                {t: "Тот, кто защищает", v: "hagrid"},
                {t: "Тот, кто знает цену", v: "snape"}
            ] 
        }
    ];

    let currentQuestionIndex = 0;
    let scores = {};
    for (let key in characters) scores[key] = 0;

    /* ===== ЗАГРУЗКА ФОТО ИЛИ МЕДАЛЬОН ===== */
    function makeFallbackMedallion(char) {
        const svg =
            '<svg xmlns="http://www.w3.org/2000/svg" width="400" height="400" viewBox="0 0 400 400">' +
            '<defs><radialGradient id="g" cx="50%" cy="40%" r="75%">' +
            '<stop offset="0%" stop-color="' + char.colors[0] + '"/>' +
            '<stop offset="100%" stop-color="' + char.colors[1] + '"/>' +
            '</radialGradient></defs>' +
            '<rect width="400" height="400" fill="' + char.colors[1] + '"/>' +
            '<circle cx="200" cy="200" r="185" fill="url(#g)" stroke="#D3A625" stroke-width="10"/>' +
            '<circle cx="200" cy="200" r="155" fill="none" stroke="#D3A625" stroke-width="2" opacity="0.6"/>' +
            '<text x="200" y="245" font-size="150" text-anchor="middle">' + char.emoji + '</text>' +
            '<text x="200" y="330" font-size="24" text-anchor="middle" fill="#D3A625" font-family="Georgia, serif" letter-spacing="4">' + char.house + '</text>' +
            '</svg>';
        return 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(svg);
    }

    function setCharacterImage(imgEl, char) {
        let i = 0;
        imgEl.onerror = function () {
            if (i < char.sources.length) {
                imgEl.src = char.sources[i];
                i++;
            } else {
                imgEl.onerror = null;
                imgEl.src = makeFallbackMedallion(char);
            }
        };
        imgEl.onerror();
    }

    /* ===== ЛОГИКА С РАЗНЫМИ ТИПАМИ ВОПРОСОВ ===== */
    function loadQuestion() {
        const qData = questions[currentQuestionIndex];
        document.getElementById('progress').style.width =
            (currentQuestionIndex / questions.length) * 100 + "%";
        document.getElementById('question-text').innerText = qData.q;

        const optionsDiv = document.getElementById('options-container');
        optionsDiv.innerHTML = '';
        
        // Сбрасываем классы стилей
        optionsDiv.className = 'options';

        // Если тип 'yesno', добавляем класс для двух колонок
        if (qData.type === 'yesno') {
            optionsDiv.classList.add('two-cols');
        }

        qData.a.forEach(answer => {
            const btn = document.createElement('button');
            btn.innerText = answer.t;
            btn.onclick = () => handleAnswer(answer.v);
            optionsDiv.appendChild(btn);
        });
    }

    function handleAnswer(characterKey) {
        if (scores[characterKey] !== undefined) {
            scores[characterKey]++;
        }
        currentQuestionIndex++;
        if (currentQuestionIndex < questions.length) loadQuestion();
        else showResult();
    }

    function showResult() {
        document.getElementById('quiz').style.display = 'none';
        document.querySelector('.progress-bar').style.display = 'none';
        document.getElementById('result').style.display = 'block';

        let winnerKey = 'harry', maxScore = -1;
        for (let key in scores) {
            if (scores[key] > maxScore) { maxScore = scores[key]; winnerKey = key; }
        }

        const char = characters[winnerKey];
        document.getElementById('char-name').innerText = char.name;
        document.getElementById('char-desc').innerText = char.desc;
        setCharacterImage(document.getElementById('char-img'), char);
    }

    loadQuestion();
</script>

</body>
</html>
