# Slf4j(Simple Logging Facade for Java)란?
다양한 LoggingFramework에 대한 추상화 역할을 한다.

# 특징
* 배포시 Logging Framework 선택 가능
* compile time에 오직 하나의 Logging Framework를 사용하도록 바인딩
* 빠른 속도로 작동
* 클래스가 JVM에 의해 로드되는 방식으로 인해 프레임워크 바인딩은 초기에 자동으로 확인된다.
* 널리 사용되는 Logging Framework를 위한 바인딩 제공
* log4j, java.util.logging, 단순 로깅 및 NOP를 지원
* logback 프로젝트는 기본적으로 SLF4J를 지원
* Bridging legacy logging API
* log4j API, JCL(Jakarta Commons Logging) API 및 java.util.logging API에 대한 호출을 대신 SLF4J API에 대한 것처럼 리디렉션하는 여러 Bridging Modules을 제공
* Migrate your source code
* SLF4J-Migrator utility를 사용하면 SLF4J를 사용하는 소스를 마이그레이션할 수 있다.
* 매개 변수화된 로그 메시지 지원

# 사용하는이유
어떤 Logging Framework를 쓰든 동일하게 동작하는 코드를 만들 수 있다.

# 출처
* https://gmlwjd9405.github.io/2019/01/04/logging-with-slf4j.html
* https://inyl.github.io/programming/2017/05/05/slf4j.html








