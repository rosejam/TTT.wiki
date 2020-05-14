```
algo = TradingAlgorithm(initialize=initialize, handle_data=handle_data)
```

TradingAlgorithm 사용 시 `JSONDecodeError` 발생

이를 처리하기 위해서는 `https://iexcloud.io/`에 가입 후 이메일 인증을 통해 token값을 발급받아야 함

우리팀은 제가 받은 토큰값 사용하세요~

`C:\Anaconda3\envs\py35\Lib\site-packages\zipline\data\benchmarks.py`

```
def get_benchmark_returns(symbol):
    ...

    token = 'pk_cb32057a4dc649518f704da91c08a83f'
    r = requests.get(
        # 'https://api.iextrading.com/1.0/stock/{}/chart/5y'.format(symbol)
        'https://cloud.iexapis.com/stable/stock/{}/chart/5y?token={}'.format(symbol, token)
    )

    ...
```

참조: https://duzi077.tistory.com/320