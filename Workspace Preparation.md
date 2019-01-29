# Подготовка рабочего пространства

## Переменные окружения

Для работы приложения, необходимо установить переменные окружения, представленные в таблице.

Для разработки достаточно переменных, требуемых для профиля **default**.

|    Переменная     | Профиль |                Назначение                |
| :---------------: | :-----: | :--------------------------------------: |
| JDBC_DATABASE_URL |   Все   | JDBC строка для подключения к PostgreSQL |

## Node.js

Для комфортной работы с frontend частью приложения, необходимо установить [Node.js](https://nodejs.org).

## Настройки Intellij IDEA

### Сборка проекта

Для настройки IDE стоит предварительно выполнить сборку проекта через Maven, чтобы подтянуть все зависимости.

### Использование ECMAScript 6

1. Открываем настройки.
2. Переходим в раздел **Languages & Frameworks > JavaScript**.
3. Проверяем, что выбраны настройки для текущего проекта (стоит отметка **For current project**).
4. Устанавливаем **JavaScript language version** в **ECMAScript 6**.

![es6](https://raw.githubusercontent.com/ncedu-tlt/social-network/master/wiki/images/workspace/es6.png)

### Выбор конфигурации Webpack

1. Открываем настройки.
2. Переходим в раздел **Languages & Frameworks > JavaScript > Webpack**.
3. Проверяем, что выбраны настройки для текущего проекта (стоит отметка **For current project**).
4. В строке **webpack configuration file** выбираем файл, расположенный в проекте по следующему пути: **src/main/vue/node_modules/@vue/cli-service/webpack.config.js**.

![webpack](https://raw.githubusercontent.com/ncedu-tlt/social-network/master/wiki/images/workspace/webpack.png)

### Использование ESLint

1. Открываем настройки.
2. Переходим в раздел **Languages & Frameworks > JavaScript > Code Quality Tools > ESLint**.
3. Проверяем, что выбраны настройки для текущего проекта (стоит отметка **For current project**).
4. Ставим галочку в пункте **Enabled**.
5. В строке **Node interpreter** выбираем **Project** (должен быть указан путь до вашей системной установки Node.js). В качестве альтернативы можно указать путь до локальной копии Node.js, которая появляется в проекте после сборки (**src/main/vue/node/node**).
6. В строке **ESLint package** указываем путь до папки eslint в node_modules проекта: **src/main/vue/node_modules/eslint**.
7. В секции **Configuration file** выбираем пункт **Automatic search**.

![eslint](https://raw.githubusercontent.com/ncedu-tlt/social-network/master/wiki/images/workspace/eslint.png)

### Использование одинарных кавычек при автоматической простановке импортов.

Конфигурация ESLint для данного проекта требует использования одинарных кавычек для строк в JS коде. Так как импорты, чаще всего, IDE проставляет за вас, есть смысл сразу настроить использование одинарных кавычек в таких случаях.

1. Открываем настройки.
2. Переходим в раздел **Editor > Code Style > JavaScript**.
3. Проверяем, что выбраны настройки для текущего проекта (стоит отметка **For current project**).
4. В разделе **Scheme** выбираем пункт **Project**.
5. Открываем вкладку **Punctuation**.
6. Во второй строке выбираем пункт **single** после слова **Use**.

![import-quotes](https://raw.githubusercontent.com/ncedu-tlt/social-network/master/wiki/images/workspace/import-quotes.png)

### Убираем обязательный отступ внутри script тега

1. Открываем настройки.
2. Переходим в раздел **Editor > Code Style > HTML**.
3. Проверяем, что выбраны настройки для текущего проекта (стоит отметка **For current project**).
4. В пункте **Do not indent children of** добавляем тег **script**.

![script-indents](https://raw.githubusercontent.com/ncedu-tlt/social-network/master/wiki/images/workspace/script-indents.png)

### Плагин для поддержки Vue

1. Открываем настройки.
2. Переходим в раздел **Plugins**.
3. Нажимаем кнопку **Install JetBrains plugin..**
4. В строке поиска вбиваем Vue.
5. Выбираем плагин **Vue.js**.
6. Нажимаем кнопку **Install**.
7. Перезапускаем IDE.

![vue-plugin-1](https://raw.githubusercontent.com/ncedu-tlt/social-network/master/wiki/images/workspace/vue-plugin-1.png)

![vue-plugin-2](https://raw.githubusercontent.com/ncedu-tlt/social-network/master/wiki/images/workspace/vue-plugin-2.png)

## Vue Dev Tools

Средства разработчика Vue для различных браузеров, а также в виде standalone приложения можно загрузить по следующей ссылке: https://github.com/vuejs/vue-devtools

![Vue Dev Tools](https://raw.githubusercontent.com/ncedu-tlt/social-network/master/wiki/images/workspace/vue-dev-tools.png)