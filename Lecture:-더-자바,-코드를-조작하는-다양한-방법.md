# 자바, JVM, JDK 그리고 JRE

## 바이트코드 보기
javap -c \<class file name excluding extension\>  

## java.lang.ClassNotFoundException: kotlin.jvm.internal.Intrinsics
kotlinc Hello.kt -include-runtime -d hello.jar  
java -jar hello.jar  

# 모자에서 토끼를 꺼내는 마술 & javaagent 실습

main에서 redefine(Moja.class)할 때 Moja.class를 로드한다. 이 때 class를 한 번 로드했기 때문에 더 이상 읽지 않고, 따라서 이후 실행 컨텍스트에서 조작된 바이트코드를 사용할 수 없다. 그전에 바이트코드 조작이 끝나야 한다.

