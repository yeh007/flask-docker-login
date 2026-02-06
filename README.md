# flask-docker-login

Codespace實作，網頁登入，python，顯示 hello world，以上使用docker完成

很好，我來幫你設計一個 在 GitHub Codespaces 中，使用 Docker 容器完成 Python Flask 網頁登入 → 顯示 Hello World 的完整實作流程。這樣你就能在雲端環境裡用 Docker 管理應用，保持一致性與可攜性。
📂 專案結構
程式碼

flask-docker-login/
├── app.py
├── requirements.txt
├── Dockerfile
└── docker-compose.yml

1. requirements.txt
txt

flask

2. app.py（Flask 登入程式）
python

from flask import Flask, request, redirect, url_for

app = Flask(__name__)

USERNAME = "admin"
PASSWORD = "1234"

@app.route('/')
def home():
    return redirect(url_for('login'))

@app.route('/login', methods=['GET', 'POST'])

def login():
    if request.method == 'POST':
        user = request.form['username']
        pwd = request.form['password']
        if user == USERNAME and pwd == PASSWORD:
            return redirect(url_for('hello'))
        else:
            return "登入失敗，請重試！"
    return '''
        <form method="post">
            使用者名稱: <input type="text" name="username"><br>
            密碼: <input type="password" name="password"><br>
            <input type="submit" value="登入">
        </form>
    '''

@app.route('/hello')
def hello():
    return "Hello, World!"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8000)

3. Dockerfile
dockerfile

# 使用官方 Python 映像
FROM python:3.10-slim

# 設定工作目錄
WORKDIR /app

# 複製需求檔與程式碼
COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

# 啟動 Flask
CMD ["python", "app.py"]

4. docker-compose.yml
yaml

version: "3.9"
services:
  web:
    build: .
    ports:
      - "8000:8000"

🚀 在 Codespaces 中執行

    啟動 Codespace → 打開 Terminal。

    建立 Docker 映像並啟動容器：

bash

docker-compose up --build

    在 Codespaces 的 Ports 面板，將 8000 設為 Public。

    打開瀏覽器 → https://<你的-codespace-URL>/login。

    輸入帳號 admin、密碼 1234 → 成功登入後顯示：

程式碼

Hello, World
🔒 延伸方向

    加入 SQLite 資料庫（用 docker-compose 加一個 DB service）。

    使用 Flask-Login 管理 Session。

    加上 Nginx 反向代理，模擬真實部署。

要不要我幫你把這個 Docker 架構圖畫出來，清楚呈現「Browser → Codespaces → Docker → Flask → Hello World」的流程？
