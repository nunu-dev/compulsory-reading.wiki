아름답고 깨끗한 코드를 작성하기 위한 기본 원칙을 서술하였다. 그러나 최근 코드 작성 스타일과 부합하지 않는 면도 있기 때문에 저자인 로버트 C 마틴이 밝혔듯이 모든 지침이 절대적이라고 생각하면 안되며, 언제든지 개선의 여지가 있다고 생각하는 편이 바람직하다.

초기에는 깨끗한 코드 작성을 위한 몇 가지 패턴과 규칙이 등장하며, 후반부에는 코드를 깔끔하게 정리하는 방법을 서술한다.

## 들어가며

### 장인정신을 익히는 방법

1. 장인에게 필요한 원칙, 패턴, 기법, 경험이라는 지식을 습득해야함
2. 열심히 일하고 연습해 지식을 몸과 마음으로 체득해야한다.

## Chapter1 - 깨끗한 코드

- DSL(Domain Specific Language): 도메인 특화 언어, 특정 문제 해결 기법에 사용할 목적으로 만든 프로그래밍 언어를 뜻한다.

### 나쁜 코드의 대가

> 르블랑의 법칙 leblanc's Law - 나중은 결코 오지 않는다

- 급해서, 서두르느라, 지겨워서, 나쁜코드를 작성했다면 그 대가는 엄청나다. 우리는 모두 자신이 짠 쓰레기 코드를 나중에 손보겠다고 했지만 나중은 결코 오지 않는다

- 우선 팀 생산성이 떨어진다가 0에 근접한다. 이때 인력을 추가로 투입해도 근본적인 원인이 제거되지 않았으므로 나쁜 코드는 실타래 처럼 얽혀서 점점 더 늘어난다. 따라서 애초부터 좋은 습관과 태도로 프로그래밍하는 것이 중요하다.

- 나쁜 코드로 기한을 맞추는게 빠른 길이아니다. **빨리가는 유일한 방법은 언제나 코드를 최대한 깨끗한게 유지**하는 것이다.

- 코드를 읽는 시간대 코드를 짜는 시간 비율은 10 대 1을 훌쩍 넘는다. 새코드를 짜면서 **우리는 끊임없이 기존 코드를 읽는다**. 하지만 기존 코드를 읽어야 새 코드를 짜므로 읽기 쉽게 만들면 사실은 짜기도 쉬워진다.

### 보이스카우트 규칙

> 캠프장은 처음 왔을 때 보다 더 깨끗하게 해놓고 떠나라

- 미국 보이스카우트가 따르는 간단한 규칙이 프로그래머들에게도 유용하다. 체크아웃할 때보다 좀 더 깨끗한 코드를 체크인한다면 코드는 절대 나빠지지 않는다.

- 한번에 많은 코드 정리가 아니라 변수 이름 하나를 개선하고, 조금 긴 함수 하나를 분할하고, 약간의 중복을 제거하는 등의 노력이면 충분하다.


## Chapter2 - 의미있는 이름

### 의도를 분명히 밝혀라

```java
// 아무런 의미도 드러나지 않는 코드
int d; // 경과 시간(단위: 날짜)

// 측정하려는 값과 단위를 표현하는 이름
int elapsedTimeInDays;
int daysSinceCreation;
int daysSinceModification;
int fileAgeInDays;
```
위의 코드의 문제점은 무엇일까?

- **주석이 필요하다면 의도를 분명히 드러지내 못했다는 말이다.** 
- 의도가 드러나는 이름을 사용하면 코드 이해와 변경이 쉬워진다.

앞서 언급했듯이 프로그래머는 자신의 코드를 보는 시간이 더 길다. 따라서 다시 보더라도 변수나 함수의 역할이 명확하도록 코드를 작성해야한다.

```java
// 
public List<int[]> getThem() {
  List<int[]> list1 = new ArrayList<int[]>();
  for(int[] x : theList)
    if (x[0] == 4)
      list1.add(x)
  return list1;
}
```

문제점은 다음과 같다.

- 위의 코드는 코드가 하는 일을 짐작하기 어렵다. 
- 복잡한 문장은 없다. 
- 문제는 코드의 단순성이 아닌 함축성이다. 

다시말해 코드 맥락이 코드 자체에 명시적으로 드러나지 않고 사용자에게 다음과 같은 정보를 안다고 가정한다.

1. theList에 무엇이 들었는가?
2. theList에 0번째 값이 어째서 중요한가?
3. 값 4는 무슨 의미인가?
4. 함수가 반환하는 리스트 list1은 어떻게 사용하는가?

그렇다면 더 나아진 코드는 어떤 식일까.

```java
public List<int[]> getFlaggedCall() {
  List<int[]> flaggedCells = new ArrayList<int[]>();
  for (int[] cell : gameBoard)
    if (cell[STATUS_VALUE] == FLAGGED)
      flaggedCells.add(cell);
  return flaggedCells
}
```

