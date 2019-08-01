# Задание псевдонимов для команд Git

Псевдонимы можно создать как в конфигурационных файлах Git, так и в конфиге Bash, но важно понимать в чем разница.

#### Задание псевдонимов в конфигах Git:

`$ git config --global alias.co checkout`

`$ git config --global alias.br branch`

`$ git config --global alias.ci commit`

`$ git config --global alias.st status`

Теперь достаточно давать команды:

`$ git co`

`$ git br`

`$ git ci`

`$ git st`

То есть через задание алиасов в конфиге Git мы не избавляемся от необходимости писать команду git, но все же это короче.

Кроме того в эти команды так же можно подставлять параметры:

`$ git config --global alias.unstage ‘reset HEAD --‘`

Это делает эквивалентными следующие две команды:

`$ git unstage fileA`

`$ git reset HEAD fileA`