# Основные команды Git

Git — система контроля версий. GitHub — сервис хранения репозиториев и совместной работы.

| Команда | Объяснение |
|---|---|
| `git config --global user.name "Tasci Nicolai"` | Устанавливает имя автора коммитов |
| `git config --global user.email "your-email@example.com"` | Устанавливает почту автора; замените пример своей почтой |
| `git config --list` | Показывает настройки Git |
| `git init` | Создаёт локальный репозиторий в текущей папке |
| `git clone https://github.com/tascinicolai-tech/Progect1.git` | Копирует существующий удалённый репозиторий |
| `git status` | Показывает состояние файлов |
| `git add .` | Подготавливает изменения текущей папки и подпапок к коммиту |
| `git commit -m "Add SRS"` | Сохраняет подготовленные изменения с сообщением |
| `git log --oneline` | Показывает краткую историю коммитов |
| `git diff` | Показывает неподготовленные изменения |
| `git branch` | Показывает список локальных веток |
| `git switch -c feature-report` | Создаёт ветку и переключается на неё |
| `git switch main` | Переключается на основную ветку |
| `git merge feature-report` | Объединяет указанную ветку с текущей |
| `git remote add origin URL` | Подключает удалённый репозиторий; URL нужно заменить адресом |
| `git remote -v` | Показывает адреса удалённых репозиториев |
| `git fetch origin` | Получает изменения без объединения |
| `git pull origin main` | Получает и интегрирует изменения основной ветки |
| `git push -u origin main` | Отправляет ветку main и устанавливает связь с удалённой веткой |

## Пример работы с этим репозиторием

```bash
git clone https://github.com/tascinicolai-tech/Progect1.git
cd Progect1
git status
git switch -c feature-report
# Отредактировать документацию
git add .
git commit -m "Update weekly report documentation"
git push -u origin feature-report
```

После отправки ветки можно открыть Pull Request на GitHub, проверить изменения и объединить их с main.

Это учебный пример команд для локального терминала. Исходные файлы документации добавлены через GitHub API, а не посредством выполнения этих команд.
