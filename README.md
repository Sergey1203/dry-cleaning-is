# Проверка версии и настройка автора коммитов
git --version
git config --global user.name "Левинзон С.М."
git config --global user.email "lsm0808@bk.ru"

# Создание папки проекта и инициализация репозитория
mkdir dry-cleaning-is
cd dry-cleaning-is
git init

# Проверка статуса, добавление файлов и первый коммит
git status
git add README.md .gitignore
git commit -m "Initial project setup"
git log

# Привязка удалённого репозитория GitHub и отправка изменений
git branch -M main
git remote add origin https://github.com<ваш-логин>/dry-cleaning-is.git
git push -u origin main
