# План правок для релиза 1.0.1

## 1. Верхнее меню браузера (`src/v92-topbar-menu.js`)
- **Кнопка «Сообщить о проблеме» (`data-topbar-link="report"`):**
  Добавить в объект `LINKS`:
  ```javascript
  report: {
    url: 'https://irgeztne.com',
    title: 'IRGEZTNE Report'
  }
  ```
- **Кнопка «О IRGEZTNE» (`data-topbar-link="about"`):**
  Убрать всплывающую статус-карточку (`topbarStatus`) и сделать прямой переход на сайт в новой вкладке:
  ```javascript
  about: {
    url: 'https://irgeztne.com',
    title: 'About IRGEZTNE'
  }
  ```

## 2. Кнопка выхода (`Exit`)
- Доработать поведение кнопки выхода из приложения (отложено с 1.0.0).

## 3. Проверка внешних ссылок (`mailto:`)
- Проверить в `main.js` открытие почтового клиента (`shell.openExternal`) при нажатии на кнопку «Открыть письмо» на странице `https://irgeztne.com`.
