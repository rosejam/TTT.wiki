MySQL과 달리 몽고디비는 처음에 root 비밀번호를 설정하라는 과정이 없습니다.
따라서 root 계정을 만들려면 별도의 과정이 필요합니다.

1. mongod와 mongo를 실행한다.
2. mongo에서 아래와 같이 실행한다.
```
use admin
db.createUser({ user:'이름', pwd:'비밀번호', roles: ['root']})
```

3. mongod와 mongo를 종료한다.
4. /mongodconf 설정 파일에서 다음 항목을 수정한다.
```
security:
  authorization: enabled
```
5. cmd 창에서 아래와 같이 mongod를 실행한다.
```
mongod --auth
```

6. mongo 또한 cmd 창에서 아래와 같이 mongo를 실행한다.
```
mongo admin -u 이름 -p 비밀번호
```
