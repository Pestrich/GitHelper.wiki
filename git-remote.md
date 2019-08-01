# Работа с удаленными репозиториями

#### Просмотр удаленных репозиториев:

`$ git remote`

#### Более подробный вывод о них:

`$ git remote -v`

#### Добавление удаленного репозитория (вместо origin можно задать любое слово):

`$ git remote add origin https://github.com/UserName/UpRemote.git`

`$ git remote add tr https://github.com/UserName/UpRemote.git`

#### Получение изменений с удаленного репозитория под именем tr в локальную ветку tr:

`$ git fetch tr`

#### Отправка данных на удаленный репозиторий. Формат git push [удал. сервер] [локальная ветка]:

`$ git push origin master`

#### Инспекция удаленного репозитория git remote show [удал. сервер]:

`$ git remote show origin`

#### Переименование удаленных репозиториев (по существу переименование локальной ссылки на удаленный репозиторий):

`$ git remote rename <old_name> <new_name>`

`$ git remote rename tr newtr`

#### Удаление удаленного репозитория (попросту отключение от него — в примере от origin):

`$ git remote rm origin`

#### Удалить ветку serverfix на удаленном сервере:

`$ git push origin --delete serverfix`