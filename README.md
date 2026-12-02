# python-learning
Системный администратор (Windows), учусь автоматизации на Python и Linux
с целью перейти в Cloud/DevOps. Здесь мои учебные проекты.
## Проекты
### log_report.py
Скрипт для анализа лог-файлов (app.log), который подсчитывает события по их уровням (например, INFO, WARNING, ERROR) и формирует отчёт (report.txt).
### calc.py
Калькулятор с меню и защитой от неверного ввода (`try/except`).
### day15.py
Запрос к GitHub API: функция `get_user` возвращает данные профиля или `None` при ошибке.
### day17.py # нужен интернет (запрос к GitHub API)
Запрашивает список публичных репозиториев через REST API, подсчитывает популярность языков программирования и сохраняет итоги в файл repos_report.txt.
## Как запустить
```bash
git clone git@github.com:VitalyGrigoryev/python-learning.git
cd python-learning
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python log_report.py
```
## Что дальше
- Bash-скрипты и автоматизация на Linux
- Работа с JSON/CSV и запуск скриптов с параметрами
- Тесты на pytest, затем Docker