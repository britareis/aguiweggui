from flask import Flask, request, jsonify
from flask_cors import CORS
from bot import website_lead_handler
import json

app = Flask(__name__)
CORS(app)  # Разрешаем запросы с других доменов

@app.route('/lead', methods=['POST'])
def handle_lead():
    """Обработка заявок с сайта"""
    try:
        # Получаем данные из формы
        data = request.get_json()
        
        name = data.get('name', '').strip()
        telegram = data.get('telegram', '').strip()
        
        # Очищаем username от лишних символов
        telegram_clean = telegram.replace('@', '').replace('https://t.me/', '')
        
        if not name or not telegram_clean:
            return jsonify({
                'success': False, 
                'message': 'Имя и Telegram обязательны'
            }), 400
        
        # Отправляем в бота
        success = website_lead_handler(name, telegram_clean)
        
        return jsonify({
            'success': True,
            'message': 'Заявка обработана! Чек-лист будет отправлен в Telegram'
        })
        
    except Exception as e:
        print(f"Ошибка: {e}")
        return jsonify({
            'success': False,
            'message': 'Ошибка сервера'
        }), 500

@app.route('/health', methods=['GET'])
def health_check():
    """Проверка работы сервера"""
    return jsonify({'status': 'OK', 'message': 'Сервер работает!'})

if __name__ == '__main__':
    print("🌐 Веб-сервер запущен на http://localhost:5000")
    print("Эндпоинт для заявок: POST /lead")
    app.run(debug=True, host='0.0.0.0', port=5000)