### 반응형 단위으로 CSS 바꾸기

바꾸기 전

```css
.login-wrapper {
  text-align: center;
  width: 85%;
  padding: 20px;
  padding-top: 50px;
  border: 1px dotted #90abbd;
  border-radius: 20px;
  margin: 0 auto;
  height: 900px;
}

.login-form {
  margin: 0 auto;
  height: 160px;
  position: relative;
  bottom: 570px;
  background-color: #fafafa;
  z-index: 20;
  width: 500px;
  padding: 30px;
  padding-left: 20px;
  border: dotted 1px rgb(215, 215, 215);
  border-radius: 20px;
}

.header-section {
  width: 100%;
  height: 400px;
  color: #e3f0fb;
  background-color: #12415d;
  padding-top: 40px;
}

.footer-section {
  margin: 0 auto;
  padding-top: 100px;
  text-align: center;
  width: 100%;
  height: 300px;
  background-color: #e3f0fb;
}
```

바꾼 후

```css
.login-wrapper {
  text-align: center;
  width: 90%;
  border: 1px dotted #90abbd;
  border-radius: 2%;
  overflow: hidden;
  margin: 0 auto;
  height: 100vh;
}

.login-wrapper::-webkit-scrollbar {
  display: none;
}

.login-form {
  margin: 0 auto;
  height: 25%;
  position: relative;
  bottom: 60vh;
  background-color: #ffffff;
  z-index: 20;
  width: 500px;
  padding: 30px;
  padding-left: 20px;
  border: dotted 1px rgb(215, 215, 215);
  border-radius: 20px;
}

.header-section {
  width: 100%;
  line-height: 6vh;
  padding-top: 5rem;
  height: 50%;
  color: #e3f0fb;
  background-color: #12415d;
}

.header-section h1 {
  font-family: "Sans bold";
  font-size: 40px;
}

.footer-section {
  margin: 0 auto;
  padding-top: 15rem;
  text-align: center;
  width: 100%;
  height: 50%;
  background-color: #e3f0fb;
}
```

- 헤더 고정 및 디자인 변경
- 고정 단위인 PX 단위를 가변 단위로 변경
- 더욱 가독성이 좋은 폰트로 변경 및 심미적인 여백 추가
- 일정 너비가 되면 리스트의 글자가 좀 더 간략화 되게 변경

![외주 반응형 적용 사원 화면 저화질](https://github.com/yeongi/work-manage/assets/40158148/a943b79e-df95-4d8f-9a39-3b3a30b84069)
