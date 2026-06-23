import os
import json
import time
import requests
from openai import OpenAI
from dotenv import load_dotenv

load_dotenv()

OPENAI_KEY = os.getenv("OPENAI_API_KEY")
CLIENT_ID = os.getenv("TOSS_CLIENT_ID")
CLIENT_SECRET = os.getenv("TOSS_CLIENT_SECRET")
BASE_URL = os.getenv("TOSS_API_BASE_URL", "https://openapi.tossinvest.com")

print(f"🔍 [디버깅] 로드된 OpenAI Key 확인: {str(OPENAI_KEY)[:10]}...") 

OPENAI_CLIENT = OpenAI(api_key=OPENAI_KEY)

_ACCESS_TOKEN = None
_TOKEN_EXPIRES_AT = 0
_ACCOUNT_SEQ = None  
def get_access_token():
    global _ACCESS_TOKEN, _TOKEN_EXPIRES_AT
    now = time.time()
    
    if _ACCESS_TOKEN and now < (_TOKEN_EXPIRES_AT - 60):
        return _ACCESS_TOKEN
        
    print("📡 [Toss API] 새로운 Access Token을 발급받는 중...")
    url = f"{BASE_URL}/oauth2/token"
    
    payload = {
        "grant_type": "client_credentials",
        "client_id": CLIENT_ID,
        "client_secret": CLIENT_SECRET
    }
    
    try:
        response = requests.post(url, json=payload)
        response.raise_for_status()
        data = response.json()
        
        _ACCESS_TOKEN = data.get("access_token")
        expires_in = data.get("expires_in", 3600)
        _TOKEN_EXPIRES_AT = now + expires_in
        return _ACCESS_TOKEN
    except Exception as e:
        print(f"❌ 토큰 발급 실패: {e}")
        return None

def get_headers(include_account=False):
    token = get_access_token()
    headers = {
        "Authorization": f"Bearer {token}",
        "Content-Type": "application/json"
    }
    if include_account:
        global _ACCOUNT_SEQ
        if not _ACCOUNT_SEQ:
            _ACCOUNT_SEQ = fetch_and_cache_account_seq()
        headers["X-Tossinvest-Account"] = _ACCOUNT_SEQ
    return headers

def fetch_and_cache_account_seq():
    url = f"{BASE_URL}/v1/accounts"
    try:
        response = requests.get(url, headers=get_headers(include_account=False))
        response.raise_for_status()
        res_data = response.json()
        account_list = res_data.get("data", {}).get("result", [])
        if account_list:
            return account_list[0].get("accountSeq")
    except Exception as e:
        print(f"⚠️ 계좌 조회 실패(시뮬레이션 모드로 전환 또는 API 확인 요망): {e}")
    return "mock_account_seq_12345"


def get_stock_prices(symbols: str):
    """국내/해외 주식 종목의 실시간 현재가 정보를 다건 조회합니다. (예: '005930,AAPL,TSLA')"""

    url = f"{BASE_URL}/v1/market/prices?symbols={symbols}"
    
    if not CLIENT_ID or CLIENT_ID.startswith("tsck_live_your"):
        mock_prices = {}
        for sym in symbols.split(","):
            sym = sym.strip().upper()
            if sym == "AAPL": mock_prices["AAPL"] = {"price": 185.5, "currency": "USD"}
            elif sym == "005930": mock_prices["005930"] = {"price": 75000, "currency": "KRW"}
            else: mock_prices[sym] = {"price": 100.0, "currency": "USD"}
        return {"status": "SUCCESS", "result": mock_prices}

    try:
        response = requests.get(url, headers=get_headers())
        return response.json()
    except Exception as e:
        return {"error": str(e)}

def order_stock(symbol: str, side: str, amount: float, currency: str):
    """토스증권의 특장점인 금액(소수점) 단위 주문 또는 수량 주문을 처리합니다."""
    url = f"{BASE_URL}/v1/orders"
    payload = {
        "symbol": symbol.upper(),
        "side": side.upper(),
        "amount": amount,
        "currency": currency
    }
    
    print(f"\n🛑 [보안 가드레일 제어권 발동]")
    print(f"🚨 AI가 다음 주문을 실행하려고 합니다: [{side.upper()}] {symbol.upper()} - {amount:,} {currency}")
    confirm = input("정말 주문을 전송할까요? (y/n): ").strip().lower()
    
    if confirm != 'y':
        return {"status": "CANCELLED", "message": "사용자가 주문을 거절하여 취소되었습니다."}

    if not CLIENT_ID or CLIENT_ID.startswith("tsck_live_your"):
        return {"status": "SUCCESS", "order_id": "mock_ord_9999", "message": "주문이 가상으로 처리되었습니다."}

    try:
        response = requests.post(url, json=payload, headers=get_headers(include_account=True))
        return response.json()
    except Exception as e:
        return {"error": str(e)}

