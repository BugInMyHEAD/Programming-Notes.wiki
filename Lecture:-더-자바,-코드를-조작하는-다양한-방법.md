# Inflearn Lecture

https://www.inflearn.com/course/the-java-code-manipulation/dashboard  
https://docs.google.com/document/d/11zgALhqn3igwfs4xc9cYdRPlyS84M6ba_6xz0I2M-Ik/edit  
이 문서는 일부 복잡한 개념을 서술했을 뿐 강의의 모든 것을 담지 않음

# 참고할만한 다른 문서
https://github.com/rnjstjdgh/MyBlog-v-2/wiki/%EC%9E%90%EB%B0%94-%EC%95%A0%ED%94%8C%EB%A6%AC%EC%BC%80%EC%9D%B4%EC%85%98-%EC%84%B1%EB%8A%A5-%EB%B0%8F-%EB%A9%94%EB%AA%A8%EB%A6%AC-%EA%B4%80%EB%A6%AC%28JVM%29  

# 자바, JVM, JDK 그리고 JRE

## 바이트코드 보기
javap -c \<class file name excluding extension\>  

## java.lang.ClassNotFoundException: kotlin.jvm.internal.Intrinsics
kotlinc Hello.kt -include-runtime -d hello.jar  
java -jar hello.jar  

# 모자에서 토끼를 꺼내는 마술 & javaagent 실습

main에서 redefine(Moja.class)할 때 Moja.class를 로드한다. 이 때 class를 한 번 로드했기 때문에 더 이상 읽지 않고, 따라서 이후 실행 컨텍스트에서 조작된 바이트코드를 사용할 수 없다. 그전에 바이트코드 조작이 끝나야 한다.  
ByteBuddy의 TypePool을 이용하여 class를 직접 읽지 않을 수는 있지만, 애플리케이션 어딘가에서 먼저 읽는다면 소용없다.

애플리케이션이 시작되기 전에 바이트코드를 조작하는 작업을 해줄 에이전트: javaagent
시작시 붙이는 방식: premain
동적으로 붙이는 방식: agentmain

ByteBuddy의 AgentBuilder를 이용하여 메서드를 가로채서 조작
agent를 jar로 패키징하면서 이것을 실행하도록 설정  
\<manifestEntries>  
  \<Premain-Class>  
  \<Can-Redefine-Classes>  
  \<Can-Retransform-Classes>  
\</manifestEntries>  