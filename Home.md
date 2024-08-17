## Установка и запуск

Следуйте этим шагам для клонирования и запуска проекта:

1. **Клонируйте репозиторий:**
   ```bash
   git clone git@github.com:sofiya05/yacut.git
   ```
2. **Перейдите в директорию проекта:**
   ```bash
   cd yacut
   ```
3. **Создайте виртуальное окружение:**
   ```bash
   python -m venv venv
   ```
4. **Активируйте виртуальное окружение:**
   - На Windows:
     ```bash
     venv\Scripts\activate
     ```
   - На macOS и Linux:
     ```bash
     source venv/bin/activate
     ```
5. **Обновите pip:**
   ```bash
   pip install --upgrade pip
   ```
6. **Установите зависимости:**
   ```bash
   pip install -r requirements.txt
   ```
7. **Настройте базу данных:**
   ```bash
   flask db upgrade
   ```
8. **Запустите приложение:**
   ```bash
   flask run
   ```

Теперь приложение должно быть доступно по адресу [`http://127.0.0.1:5000/`](http://127.0.0.1:5000/).