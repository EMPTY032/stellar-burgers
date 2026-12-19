# Stellar Burgers · Конструктор заказа

[Код с тестами](https://github.com/EMPTY032/stellar-burgers/tree/review) · [Jest](https://github.com/EMPTY032/stellar-burgers/blob/review/__test__/reducer.test.ts) · [Cypress](https://github.com/EMPTY032/stellar-burgers/blob/review/cypress/e2e/burgerConstructor.cy.ts) · [Ревью работы](https://github.com/EMPTY032/stellar-burgers/pull/6)

В приложении можно собрать бургер, изменить порядок ингредиентов и оформить заказ после входа в аккаунт. Есть общая лента заказов и история заказов пользователя.

**Стек** · React, TypeScript, Redux Toolkit, React Router, Webpack, Jest и Cypress.

## Мой вклад

В учебном проекте я связал готовые UI-компоненты и клиент API с Redux, настроил маршрутизацию, авторизацию и защищённые страницы. Для конструктора и запросов к серверу написал автотесты.

Один и тот же ингредиент можно добавить несколько раз. Если удалять его по идентификатору товара, из заказа могут исчезнуть сразу все копии. В [редьюсере конструктора](https://github.com/EMPTY032/stellar-burgers/blob/review/src/services/constructorSlice.ts) каждая добавленная позиция получает отдельный идентификатор. Булка хранится отдельно, поэтому выбор новой булки заменяет предыдущую.

## Запуск версии с тестами

Для локальной разработки подойдут Node.js 22, npm и Git. Нужен доступ к учебному API. Тесты из [PR №6](https://github.com/EMPTY032/stellar-burgers/pull/6) находятся в ветке `review`.

```bash
git clone --branch review https://github.com/EMPTY032/stellar-burgers.git
cd stellar-burgers
npm ci
```

Создайте в корне проекта файл `.env`. Адрес взят из [примера Практикума](https://github.com/yandex-praktikum/stellar-burgers/blob/main/.env.example).

```dotenv
BURGER_API_URL=https://burger.education-services.ru/api
```

Выполните `npm start` и откройте [localhost:4000](http://localhost:4000). После изменения `.env` перезапустите сервер.

## Что проверяют тесты

| Команда | Что проверяется |
| --- | --- |
| `npm test -- --runInBand` | Начальное состояние Redux, добавление и удаление ингредиентов, состояния запросов данных, авторизации и заказа |
| `npm run cypress:open` | Добавление булки, поведение модальных окон и оформление заказа в браузере |

Для Cypress оставьте приложение запущенным. Во втором терминале откройте Cypress, выберите E2E Testing и файл `burgerConstructor.cy.ts`. Тесты подменяют ответы API через `cy.intercept`.

## Следующая проверка

Добавить два одинаковых ингредиента, удалить один и проверить, что вторая порция осталась в конструкторе и сумма изменилась на цену одной порции.
