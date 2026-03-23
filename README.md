locators — папка с локаторами элементов main_page_locators.py — локаторы главной страницы order_page_locators.py — локаторы формы заказа

pages — папка с классами страниц base_page.py — базовый класс с общими методами (клики, ожидания) main_page.py — главная страница и раздел «Вопросы о важном» order_page.py — форма заказа самоката

tests — папка с автотестами test_faq.py — тесты для FAQ test_order_scooter.py — тесты на заказ самоката test_navigation_logo.py — тесты на переходы по логотипам

data.py — тестовые данные (2 пользователя, 8 вопросов)

curl.py — URL проекта

conftest.py — фикстура драйвера

requirements.txt — зависимости