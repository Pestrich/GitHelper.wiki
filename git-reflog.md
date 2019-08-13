# Логи ссылок (Reference log)

Такие файлы находятся в директории .git/logs/:

#### Чтобы посмотреть reflog для ссылки HEAD, необходимо ввести команду:

`$ cat .git/logs/HEAD`

#### Для красивого вывода reflog'ов используют:

`$ git reflog master`

`$ git reflog` (без аргументов) - выведет reflog для HEAD

#### Вывод reflog'а с датой:

`$ git reflog --date=iso` - iso - это формат даты, есть другие.

#### Восстановить ветку из коммита reflog'а:

`$ git branch feature HEAD@{6}` - цифра в скобках показывает порядковый номер записи

#### Восстановить ветку из даты reflog'а:

`$ git branch feature HEAD@{'Дата из git reflog'}` - дата в кавычках

#### Переключиться на предыдущую ветку с которой был сделан checkout:

`$ git checkout @{-1}`

Работает так:
1. Смотрит git reflog.
2. Ищет запись со словом checkout и соответствующую номеру в кавычках.
3. Переключается на ветку с которой был выполнен checkout.

#### Очистить reflog:

`$ git reflog expire --expire=now --all`