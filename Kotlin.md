# 왜 필요할까?

## ```reified``` in Inline Functions

```reified```를 inline fun의 type variable에 쓰면, as와 is를 쓸 수 있어 타입 검사를 위해 KClass, Class 전달이 필요없다.
https://kotlinlang.org/docs/inline-functions.html#reified-type-parameters  
일반적인 inline fun보다 상위호환인 이 기능이 왜 기본값이 아닐까? 둘은 왜 구별되어야 할까? reified라는 키워드를 사용하지 않을 때의 이점이 있어야 할 것이다.  

**Java에서 reified를 쓴 inline fun은 실행할 수 없다**  
힌트: Java에서 inline fun을 inline할 수 있을까?

```inline```을 붙이면 Kotlin compiler는 fun을 call하는 bytecode를 삽입하는 것이 아니라, 구현한 bytecode 전체를 inline, embed한다. 단, 이는 caller source code가 Kotlin으로 작성되었을 때 가능한 것이다.  
Java는 Kotlin 구현을 알 수 없기 때문에 inline fun의 functor 객체를 생성하지 않는 실행 속도 이점을 활용할 수는 없다. 그럼에도 상호운용을 위해 호출할 수는 있어야지? Kotlin compiler는 Java가 inline fun을 call할 수 있도록 class 파일을 생성한다. Inlined bytecode가 아니라 일반 메서드 호출로 실행할 수 있게 된다.  

```reified```를 사용할지 말지를 고민한다는 것은 type variable이 있다는 것이고, 따라서 이 inline fun은 generic fun이다.  
reified를 사용하지 않은 inline fun이 Java에서 호출되어 inline되지 않고 일반 메서드로 동작하고, functor 객체를 전달받았다고 하자. 여기서 Java generics 구현의 한계인 type erasure의 쓴맛을 보게 된다.  
전달받은 functor에 쓰인 generic type variable은 runtime에 사라져 있다. 타입 검사를 할 수 있을까? 그냥은 못한다. Java 코드에서 흔히 보듯이 Class 객체도 전달받아야만 한다.

```reified```는 코드를 callee에 복붙할 때, type variable에 넣은 type도 복붙해서, type erasure를 극복하기 위한 저 Java 코드에서의 boilerplate를 제거한다. 
이 코드 복붙은 Kotlin source code에만 가능해서 남용하는 경우 Java와의 상호운용성을 없애버린다. 이것을 방지하는 것이 ```reified``` 키워드의 존재 이유이다.

## interface DefaultImpls

Kotlin은 최초 Java 1.6과의 호환성 제공을 목적으로 하였다. Java 1.6에서는 interface의 default method 지원이 없다.  
DefaultImpls는 이 default method들을 구현하는 자동 생성된 class로, Kotlin만이라도 default method를 사용할 수 있도록 JVM 수준 호환성을 제공한다. Java에서 직접 접근하는 것도 가능하다.  
default method를 지원하는 Java 1.8에서 default method가 있는 Kotlin interface를 구현하려 할 때 모든 method를 다 override 해야 하는 문제가 있다. 1.6과의 호환성을 버린다면, ```-XJvm-default=all``` 또는 ```-XJvm-default=all-compatibility``` 컴파일러 인자를 사용할 수 있다.  

```groovy
// Gradle
kotlinOptions {
    freeCompilerArgs += '-Xjvm-default=all'
}
```

- all 옵션은 DefaultImpls 클래스를 생성하지 않아 이 DefaultImpls를 의존하는 Java 소스 코드를 변경해야 한다.  
- all-compatibility 옵션은 default method와 DefaultImpls 클래스 둘 다 만들기 때문에 바이트코드 크기가 증가한다.  

https://blog.jetbrains.com/kotlin/2020/07/kotlin-1-4-m3-generating-default-methods-in-interfaces/  
https://kotlinlang.org/docs/gradle.html#attributes-common-to-jvm-js-and-js-dce  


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
