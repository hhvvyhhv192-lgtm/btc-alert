import requests, os

BOT_TOKEN = os.getenv("BOT_TOKEN")
CHAT_ID = os.getenv("CHAT_ID")
TARGET = 100000
MODE = "above"

def send_telegram(msg):
    url = f"https://api.telegram.org/bot{BOT_TOKEN}/sendMessage"
    requests.post(url, json={"chat_id": CHAT_ID, "text": msg})

def check():
    r = requests.get("https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd", timeout=15)
    price = r.json()["bitcoin"]["usd"]
    print(f"السعر الحالي: {price}")
    hit = (price >= TARGET) if MODE == "above" else (price <= TARGET)
    if hit:
        send_telegram(f"🔔 تنبيه BTC!\nالسعر الحالي: ${price:,}\nوصل لهدفك: ${TARGET:,}")

if __name__ == "__main__":
    check()
