# QA-портфолио

Учебные проекты по ручному тестированию, автоматизации на Java и Java Core, выполненные в рамках программы «Инженер по тестированию: от новичка до автоматизатора» в Яндекс Практикуме.

**14 проектов:** 6 по ручному тестированию, 6 по автоматизации тестирования и 2 по Java Core.

> **Быстрый переход:** [Автоматизация на Java](#автоматизация-тестирования-на-java) · [Ручное тестирование](#ручное-тестирование) · [Java Core](#java-core) · [Навыки и инструменты](#навыки-и-инструменты)

![Java 11](https://img.shields.io/badge/Java-11-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![JUnit 4](https://img.shields.io/badge/JUnit-4-25A162?style=flat-square)
![Mockito](https://img.shields.io/badge/Mockito-mocking-78A641?style=flat-square)
![Selenium](https://img.shields.io/badge/Selenium-WebDriver-43B02A?style=flat-square&logo=selenium&logoColor=white)
![REST Assured](https://img.shields.io/badge/REST-Assured-2C7FB8?style=flat-square)
![Postman](https://img.shields.io/badge/Postman-API_testing-FF6C37?style=flat-square&logo=postman&logoColor=white)

Материалы по ручному тестированию размещены на Google Drive. Репозитории автоматизации и Java Core доступны на GitHub. Все работы являются учебными проектами.

---

## Автоматизация тестирования на Java

### Дипломные проекты

#### [Diplom_1 — Unit-тестирование бизнес-логики Stellar Burgers](https://github.com/StardustWanderer/Diplom_1)

Unit-тестирование класса `Burger` с JUnit 4 и Mockito: проверка расчётов, формирования чека, использование моков и стабов, параметризованные тесты.

**Результат:** 100% покрытия целевого класса по JaCoCo.  
**Технологии:** Java 11, JUnit 4, Mockito, JaCoCo, Maven.

#### [Diplom_2 — API-автоматизация Stellar Burgers](https://github.com/StardustWanderer/Diplom_2)

Автоматизация позитивных и негативных сценариев регистрации, авторизации и создания заказов. Реализованы получение актуальных ID ингредиентов, генерация пользователей и очистка тестовых данных.

**Технологии:** Java 11, JUnit 4, REST Assured, Allure, AspectJ Weaver, JavaFaker, Gson, Lombok, Maven.

#### [Diplom_3 — UI-автоматизация Stellar Burgers](https://github.com/StardustWanderer/Diplom_3)

UI-автотесты регистрации, авторизации и вкладок конструктора. Использованы Page Object Model, явные ожидания Selenium и REST API для подготовки и удаления тестовых пользователей.

**Результат:** 9 тестовых методов, запуск в Google Chrome и Яндекс Браузере.  
**Технологии:** Java 11, Selenium WebDriver, JUnit 4, REST Assured, Allure, JavaFaker, Gson, Lombok, Maven.

### Дополнительные проекты по автоматизации

| Проект | Что проверялось и реализовано | Результат / технологии |
|---|---|---|
| [Sprint 4 — UI-автоматизация Яндекс Самоката](https://github.com/StardustWanderer/Sprint_4) | FAQ, оформление заказа и финальное модальное окно; Page Object Model, явные ожидания, параметризация | 2 параметризованных метода, 10 запусков на браузер; Java 11, Selenium WebDriver, JUnit 4, Maven |
| [Sprint 6 — Unit-тестирование](https://github.com/StardustWanderer/Sprint_6) | Изоляция зависимостей, моки, стабы, шпионы, параметризованные тесты и проверка исключений | 100% покрытия четырёх целевых классов; Java 11, JUnit 4, Mockito, JaCoCo, Maven |
| [Sprint 7 — API-автоматизация Яндекс Самоката](https://github.com/StardustWanderer/Sprint_7) | Создание и авторизация курьеров, создание заказов с разными вариантами цвета, получение списка заказов | Java 11, JUnit 4, REST Assured, Allure, JavaFaker, Gson, Lombok, Maven |

---

## Ручное тестирование

Проекты по тестированию веб- и мобильных приложений, а также REST API. Практика включает анализ требований, тест-дизайн, функциональные проверки, регистрацию дефектов и анализ результатов.

### Дипломный проект

#### Яндекс Самокат — тестирование веб-приложения аренды самокатов

Функциональное и UI-тестирование веб-приложения: проверка экрана «Статус заказа», валидации полей, кросс-браузерное и исследовательское тестирование. Postman использовался для подготовки тестовых данных и управления состояниями заказов.

Для курьерского Android-приложения разработаны тест-кейсы на основе требований и макетов Figma. **Само мобильное приложение в рамках проекта не тестировалось.**

**Результаты:** 238 проверок веб-приложения, 77 баг-репортов (51 UI, 15 валидация, 11 функциональность), 39 тест-кейсов для курьерского приложения.  
**Инструменты:** Google Sheets, Postman, Figma, Chrome DevTools, Google Chrome, Яндекс Браузер.  
**Материалы:** [Google Drive](https://drive.google.com/drive/folders/1cK0d9xuMK1KzksjJgXFhmGqSMUXgQiPd?usp=drive_link)

### Другие учебные проекты

| Проект | Основной фокус | Результаты | Материалы |
|---|---|---:|---|
| Mesto | Регрессионное тестирование и ретест дефектов | 17 тест-кейсов, 7 баг-репортов, 15 ретестов | [Google Drive](https://drive.google.com/drive/folders/14McemagzoXipB5aTh9EncaXYeSukT3ht?usp=drive_link) |
| Яндекс Маршруты — расчёт маршрута | Анализ требований, тест-дизайн, классы эквивалентности и граничные значения, функциональные проверки | 74 тест-кейса, 20 баг-репортов | [Google Drive](https://drive.google.com/drive/folders/1efbi5tH3KOovQmZYZHZAim5aS5skmN8u?usp=drive_link) |
| Яндекс Маршруты — каршеринг | UI, форма бронирования, оплата, валидация и кросс-браузерные проверки | 152 проверки, 53 баг-репорта | [Google Drive](https://drive.google.com/drive/folders/1d0JZ98xvSrhx4KCwB-b6767lzJzjoObx?usp=drive_link) |
| Яндекс Метро | Функциональное и регрессионное тестирование Android-приложения, геолокация, разрешения, жесты, сеть и жизненный цикл | 156 проверок, 19 баг-репортов | [Google Drive](https://drive.google.com/drive/folders/1uJCt7wC43QxC9wbYMtjhxlW9qETt3v5M?usp=drive_link) |
| Яндекс.Прилавок | API-тестирование пяти эндпоинтов: товары, расчёт доставки и корзина; позитивные и негативные проверки | 171 API-сценарий, 33 баг-репорта | [Google Drive](https://drive.google.com/drive/folders/1RGa4zUgXfZ1sWsiPGbezOgOap0jGv6fq?usp=drive_link) |

---

## Java Core

### [Sprint 2 — Shopping Cart](https://github.com/StardustWanderer/java-sprint-2-shopping-cart)

Консольное приложение с иерархией продуктов и расчётом стоимости корзины. Практика ООП, наследования, абстрактных классов, интерфейсов, полиморфизма и применения скидок.

**Технологии:** Java 11, Maven.

### [Sprint 5 — Animal Farm](https://github.com/StardustWanderer/Sprint_5)

Практика работы с коллекциями и обработки данных: подсчёт элементов через `Map`, поиск уникальных значений через `Set`, перегрузка методов, обработка исключений и форматирование строк.

**Технологии:** Java 11, Collections Framework (`List`, `Set`, `Map`), `enum`, регулярные выражения, `StringBuilder`, Maven.

---

## Навыки и инструменты

| Направление | Технологии и навыки |
|---|---|
| Тест-анализ и тест-дизайн | Анализ и декомпозиция требований, классы эквивалентности, граничные значения, попарное тестирование |
| Тестовая документация | Чек-листы, тест-кейсы, тестовые данные, баг-репорты |
| Ручное тестирование | Функциональное, регрессионное, исследовательское, UI- и мобильное тестирование, ретест |
| API-тестирование | REST API, HTTP, JSON, XML, Postman, cURL, REST Assured, Apidoc |
| Java Core | Java 11, ООП, коллекции, исключения, Stream API, строки, регулярные выражения |
| Unit-тестирование | JUnit 4, Mockito, JaCoCo |
| UI-автоматизация | Selenium WebDriver, Page Object Model, CSS/XPath, явные ожидания |
| Сборка и отчётность | Maven, Maven Surefire, Allure Report |
| Инструменты и технологии | Git, GitHub, IntelliJ IDEA, Chrome DevTools, Android Studio, Android Emulator, Figma, Google Sheets, Linux CLI, SSH, Charles Proxy, HTML, CSS |

---

Подробные README, исходный код, тестовая документация и результаты проверок доступны по ссылкам в описаниях проектов.