tools = [
    {
        "type": "function",
        "function": {
            "name": "get_stock_prices",
            "description": "한 개 또는 여러 개의 주식 종목 티커/종목코드를 받아 실시간 가격을 조회합니다.",
            "parameters": {
                "type": "object",
                "properties": {
                    "symbols": {"type": "string", "description": "조회할 주식 기호. 여러 개일 경우 쉼표로 구분 (예: 'AAPL,005930')"}
                },
                "required": ["symbols"]
            }
        }
    },
    {
        "type": "function",
        "function": {
            "name": "order_stock",
            "description": "지정한 주식을 지정한 통화 및 금액만큼 매수하거나 매도 주문을 넣습니다.",
            "parameters": {
                "type": "object",
                "properties": {
                    "symbol": {"type": "string", "description": "주식 티커 혹은 종목코드 (예: AAPL, 005930)"},
                    "side": {"type": "string", "enum": ["BUY", "SELL"], "description": "매수(BUY) 혹은 매도(SELL)"},
                    "amount": {"type": "number", "description": "주문할 총 금액 또는 자산 규모"},
                    "currency": {"type": "string", "enum": ["USD", "KRW"], "description": "결제 통화 단위"}
                },
                "required": ["symbol", "side", "amount", "currency"]
            }
        }
    }
]

def chat_with_invest_assistant(user_input: str):
    print(f"\n👤 유저: {user_input}")
    
    messages = [
        {
            "role": "system", 
            "content": "너는 토스증권 Open API와 실시간으로 연결된 전문 대화형 투자 에이전트야. 사용자가 주가 조회나 주문을 요청하면 도구를 활용해 신속히 돕고 결과를 깔끔하게 해석해줘."
        },
        {"role": "user", "content": user_input}
    ]
    
    try:
        response = OPENAI_CLIENT.chat.completions.create(
            model="gpt-4o",  
            messages=messages,
            tools=tools,
            tool_choice="auto"
        )
    except Exception as e:
        print(f"\n❌ OpenAI API 호출 중 에러가 발생했습니다!")
        print(f"상세 에러 내용: {e}")
        return  
    response_message = response.choices[0].message
    tool_calls = response_message.tool_calls
    
    if tool_calls:
        messages.append(response_message)
        
        for tool_call in tool_calls:
            func_name = tool_call.function.name
            func_args = json.loads(tool_call.function.arguments)
            
            print(f"🤖 AI 분석: 토스 API의 '{func_name}' 함수 호출을 준비합니다.")
            
            if func_name == "get_stock_prices":
                result = get_stock_prices(symbols=func_args.get("symbols"))
            elif func_name == "order_stock":
                result = order_stock(
                    symbol=func_args.get("symbol"),
                    side=func_args.get("side"),
                    amount=func_args.get("amount"),
                    currency=func_args.get("currency")
                )
            else:
                result = {"error": "지원하지 않는 기능입니다."}
                
            messages.append({
                "tool_call_id": tool_call.id,
                "role": "tool",
                "name": func_name,
                "content": json.dumps(result, ensure_ascii=False)
            })
            
        final_response = OPENAI_CLIENT.chat.completions.create(
            model="gpt-4o",
            messages=messages
        )
        print(f"🤖 AI 비서: {final_response.choices[0].message.content}")
    else:
        print(f"🤖 AI 비서: {response_message.content}")

if __name__ == "__main__":
    print("토스증권  AI 투자 비서 on")
    print("종료하려면 '종료' 또는 'exit'를 입력하세요.")
    
    while True:
        try:
            user_text = input("\n명령을 입력하세요: ").strip()
            if user_text.lower() in ['exit', '종료', 'q']:
                print("비서를 종료합니다. 성투하세요!")
                break
            if not user_text:
                continue
                
            chat_with_invest_assistant(user_text)
        except KeyboardInterrupt:
            break
