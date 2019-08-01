# Задаем имя пользователя и электронную почту

#### Глобально для всех проектов текущего пользователя:

`$ git config —global user.name «John Doe»`
`$ git config —global user.email johndoe@example.com`

#### Для конкретного проекта (эти настройки переопределят глобальные):

`$ git config —local user.name «John Doe»`
`$ git config —local user.email johndoe@example.com`

# Просмотр настроек Git

#### Всех (глобальных, системных и локальных). Некоторые параметры могут появится в списке несколько раз, так как читаются из трех файлов настроек:

`$ git config —list`

#### Локальных для определенного проекта:

`$ git config —local —list`

#### Системных:

`$ git config —system —list`