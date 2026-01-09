from flask import Flask, render_template, request, jsonify
import json
import os
from datetime import datetime

# Initialize Flask with the current directory as the template folder
app = Flask(__name__, template_folder='.')
DATA_FILE = 'data.json'

def load_data():
    if not os.path.exists(DATA_FILE):
        return []
    try:
        with open(DATA_FILE, 'r') as f:
            return json.load(f)
    except json.JSONDecodeError:
        return []

def save_message(msg, name=None, mobile=None, email=None, location=None, company=None, company_location=None, designation=None, request_type="inquiry", whatsapp=None):
    data = load_data()
    entry = {
        'timestamp': datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
        'message': msg,
        'type': request_type
    }
    if name:
        entry['name'] = name
    if mobile:
        entry['mobile'] = mobile
    if email:
        entry['email'] = email
    if whatsapp:
        entry['whatsapp'] = whatsapp
    if location:
        entry['location'] = location
    if company:
        entry['company'] = company
    if company_location:
        entry['company_location'] = company_location
    if designation:
        entry['designation'] = designation
    data.append(entry)
    with open(DATA_FILE, 'w') as f:
        json.dump(data, f, indent=4)

@app.route('/')
def index():
    return render_template('portfolio.html')

@app.route('/send_message', methods=['POST'])
def send_message():
    data = request.get_json()
    if data and 'message' in data:
        save_message(
            data['message'],
            name=data.get('name'),
            mobile=data.get('mobile'),
            email=data.get('email'),
            location=data.get('location'),
            company=data.get('company'),
            company_location=data.get('company_location'),
            designation=data.get('designation'),
            request_type=data.get('type', 'inquiry'),
            whatsapp=data.get('whatsapp')
        )
        return jsonify({"status": "success"}), 200
    return jsonify({"error": "No message provided"}), 400

@app.route('/cv')
def cv():
    return render_template('cv.html')

if __name__ == '__main__':
    app.run(debug=True)
