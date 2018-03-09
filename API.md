### 1. Создание события посещения сайта пользователем. 
Метод создает событие и возвращает дневную статистику

**Метод:** GET

**URL:** http://localhost:8080/api/visit?userId={id}&pageURL={url}

**Входные параметры:**

userId — Идентификатор пользователя — int

pageURL — Идентификатор страницы сайта — String

**Response:**
`{"totalNumberOfVisits":1,"numberOfUniqueUsers":1}`

### 2. Получение статистики посещения за произвольный период. 
Метод возвращает статистику за определенный период

**Метод:** GET

**URL:** http://localhost:8080/api/statistics?from={date}&to={date}

**Входные параметры:**
[формат yyyy-MM-dd]

from — дата начала периода — String 

to — дата конца периода — String

**Response:**
`{"totalNumberOfVisits":25,"numberOfUniqueUsers":4,"numberOfRegularUsers":2}`