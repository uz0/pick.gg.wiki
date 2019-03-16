### Не используем **else**
Почти всегда в коде можно избежать использования else. Стараемся так и делать.

Такой код:
```
if (isEqual) {
  ...
} else {
  ...
}
```
Можно заменить на такой:
```
if (!isEqual) {
  ... // тут вы делаете все, что хотели сделать в else
  return;
}

... // тут то, что хотели делать в if
```
### Вложенности
Избегаем больших вложенностей. По-хорошему, их не должно быть больше 2-х.

**Это плохо:**
```
if (tournament) {
  if (tournament.matches) {
    tournament.matches.forEach(match => {
      ...
    });
  }
}
```
Этот код можно переделать примерно так:
```
if (!tournament) {
  return;
}

if (!tournament.matches) {
  return;
}

tournament.matches.forEach(match => {
  ...
});
```