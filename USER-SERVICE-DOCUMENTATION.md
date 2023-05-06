1. Registration. 
эндпойнт: http://localhost:6969/registration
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
эндпойнт: http://localhost:6969/user/password

3. Смена eмейла 
эндпойнт: http://localhost:6969/user/email

4. Биография пользователя
эндпойнт: http://localhost:6969/user/about

5. Получение списка пользователей
эндпойнт: http://localhost:6969/users