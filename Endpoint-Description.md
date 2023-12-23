# User
## Register
### POST user/register?username="username"&&password="password"
Используется для создания пользователя с помощью логина и пароля
## Login
### POST user/login?username="username"&&password="password"
Используется для входа пользователя, в ответ возвращает токен сессии
```
{
  token: "token",
  id: 1
}
```
## Get data
### GET user/{id}
Возвращает основные данные о пользователе без пароля в формате
```
{
  "id": 1,
  "username": "\"username\"",
  "role": 0,
  "createdAt": "2023-12-22T21:30:26.295274Z",
  "password": "",
  "firstName": "Firstname",
  "secondName": "sname",
  "lastName": "lname",
  "burthDate": "2023-12-22T00:00:00Z"
}
```
## Settings
### POST user/{id}/settings/first_name?first_name="first_name"&&token="token"
Используется для добавления или изменения имени пользователя
### POST user/{id}/settings/second_name?second_name="second_name"&&token="token"
Используется для добавления или изменения фамилии пользователя
### POST user/{id}/settings/last_name?last_name="last_name"&&token="token"
Используется для добавления или изменения отчества пользователя
### POST user/{id}/settings/birth_date?birth_date="birth_date"&&token="token"
Используется для добавления или изменения даты рождения пользователя. Должно передаваться в следующем формате
```
  YYYY-MM-DDT00:00:00Z
```
# Quez
## ALL
### GET guez/all/{n}
Возвращает список из 9 квизов из списка всех отсортированных по дате создания
```
{
  [
    {
      quez_name: "name"
      quez_id: "id"
      quez_aithor: "author"
      quez_tag: "tag"
      quez_img: "img_link"
      quez_date: "dd.MM.yyyy"
      quez_decription: "description"
  
    }
  ],
  ...
  [
    {
      quez_name: "name"
      quez_id: "id"
      quez_aithor: "author"
      quez_tag: "tag"
      quez_img: "img_link"
      quez_date: "dd.MM.yyyy"
      quez_decription: "description"
    }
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
  quez_aithor: "author"
  quez_tag: "tag"
  quez_date: "dd.MM.yyyy"
  quez_decription: "description"
  quez_questions: ["question_id", ... "question_id"]
}
```
### GET quez/{id}/result?token=TOKEN
Возвращает процент парвильных ответов
```
  {
    right: 0.88
  }
```
## Question
### GET question/{question_id}
```
{
  question_contents: "contents"
  question_isPic: bool
  question_answers: [answer_id ... answer_id]
}
```
## Answer
### GET answer/{answer_id}
```
{
  answer_contents: "contents"
  answer_isPic: bool
}
```
### POST answer/?answer_id=id&&token=token
Используется для того чтобы оставить ответ на вопрос.
