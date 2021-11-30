# Lint

웹 개발을 할 때 VSCode에서 JavaScript로 하죠? JavaScript는 이름에서 보듯이 Script언어라, 실행하기 전에는 우리가 하는 실수를 잡아낼 수가 없어요ㅠㅠ 그런데!!! Lint라는 녀석이 있답니다.

린트(Lint)란 소스 코드를 분석해서 프로그램 오류, 버그, 스타일 오류, 의심스러운 구조체에 표시(flag)를 달아놓기 위한 도구들을 가리켜요.

벨 연구소의 컴퓨터 과학자 스티픈 C. 존슨(?!)이 1978년에 린트(lint)라는 용어를 창안했다고 합니다.

# 참고자료

https://ko.wikipedia.org/wiki/린트_(소프트웨어)

# JavaScript Linter

Lint도 엄청나게 많은데 그중 JavaScript를 위한 Linter 종류는 아래와 같아요.

- JSLint

- JSHint

- ESLint

- JSCS

각각에 대한 설명은 굳이 지금 알 필요가 없어서 링크로 대체하겠습니다 ㅎㅎㅎ

# 참고자료

https://egas.tistory.com/104

# ESLint

eslint를 설치하기 위해서는 패키지 관리 프로그램이 필요합니다. 우리는 npm을 사용해서 설치해봅시다!

```
npm install -g -d eslint
```

터미널에서 eslint명령어를 사용하기 위해서는 -g 옵션을 추가해줘야 합니다.

설치가 끝난 후에 init합시다.

```
eslint --init
```

그러면 다양한 설정을 묻는데, 팀과 함께 정한 규칙에 맞게 선택해줍시다!

저는 그냥 제 맘대로 설정했습니다 ㅎㅎㅎ

```
✔ How would you like to use ESLint? · style
✔ What type of modules does your project use? · commonjs
✔ Which framework does your project use? · none
✔ Does your project use TypeScript? · No / Yes
✔ Where does your code run? · browser
✔ How would you like to define a style for your project? · guide
✔ Which style guide do you want to follow? · airbnb
✔ What format do you want your config file to be in? · JSON
```

설정을 하고 나면 .eslintrc.json파일이 생성됩니다. 이 파일에 json형식으로 eslint를 설정할 수 있습니다.

```
"devDependencies": {
    "eslint": "^7.32.0",
    "eslint-config-airbnb-base": "^14.2.1",
    "eslint-plugin-import": "^2.25.2"
}
```

이제 터미널에서 eslint를 이용해서 테스트 해봅시다.

```
//test.js
function init(){
    const single_q = 'hello world';
    const double_q = "hello world";
	    const no_semi = 500
		console.log('hello world!')
}
init();
```

```
eslint test.js
```

그러면 아래와 같은 에러 메시지가 나옵니다?!

```
  3:9   error    'singleQ' is assigned a value but never used   no-unused-vars
  4:9   error    Identifier 'double_q' is not in camel case     camelcase
  4:9   error    'double_q' is assigned a value but never used  no-unused-vars
  5:1   error    Unexpected tab character                       no-tabs
  5:1   error    Mixed spaces and tabs                          no-mixed-spaces-and-tabs
  5:12  error    Identifier 'no_semi' is not in camel case      camelcase
  5:12  error    'no_semi' is assigned a value but never used   no-unused-vars
  6:3   warning  Unexpected console statement                   no-console

✖ 8 problems (7 errors, 1 warning)
```

—fix옵션을 넣어서 바로 수정도 할 수 있답니다.

# 참고자료

- https://eslint.org/
- https://sunmon.github.io/vscode-eslint-prettier-setting/
- https://egas.tistory.com/13?category=499864