## USER
### Регистрация нового пользователя через OAUTH
Тип запроса: 

## TOURNAMENT
### Создание турнира
Тип запроса: **POST**<br/>
Endpoint: **/api/tournaments/tournament/**<br/>
Body:<br/>
```javascript
{
  id: tournamentId // mongo db сама сгенерит его,
  name: string,
  description?: string,
  url?: string,
  imageUrl?: string,
  createdAt: Date, // проставляем дату на сервере
  startAt: Date, // предположительное ВРЕМЯ начала и день КОГДА будет проходить турнир
  rewards: [{ rewardId, rewardPositionId }], // если юзер не передал награды, то сохраняем пустой массив []
  price: number, // стоимость участия, если 0 - то бесплатно.
  rules: [{ ruleId: number }], // Массив правил. Правила - статическая сущность.
  isReady: boolean, // По умолчанию false,
  winnerId: userId, // По умолчанию null,
  creatorId: userId, // id юзера создавшего турнир,
  summoners: [userId], // массив игроков, которые будут участвовать в матчах (их должно быть 10), по умолчанию [],
  applicants: [userId], // игроки, которые хотят принять участие в турнире в качестве summoners, по умолчанию [],
  viewers: [{ userId, summoners: [userId] }], // это зрители, которые заплатили деньги за участие в турнире и выбрали своих кандидатов (summoners) за достижениях которых они будут получать баллы в соответствии с rules, по умолчанию [],
}
```

### Редактирование турнира
Тип запроса: **PUT**<br/>
Endpoint: **/api/tournaments/tournament/:id**<br/>
Body:<br/>
```javascript
{
  name: string,
  description?: string,
  url?: string,
  imageUrl?: string,
  startAt: Date, // предположительное ВРЕМЯ начала и день КОГДА будет проходить турнир
  rewards: [{ rewardId, rewardPositionId }],
  price: number,
  summoners: [userId], // массив игроков, которые будут участвовать в матчах (их должно быть 10), по умолчанию [],
  applicants: [userId], // игроки, которые хотят принять участие в турнире в качестве summoners, по умолчанию [],
  viewers: [{ userId, summoners: [userId] }]
}
```

### Получение списка всех турниров
Тип запроса: **GET**<br/>
Endpoint: **/api/tournaments/**

### Получение определённого турнира
Тип запроса: **GET**<br/>
Endpoint: **/api/tournaments/tournament/:id**

### Получение списка турниров юзера
Тип запроса: **GET**<br/>
Endpoint: **/api/tournaments/user/:id**

### Принять участие в турнире
Тип запроса: **POST**<br/>
Endpoint: **/api/tournaments/tournament/:id/setup**<br/>
Body:<br/>
```javascript
{
  summoners: [userId], // массив призывателей, которых выбрал зритель в качестве своей фентези-команды
}
```