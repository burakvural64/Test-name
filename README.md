
import json
import urllib.request
from datetime import datetime, timezone

BASE = "https://testnet.binance.vision/api"
SYMBOL = "BTCUSDT"

def get_klines(interval, limit=100):
    url = f"{BASE}/v3/klines?symbol={SYMBOL}&interval={interval}&limit={limit}"
    with urllib.request.urlopen(url, timeout=15) as response:
        return json.loads(response.read())

def ema(values, period):
    alpha = 2 / (period + 1)
    result = values[0]
    for value in values[1:]:
        result = alpha * value + (1 - alpha) * result
    return result

def rsi(values, period=14):
    changes = [values[i] - values[i-1] for i in range(1, len(values))]
    gains = [max(x, 0) for x in changes[-period:]]
    losses = [max(-x, 0) for x in changes[-period:]]
    avg_gain = sum(gains) / period
    avg_loss = sum(losses) / period
    if avg_loss == 0:
        return 100
    return 100 - (100 / (1 + avg_gain / avg_loss))

def analyze(interval):
    candles = get_klines(interval)
    # Son mum kapanmamış olabileceği için çıkarılır.
    closes = [float(c[4]) for c in candles[:-1]]

    e9 = ema(closes[-60:], 9)
    e21 = ema(closes[-60:], 21)
    e50 = ema(closes[-60:], 50)
    current_rsi = rsi(closes)

    return {
        "interval": interval,
        "price": closes[-1],
        "ema9": e9,
        "ema21": e21,
        "ema50": e50,
        "rsi": current_rsi
    }

def main():
    m15 = analyze("15m")
    m5 = analyze("5m")

    buy = (
        m15["price"] > m15["ema50"]
        and m5["ema9"] > m5["ema21"]
        and m5["rsi"] > 50
    )

    result = {
        "time": datetime.now(timezone.utc).isoformat(),
        "symbol": SYMBOL,
        "signal": "BUY" if buy else "WAIT",
        "15m": m15,
        "5m": m5
    }

    print(json.dumps(result, indent=2))

if __name__ == "__main__":
    main()
