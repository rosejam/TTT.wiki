### 이동평균선

##### : 일정 기간 동안의 주가를 산술 평균한 값인 주가이동평균을 차례로 연결해 만든 선

- 2020.5.15의 '5일 이동평균' : 2020.5.11 ~ 2020.5.15 주가의 평균

- 각 일자 별 이동평균을 선으로 이으면 이동평균선이 됨



![image](uploads/9cf25b7a7e50bd8d160739709b7f9240/image.png)



- 보통 5일 이동평균선, 20일 이동평균선, 60일 이동평균선, 120일 이동평균선을 이용

---

### 백테스팅

##### Zipline: 알고리즘 트레이딩 라이브러리로서 백테스팅 기능을 제공(https://github.com/quantopian/zipline)

##### 백테스팅: 과거의 데이터를 바탕으로 테스트하는 것

- Zipline 백테스팅 시뮬레이션

![image](uploads/f37f58f4deb25e052f84c6f03d7c225d/image.png)

---

### 골든크로스와 데드크로스

: 주가 이동평균선을 이용하는 대표적인 기술적 분석 지표



##### 골든크로스

- 단기 이동평균선이 중·장기 이동평균선을 아래에서 위로 상향 돌파하면서 생기는 교차점

- 이동평균선이 일정 기간의 주가의 평균값을 의미하므로 골든크로스가 발생했다는 것은 최근 주가의 흐름이 강세로 접어들었음을 의미

##### 데드크로스

- 단기 이동평균선이 중·장기 이동평균선을 위에서 아래로 하향 돌파하면서 생기는 교차점을 의미
- 최근 주가의 흐름이 약세로 접어들었음을 의미



##### 골든크로스와 데드크로스를 계산할 때

- 5일 주가 이동평균선(단기 이동평균선) + 20일 주가 이동평균선(중·장기 이동평균선)
- 20일 주가 이동평균선(단기 이동평균선) + 60일 주가 이동평균선(중·장기 이동평균선)

일반적으로 두 조합 중 하나를 택하여 사용



![image](uploads/0515bcf7f3bf49230655ddbf05776677/image.png)

---

### 이동평균선 전략 백테스트

##### 1. `단기 이동평균선 > 중장기 이동평균선`일 때 매수, `단기 이동평균선 < 중장기 이동평균선`일 때 매도

```
def handle_data(context, data):
    """
    백테스트 시뮬레이션 동안 거래일마다 호출되는 함수
    :param context: TradingAlgorithm 클래스의 인스턴스
    :param data: BarData 클래스의 인스턴스
    """
    context.i += 1
    if context.i < 20:
        return

    # history 메소드: 일정 기간의 데이터를 얻을 수 있음
    ma5 = data.history(context.sym, 'price', 5, '1d').mean()    #  5일 주가 이동 평균값
    ma20 = data.history(context.sym, 'price', 20, '1d').mean()  # 20일 주가 이동 평균값

    # 5일 주가 이동 평균값이 20일 주가 이동 평균값보다 큰 상태일 때 1주를 매수하고, 반대면 1주를 매도
    if ma5 > ma20:
        order_target(context.sym, 1)
    else:
        order_target(context.sym, -1)

    # record(): 5일 이동 평균값, 20일 이동 평균값을 저장 -> 향후 전략을 검증하거나 코드를 디버깅할 때 활용
    record(AAPL=data.current(context.sym, "price"), ma5=ma5, ma20=ma20)

algo = TradingAlgorithm(initialize=initialize, handle_data=handle_data)
result = algo.run(data)

result['portfolio_value'].plot()
plt.show()
```

위의 알고리즘을 적용하였을 때의 자산 변화 그래프

![image](uploads/3a2c48cca8e40d050e31d4d54cda850c/image.png)

초기 자산: `2009-12-31 21:00:00+00:00    100000.000000`

시뮬레이션 후 자산: `2016-03-29 20:00:00+00:00     99892.986383`


##### 2. 골든크로스/데드크로스를 이용하여 알고리즘 보완

```
def handle_data(context, data):
    context.i += 1
    if context.i < 20:
        return

    buy = False     # 해당 거래일 매수 여부
    sell = False    # 해당 거래일 매도 여부

    ma5 = data.history(context.sym, 'price', 5, '1d').mean()
    ma20 = data.history(context.sym, 'price', 20, '1d').mean()

    # 골든크로스 발생 시 100주 매수
    if ma5 > ma20 and context.hold == False:
        order_target(context.sym, 100)
        context.hold = True
        buy = True
    # 데드크로스 발생 시 100주 매도
    elif ma5 < ma20 and context.hold == True:
        order_target(context.sym, -100)
        context.hold = False
        sell = True

    record(AAPL=data.current(context.sym, "price"), ma5=ma5, ma20=ma20, buy=buy, sell=sell)

algo = TradingAlgorithm(initialize=initialize, handle_data=handle_data)
result = algo.run(data)

plt.plot(result.index, result.portfolio_value)
plt.show()
```

1번 알고리즘을 보완하여 적용하였을 때의 자산 변화 그래프

![image](uploads/4e0f9a82e462b81493e855732a9f2c5e/image.png)

초기 자산: `2009-12-31 21:00:00+00:00    100000.000000`

시뮬레이션 후 자산: `2016-03-29 20:00:00+00:00     99985.986383`


##### 3. 매수, 매도 시점 확인



![image](uploads/2207d6324f0411d18e026ef812120871/image.png)

- ma5: 5일 이동평균선
- ma20: 20일 이동평균선
- ▲: 매수 시점
- ▼: 매도 시점


##### 4. 결론

두 가지 알고리즘 모두 시간이 지날수록 하락하는 모습을 보임

-> 단순히 널리 알려진 알고리즘을 사용한다고 해서 수익률을 보장할 수는 없음

-> 향후 다양한 알고리즘을 구현하여 상황에 맞는 알고리즘 적용 필요