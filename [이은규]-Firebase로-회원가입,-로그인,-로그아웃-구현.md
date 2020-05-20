### firebase를 이용하기 위한 초기 환경 설정

1. Google Firebase 프로젝트 생성 후 API key 발급 받음

   -> 이전에 제가 했던 파이어베이스 프로젝트 그대로 사용할 예정(Facebook이랑 Google 로그인을 이미 구현해놓음)

2. Firebase 설치

   `npm install firebase`

3. `main.js`에 아래 내용 추가

   ```
   import firebase from 'firebase';
   
   const firebaseConfig = {
   	apiKey: "AIzaSyAQcDuePSnmmdWecgcYpxkfg_qMsSWiRQk",
   	authDomain: "cre8or-2a293.firebaseapp.com",
   	databaseURL: "https://cre8or-2a293.firebaseio.com",
   	projectId: "cre8or-2a293",
   	storageBucket: "cre8or-2a293.appspot.com",
   	messagingSenderId: "760192275657",
   	appId: "1:760192275657:web:1a1a9ab7a20c6ac02d2918"
   };
   
   firebase.initializeApp(firebaseConfig);
   ```



### 회원가입

`src/pages/components/SignupForm.vue`

```
import firebase from 'firebase';

...

  methods: {
    signUp() {
      firebase.auth().createUserWithEmailAndPassword(this.email, this.pw)
        .then(
          user => {
            console.log("회원 가입 완료>>", user);
            location.reload();
          },
          function(err) {
            alert("에러: " + err.message);
          }
        )
    }
  },
  
...
```



### 로그인

`src/pages/Login.vue`

```
import firebase from 'firebase';

...

  methods: {
    login() {
      firebase.auth()
        .signInWithEmailAndPassword(this.email, this.pw)
        .then(
          user => {
            alert("로그인 완료!");
            this.$router.replace("/");
          },
          function(err) {
            alert("에러: " + err.message);
          }
        );
    },
  },

...
```



### 로그인 여부

`src/layout/MainNavBar.vue`

```
  ...
  
  computed: {
    logined() {
      console.log(firebase.auth().currentUser);
      firebase.auth().onAuthStateChanged(user => {
        if(user) {
          this.userLogined = true;
        }
        else {
          this.userLogined = false;
        }
      })
    }
  },
  
  ...
```



### 로그아웃

`src/layout/MainNavBar.vue`

```
  ...
  
  methods: {
    logout() {
      firebase.auth().signOut()
              .then(() => {
                this.$router.replace("/");
              });
    }
  },
  
  ...
```



### 결과

##### 회원가입 창

![image](uploads/71ec2eb069b588e5a6198cd6707eda3c/image.png)

##### firebase 콘솔(https://console.firebase.google.com/)

![image](uploads/7f68247529dbd37bfa2f9a798835ba8e/image.png)



참고: https://kim6394.tistory.com/220