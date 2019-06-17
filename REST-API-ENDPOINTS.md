## USER
### Авторизация пользователя через OAUTH
Тип запроса: **POST**<br/>
Endpoint: **/api/tournaments/tournament/oauth**<br/>
Если пользователя с данным email не существует, тогда создаём нового пользователя и авторизируем его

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
  creatorId: userId, // id юзера создавшего турнир - берем его текущий id
  summoners: [userId], // массив игроков, которые будут участвовать в матчах (их должно быть 10), по умолчанию [],
```

### Редактирование турнира
Тип запроса: **PUT**<br/>
Endpoint: **/api/tournaments/tournament/:id**<br/>
Body:<br/>
```javascript
{
  name: string,
  description: string,
  url: string,
  imageUrl: string,
  isReady: boolean, // отдельная кнопка
  summoners: [userId], // массив игроков, которые будут участвовать в матчах (их должно быть 10), по умолчанию [],
  applicants: [userId], // можно редактировать до начала турнира,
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

## REWARD
### Получение списка наград пользователя
Тип запроса: **GET**<br/>
Endpoint: **/api/rewards/my** // достаём из токена _id и по нему получаем награды
