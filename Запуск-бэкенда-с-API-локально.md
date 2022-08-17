## Установить docker
https://docs.docker.com/engine/install/

Для windows доступен только Docker Desktop

Для linux можно выбрать server версию (она без gui)

## Склонировать к себе репозиторий с API
https://github.com/rincewizz/react-rslang-api

## Запустить docker с mongo
В репозитории с api заходим в папку docker-config.

В консоли запускаем `docker-compose up`.

(при первом запуске будут скачиваться образы, поэтому может занять какое-то время)

Для остановки докера нажимаем ctrl+c, а затем `docker-compose down`

## Запускаем сервер API
По инструкции создаем файл .env в корне приложения

В созданном файле:
```
PORT=8082
MONGO_CONNECTION_STRING=mongodb://root:secret@127.0.0.1:27017
JWT_SECRET_KEY=rqE9rpcTCJPXHUm9hmjbU6by4z34WWr7
JWT_REFRESH_SECRET_KEY=Aip71wEa0ShCicP1H6p2lnHksH6IB9uY
```

Затем, устанавливаем зависимости `npm i`
и запускам сервер `npm run start:dev`

## Загрузка слов
Устанавливаем и запускаем [Compass](https://www.mongodb.com/products/compass)

В поле URI вводим: `mongodb://root:secret@localhost:27017/?authMechanism=DEFAULT`

Заходим в базу `test` - там находятся уже сгенерированные приложением коллекции

Создаем новую коллекцию `words`

Переходим в коллекцию words, нажимаем "Import", выбираем путь к файлу (react-rslang-api/words/words.json) и формат файла JSON.
