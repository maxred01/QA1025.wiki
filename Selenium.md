# Инструкция по работе с Selenium и Python

## Оглавление
1. [Установка и настройка](#установка-и-настройка)
2. [Базовое использование](#базовое-использование)
3. [Примеры с комментариями](#примеры-с-комментариями)
4. [Лучшие практики](#лучшие-практики)
5. [Интеграция с GitHub](#интеграция-с-github)

---

## Установка и настройка

### 1. Установка Python
Убедитесь, что Python установлен:
```bash
python --version
# Рекомендуется версия 3.8+
```

### 2. Установка Selenium
```bash
pip install selenium
```

### 3. Установка WebDriver
- **ChromeDriver** (для браузера Chrome):
  1. Скачайте версию, совместимую с вашим Chrome: https://googlechromelabs.github.io/chrome-for-testing/
  2. Распакуйте файл и добавьте путь к нему в переменные среды (или укажите путь в коде)

---

## Базовое использование

### Инициализация браузера
```python
from selenium import webdriver
from selenium.webdriver.common.by import By

# Укажите путь к драйверу (пример для Windows)
driver = webdriver.Chrome(executable_path='C:/path/to/chromedriver.exe')

# Открыть страницу
driver.get("https://www.google.com")

# Закрыть браузер
driver.quit()
```

---

## Примеры с комментариями

### Пример 1: Поиск элемента и ввод текста
```python
# Открыть страницу
driver.get("https://www.google.com")

# Найти поле поиска по имени 'q'
search_box = driver.find_element(By.NAME, 'q')

# Ввести текст
search_box.send_keys("Selenium with Python")

# Эмулировать нажатие Enter
search_box.submit()
```

### Пример 2: Ожидание элемента
```python
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

# Ждать до 10 секунд, пока элемент не станет видимым
element = WebDriverWait(driver, 10).until(
    EC.visibility_of_element_located((By.ID, "result-stats"))
)
print(element.text)
```

---

## Лучшие практики

### 1. Используйте Page Object Model (POM)
Создайте классы для каждой страницы:
```python
class LoginPage:
    def __init__(self, driver):
        self.driver = driver
        self.username = (By.ID, "username")
        self.password = (By.ID, "password")
    
    def login(self, username, password):
        self.driver.find_element(*self.username).send_keys(username)
        self.driver.find_element(*self.password).send_keys(password)
        self.driver.find_element(By.TAG_NAME, "form").submit()
```

### 2. Закрывайте браузер после тестов
Всегда используйте `driver.quit()` в блоке `finally` или с `contextlib`.

---

## Интеграция с GitHub

### 1. Добавьте файл `requirements.txt`
```
selenium==4.0.0
```

### 2. Настройка GitHub Actions
Создайте файл `.github/workflows/tests.yml`:
```yaml
name: Selenium Tests

on: [push]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Set up Python
        uses: actions/setup-python@v2
        with:
          python-version: '3.9'
      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          sudo apt-get install -y chromium-chromedriver
      - name: Run tests
        run: python your_test_script.py
```

---

## Полезные ссылки
- [Официальная документация Selenium](https://www.selenium.dev/documentation/)
- [ChromeDriver Downloads](https://chromedriver.chromium.org/downloads)

---


---

## Основные методы Selenium с примерами

### 1. Поиск элементов
#### `find_element()` vs `find_elements()`
```python
# Найти первый элемент с тегом 'input'
element = driver.find_element(By.TAG_NAME, 'input')

# Найти все элементы с классом 'button' (возвращает список)
all_buttons = driver.find_elements(By.CLASS_NAME, 'button')
```

#### Поиск по разным стратегиям:
```python
# По ID
driver.find_element(By.ID, 'submit-btn')

# По XPath (поиск кнопки с текстом "Login")
driver.find_element(By.XPATH, '//button[text()="Login"]')

# По CSS селектору
driver.find_element(By.CSS_SELECTOR, 'div.content > p.highlight')
```

---

### 2. Взаимодействие с элементами
#### Клики и ввод текста
```python
# Пример заполнения формы логина
username = driver.find_element(By.ID, 'username')
password = driver.find_element(By.NAME, 'pass')

username.send_keys('test_user')  # Ввод текста
password.send_keys('secure_password123')
username.clear()  # Очистка поля
password.submit()  # Отправка формы
```

#### Работа с выпадающими списками
```python
from selenium.webdriver.support.select import Select

dropdown = Select(driver.find_element(By.ID, 'country'))
dropdown.select_by_visible_text('Russia')  # Выбор по тексту
dropdown.select_by_value('ru')            # Выбор по значению
dropdown.select_by_index(2)               # Выбор по индексу
```

---

### 3. Навигация и управление браузером
```python
# Переход по URL
driver.get('https://example.com')

# Назад/Вперед в истории браузера
driver.back()
driver.forward()

# Обновление страницы
driver.refresh()

# Управление окнами
driver.maximize_window()
driver.minimize_window()
driver.set_window_size(1024, 768)

# Скриншот
driver.save_screenshot('screenshot.png')
```

---

### 4. Ожидания (Waits)
#### Явные ожидания
```python
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

# Ожидание появления элемента
element = WebDriverWait(driver, 10).until(
    EC.presence_of_element_located((By.ID, "dynamic-element"))
)

# Ожидание кликабельности кнопки
button = WebDriverWait(driver, 15).until(
    EC.element_to_be_clickable((By.XPATH, '//button[@type="submit"]'))
)
button.click()
```

#### Неявные ожидания
```python
# Установить глобальное ожидание для всех find_element
driver.implicitly_wait(5)  # секунд
```

---

### 5. Работа с cookies
```python
# Добавить cookie
driver.add_cookie({'name': 'test', 'value': '123'})

# Получить все cookies
all_cookies = driver.get_cookies()

# Удалить конкретный cookie
driver.delete_cookie('test')

# Удалить все cookies
driver.delete_all_cookies()
```

---

### 6. JavaScript выполнение
```python
# Прокрутка страницы
driver.execute_script("window.scrollTo(0, document.body.scrollHeight);")

# Клик через JS (полезно для элементов, перекрытых другими элементами)
element = driver.find_element(By.ID, 'hidden-btn')
driver.execute_script("arguments[0].click();", element)

# Получение значения атрибута
title = driver.execute_script('return document.title;')
```

---

### 7. Работа с фреймами
```python
# Переключение на фрейм по имени
driver.switch_to.frame('iframe-name')

# Возврат к основному контенту
driver.switch_to.default_content()

# Переключение на родительский фрейм
driver.switch_to.parent_frame()
```

---

### 8. ActionChains (сложные взаимодействия)
```python
from selenium.webdriver.common.action_chains import ActionChains

actions = ActionChains(driver)

# Цепочка действий: наведение -> клик -> двойной клик
actions.move_to_element(menu_element)\
       .click(hidden_submenu)\
       .double_click(target_element)\
       .perform()

# Drag and drop
source = driver.find_element(By.ID, 'draggable')
target = driver.find_element(By.ID, 'droppable')
actions.drag_and_drop(source, target).perform()
```

---

### 9. Работа с вкладками
```python
# Открыть новую вкладку
driver.execute_script("window.open('');")

# Переключение между вкладками
driver.switch_to.window(driver.window_handles[1])  # Вторая вкладка

# Закрыть текущую вкладку
driver.close()
```

---

### 10. Пример комплексного использования
```python
def test_search():
    driver.get("https://ya.ru")
    search = WebDriverWait(driver, 10).until(
        EC.presence_of_element_located((By.ID, "text"))
    )
    search.send_keys("Selenium Python")
    search.submit()
    
    # Проверка результатов поиска
    results = WebDriverWait(driver, 10).until(
        EC.presence_of_all_elements_located((By.CSS_SELECTOR, ".serp-item"))
    )
    assert len(results) > 0, "No search results found"
    print(f"Found {len(results)} results")
```

---

## Рекомендации по методам

1. Всегда используйте явные ожидания (`WebDriverWait`) вместо `time.sleep()`
2. Для динамических элементов предпочитайте XPath с условиями (`contains()`, `starts-with()`)
3. Используйте CSS селекторы для максимальной производительности
4. Обрабатывайте исключения через `try/except` (например, `NoSuchElementException`)
5. Для кросс-браузерного тестирования используйте WebDriverManager:
```python
from webdriver_manager.chrome import ChromeDriverManager
driver = webdriver.Chrome(ChromeDriverManager().install())
```