# 개발, 유지보수를 위하여 **CSS 선택자의 이름을 가능한 명확하게 만드는 것이 목표**이다.


## 공통

* 들여쓰기는 공백(space) 2문자를 사용한다.
```
//bad
.a {
    color: red;
}

// good
.a {
  color: red;
}

```

* 이름 뒤 1칸 띄어쓰기 한다.
```
//bad
.a{
    color: red;
}

// good
.a {
  color: red;
}

```


## css 작명규칙(Naming Convention)
* 소문자, 숫자, 하이픈(-)만을 이용해서 작명한다.
* **여러단어의 조합은 하이픈(-)으로 연결**하여 작명한다.(가급적 3개 이상이 되지 않도록 한다)
* 줄임에 경우 **명확한 것만 줄임**을 사용한다(ex message => msg, facebook => fb, text => txt, image => img)
* **공통으로 사용할때는 커스텀**을 붙인다.(ex 공통 select => custom-select)
* 중첩 클래스에 경우 최대 3개를 넘지 않도록 한다 프레임워크 css무력화 제외.(ex .custom-input.yellow.active)
* id 사용을 금지_한다.
* 태그 선택자의 사용을 지양한다.

```
aaa
```

* 

## scss 작업 규칙


## 기타
* 가급적 grid, float 사용을 자제한다.

