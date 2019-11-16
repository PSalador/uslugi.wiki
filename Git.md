## Настрока git

[Установка git на centos](https://www.8host.com/blog/ustanovka-git-na-centos-7/)
В основном отсюда [Пошаговая инструкция по работе с git и github для студентов](https://github.com/andreiled/mipt-cs-4sem/wiki/%D0%9F%D0%BE%D1%88%D0%B0%D0%B3%D0%BE%D0%B2%D0%B0%D1%8F-%D0%B8%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%86%D0%B8%D1%8F-%D0%BF%D0%BE-%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B5-%D1%81-git-%D0%B8-github-%D0%B4%D0%BB%D1%8F-%D1%81%D1%82%D1%83%D0%B4%D0%B5%D0%BD%D1%82%D0%BE%D0%B2)
Скопировать репозиторий в каталог. Запускать команду в нужном каталоге, в нем он создаст папку uslugi и там будут все файлы
`git clone https://github.com/PSalador/uslugi.git`
Клонирование ветки `git clone -b develop https://github.com/orchidsoftware/platform.git`

Просмотреть конфигурацию - эти команды делать 1 раз
`git config --list`
Настройка конфигураций
```
git config user.name ivan.ivanov
git config user.email ivanov@example.com
```
Клонирование ветки 
`git checkout -b new_branch`
Анологично предыдущему:
Клонирование ветки: `git branch new_feature`
Переключиться на другую ветку: `git checkout new_feature`

Узнать в правильном ли каталоге, и какие изменение есть
`git status`

Обновление репозитория на сервере с github
`git pull` если с ветки `git pull origin develop`


Загрузка с сервера в github
1) Изменяем файлы, только после того как все норм и работает переходим к следующему шагу - не нужно после каждого сохранения заливать в github, если новый проект то `git init`, стравнение текущих изменений с последним коммитом `git diff HEAD`.
2) Командой `git add %file_path%` отмечаем все измененные и добавленные файлы или папки, для добавления всех папок `git add .`
3) Командой `git commit` добавляем описание к изменению - это изменение добавится ко всем измененным файлам (Выход - нажимаем esc потом :q или :wq и Enter) также можно использовать команду `git commit -m "%commit_message%"` добавить изменения к последнему своему коммиту `git commit -a --amend`
4) Можно посмотреть историю изменений `git log`, `git show` и `git log -p.`,.
5) Загрузка в репозиторий на github `git push origin master` далее вводим логин пароль. Загрузка в ветку `git push origin master:develop`, если клонировали с ветки то `git push origin develop`


Загрузка на fork  репозитория
1) в каталоге репозитория выполнить `git remote add salador https://github.com/psalador/platform.git`
где salador любое имя
2) смотрим информацию `git remote show salador`
3) загружаем `git push salador master` [доп информация](https://git-scm.com/book/ru/v1/%D0%92%D0%B5%D1%82%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B2-Git-%D0%9F%D0%B5%D1%80%D0%B5%D0%BC%D0%B5%D1%89%D0%B5%D0%BD%D0%B8%D0%B5)

Переписать с github
1) git fetch --all
2) git reset --hard origin/<branch_name>
[Отсюда](http://qaru.site/questions/92/how-do-i-force-git-pull-to-overwrite-local-files)

Удалить последний коммит
git reset HEAD^ --hard
переписать удаленный реп (-force) `git push origin master:userscreen -f`
