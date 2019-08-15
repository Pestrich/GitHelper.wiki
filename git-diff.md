# Просмотр разницы в Git

#### Посмотреть изменения между рабочим каталогом и индексом (staged area):

`$ git diff`

#### Посмотреть изменения между рабочим каталогом и репозиторием:

`$ git diff HEAD`

#### Посмотреть изменения между последним коммитом и индексом (репозиторием и индексом):

`$ git diff --staged`

(или)

`$ git diff --cached`

#### Посмотреть изменения в файлах уже добавленных под коммит, но еще не зафиксированных командой git commit:

`$ git diff --cached`

#### Посмотреть изменения в двух разных ветках:

`$ git diff master feature`

(или)

`$ git diff master..feature`

#### Посмотреть что именно изменилось в feature с момента её отхождения от master:

`$ git diff master...feature`

(работает и в обратную сторону)

`$ git diff feature...master`

#### Посмотреть изменения в двух разных коммитах:

`$ git diff ffd6b37 c258082`

#### Посмотреть изменения файла в разных коммитах:

`$ git diff ffd6b37 c258082 —cc test.txt`

#### Посмотреть изменения файла test.txt между двумя коммитами c помощью внешних утилит ExamDiffPro и P4Merge:

`$ git difftool 9491cc8 02c1df6 --tool=edp —cc test.txt`

`$ git difftool 9491cc8 02c1df6 --tool=p4m —cc test.txt`

#### Картинка иллюстрирующая разницу между различными типами diff:

![](https://github.com/Pestrich/GitHelper/blob/master/git%20diff.png)