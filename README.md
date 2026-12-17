# UX библиотека

Собрал 12 коротких разборов для дизайнеров. Например, если в макете нужно выбрать даты поездки, можно найти статью по слову «календарь», посмотреть пример и сохранить разбор в закладках.

## Запуск

Нужен Node.js 20 или новее. Из папки проекта запустите `node server.mjs` и откройте http://127.0.0.1:8080. Зависимостей нет. Для автономной сборки команда `node build.mjs` создаёт UX-Library.html на один уровень выше. В этой версии данные и изображения встроены, запрос к серверу не нужен.

## Как это работает

На главной две ленты. Прокрутка работает жестом и колесом мыши. «Все статьи» открывает сетку с выбором темы и сортировкой. Поиск учитывает названия, описания и синонимы. Из статьи можно посмотреть пример интерфейса, открыть источник или вернуться к подборке.

Цены условные. В деморежиме подтверждение открывает статью без оплаты. Закладки и открытые материалы хранятся в localStorage конкретного браузера. Это учебная модель без аккаунтов и защиты платного контента.

Фронтенд написан на HTML, CSS и JavaScript. В серверной версии data.js получает JSON через GET /api/articles один раз при открытии. Дальше фильтрация идёт в памяти. За сохранение отвечает storage.js, за переходы и отображение — app.js. Запрос пользователя попадает на экран через textContent.

## Проверки

Для автоматических проверок запустите `node test.mjs`. Интерфейс проверялся в автономной сборке Chrome. Проверка обработчика API выполнялась напрямую, без запуска HTTP-сервера.

| Действие | Ожидание | Получилось | Статус |
|---|---|---|---|
| Открыть «Аккордеон» и нажать «назад» | Вернуться в каталог | Снова видны две ленты | Пройден |
| Ввести xyz в бесплатной подборке | Нет совпадений | Фильтр вернул пустой массив | Пройден |
| Сохранить статью и обновить страницу | Закладка остаётся | Видно «Убрать из закладок» | Пройден |
| Подменить ответ API на ok=false | Отклонить загрузку | loadArticles вернула ошибку API | Пройден |
| Ввести `<b>тест</b>` в поиск | Теги видны буквально | Строка целиком видна в сообщении | Пройден |
| Открыть демопокупку и отменить | Статья остаётся закрытой | Кнопка доступа осталась на месте | Пройден |
| Найти «КАЛЕНДАРЬ» в платных формах | Найти выбор даты | Фильтр вернул статью 7 | Пройден |

## Источники

Тексты написаны для проекта. У каждого разбора в articles.json есть ссылка на рекомендации и источник изображения. Права на иллюстрации остаются у их авторов. Перед публичной публикацией проверьте условия использования или замените иллюстрации своими.

- [Аккордеон](https://www.w3.org/WAI/ARIA/apg/patterns/accordion/) — [FAQs accordion by Nazar Shtoiunda on Dribbble](https://dribbble.com/shots/20550103-FAQs-accordion)
- [Вкладки](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/) — [Navigation Tabs by Artur Makaryan on Dribbble](https://dribbble.com/shots/18461820-Navigation-Tabs)
- [Хлебные крошки](https://www.w3.org/WAI/ARIA/apg/patterns/breadcrumb/) — [Browse thousands of Breadcrumbs images for design inspiration | Dribbble](https://dribbble.com/search/breadcrumbs)
- [Автодополнение](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/) — [Search Suggestions - Autosuggest by Neel for Flipkart on Dribbble](https://dribbble.com/shots/5753270-Search-Suggestions-Autosuggest)
- [Карусель](https://www.w3.org/WAI/ARIA/apg/patterns/carousel/) — [Carousel UI by Stand (UI) on Dribbble](https://dribbble.com/shots/24765193-Carousel-UI)
- [Переключатели](https://www.w3.org/WAI/ARIA/apg/patterns/switch/) — [Privacy Settings UI by Suman Sil on Dribbble](https://dribbble.com/shots/7028481-Privacy-Settings-UI)
- [Удаление данных](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/) — [Confirmation Modal UI — Delete Account by Laksa Ersa on Dribbble](https://dribbble.com/shots/27043069-Confirmation-Modal-UI-Delete-Account)
- [Выбор даты](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/examples/datepicker-dialog/) — [Date Picker, Design System Component by Octet Design Studio on Dribbble](https://dribbble.com/shots/22855845-Date-Picker-Design-System-Component)
- [Пошаговая форма](https://www.w3.org/WAI/tutorials/forms/multi-page/) — [Multistep Form - Clean Light UI by Ahmed Alsayad on Dribbble](https://dribbble.com/shots/21571752-Multistep-Form-Clean-Light-UI)
- [Показ пароля](https://design-system.service.gov.uk/components/password-input/) — [Password input](https://myds.vercel.app/en/docs/design/password-input)
- [Отмена действия](https://m2.material.io/components/snackbars) — [A touch of ❤️ in the delete toast by Dmitry Trostin on Dribbble](https://dribbble.com/shots/24712625-A-touch-of-in-the-delete-toast)
- [Пустой поиск](https://carbondesignsystem.com/patterns/empty-states-pattern/) — [CloudConfig Portal Search (No Results) by Thabo Mbuyisa on Dribbble](https://dribbble.com/shots/6297760-CloudConfig-Portal-Search-No-Results)
# misis_client_scripts_4
