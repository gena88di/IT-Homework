# Задание 03 — API

Выбран пользователь с `userId = 1`.

## GET пользователя
`GET https://jsonplaceholder.typicode.com/users/1`
Статус `200 OK` — данные пользователя получены. Ответ находится в `user.json`.

## GET постов
`GET https://jsonplaceholder.typicode.com/posts?userId=1`
Статус `200 OK` — получены посты пользователя. Ответ находится в `posts.json`.

## GET комментариев
`GET https://jsonplaceholder.typicode.com/comments?postId=1`
Статус `200 OK` — получены комментарии к посту 1. Ответ находится в `comments.json`.

## Ошибочный запрос
`GET https://jsonplaceholder.typicode.com/users/999`
Ожидаемый статус `404 Not Found`: пользователя с таким ID нет.

## POST
Адрес: `https://jsonplaceholder.typicode.com/posts`
Метод: `POST`
Заголовок: `Content-Type: application/json`

Тело:
```json
{
  "title": "My test post",
  "body": "This is my test post.",
  "userId": 1
}
```
Ожидаемый статус `201 Created`. Это тестовый сервис, поэтому запись не сохраняется постоянно.

## GET и POST
GET используют для получения данных. POST используют, чтобы отправить данные на сервер, например создать пост.

## Связи User → Post → Comment
У пользователя есть `id`. Поле `userId` в посте показывает автора. Поле `postId` в комментарии показывает, к какому посту он относится.

## Скриншоты
Добавьте четыре настоящих скриншота из ReqBin: GET пользователя, GET постов, ошибочный GET и POST. На каждом должны быть видны URL, ответ и HTTP-статус.
