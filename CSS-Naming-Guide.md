## 공통
* 모든 속성은 영문 소문자,-로만 작성한다.
* 들여쓰기는 공백(space) 2문자 혹은 tab(2공간)을 사용한다.
```
// bad
.a {
    color: red;
}

// good
.a {
  color: red;
}

```

* 1줄 작성은 속성이 1개 일 경우에만 사용한다.
```
// bad
.sample {padding:20px; margin:10px;}


// good
.sample {
  padding:20px; 
  margin:10px;
}
.sample2 {padding:20px;}
```

* 클래스,id 이름 뒤 1칸 띄어쓰기 한다.
```
// bad
.a{
    color: red;
}

// good
.a {
  color: red;
}

```
* 속성: 뒤 속성 설명 사이에 공백을 둔다.
```
// bad
.sample{
  display:block;
  height :100px
}

// good
.sample{
  display: block;
  height: 100px;
}
```

* 마지막 속성에도 ;를 붙인다.
```
// bad
.test {
  display: block;
  height: 100px
}

// good
.test {
  display: block;
  height: 100px;
}
```
* 애트리뷰트값은 큰따옴표(" ")로 묶는다
```
// bad
<img src='test.gif' width='100' height='100' alt='테스트'>

// good
<img src="test.gif" width="100" height="100" alt="테스트">
```

* class와 style은 제일 뒷부분에 선언한다.

```
<input type="text" id="user_id" title="사용자ID"    **class="input_txt" style="width:100px"**   >
```

* 속성과 값 사이에 한칸의 여백을 둔다.

```
// bad
.a,.b,.c {}

// good
.a, .b, .c {}

//bad
.class p{
  color: #000;
  line-height: 18px;
}

// good
.class p{
  color: #000; 
  line-height: 18px;
}
```

* 최 상위 공통 선택자 '*'는 웹 페이지의 성능을 떨어뜨리고, Internet Explorer에서는 주석까지 영향을 받을 수 있으므로 사용하지 않는다.
* naming 정의 시 prefix, subfix, suffix를 최대한 활용한다.
* 가급적 grid, float 사용을 자제한다.


## css 작명규칙
* 소문자, 숫자, 하이픈(-)만을 이용해서 작명한다.
* **여러단어의 조합은 하이픈(-)으로 연결**하여 작명한다.(가급적 3개 이상이 되지 않도록 한다)
* 줄임에 경우 **명확한 것만 줄임**을 사용한다(ex message => msg, facebook => fb, text => txt, image => img)
```
//bad
.tc {text-align: center;}

// good
.fb-size {width: 500px;}
```
* **공통으로 사용할때는 커스텀**을 붙여 작명한다.
```
.custom-input {
  width: 500px;
  height: 300px;
}
```
* 중첩 클래스에 경우 최대 3개를 넘지 않도록 한다.
```
// bad
.a.b.c.d {color: red;}


// good
.a.b.c {color: red;}
```
* id 사용을 금지 한다.
* 태그 선택자의 사용을 지양한다.
```
// bad
.sample > div {width: 100px;}

// good
.sample .sample2 {width: 100px;}
```
* 축약 가능할 경우 축약형을 사용한다.(단 background에 경우 축약형을 사용하지 않는다)
```
// bad
.sample {padding:20px 20px 20px 20px;}
.sample2 {background:#ccc url(bg.gif) no-repeat;}

//good 
.sample {padding:20px;}
.sample2 {
  background-color: #ccc;
  background-image: url("bg.gif");
  background-repeat: no-repeat;
}
```

* 적절한 시맨틱한 태그를 사용한다.
```
<!-- Bad -->
<div class="footer"> ... </div>

<!-- Good -->
<footer"> ... </footer>
``` 

* 선언(속성) 순서는 아래의 규칙을 따른다.

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FdiEEK0%2FbtqxWc8083c%2FHxfiqurJJ2hjaQs0VchkD1%2Fimg.png)
```
.sample {
  // 1. 레이아웃
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  position: relative;
  top: 50px;
  bottom: 30px;
  left: 30px;

  // 2. box
  box-sizing: border-box;
  box-shadow: inset;
  width: 500px;
  height: 300px;
  margin: 50px;
  padding: 30px;
  border: 1px solid red;
  border-radius: 50px;

  // 3. background
  background-attachment: fixed;
  background-color: red;
  background-position: bottom;
  background-repeat: no-repeat;
  
  // 4. font
  font-size: 50px;
  font-weight: 700;
  letter-spacing: .3rem;
  text-align: center;
  white-space: nowrap;

  // 기타 
  cursor: pointer;
  transition: ease;
}

```


* 다음 HTML의 기본 템플릿 구조를 따른다.
```
  <!-- 감싸기 -->
  <div class="wrap">
    <header>
      <!-- lnb + gnb -->
      <div class="gnb"></div>
      <div class="lnb"></div>
    </header>
    <!-- container -->
    <div class="container">
      <!-- die nav bar -->
      <div class="snb">
        <!-- nav -->
        <div class="nav"></div>
      </div>
      <!-- 본문표시 -->
      <div class="content"></div>
      <div class="aside"></div>
    </div>
    <!-- footer -->
    <footer></footer> 
  </div>
```

* 팝업 레이아웃에 경우 pop-를 붙여 강조한다.
```
.pop-wrap{height: 600px;}
.pop-container .content-font {font-size:12px;}
```

* border가 없을 경우에는 none 대신 0을 사용한다.
```
// bad
.sample {border-bottom: none;}

// good
.sample {border-bottom: 0;}
```


## 참조 
toast css 가이드


구글 css 가이드


NHN 네이밍 가이드