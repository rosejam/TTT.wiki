웹페이지 크롤링을 위해 `html = requests.get(url)` 와 같이 requests 모듈 사용시 `requests.exceptions.SSLError: HTTPSConnectionPool` 에러 발생



이를 해결하기 위해 `html = requests.get(url, verify=False)` 처럼 `verify=False` 옵션을 추가하여 해결