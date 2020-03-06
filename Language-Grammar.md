이 글은 [TextMate - Language Grammar](https://macromates.com/manual/en/language_grammars)를 학습한 나름의 기록일 뿐 번역도 아니고, 정확한 설명은 더더욱 아니다.

## 기본 구조

```json
{
  "$schema": "https://raw.githubusercontent.com/martinring/tmlanguage/master/tmlanguage.json",
  "name": "wlm-il",
  "patterns": [
    {
      "name": "constant.language.il",
      "match": "(true|false)"
    }
  ],
  "scopeName": "source.wlm.il"
}
```

언어들의 문법 요소를 가리키는 이름과 그것을 식별할 수 있는 정규식의 모음 정도로 이해하면 될 것 같다.

문법 요소는 크게

comment
constant
entity
invalid
keyword
markup
meta
storage
string
support
variable

이렇게 구분되어 있다. 이게 name의 첫 부분이고, 가장 큰 분류를 지칭하는 것으로 이해된다. 이후로 '.'으로 구분해서 좀 더 세부적인 항목들이 나오고, 끝으로, 언어의 이름이 붙는 식으로 name을 명명한다.

constant.language.il 라는 이름과 그 정규식은 true 또는 false는 기본적으로 상수(constant)라는 것을 말하고 있다.
그리고 1, 2, 3 같은 수(numeric)나, 'a', 'b', 'c' 같은 문자(character)와 비교할 때 언어(language)적인 측면이 있음을 보인다.
이렇게 문법 요소가 찾아지면 constant.language.il 라는 이름에 지정된 색이라든가 장식을 따름으로써 자연스럽게 문법 강조가 된다고 보면 될 것이다. 그리고 아마도 여기서 전체 이름 constant.language.il에 대한 색상 지정이 없다면 세부 항목을 하나씩 버리면서 constant.language 혹은 constant에 대한 지정을 따르게 함으로써 

comment, constant, keyword, string, variable은 쉽게 이해가 되고, invalid도 이해가 되는데, 나머지들은 선뜻 뭘 말하고 싶은 건지 잘 모르겠다.