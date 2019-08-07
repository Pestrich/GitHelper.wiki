# Задаем конфигурацию Git

#### Глобально для системы:

`$ git config --system user.name «John Doe»`

`$ git config --system user.email johndoe@example.com`

#### Глобально для всех проектов текущего пользователя (эти настройки переопределяют системные):

`$ git config --global user.name «John Doe»`

`$ git config --global user.email johndoe@example.com`

#### Для конкретного проекта (эти настройки переопределят глобальные):

`$ git config --local user.name «John Doe»`

`$ git config --local user.email johndoe@example.com`

# Просмотр настроек Git

#### Всех (глобальных, системных и локальных). Некоторые параметры могут появится в списке несколько раз, так как читаются из трех файлов настроек:

`$ git config --list`

#### Системных:

`$ git config --system --list`

#### Глобальных:

`$ git config --global --list`

#### Локальных для определенного проекта:

`$ git config --local --list`

# Удаление настроек Git

#### Удаление конкретных системных настроек:

`$ git config --system --unset user.name`

#### Удаление конкретных глобальных настроек:

`$ git config --global --unset user.name`

#### Удаление конкретных локальных настроек:

`$ git config --local --unset user.name`

`$ git config --unset user.name`

#### Удаление секции системных настроек:

`$ git config --system --remove-section user`

#### Удаление секции глобальных настроек:

`$ git config --global --remove-section user`

#### Удаление секции локальных настроек:

`$ git config --local --remove-section user`

`$ git config --remove-section user`

# Разное

#### Настройка русских шрифтов (cp1251) в Git

#### Настраиваем правильное отображение файлов с русскими названиями в командах Git:

`$ git config --local core.quotepath false`

#### Настраиваем кодировку Windows cp1251 для коммитов в Git:

`$ git config --local core.pager «iconv.exe -f cp1251 -t utf-8 | less»`

`$ git config --local i18n.commitEncoding utf8`

`$ git config --local i18n.logoutputencoding cp1251`

Эти команды точно работают в msysgit 1.9.5. Как будет в других версия не знаю. Но надеюсь, что в более новых тоже будет работать. Так же они правильно работают при установке Git из пакетов Cygwin.

#### Так же можно задать кодовую страницу для файлов проекта командой:

`$ git config --local i18n.filesEncoding windows-1251`

А вообще лучше вести проекты в кодировке UTF-8, если это возможно конечно.

#### Если у вас свой собственный репозиторий Git на сервере с само подписанным сертификатом, то перед любыми командами работы у удаленным репозиторием (clone, fetch, push, pull и т.п.), Git будет ругаться на само подписанный сертификат. Решить проблему можно изменив чуток конфиг:

`$ git config --local http.sslVerify false`

Или же перед каждой операцией работы с удаленным репозиторием вставлять доп команду:

`$ git -c http.sslVerify=false push origin newbranch`

#### Задание псевдонима в конфиге Git:

`$ git config --global alias.co checkout`

Теперь достаточно давать команду:

`$ git co`