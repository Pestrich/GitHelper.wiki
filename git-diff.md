# Просмотр разницы в Git

#### Просмотр разницы (что конкретно было изменено в файлах) между рабочим каталогом и индексом (staged area):

`$ git diff`

#### Просмотр разницы между последним коммитом и индексом:

`$ git diff —staged`

#### Сравнение файла в разных коммитах:

`$ git diff ffd6b37 c258082 —cc test.txt`

#### Смотрим изменения файла test.txt между двумя коммитами c помощью внешних утилит ExamDiffPro и P4Merge:

`$ git difftool 9491cc8 02c1df6 —tool=edp —cc test.txt`

`$ git difftool 9491cc8 02c1df6 —tool=p4m —cc test.txt`