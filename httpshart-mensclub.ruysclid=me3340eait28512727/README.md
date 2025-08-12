# 🚀 Сайт Егора PROD - Продюсер нового поколения

Современный адаптивный сайт в стиле Миши Тимочко с прогревочными текстами по методике Алекса Хормози.

## 📁 Структура проекта

```
egor-prod-website/
├── index.html          # Главная страница
├── history.html        # Страница истории
├── services.html       # Страница услуг
├── styles.css          # Основные стили
├── script.js           # JavaScript функциональность
└── README.md           # Инструкция (этот файл)
```

## 🌟 Особенности сайта

- ✅ **Адаптивный дизайн** - работает на всех устройствах
- ✅ **Современные технологии** - HTML5, CSS3, ES6
- ✅ **Прогревочные тексты** - по методике Хормози
- ✅ **Минималистичный дизайн** - в стиле премиум сайтов
- ✅ **Анимации и эффекты** - плавные переходы
- ✅ **SEO оптимизация** - мета-теги и семантика
- ✅ **Формы обратной связи** - с валидацией
- ✅ **Интеграция с Telegram** - прямые ссылки

## 🛠 Как запустить сайт

### Вариант 1: Простое открытие файла
1. Скачайте все файлы в одну папку
2. Дважды кликните на файл `index.html`
3. Сайт откроется в браузере

### Вариант 2: Через локальный сервер (рекомендуется)

#### Если у вас установлен Python:
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

#### Если у вас установлен Node.js:
```bash
# Установите live-server глобально
npm install -g live-server

# Запустите сервер
live-server
```

#### Через VS Code:
1. Установите расширение "Live Server"
2. Откройте папку с сайтом в VS Code
3. Кликните правой кнопкой на `index.html`
4. Выберите "Open with Live Server"

## 📱 Тестирование на мобильных устройствах

1. Запустите локальный сервер
2. Узнайте IP-адрес компьютера:
   - Windows: `ipconfig`
   - Mac/Linux: `ifconfig`
3. На мобильном устройстве откройте: `http://[IP-адрес]:8000`

## 🎨 Кастомизация

### Изменение цветов
В файле `styles.css` найдите CSS-переменные в начале файла:
```css
:root {
    --primary-color: #ff6b6b;
    --secondary-color: #ffd93d;
    --background-color: #0a0a0a;
}
```

### Изменение контента
- **Тексты**: редактируйте HTML файлы
- **Изображения**: добавьте в папку и обновите пути в HTML
- **Ссылки**: замените ссылки на Telegram в HTML файлах

### Добавление новых страниц
1. Создайте новый HTML файл
2. Скопируйте структуру из существующих страниц
3. Обновите навигационное меню во всех файлах

## 📊 Интеграции

### Google Analytics
Добавьте код в `<head>` каждой страницы:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_TRACKING_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_TRACKING_ID');
</script>
```

### Yandex Metrica
Добавьте код перед `</head>`:
```html
<!-- Yandex.Metrica -->
<script type="text/javascript">
   (function(m,e,t,r,i,k,a){m[i]=m[i]||function(){(m[i].a=m[i].a||[]).push(arguments)};
   m[i].l=1*new Date();k=e.createElement(t),a=e.getElementsByTagName(t)[0],k.async=1,k.src=r,a.parentNode.insertBefore(k,a)})
   (window, document, "script", "https://mc.yandex.ru/metrica/tag.js", "ym");

   ym(METRICA_ID, "init", {
        clickmap:true,
        trackLinks:true,
        accurateTrackBounce:true
   });
</script>
```

### Telegram Bot для форм
В файле `script.js` найдите функцию `sendToTelegram` и замените:
```javascript
const TELEGRAM_BOT_TOKEN = 'ваш_токен_бота';
const TELEGRAM_CHAT_ID = 'ваш_chat_id';
```

## 🚀 Деплой на хостинг

### GitHub Pages (бесплатно)
1. Создайте репозиторий на GitHub
2. Загрузите файлы
3. В настройках репозитория включите GitHub Pages
4. Ваш сайт будет доступен по адресу: `https://username.github.io/repository-name`

### Netlify (бесплатно)
1. Зарегистрируйтесь на netlify.com
2. Перетащите папку с сайтом на страницу
3. Получите готовую ссылку

### Обычный хостинг
1. Купите домен и хостинг
2. Загрузите файлы через FTP в папку `public_html`
3. Сайт будет доступен по вашему домену

## 🔧 Оптимизация

### Сжатие изображений
- Используйте WebP формат для лучшего сжатия
- Оптимизируйте размеры под разные устройства

### Минификация
- CSS: используйте онлайн минификаторы
- JavaScript: сжимайте перед продакшеном
- HTML: удалите лишние пробелы и комментарии

### Кеширование
Добавьте в `.htaccess` (для Apache):
```apache
<IfModule mod_expires.c>
    ExpiresActive on
    ExpiresByType text/css "access plus 1 year"
    ExpiresByType application/javascript "access plus 1 year"
    ExpiresByType image/png "access plus 1 year"
    ExpiresByType image/jpg "access plus 1 year"
    ExpiresByType image/jpeg "access plus 1 year"
</IfModule>
```

## 📞 Поддержка

Если возникли вопросы по настройке или кастомизации сайта:
- Telegram: [@britonlyprod](https://t.me/britonlyprod)
- Описывайте проблему максимально подробно

## 🔒 Безопасность

- Регулярно обновляйте контент
- Делайте резервные копии
- Используйте HTTPS на продакшене
- Не храните чувствительные данные в коде

## 📈 Аналитика

### Важные метрики для отслеживания:
- Время загрузки страниц
- Конверсия форм
- Источники трафика
- Поведение пользователей

### Рекомендуемые инструменты:
- Google Analytics 4
- Yandex Metrica
- Google PageSpeed Insights
- GTmetrix

---

**Удачи с запуском! 🎉**

*Создано специально для Егора PROD*