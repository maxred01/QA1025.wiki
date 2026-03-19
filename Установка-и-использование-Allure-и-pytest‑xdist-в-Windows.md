Содержание

· 1. Установка Allure Commandline на Windows
  · Проверка наличия Java
  · Способ 1: Установка через Scoop
  · Способ 2: Установка через Chocolatey
  · Способ 3: Ручная установка
  · Проверка установки Allure
· 2. Установка необходимых пакетов Python
· 3. Использование Allure в Python‑тестах
  · Пример теста с Allure‑декораторами
  · Запуск тестов с сохранением результатов Allure
  · Просмотр отчёта
· 4. Установка и использование pytest‑xdist
  · Основные возможности
  · Совместное использование с Allure
· 5. Полный пример рабочего процесса
· 6. Возможные проблемы

---

1. Установка Allure Commandline на Windows

Allure требует Java Runtime Environment (JRE) версии 8 или выше.

Проверка наличия Java

Откройте командную строку (cmd) или PowerShell и выполните:

```bash
java -version
```

Если Java не установлена, скачайте её с официального сайта Oracle или используйте OpenJDK.

Способ 1: Установка через Scoop (рекомендуется)

Scoop — менеджер пакетов для Windows.

1. Установите Scoop (в PowerShell):
   ```powershell
   Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
   irm get.scoop.sh | iex
   ```
2. Установите Allure:
   ```powershell
   scoop install allure
   ```

Способ 2: Установка через Chocolatey

Если у вас установлен Chocolatey:

```powershell
choco install allure
```

Способ 3: Ручная установка

1. Скачайте архив allure-commandline с GitHub releases (например, allure-2.24.1.zip).
2. Распакуйте архив, например, в C:\allure.
3. Добавьте путь к папке bin в переменную окружения PATH:
   · Откройте Система → Дополнительные параметры системы → Переменные среды.
   · В разделе Переменные среды пользователя найдите переменную Path, выберите Изменить → Создать и добавьте C:\allure\bin.
   · Нажмите ОК во всех окнах.
4. Перезапустите командную строку.

Проверка установки Allure

Выполните в командной строке:

```bash
allure --version
```

Вы должны увидеть номер версии Allure.

---

2. Установка необходимых пакетов Python

Убедитесь, что у вас установлен Python (версия 3.6 или выше).
В командной строке выполните:

```bash
pip install pytest allure-pytest pytest-xdist
```

Эти пакеты обеспечат:

· pytest — фреймворк для тестирования;
· allure-pytest — интеграция Allure с pytest;
· pytest-xdist — параллельный запуск тестов.

---

3. Использование Allure в Python‑тестах

Allure позволяет добавлять к тестам метаданные: фичи, истории, шаги, вложения и т.д.

Пример теста с Allure‑декораторами

Создайте файл test_sample.py:

```python
import allure
import pytest

@allure.feature("Авторизация")
@allure.story("Успешный вход")
@allure.title("Тест входа с правильным паролем")
@allure.severity(allure.severity_level.CRITICAL)
def test_login_success():
    with allure.step("Открыть страницу входа"):
        # Здесь код открытия страницы
        pass
    with allure.step("Ввести логин и пароль"):
        # Ввод данных
        pass
    with allure.step("Нажать кнопку 'Войти'"):
        # Клик
        pass
    with allure.step("Проверить, что отображается приветствие"):
        assert True  # заглушка

@allure.feature("Авторизация")
@allure.story("Неудачный вход")
def test_login_failure():
    allure.attach("Лог ошибки", "Текст ошибки", allure.attachment_type.TEXT)
    assert False  # тест упадёт
```

Запуск тестов с сохранением результатов Allure

Выполните в командной строке:

```bash
pytest --alluredir=allure-results
```

В папке allure-results появятся XML-файлы с результатами.

Просмотр отчёта

1. Запустить встроенный веб‑сервер Allure (откроется браузер):
   ```bash
   allure serve allure-results
   ```
2. Сгенерировать статический отчёт (можно открыть позже):
   ```bash
   allure generate allure-results -o allure-report
   allure open allure-report
   ```

---

4. Установка и использование pytest‑xdist

Пакет pytest-xdist уже установлен (см. пункт 2). Он позволяет запускать тесты параллельно в нескольких процессах.

Основные возможности

· Запуск тестов на N ядрах:
  ```bash
  pytest -n 4
  ```
· Автоматическое определение числа CPU:
  ```bash
  pytest -n auto
  ```
· Распределение тестов по процессам (по умолчанию — по модулям, можно изменить).

Совместное использование с Allure

Просто добавьте параметры --alluredir и -n:

```bash
pytest --alluredir=allure-results -n auto
```

Allure‑плагин корректно работает с xdist: результаты от разных процессов записываются в одну папку (каждый процесс создаёт свои файлы с уникальными именами).

---

5. Полный пример рабочего процесса

1. Убедитесь, что Java и Allure установлены.
2. Установите пакеты:
   ```bash
   pip install pytest allure-pytest pytest-xdist
   ```
3. Напишите тесты (как в примере выше).
4. Запустите тесты параллельно с сохранением результатов:
   ```bash
   pytest --alluredir=allure-results -n auto
   ```
5. Просмотрите отчёт:
   ```bash
   allure serve allure-results
   ```

---

6. Возможные проблемы

· Allure не найден: проверьте, что путь к allure.bin добавлен в PATH или перезапустите терминал после установки.
· Ошибки Java: убедитесь, что Java установлена и её версия 8+.
· Конфликты записи в allure-results: при использовании xdist папка allure-results должна быть доступна на запись для всех процессов. Плагин allure-pytest самостоятельно генерирует уникальные имена файлов, поэтому конфликтов не возникает.
· Параллельный запуск с xdist и отчётами Allure: все декораторы и вложения работают как обычно.

---
