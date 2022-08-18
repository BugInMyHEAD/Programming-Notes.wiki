# 왜 그럴까?

## enum은 enum value들의 constructor가 static 영역보다 먼저 동작한다

### 소스 코드1

```java
enum Enum1 {

   ENUM_VALUE_1("PROPERTY_1"),
   ENUM_VALUE_2("PROPERTY_2"),
   ;

   public final String property;

   Enum1(String property) {
      System.out.println("constructor");
      this.property = property;
   }

   static {
      System.out.println("static block");
   }

   private static final Map<String, Enum1> propertyToEnum1Map = Arrays
         .stream(values())
         .collect(Collectors.toMap((enum1) -> enum1.property, Function.identity()));

   public static Enum1 fromProperty(String property) {
      return propertyToEnum1Map.get(property);
   }

}
```

#### 결과

```
constructor
constructor
static block
```

### 소스 코드 2 - Compile Error

<img width="500" alt="스크린샷 2022-08-19 02 41 58" src="https://user-images.githubusercontent.com/36208847/185464408-d533036d-97f7-4c09-b0d1-d4796f3acb0c.png">

### 고찰

enum은 상수를 type화하여 관리하기 위한 것으로 이같은 언어 설계는 합리적이다. 상수는 코드의 실행에서 가장 먼저 처리되어야 하기 때문이다.  
일반 클래스의 경우처럼 constructor가 static보다 나중에 실행된다면, fromProperty와 같은 유틸 메서드는 따로 유틸 클래스를 만들어 작성해야 할 것이다.  