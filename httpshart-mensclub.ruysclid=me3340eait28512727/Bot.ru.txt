import requests
import time
import json
from datetime import datetime

# НАСТРОЙКИ БОТА
BOT_TOKEN = "ТВОЙ_ТОКЕН_БОТА"  # Замени на токен от @BotFather
ADMIN_CHAT_ID = "ТВОЙ_CHAT_ID"  # Твой Chat ID
LEAD_MAGNET_LINK = "https://drive.google.com/file/d/ТВОЙ_FILE_ID/view"  # Ссылка на чек-лист

# URL для Telegram API
TELEGRAM_API = f"https://api.telegram.org/bot{BOT_TOKEN}"

def send_message(chat_id, text):
    """Отправка сообщения"""
    url = f"{TELEGRAM_API}/sendMessage"
    data = {
        "chat_id": chat_id,
        "text": text,
        "parse_mode": "HTML"
    }
    response = requests.post(url, data=data)
    return response.json()

def get_user_by_username(username):
    """Получение информации о пользователе по username"""
    # Убираем @ если есть
    username = username.replace("@", "")
    
    # Попытка найти пользователя через поиск
    # Это работает только если пользователь уже писал боту
    try:
        url = f"{TELEGRAM_API}/getUpdates"
        response = requests.get(url)
        updates = response.json()
        
        if updates.get("ok"):
            for update in updates["result"]:
                if "message" in update:
                    user = update["message"]["from"]
                    if user.get("username") == username:
                        return user["id"]
        return None
    except:
        return None

def send_lead_magnet(username, client_name):
    """Отправка лид-магнита клиенту"""
    
    # Сообщение для клиента
    message = f"""🎉 Привет, {client_name}!

Спасибо за заявку! Вот твой чек-лист "5 шагов к прогревочной воронке":

📎 <a href="{LEAD_MAGNET_LINK}">Скачать чек-лист</a>

🎁 БОНУС: Первые 50 человек получают бесплатный разбор ниши!

Для получения бонуса напиши мне: @britonlyprod

Удачи с воронками! 🚀

—
Егор PROD"""

    # Получаем Chat ID пользователя
    user_chat_id = get_user_by_username(username)
    
    if user_chat_id:
        # Отправляем лид-магнит
        result = send_message(user_chat_id, message)
        
        if result.get("ok"):
            # Уведомляем админа об успешной отправке
            admin_message = f"✅ Лид-магнит отправлен пользователю @{username}"
            send_message(ADMIN_CHAT_ID, admin_message)
            return True
        else:
            # Уведомляем админа об ошибке
            admin_message = f"❌ Ошибка отправки @{username}: {result.get('description', 'Неизвестная ошибка')}"
            send_message(ADMIN_CHAT_ID, admin_message)
            return False
    else:
        # Пользователь не найден - просим написать боту
        admin_message = f"""⚠️ Пользователь @{username} не найден!

Возможные причины:
1. Пользователь еще не писал боту
2. Username изменился
3. Приватность настроек

🔧 Решение: Попроси клиента написать боту /start"""
        send_message(ADMIN_CHAT_ID, admin_message)
        return False

def handle_webhook_data(name, telegram_username):
    """Обработка данных с сайта"""
    
    # Логируем новую заявку
    admin_notification = f"""🎯 НОВАЯ ЗАЯВКА!

👤 Имя: {name}
📱 Telegram: @{telegram_username}
⏰ Время: {datetime.now().strftime('%d.%m.%Y %H:%M:%S')}

🤖 Попытка автоотправки..."""
    
    send_message(ADMIN_CHAT_ID, admin_notification)
    
    # Пытаемся отправить лид-магнит
    success = send_lead_magnet(telegram_username, name)
    
    return success

def get_updates():
    """Получение обновлений от Telegram"""
    url = f"{TELEGRAM_API}/getUpdates"
    response = requests.get(url)
    return response.json()

def process_updates():
    """Обработка команд боту"""
    updates = get_updates()
    
    if updates.get("ok"):
        for update in updates["result"]:
            if "message" in update:
                message = update["message"]
                chat_id = message["chat"]["id"]
                text = message.get("text", "")
                
                if text == "/start":
                    welcome_message = """👋 Привет! Я бот для рассылки чек-листов.

Если ты оставил заявку на сайте, то скоро получишь свой чек-лист!

Если что-то не пришло, напиши: @britonlyprod"""
                    
                    send_message(chat_id, welcome_message)

# Функция для вызова с сайта
def website_lead_handler(name, telegram_username):
    """Главная функция для обработки заявок с сайта"""
    return handle_webhook_data(name, telegram_username)

if __name__ == "__main__":
    print("🤖 Бот запущен!")
    print("Для тестирования вызовите:")
    print('website_lead_handler("Тестовое имя", "твой_username")')
    
    # Тестовый вызов (раскомментируй для теста)
    # website_lead_handler("Егор", "твой_username")