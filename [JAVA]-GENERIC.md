# 규칙23. 새 코드에는 무인자 제네릭 자료형을 사용하지 마라

## 형인자 자료형
- 이름 뒤에 <와> 기호로 감싼 실 형인자 목록이 붙은 제네릭 자료형
- ex. List<String>은 원소 자료형이 String인 리스트를 나타내는 형인자 자료형
## 무인자 자료형
- 실 형인자없이 사용되는 제너릭 자료형
- ex. List<E>의 무인자 자료형은 List
- 자료형 선언에 자료형 정보가 전부 삭제된 것처럼 동작
```java
private final Collection stamps = ...; // 내 우표 컬렉션, Stamp 객체만 보관한다.

stamps.add(new Coin(...)); // 엉뚱한 자료형의 객체를 넣어도 컴파일 시에는 아무런 문제가 없다.

// 무인자 반복자 자료형. 앞으로는 이렇게 코딩하면 안 된다.
for (Iterator i = stamps.iterator(); i.hasNext();) {
    Stamp s = (Stamp) i.next(); // ClassCastException 예외 발생
}
```
**오류는 가능한 빨리 발견해야 하며, 컴파일 할 때 발견할 수 있으면 가장 이상적이다.**
위 예제의 오류는 코드에 섞인 한참 후에, 프로그램 실행 중에 발견된다. 그것도 오류가 생긴 곳과 멀리 떨어진 장소에서.

```java
// 형인자 컬렉션 자료형 - 형 안정성(typesafe) 확보
private final Collection<Stamp> stamps = ...;

stamps.add(new Coin()); // 잘못된 객체 삽입시 오류 메세지 출력 add(Stamp) in Collection<Stamp> cannot be applied to (Coin)

// 형인자 반복자 자료형을 이용한 for문 - 형 안정성 보장
for (Iterator<Stamp> i = stamps.iterator(); i.hasNext();) {
    Stamp s = i.next(); // 형변환 불필요
}
```
제네릭을 쓰면, 컴파일러에게 컬렉션에 담길 객체의 자료형이 무엇인지 선언할 수 있다. 
이 선언을 보면 컴파일러는 stamps 컬렉션에 Stamp 객체만 넣을 수 있다는 것을 이해하며, 실제로 Stamp 객체만 삽입되도록 한다.
컴파일러가 자동으로 형변환 코드 삽입하며, 이 형변환은 절대 실패하지 않는다.

**무인자 자료형을 쓰면 형 안정성이 사라지고, 제네릭의 장점 중 하나인 표현력(expressive) 측면에서 손해를 보게 된다.**
그런데 왜 자바는 이것을 지원하는가? 오직 이전 호환성(migration compatibility)때문에

## List<Object>와 같은 형인자 자료형을 쓰는 것은 괜찮다. 
List는 형 검사 절차는 완전히 생략한 것이고, List<Object>는 아무 객체나 넣을 수 있다는 것을 컴파일러에게 알리는 것이다.

```java
public static void main(String[] args) {
    List<String> strings = new ArrayList<String>();
    
    // 컴파일은 되지만 경고 발생 
    // warning: unchecked call to add(E) in raw type List list.add(o);
    unsafeAdd(strings, new Integer(42); 
    
    // 컴파일러가 자동으로 형변환
    // 런타임시 ClassCastException 예외 발생
    String s = strings.get(0);
}
private static void unsafeAdd(List list, Object o) {
    list.add(o);
}
```
컴파일러가 자동으로 만드는 형변환은 보통 성공적으로 동작하지만 위 경우는 경고를 무시했기 때문에 대가를 치르게 된다.

```java
public static void main(String[] args) {
    List<String> strings = new ArrayList<String>();
    
    // 컴파일 에러 발생
    // unsafeAdd(List<Object>, Object>) cannot be applied to (List<String>, Integer)
    unsafeAdd(strings, new Integer(42); 
    
    String s = strings.get(0);
}
private static void unsafeAdd(List<Object> list, Object o) {
    list.add(o);
}
```
unsafeAdd 선언부의 List를 List<Object>로 바꾸면 컴파일 에러 발생

## 컬렉션에 들어갈 원소들의 자료형을 모르고 상관할 필요도 없다면 비한정적 와일드카드 자료형(unbounded wildcard type) 사용
형인자를 <?>로 쓰는 것으로 형 안정성과 유연성 만족

## 예외
#### 1. 클래스 리터럴(class literal)에는 반드시 무인자 자료형을 사용해야 한다.
- 자바 표준에 정의되어 있음.
- ex. List.class는 사용 가능하지만 List<String>.class는 사용 불가
#### 2. instanceof 연산자는 비한정적 와일드카드 자료형 이외의 형인자 자료형에 적용할 수 없다.
```java
if (o instanceof Set) { // 무인자 자료형
    Set<?> m = (Set<?>) o; // 와일드카드 자료형
}
```

# 규칙24. 무점검 경고(unchecked warning)을 제거하라
# 규칙25. 배열 대신 리스트를 써라
# 규칙26. 가능하면 제네릭 자료형으로 만들 것
# 규칙27. 가능하면 제네릭 메서드로 만들 것
# 규칙28. 한정적 와일드카드를 써서 API 유연셩을 높여라
# 규칙29. 형 안전 다형성 컨테이너를 쓰면 어떨지 따져보라