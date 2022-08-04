# 자바, JVM, JDK 그리고 JRE

## 바이트코드 보기
javap -c \<class file name excluding extension\>  

## java.lang.ClassNotFoundException: kotlin.jvm.internal.Intrinsics
kotlinc Hello.kt -include-runtime -d hello.jar  
java -jar hello.jar  