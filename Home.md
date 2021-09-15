Welcome to the mycontact wiki!

## Chapter 03. JPA - 01. JPA 시작하기 - 스프링 부트 프로젝트 (지인 정보 관리 시스템 만들기)

16:51
static method 가 import 안되는 경우
윈도우 기준
assertThat() 까지 친 다음 Ctrl + space(2번) 하고나서
org.assertj.core 로 시작하는 걸 선택하고 다시 Alt + Enter
팝업으로 나오는 메뉴에서 "Import statically" 선택하면 import 됨

## Chapter04. 05. JPA @query - 스프링 부트 프로젝트 (지인 정보 관리 시스템 만들기)

13:12
build.gradle > dependencies 에 implementation 'org.springframework.boot:spring-boot-starter-validation' 필요

## Chapter04.06. JPA data.sql 사용하기 - 스프링 부트 프로젝트 (지인 정보 관리 시스템 만들기)

2:54
spring boot 2.5 이상에서는 별도 옵션을 해줘야 data.sql 이 설정됨
https://velog.io/@khsb2012/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8-2.5-%EC%97%85%EB%8D%B0%EC%9D%B4%ED%8A%B8-hibernate-data.sql-%EA%B4%80%EB%A0%A8-%EB%B3%80%EB%8F%99%EC%82%AC%ED%95%AD
data.sql가 실행되기를 원한다면 application.yml(또는 properties)에 spring.jpa.defer-datasource-initialization 옵션 값을 true로 추가해주어야 한다.

## Chapter 04. Controller - 10. @DeleteMapping 사용하기 - 스프링 부트 프로젝트 (지인 정보 관리 시스템 만들기)

11:53
테스트에서 slf4j 사용하려면 dependency 설정 필요
compileOnly 'org.projectlombok:lombok' 를 implementation 'org.projectlombok:lombok:1.18.18' 으로 변경

## Chapter 05. Refactoring - 01. 리팩토링 도메인코드 #1 - 스프링 부트 프로젝트 (지인 정보 관리 시스템 만들기)

7:06
getAge 와 isBirthdayToday 에 아래와 같은 오류 발생
For property-based access both setter and getter should be present
https://www.inflearn.com/questions/78106
@access(AccessType.FIELD) 적용

## Chapter 06. Controller-Test - 02. Controller Test #2 - 스프링 부트 프로젝트 (지인 정보 관리 시스템 만들기)

7:42
나이 검증에서 강의 작성시점이 오래되었기에 현재(2021년) 에는 age 가 31이 되어야 함