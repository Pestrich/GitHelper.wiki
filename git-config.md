# Задаем имя пользователя и электронную почту

#### Глобально для всех проектов текущего пользователя:

`$ git config —global user.name «John Doe»`
`$ git config —global user.email johndoe@example.com`

#### Для конкретного проекта (эти настройки переопределят глобальные):

`$ git config —local user.name «John Doe»`
`$ git config —local user.email johndoe@example.com`