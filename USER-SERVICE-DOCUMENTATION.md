1. Registration. 
эндпойнт: http://localhost:6969/registration
метод POST
С фронтенда прилетает json в следующем виде: 
{
"name": "Taras",
"email": "taras@sobaka.sobaka",
"password": "1211232133123"
}
Генерирует уникальный id пользователя (uuid), 
после чего данные отправляются в таблицу users 
пример структуры 
type User struct {
	Id       uuid.UUID `json:"id"`
	Name     string    `json:"name"`
	Email    string    `json:"email"`
	Password string    `json:"password"`
}
Коды ответа: 
Успех: 201 created
Ошибка: 400, 500 

2. Смена пароля
метод POST
эндпойнт: http://localhost:6969/user/password
Json:
{
"newPassword": "1211232133123",
"id": "cb6ace66-ec18-11ed-a05b-0242ac120003"
}

3. Смена eмейла 
метод POST
эндпойнт: http://localhost:6969/user/email
Json:
{
"newEmail": "1211232133123"
}

4. Биография пользователя
метод POST
эндпойнт: http://localhost:6969/user/about
Json:
{
"about": "1211232133123"
}

5. Получение списка пользователей
метод GET
эндпойнт: http://localhost:6969/users
ГЕТ запрос без тела. 
Возвращается джсон с массивом пользователей
{
"id": "cb6ace66-ec18-11ed-a05b-0242ac120003",
"name": "Taras",
"email": "taras@sobaka.sobaka",
"password": "1211232133123"
} 

6. Удаление пользователя
метод POST
эндпойнт: http://localhost:6969/user/delete
Json:
{
"id": "2f8b704c-d642-42ac-8815-b4bd5941c7cf"
}

7. Логин/авторизация пользователя
метод POST
эндпойнт: http://localhost:6969/login

json:
{
"email": "taras@sobaka.sobaka",
"password": "1211232133123"
} 

8. Получение пользователя по айдишке
МЕТОД GET
http://localhost:6969/user?id={user_id}
Json
{
"name": "Taras",
"email": "taras@sobaka.sobaka",
"about": "1211232133123"
}
