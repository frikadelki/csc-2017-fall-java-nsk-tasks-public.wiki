#### Алгоритм сдачи задачи
* Делаем форк основного репозитория на аккаунте cscenter.
* Клонируем свой форк `git clone private-repo-url some-work-dir`
> Все команды после этой точки предполагают запуск в директории, в которую был склонирован репозиторий
* Переключаемся на ветку с задачей `git checkout -b <github-login>/task01/root`
* Пишем код, делаем регулярные коммиты
```
    git add *
    git status
    git commit -m "Commit message."
```
* После того, как вам кажется, что задача готова к сдаче, убеждаемся, что код проходит все необходимые проверки.
* Чекстайл
```
    ./gradlew :task-01-containers:checkstyleMain
    ./gradlew :task-01-containers:checkstyleTest
    ./gradlew :task-01-containers:checkstyleMain :task-01-containers:checkstyleTest
```
* Юнит-тесты 
```
    ./gradlew :task-01-containers:test`
```
* Скомпилировать, собрать джар, прогнать чекстайл, собрать юнит-тесты, прогнать юнит-тесты, прогнать чекстайл юнит-тестов
```
    ./gradlew :task-01-containers:build`
```
* Делаем пуш в свой приватный репозиторий
```
    git push private-github-fork-remote-name +<github-login>/task01/root
```
* Создаем пулл-реквест в своем приватном форке, `base`:`develop`, `compare`:`<github-login>/task01/root`.
* Название пулл-реквеста `<github-login> Task XX - Attempt Y` или `Task XX - Audit Y`. (XX - номер задачи, Y - номер попытки сдачи/аудита)
* Дожидаемся прохождения автоматических проверок.
* Проходим код-ревью.
* После исправления всех замечаний по результатам код-ревью, прохождения всех автоматических проверок, получения аппрува на пулл реквест от преподавателя, и мерджа корневой ветки задачи `<github-login>/taskXX/root` в `develop` - задача считается принятой.