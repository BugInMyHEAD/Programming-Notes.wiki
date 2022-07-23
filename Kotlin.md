# ```reified``` in Inline Functions

# 알아야 bug를 막을 수 있다

## ```+```, ```-``` 와 line break를 같이 쓰는 경우

다음 코드의 a의 계산 결과를 맞춰보자.  
```kotlin
val a = 1000
    + 2000
    + 3000
```
너무 쉬운가? 6000이라 답했다면 틀렸다.  
Kotlin 구문은 Java와 달리 ;(semicolon)을 쓰지 않아도 line break을 statement, expression의 끝으로 인식하기 때문에 연산자가 단항(unary), 이항(binary) 연산 둘 모두에 쓰이는 경우에 주의해야 한다.  

ANTLR 소스 코드에서 자세한 구문 분석을 해보면, additiveExpression에서 첫번째 토큰과 두번째 토큰 사이에 NL이 없다.  
```antlr
additiveExpression
    : multiplicativeExpression (additiveOperator NL* multiplicativeExpression)*
    ;

additiveOperator
    : ADD
    | SUB
    ;
```
그리고 +는 unary operator로의 fallback 해석이 될 것이다.  
```antlr
statements
    : (statement (semis statement)*)? semis?
    ;

semis
    : (SEMICOLON | NL)+
    ;

prefixUnaryExpression
    : unaryPrefix* postfixUnaryExpression
    ;
```
단항 연산이 없는 ```||```(disjunction), ```&&```(conjunction)의 경우에는 첫번째 피연산자 뒤에 line break를 넣을 수 있고, 실제로 파서 구현이 다름을 확인할 수 있다.  
```antlr
expression
    : disjunction
    ;

disjunction
    : conjunction (NL* DISJ NL* conjunction)*
    ;

conjunction
    : equality (NL* CONJ NL* equality)*
    ;
```
https://stackoverflow.com/questions/59712664/kotlin-line-break-in-sums-result-depends-on-operator-placement  
https://github.com/Kotlin/kotlin-spec/blob/release/grammar/src/main/antlr/KotlinParser.g4  
