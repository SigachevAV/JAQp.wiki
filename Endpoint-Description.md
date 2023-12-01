# User
## Register
### POST user/register?username="username"&&password="password"
Используется для создания пользователя с помощью логина и пароля
## Login
### POST user/login?username="username"&&password="password"
Используется для входа пользователя, в ответ возвращает токен сессии
```
{
  token: "token"
}
```
## Settings
### POST user/{id}/settings?first_name="first_name"&&token="token"
Используется для добавления или изменения имени пользователя
### POST user/{id}/settings?second_name="second_name"&&token="token"
Используется для добавления или изменения фамилии пользователя
### POST user/{id}/settings?last_name="last_name"&&token="token"
Используется для добавления или изменения отчества пользователя
### POST user/{id}/settings?birth_date="birth_date"&&token="token"
Используется для добавления или изменения даты рождения пользователя
# Quez
## ALL
### GET guez/all/{n}
Возвращает список из 9 квизов из списка всех отсортированных по дате создания
```
{
  [
    quez_name: "name"
    quez_id: "id"
    quez_img: "img_link"
  ],
  ...
  [
    quez_name: "name"
    quez_id: "id"
    quez_img: "img_link"
  ],
}
```
## Конкретный квиз
### GET quez/{id}
Возвращает список впоросов, имя, название, картинку, описание
```
{
  quez_name: "name"
  quez_img: "img_link"
  quez_decription: "description"
  quez_questions: ["question_id", ... "question_id"]
}
```