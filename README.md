# TopUchët
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Топ Учёт | Сервис и Регистрация</title>
    <!-- Подключение Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Настройка шрифта Inter -->
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            /* Стиль для блокировки прокрутки при открытом модальном окне */
            overscroll-behavior: contain;
        }
        /* Стиль для предотвращения сдвига при скролле */
        .overflow-hidden {
            overflow: hidden;
        }
    </style>
    <!-- Настройка Tailwind для кастомизации под автомобильный дизайн -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'primary': '#334155', /* Темно-серый/Gunmetal для основного текста и фона */
                        'secondary': '#f97316', /* Яркий Оранжевый/Янтарный для акцентов и CTA */
                        'bg-dark': '#1e293b', /* Очень темный фон для шапки и футера */
                    }
                }
            }
        }
    </script>
</head>
<body class="antialiased text-gray-800">

    <!-- Header / Navigation -->
    <header class="bg-bg-dark text-white shadow-xl sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4 flex justify-between items-center">
            <!-- Логотип -->
            <div class="text-2xl font-bold tracking-tight flex items-center">
                <span class="text-secondary text-3xl mr-1">⚙️</span> Топ Учёт
            </div>

            <!-- Навигация -->
            <nav class="hidden md:flex space-x-8 text-sm font-medium">
                <a href="#services" class="hover:text-secondary transition duration-300">Услуги</a>
                <a href="#registration" class="hover:text-secondary transition duration-300">Регистрация</a>
                <a href="#contacts" class="hover:text-secondary transition duration-300">Контакты</a>
            </nav>

            <!-- Кнопка CTA -->
            <a href="tel:+79302099995" class="bg-secondary hover:bg-orange-600 text-white px-4 py-2 rounded-lg font-semibold transition duration-300 shadow-lg">
                +7 (930) 209-99-95
            </a>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="bg-gray-100 pt-16 pb-24 border-b border-gray-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center justify-between">
            <div class="md:w-1/2">
                <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-primary leading-tight mb-4">
                    <span class="text-secondary">Топ Учёт</span> – Быстрая Постановка на Учёт в Нижнем
                </h1>
                <p class="text-xl text-gray-600 mb-8">
                    Полный спектр услуг: от профессионального техобслуживания и ремонта до быстрой и законной постановки автомобиля на учёт в ГИБДД.
                </p>
                <div class="flex flex-col sm:flex-row space-y-4 sm:space-y-0 sm:space-x-4">
                    <!-- Кнопка 1: Использует новый Primary цвет и Hover на Dark -->
                    <a href="#services" class="inline-block px-8 py-3 bg-primary hover:bg-bg-dark text-white text-lg font-bold rounded-xl shadow-lg transform hover:scale-[1.02] transition duration-300 text-center">
                        Записаться на Сервис
                    </a>
                    <!-- Кнопка 2: Использует Secondary цвет -->
                    <a href="#registration" class="inline-block px-8 py-3 bg-secondary hover:bg-orange-600 text-white text-lg font-bold rounded-xl shadow-lg transform hover:scale-[1.02] transition duration-300 text-center">
                        Помощь с Регистрацией
                    </a>
                </div>
            </div>
            
            <!-- Изображение-заглушка с автомобильной тематикой -->
            <div class="md:w-1/2 mt-10 md:mt-0 md:pl-12">
                <img src="https://placehold.co/600x400/334155/ffffff?text=Автосервис+%26+Регистрация+ТС" 
                     alt="[Изображение современного автосервиса в Нижнем Новгороде]"
                     class="rounded-2xl shadow-2xl object-cover w-full h-auto border-4 border-gray-300">
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section id="services" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <h2 class="text-3xl sm:text-4xl font-extrabold text-center text-primary mb-12">
                Наши Ключевые Услуги
            </h2>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
                
                <!-- Service 1: Техническое Обслуживание (Сделано кликабельным) -->
                <div class="cursor-pointer bg-gray-50 p-6 rounded-xl shadow-xl hover:shadow-2xl hover:ring-2 hover:ring-primary transition duration-300 border-b-4 border-primary" 
                     onclick="openServiceModal('Техническое Обслуживание (ТО)', 'Замена масла, фильтров, свечей, диагностика всех систем. Гарантия качества и использование оригинальных запчастей.')">
                    <div class="text-4xl text-primary mb-4">🛠️</div>
                    <h3 class="text-xl font-bold mb-3 text-primary">Техническое Обслуживание (ТО)</h3>
                    <p class="text-gray-600">Замена масла, фильтров, свечей, диагностика всех систем. Гарантия качества и использование оригинальных запчастей.</p>
                </div>

                <!-- Service 2: Ремонт любой сложности (Сделано кликабельным) -->
                <div class="cursor-pointer bg-gray-50 p-6 rounded-xl shadow-xl hover:shadow-2xl hover:ring-2 hover:ring-primary transition duration-300 border-b-4 border-primary"
                     onclick="openServiceModal('Ремонт Двигателя и Ходовой', 'Комплексный ремонт моторов, трансмиссии, подвески и тормозных систем. Опытные мастера и современное оборудование.')">
                    <div class="text-4xl text-primary mb-4">🔧</div>
                    <h3 class="text-xl font-bold mb-3 text-primary">Ремонт Двигателя и Ходовой</h3>
                    <p class="text-gray-600">Комплексный ремонт моторов, трансмиссии, подвески и тормозных систем. Опытные мастера.</p>
                </div>

                <!-- Service 3: Компьютерная Диагностика (Сделано кликабельным) -->
                <div class="cursor-pointer bg-gray-50 p-6 rounded-xl shadow-xl hover:shadow-2xl hover:ring-2 hover:ring-primary transition duration-300 border-b-4 border-primary"
                     onclick="openServiceModal('Компьютерная Диагностика', 'Быстрое и точное выявление неисправностей с помощью современного диагностического оборудования. Устранение ошибок ЭБУ.')">
                    <div class="text-4xl text-primary mb-4">💻</div>
                    <h3 class="text-xl font-bold mb-3 text-primary">Компьютерная Диагностика</h3>
                    <p class="text-gray-600">Быстрое и точное выявление неисправностей с помощью современного диагностического оборудования.</p>
                </div>
                
                <!-- Service 4: Постановка на Учет (Акцент) (Сделано кликабельным) -->
                <div class="cursor-pointer bg-gray-50 p-6 rounded-xl shadow-xl hover:shadow-2xl hover:ring-2 hover:ring-secondary transition duration-300 border-b-4 border-secondary"
                     onclick="openServiceModal('Постановка на Учет (ГИБДД НН)', 'Помощь в оформлении документов, сопровождение сделок, регистрация ТС без очередей и ошибок. Гарантия законности.')">
                    <div class="text-4xl text-secondary mb-4">🚗</div>
                    <h3 class="text-xl font-bold mb-3 text-secondary">Постановка на Учет (ГИБДД НН)</h3>
                    <p class="text-gray-600">Помощь в оформлении документов, сопровождение сделок, регистрация ТС без очередей и ошибок.</p>
                </div>

            </div>
        </div>
    </section>

    <!-- Registration Section (темный фон как приборная панель) -->
    <section id="registration" class="bg-primary py-20 text-white shadow-inner">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <h2 class="text-3xl sm:text-4xl font-extrabold mb-6 text-white">
                Топ Учёт: Ваша Постановка Автомобиля на Учёт в Нижнем Новгороде
            </h2>
            <p class="text-lg mb-8 opacity-80">
                Мы берем на себя все бюрократические процедуры, связанные с регистрацией нового или подержанного автомобиля в ГИБДД Нижегородской области.
            </p>
            
            <div class="bg-white text-bg-dark p-6 sm:p-8 rounded-xl shadow-2xl border-t-4 border-secondary">
                <h3 class="text-2xl font-bold mb-4 text-primary">Что мы делаем:</h3>
                <ul class="text-left space-y-3 mb-6 text-gray-700 list-none">
                    <li class="flex items-center">
                        <span class="text-secondary mr-3 text-xl">✅</span>
                        Проверка и подготовка полного пакета документов (ДКП, ОСАГО, ПТС).
                    </li>
                    <li class="flex items-center">
                        <span class="text-secondary mr-3 text-xl">✅</span>
                        Сопровождение в отделение ГИБДД в Нижнем Новгороде.
                    </li>
                    <li class="flex items-center">
                        <span class="text-secondary mr-3 text-xl">✅</span>
                        Снятие/постановка на учет, смена собственника, получение новых номеров/СТС.
                    </li>
                    <li class="flex items-center">
                        <span class="text-secondary mr-3 text-xl">✅</span>
                        Консультация по вопросам налогов и штрафов.
                    </li>
                </ul>
                <a href="#contacts" class="inline-block px-10 py-3 bg-secondary hover:bg-orange-600 text-white text-lg font-bold rounded-xl shadow-xl transition duration-300 mt-4">
                    Узнать Стоимость и Сроки
                </a>
            </div>
        </div>
    </section>

    <!-- Contacts/Location Section -->
    <section id="contacts" class="py-20 bg-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <h2 class="text-3xl sm:text-4xl font-extrabold text-center text-primary mb-12">
                Свяжитесь с Нами
            </h2>
            
            <div class="flex flex-col md:flex-row gap-8">
                <!-- Contact Form (Placeholder) -->
                <div class="md:w-1/2 bg-white p-8 rounded-xl shadow-xl border-t-4 border-primary">
                    <h3 class="text-2xl font-bold mb-4 text-primary">Форма Обратной Связи</h3>
                    <!-- Обновлен onsubmit для передачи формы в функцию -->
                    <form onsubmit="event.preventDefault(); handleFormSubmit(this);" class="space-y-4">
                        <input type="text" placeholder="Ваше Имя" required class="w-full p-3 border border-gray-300 rounded-lg focus:ring-secondary focus:border-secondary">
                        <input type="tel" placeholder="Ваш Телефон" required class="w-full p-3 border border-gray-300 rounded-lg focus:ring-secondary focus:border-secondary">
                        <textarea placeholder="Ваш Вопрос или Описание Проблемы" rows="4" class="w-full p-3 border border-gray-300 rounded-lg focus:ring-secondary focus:border-secondary"></textarea>
                        <button type="submit" class="w-full px-4 py-3 bg-secondary hover:bg-orange-600 text-white font-bold rounded-lg transition duration-300 shadow-md">
                            Отправить Заявку
                        </button>
                    </form>
                    <div id="messageBox" class="mt-4 p-3 bg-green-100 text-green-700 border border-green-300 rounded-lg hidden">
                        Ваша заявка успешно отправлена! Мы свяжемся с вами в ближайшее время.
                    </div>
                </div>

                <!-- Contact Info & Map -->
                <div class="md:w-1/2 space-y-6">
                    <div class="bg-white p-6 rounded-xl shadow-xl border-t-4 border-primary">
                        <h3 class="text-2xl font-bold mb-4 text-primary">Наши Контакты и Адрес</h3>
                        <p class="text-lg mb-2">
                            <span class="font-semibold text-bg-dark">Телефон:</span> 
                            <a href="tel:+79302099995" class="text-secondary hover:underline">+7 (930) 209-99-95</a>
                        </p>
                        <p class="text-lg mb-2">
                            <span class="font-semibold text-bg-dark">E-mail:</span> 
                            <a href="mailto:info@top-uchet-nn.ru" class="text-primary hover:underline">info@top-uchet-nn.ru</a>
                        </p>
                        <p class="text-lg mb-4">
                            <span class="font-semibold text-bg-dark">Адрес:</span> 
                            Нижний Новгород, ул. Агрономическая, д. 132/35
                        </p>
                        <p class="text-sm text-gray-500">
                            Режим работы: Пн-Сб, 9:00–20:00
                        </p>
                    </div>

                    <!-- Map Placeholder -->
                    <div class="bg-gray-200 rounded-xl overflow-hidden shadow-xl h-64 border-4 border-primary">
                        <img src="https://placehold.co/600x256/334155/ffffff?text=Местоположение+Топ+Учёт"
                             alt="[Заглушка карты с расположением сервиса]"
                             class="w-full h-full object-cover">
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-bg-dark text-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center text-sm">
            <p>&copy; 2025 Топ Учёт. Все права защищены.</p>
            <p class="mt-2 text-gray-400">Сайт создан для демонстрации услуг автосервиса и помощи в регистрации в Нижнем Новгороде.</p>
        </div>
    </footer>

    <!-- Модальное Окно Записи на Сервис (Изначально скрыто) -->
    <div id="serviceModal" class="fixed inset-0 bg-gray-900 bg-opacity-90 z-[100] hidden overflow-y-auto" 
         onclick="closeServiceModal()">
        <!-- Контейнер для центрирования и обработки клика вне окна -->
        <div class="flex items-center justify-center min-h-screen px-4 py-8"
             onclick="event.stopPropagation()">
            <!-- Содержимое Модального Окна -->
            <div class="bg-white rounded-xl shadow-2xl max-w-lg w-full p-6 sm:p-8 transform transition-all duration-300">
                <div class="flex justify-between items-start mb-6 border-b pb-3">
                    <h3 id="modalTitle" class="text-3xl font-extrabold text-primary">Название Услуги</h3>
                    <!-- Кнопка закрытия -->
                    <button onclick="closeServiceModal()" class="text-gray-500 hover:text-gray-900 text-3xl leading-none">
                        &times;
                    </button>
                </div>
                
                <p id="modalDescription" class="text-gray-600 mb-6 border-b pb-4"></p>

                <h4 class="text-xl font-bold mb-3 text-secondary">Запись на Услугу</h4>
                
                <!-- Форма записи внутри модального окна -->
                <form onsubmit="event.preventDefault(); handleModalSubmit();" class="space-y-4">
                    <input type="text" id="modalName" placeholder="Ваше Имя" required class="w-full p-3 border border-gray-300 rounded-lg focus:ring-secondary focus:border-secondary">
                    <input type="tel" id="modalPhone" placeholder="Ваш Телефон" required class="w-full p-3 border border-gray-300 rounded-lg focus:ring-secondary focus:border-secondary">
                    <!-- Скрытое поле для передачи названия услуги -->
                    <input type="hidden" id="modalServiceInput" name="service" value="">
                    <textarea id="modalComment" placeholder="Комментарий (модель авто, удобное время)" rows="2" class="w-full p-3 border border-gray-300 rounded-lg focus:ring-secondary focus:border-secondary"></textarea>
                    <button type="submit" class="w-full px-4 py-3 bg-secondary hover:bg-orange-600 text-white font-bold rounded-lg transition duration-300 shadow-md">
                        Подтвердить Запись
                    </button>
                </form>
                <div id="modalMessageBox" class="mt-4 p-3 bg-green-100 text-green-700 border border-green-300 rounded-lg hidden">
                    Ваша заявка на <span id="modalServiceConfirmation" class="font-bold"></span> успешно отправлена!
                </div>
            </div>
        </div>
    </div>

    <!-- JavaScript для обработки форм и модального окна -->
    <script>
        // Функция для обработки отправки главной контактной формы
        function handleFormSubmit(formElement) {
            const messageBox = document.getElementById('messageBox');
            
            // Показываем сообщение об успехе
            messageBox.classList.remove('hidden');
            
            // Скрываем его через 5 секунд
            setTimeout(() => {
                messageBox.classList.add('hidden');
            }, 5000);
            
            // Очищаем форму (ищем все поля внутри переданного элемента формы)
            formElement.querySelectorAll('input:not([type="submit"]), textarea').forEach(input => input.value = '');
        }

        // Функция для открытия модального окна сервиса
        function openServiceModal(title, description) {
            const modal = document.getElementById('serviceModal');
            document.getElementById('modalTitle').textContent = title;
            document.getElementById('modalDescription').textContent = description;
            document.getElementById('modalServiceInput').value = title; // Запоминаем название услуги
            document.getElementById('modalMessageBox').classList.add('hidden'); // Сброс сообщения
            
            modal.classList.remove('hidden');
            document.body.classList.add('overflow-hidden'); // Запрет прокрутки фона
        }

        // Функция для закрытия модального окна сервиса
        function closeServiceModal() {
            const modal = document.getElementById('serviceModal');
            modal.classList.add('hidden');
            document.body.classList.remove('overflow-hidden');
            
            // Очистка полей
            document.getElementById('modalName').value = '';
            document.getElementById('modalPhone').value = '';
            document.getElementById('modalComment').value = '';
        }

        // Функция для обработки отправки формы внутри модального окна
        function handleModalSubmit() {
            const serviceTitle = document.getElementById('modalServiceInput').value;
            const messageBox = document.getElementById('modalMessageBox');
            document.getElementById('modalServiceConfirmation').textContent = serviceTitle;

            // Показываем сообщение об успехе в модальном окне
            messageBox.classList.remove('hidden');
            
            // Имитация отправки данных (в реальном приложении здесь будет fetch или AJAX)
            console.log(`[LOG] Заявка на услугу: "${serviceTitle}" отправлена.`);
            
            // Очистка полей, чтобы пользователь не отправил повторно старые данные
            document.getElementById('modalName').value = '';
            document.getElementById('modalPhone').value = '';
            document.getEl