- theList가 게임판이라는 가정으로 theList를 gameBoard로 변경한다. 
- 배열에서 0번째 값은 칸 상태를, 값 4는 깃발이 꽂힌 상태를 가리킨다. 

각 개념에 이름만 붙여도 코드가 나아진다. 여기서 한걸음 더 나아가 보자

```java
public List<Cell> getFlaggedCall() {
  List<Cell> flaggedCells = new ArrayList<Cell>();
  for (Cell cell : gameBoard)
    if (cell.isFlagged())
      flaggedCells.add(cell);
  return flaggedCells
}
```

- int 배열을 사용하는 대신 칸을 간단한 클래스로 변경한다.
- isFlagged라는 좀 더 명시적인 함수를 사용해 FLAGGED라는 상수를 감췄다.

### 그릇된 정보를 피해라

- 나름대로 널리쓰이는 의미가 있는 단어를 다른 의미로 사용하면 안된다.
- 컨테이너 속성을 변수 이름에 붙이지 않도록하자(List, Set, Map 등). 실제 해당 컨테이너가 아닌경우에도 붙이는 경우가 있고, 설사 맞더라도 넣지 않는편이 바람직하다.
- 서로 흡사한 이름을 가진 변수/함수 들을 사용하지 않도록 하자. 자동완성으로 인한 혼동의 여지가 많다.

### 의미 있게 구분하라

- 컴파일러를 통과하려고 한쪽 이름을 마음대로 바꾸지 말라. 동일한 범위 안에서는 다른 두 개념에 같은 이름을 사용하지 못한다.(예. class -> klass)
- 중복을 피한다(NameString vs Name, CustomerObject vs Customer, moneyAmount vs money, customerInfo vs customer)
- 변수 이름에 연속적인 숫자를 붙이거나 의미가 불명확한 불용어(noise word)를 사용하지 말자 (불용어의 예. info, data, variable, a, an, the)

```java
// bad
public static void copyChars(char a1[], char a2[]) {
  for (int i = 0; i < a1.length; i++) {
    a2[i] = a1[i]
  }
}

// good
public static void copyChars(char source[], char destination[]) {
  for (int i = 0; i < source.length; i++) {
    destination[i] = source[i]
  }
}
```

### 클래스와 메서드 이름 명명 

1. 클래스 이름
  - 클래스 이름과 객체 이름은 명사나 명사구가 적합하다(Customer, WikiPage, Account)
  - Manager, Processor, Data, Info 등과 같은 단어는 피하고, 동사는 사용하지 않도록 하자
2.메서드 이름
  - 메서드 이름은 동사나 동사구가 적합하다.(postPayment, deletePage, save)
  - 접근자, 변경자, 조건자는 값 앞에 get, set, is를 붙인다(getName, setName, isPosted)

### 한개념에 한단어를 사용하라

- 추상적인 개념 하나에 단어 하나를 선택해 이를 고수한다. 예를 들어, 똑같은 메서드인데 (fetch, retrieve, get) 또는 (controller, manager, driver)로 제각각 부르면 혼란스럽다.

### 의미있는 맥락을 추가하라

- 스스로 의미가 분명한 이름들이 있지만 대다수는 그렇지 못하다.
- 따라서 클래스, 함수, 네임스페이스에 넣어 맥락을 부여한다. 모든 수단이 실패하면 마지막으로 접두어를 붙인다
- firstName, lastName, street, houseNumber, city, state, zipcode라는 변수는 훑어보면 주소라는 사실을 알아챌 수 있다. 하지만 어느 메서드가 state라는 변수 하나만 사용한다면?
- addr라는 접두어를 추가해서 addrFirstName, addrLastName, addrStreet라고 쓰면 맥락이 분명해진다.
- 물론 Address라는 클래스를 생성하면 더 좋다.

### 불필요한 맥락을 없애라

- 고급 휘발유 충전소(Gas Station Deluxe)라는 애플리케이션을 짤때 모든 클래스이름을 GSD로 시작하겠다는 생각은 바람직하지 못하다.(G에서 자동완성키를 누르면 모든 클래스가 나오므로)
- 일반적으로 짧은 이름이 긴 이름보다 좋지만 의미가 분명한 경우에 한해서이다. 이름에 불필요한 맥락을 추가하지 말자

## Chapter3 - 함수

## Chapter4 - 주석

## Chapter5 - 형식 맞추기

## Chapter6 - 객체와 자료 구조

## Chapter7 - 오류 처리

## Chapter8 - 경계

## Chapter9 - 단위 테스트

## Chapter10 - 클래스

## Chapter11 - 시스템

## Chapter12 - 창발성

## Chapter13 - 동시성

## Chapter14 - 점진적인 개선

## Chapter15 - JUnit 들여다보기

## Chapter16 - SerialDate 리팩터링

## Chapter17 - 냄새와 휴리스틱