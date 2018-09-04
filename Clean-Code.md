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

어떤 프로그램이든 가장 기본적인 단위가 함수다. 이 장은 함수를 잘 만드는 법을 소개한다. 주요 내용은 아래와 같다.

- 의도를 분명히 표현하는 함수 구현하는 방법이 무엇일까
- 함수에 어떤 속성을 부여해야 **처음 읽는 사람이** 프로그램 내부를 직관적으로 파악 할 수 있을까

### 작게 만들어라

함수를 만드는 첫번째 규칙은 '작게'다. 함수를 만드는 둘째 규칙은 '더 작게'다. 각 함수가 이야기 하나를 표현하고, 각 함수가 멋지게 다음  무대를 준비해야한다.

### 블록과 들여쓰기

다시 말해, if/else/while 문 등에 들어가는 블록은 한 줄이어야 한다는 의미다. 이말은 중첩 구조가 생길만큼 함수가 커져서는 안된다는 것이며, **함수에서 들여쓰기 수준은 1단이나 2단을 넘어서면 안된다.**

### 한 가지만 해라

> 함수는 한 가지를 해야한다. 그 한 가지를 '잘' 해야한다. 그 한 가지'만을' 해야한다.

여기서 문제라면 그 '한 가지'가 무엇인지 알기 어렵다는 점이다. 판단 기준은 아래와 같다.

1. 지정된 함수 이름 아래서 추상화 수준이 하나인 단계만 수행한다면 그 함수는 한 가지 작업만 한다.
2. 단순히 다른 표현이 아니라 의미 있는 이름으로 다른 함수를 추출할 수 있다면, 그 함수는 여러 작업을 하는 셈이다.

### 위에서 아래로 코드 읽기: **내려가기 규칙**

코드는 위에서 아래로 이야기처럼 읽혀야 좋다. 한 함수 다음에는 추상화 수준이 한 단계 낮은 함수가 온다.

### Switch 문

switch문은 작게 만들기 어렵다(당연히 if/else가 여럿 이어지는 구문도 포함된다) 또한 '한 가지' 작업만 하는 switch 문도 만들기 어렵다. 본질적으로 switch 문은 N가지를 처리한다. 하지만 각 switch문을 저차원 클래스에 숨기고 절대로 반복하지 않는 방법은 있다. 바로 다형성을 이용하는 것이다.

```java
public Money calculatePay(Employee e)
throws InvalidEmployeeType {
  switch (e.type) {
    case COMMISSIONED:
      return calculateCommissionedPay(e);
    case HOURY:
      return calculateHourlyPay(e);
    case SALARIED:
      return calculateSalariedPay(e);
    default:
      throw new InvalidEmployeeType(e.type);
  }
}
``` 

위 함수는 다음과 같은 문제가 있다.

1. 함수가 길다. 새 직원 유형을 추가하면 더 길어진다.
2. '한 가지' 작업만 수행하지 않는다.
3. SRP(Single Responsibility Principle)를 위반한다. 코드를 변경할 이유가 어렷이기 때문이다.
4. OCP(OPEN Closed Principle)를 위반한다. 새 직원 유형을 추가할 때 마다 코드를 변경하기 때문이다
5. 가장 심각한 문제점은, 위 함수 구조가 동일한 함수가 무한정 존재한다는 사실이다. 예를 들어 isPayday(Employee e, Date date) 또는 deliverPay(Employee e, Money pay) 등, 가능성은 무한하다.

이와 같은 문제점을 해결한 코드를 살펴보자.

```java
public abstract class Employee {
  public abstract boolean isPayday();
  public abstract Money calculatePay();
  public abstract void deliverPay(Money pay);
}
----------------------------
public interface EmployeeFactory {
  public Employee makeEmployee(EmployeeRecord r) throws InvalidEmployeeType;
}
----------------------------
public class EmployeeFactoryImpl implements EmployeeFactory {
  public Employee makeEmployee(EmployeeRecord r) throws InvalidEmployeeType {
  switch (r.type) {
    case COMMITSSIONED:
      return new CommissionedEmployee(r);
    case HOURLY:
      return new HourlyEmployee(r);
    case SALARIED:
      return new SalariedEmployee(r);
    default:
      throw new InvalidEmployeeType(r.type)
  }
}
```

### 서술적인 이름을 사용하라!

1. 좋은 이름이 주는 가치는 아무리 강조해도 지나치지 않다. 이름이 길어도 괜찮다. 길고 서술적인 이름이 짧고 어려운 이름보다 좋다.
2. 이름을 붙일 때는 일관성이 있어야한다. 모듈 내에서 함수 이름은 같은 문구, 명사, 동사를 사용한다. 예) includeSetUpAndTeardownPages, includeSetupPages, includeSuiteSetupPage, includeSetupPage 등

### 함수 인수

- 함수에서 이상적인 인수 개수는 순서대로 0개(무항), 1개(단항), 2개(이항) 순이다. 3개(삼항)은 가능한 피하고, 4개(다항) 이상은 특별한 이유가 필요하다
- 최선은 입력 인수가 없는 경우이며, 차선은 입력 인수가 1개뿐인 경우이다.
- SetupTeardownIncluder.render(pageData)는 이해하기 아주 쉽다. pageData 객체 내용을 렌더링 하겠다는 뜻이다.

### 많이 쓰는 단항 형식

함수에 인수 1개를 넘기는 이유로 가장 흔한 경우는 두 가지이다.

1. 인수에게 질문을 던지는 경우(예 - boolean fileExists("MyFile"))
2. 인수를 뭔가로 변환해 결과를 반환하는 경우(예 - InputStream fileOpen("MyFile"))

위의 경우가 아니라면 단항 함수는 가급적 피한다. 예를 들어, void includeSetupPageInto(StringBuffer pageText)는 피한다. 변환 함수에서 출력값을 사용하면 혼란을 일으킨다.

### 플래그 인수

플래그 인수는 추하다. 함수로 부울값을 넘기는 것은 끔찍하다. 이는 함수가 한꺼번에 여러가지를 처리한다고 대놓고 공표하는 셈이다. 즉, 플래그가 참이면 이걸하고 거짓이면 저걸한다는 말이다.

플래그를 넘기지 말고, 별도의 두개의 함수로 나눠야 마땅하다. (예 - render(boolean isSuite) -> renderForSuite(), renderForSignleTest())

### 이항 함수

- 일반적으로 인수가 2개인 함수는 인수가 1개인 함수보다 이해하기 어렵다.(예 - writeField(name) vs writefield(outputStream, name)) 이 경우 이항 함수의 처리 방법은 다음과 같다.
  1. writeField 메서드를 outputStream 클래스 구성원으로 만들어 outputStream.writeField(name)으로 호출한다. 
  2. outputStream을 현재 클래스 구성원 변수로 만들어 인수로 넘기지 않는다. 
  3. FieldWriter라는 새 클래스를 만들어서 구성자에서 outputStream을 받고 write 매서드를 구현한다.

- 물론 이항 함수가 적절한 경우도 있다(예 Point p = new Point(0,0)). 이는 인수 2개가 한 값을 표현하며, 두 요소에는 자연적인 순서가 있기때문이다.

- 이항 함수가 무조건 나쁜것은 아니지만 프로그램 작성시 위험이 따른다는 사실을 인지해야한다.

### 삼항 함수

인수가 3개인 함수는 2개인 함수보다 훨씬 더 이해하기 어렵다. 따라서 이때는 신중히 고려해야한다.

인수 2,3개가 필요하다면 일부 독자적인 클래스 변수로 선언할 가능성을 짚어본다.

```java
Circle makeCircle(double x, double y, double radius);
Circle makeCircle(Point center, double radius);
```

이를 눈속임이라 여길지 모르지만, x와 y를 묶었듯이 변수를 묶어 넘기려면 이름을 붙여야하므로 결국 개념을 표현하게 된다.

### 동사와 키워드

함수의 의도나 인수의 순서와 의도를 제대로 표현하려면 좋은 함수 이름이 필수다. **단항 함수는 함수와 인수가 동사/명사 쌍을 이루어야한다.**

예) write(name)은 누구나 곧바로 이해한다. 좀 더 나은 이름은 writeField(name)이다.

### 부수 효과(Side Effect)를 일으키지 마라!

> 부수 효과는 거짓말이다. 함수에서 한가지를 하겠다고 약속하고선 남몰래 다른 짓도 하니까.

부수 효과는 시간적인 결합(temporal coupling)이나 순서 종속성(order dependency)을 초래한다. 아래는 부수효과를 일으키는 코드의 예이다

```java
public class UserValidator {
  private Cryptographer cryptographer;

  public boolean checkPassword(String userName, String password) {
    User user = UserGateway.findByName(userName);
    if (user != User.NULL) {
      String codedPhrase = user.getPhraseEncodedByPassword();
      String phrase = cryptographer.decrypt(codedPhrase, password);
      if("Valid Password".equals(phrase)) {
        Session.initialize();
        return true;
      }
    }
    return false;
  }
}
```

위의 코드는 함수 표준 알고리즘을 사용해 userName과 password를 확인한다. 두 인수가 올바르면 true, 아니면 false를 반환한다.

문제는 다음과 같다.

Session.initialize() 호출이 있는데 checkPassword 함수는 이름 그대로 암호를 확인한다. 이름만 봐서는 세션을 초기화 한다는 사실이 드러나지 않는다. 따라서 사용자가 인증 절차를 통해 기존 세션 정보를 지워버릴 위험에 처한다.

이런 부수 효과가 시간적인 결합을 초래하는데, 즉, checkPassword 함수는 세션을 초기화해도 괜찮은 특정 상황에서만 호출이 가능하다.

따라서 checkPasswordAndInitializeSession이라는 이름이 훨씬좋다.(함수가 한 가지만 한다는 규칙은 위배)

### 명령과 조회를 분리하라!

함수는 뭔가 수행하거나 뭔가에 답하거나 둘 중 하나만 해야한다. 둘 다 하면 혼란을 초래하는데, 그 예는 다음과 같다.

```java
public boolean set(String attribute, String value);
```

이 함수는 이름이 attribute인 속성을 찾아 값을 value로 설정한 후 성공하면 true를 반환하고 실패하면 false를 반환한다. 따라서 다음과같은 괴상한 코드가 동반된다

```java
if (set("username", "unclebob"))...
```

사용자가 헷갈리는 이유는 함수를 호출하는 코드만 봐서는 의미가 모호하기 때문이다. set이라는 단어가 동사인지 형용사인지 분간이 어렵다. 진짜 해결책은 명령과 조회를 분리해 혼란을 애초에 뿌리뽑는 방법이다.

```
if(attributeExists("username")) {
  setAttribute("username", "unclebob")
  ...
}
```

### 오류 코드보다는 예외를 사용하라!

```java
if(deletePage(page) == E_OK)
```

위 코드는 동사/형용사 혼란을 일으키지 않는 대신 여러 단계로 중첩되는 코드를 야기한다. 오류 코드는 반환하면 호출자는 오류 코드를 곧바로 처리해야 하다는 문제 부딪힌다.

아래의 두 코드를 비교해보자

```java
// 오류 코드 반환
if(deletePage(page) == E_OK) {
  if(registry.deleteReference(page.name) == E_OK) { 
    if(configKeys.deleteKey(page.name.makeKey()==E_OK)){
      logger.log("page deleted");
    } else {
      logger.log("configKey not deleted");
    }
  }
  else {
    logger.log("deletedReference form registry fail");
  }
  else{
    logger.log("delete failed");
    return E_ERROR;
  }
}

// 예외 처리
try {
  deletePage(page);
  registry.deleteReference(page.name);
  configKeys.deleteKey(page.name.makeKey());
}
catch (Exception e) {
  logger.log(e.getMessage());
}
```

### Try/Catch 블록 뽑아내기

try/catch 블록은 코드 구조에 혼란을 일으키고 정상 동작과 오류 처리 동작을 뒤섞는다. 그러브로 try/catch 블록을 별도 함수로 뽑아내는 편이 좋다.

```java
// bad
public void delete(Page page) {
  try {
    deletePageAndAllReference(page);
  }
  catch (Exception e) {
    logError(e);
  }
}

// good
private void deletePageAndAllReference(Page page) throws Exception {
  deletePage(page);
  registry.deleteReference(page.name);
  configKeys.deleteKey(page.name.makeKey());
}

private void logError(Exception e) {
  logger.log(e.getMessage())
}
```

### 반복하지 마라

반복하면 발생하는 문제점은 다음과 같다.

1. 다른 코드와 섞이면서 모양새가 조금 달라진다.
2. 코드 길이가 늘어난다.
3. 알고리즘이 변하면 여러곳을 손봐야한다.
4. 어느 한곳이라도 빠뜨리면 오류가 발생한다.

### 그래서 함수를 어떻게 짜죠?

> 소프트웨어를 짜는 행위는 글짓기와 비슷해서 논문이나 기사를 작성할때 처럼 먼저 생각을 기록한 후 읽기 좋게 다듬는다. 즉, 서투른 코드를 작성후에 빠짐없이 테스트하는 단위 테스트 케이스를 만든다. 그런 다음 코드를 다듬고, 함수를 만들고, 이름을 바꾸고, 중복을 제거하며, 메서드를 줄이고, 순서를 바꾼다. **이 와중에도 코드는 항상 단위 테스트를 통과한다.**

## Chapter4 - 주석

> 나쁜 코드에 주석을 달지마라. 새로 짜라 - 브라이언 커니핸

> 진실은 한 곳에만 존재하며 이는 바로 코드이다.

- 우리는 코드로 의도를 표현하지 못해 주석을 사용한다. 때때로 주석 없이는 자신을 표현할 방법을 찾지 못해 할 수 없이 주석을 사용한다. 
- 주석은 오래될 수록 코드에서 멀어지며 그릇될 가능성이 커진다. 이유는 프로그래머들이 주석을 유지하고 보수하기란 현실적으로 불가능하기 때문이다. 가끔 주석은 분리/병합 되는 과정에서 고아가 되기도 한다.
- 부정확한 주석은 아예 없는 주석보다 훨씬 더 나쁘므로 차라리 코드를 깔끔하게 정리하거나 표현력을 강화하는 방법이 더 나을수도 있다.

### 주석은 나쁜 코드를 보완하지 못한다.

코드에 주석을 추가하는 이유는 코드 품질이 나쁘기 때문이다. 난장판을 주석으로 설명하기 대신에 이를 깨끗히 치우는데 시간을 보내자

### 코드로 의도를 표현하라!

간단한 예제를 보자. 이 예제를 통해서 '코드로 표현한 의도'가 무엇인지 직감할 수 있을것이다.

```java
//직원에게복지 혜택을 받을 자격이 있는지 검사한다
if((employee.flags & HOURLY_FLAG)&&(employee.age > 65))
```

```java
if(employee.isEligibleForFullBenefits())
```

### 좋은 주석

어떤 주석은 필요하거나 유익하다. 그 예는 다음과 같다.

#### 법적인 주석

저작권 정보와 소유권 정보는 필요하고 타당하다.

#### 정보를 제공하는 주석

때로는 기본적인 정보를 주석으로 제공하면 편리하다

```java
// 테스트 중인 Responder 인스턴스를 반환한다.
protected abstract Responder responderInstance();
```

사실, 위의 주석이 유용하다 할지라도 함수 이름을 responderBeingTested로 바꾸는게 더 좋다.

다음은 좀 더 나은 예제이다.

```java
// kk:mm:ss EEE, MMM dd, yyyy형식이다.
pattern timeMatcher = Pattern.compile(
  "\\d*:\\d*\\d* \\w*, \\w* \\d*, \\d*"
);
```

위에서 제시한 주석은 코드에 사용한 정규표현식이 시각과 날짜를 뜻한다고 설명한다. 이왕이면 시각과 날짜를 변환하는 클래스를 만들어 코드를 옮겨주면 더 좋고 깔끔해진다.

#### 의도를 설명하는 주석

때때로, 주석은 이해를 넘어 의도까지 설명한다. 아래의 코드는, 두 객체를 비교할 때 저자는 다른 어떤 객체보다 자기 객체에 높은 순위를 주기로 했다

```java
public int compareTo(Object o)
{
  if(o instanceof WikiPagePath)
  {
    WikiPagePath p = (WikiPagePath) o;
    String compressedName = StringUtil.join(names, "");
    String compressedArgumentName = StringUtil.join(p.names, "")
    return compressedName.compareTo(compressedArgumentName);
  }
  return 1; // 오른쪽 유형이므로 정렬 순위가 더 높다.
}
```

#### 의미를 명료하게 밝히는 주석

인수나 반환값이 표준 라이브러리나 변경하지 못하는 코드에 속하다면 주석이 필요하다.

#### 결과를 경고하는 주석

때로 다른 프로그래머에게 결과를 경고할 목적으로 주석을 사용한다. 예를들면 "여유시간이 충분하지 않다면 실행하지 마십시오" 또는 "SimpleDateFormat은 스레드에 안전하지 못하다. 따라서 각 인스턴스를 독립적으로 생성해야한다" 등이 되겠다.

#### TODO 주석

앞으로 할 일을 나타내는 TODO 주석이있다. 이는 필요하다고 여기지만 당장 구현하기 어려운 업무를 기술한다.

#### 중요성을 강조하는 주석

자칫 대수롭지 않다고 여겨질 뭔가의 중요성을 강조하기 위해서도 주석을 사용한다.

```java
String listItemContent = match.group(3).trim();
// 여기서 trim은 정말 중요하다. 
// trim 함수는 문자열에서 시작 공백을 제거한다.
new ListItemWidget(this, listItemContent, this.level + 1)
return buildList(text.substring(match.end()))
```

### 나쁜 주석

대다수 주석이 이 범주에 속한다. 주로 허술한 코드를 지탱하거나, 엉성한 코드를 변명하거나, 미숙한 결정을 합리화하는 등의 주석이다. 그 종류는 다음과 같다.

- 주절거리는 주석
- 같은 이야기를 중복하는 주석
- 오해할 여지가 있는 주석
- 의무적으로 다는 주석
- 이력을 기록하는 주석
- 있으나 마나 한 주석, 무서운 잡음(헛소리)
- 함수나 변수로 표현할 수 있으면서 기록한 주석
- 위치를 표시하는 주석
- 닫는 괄호에 다는 주석
- 공로를 돌리거나 저자를 표시하는 주석
- 주석으로 처리한 코드
- HTML 주석
- 전역 정보
- 너무 많은 정보
- 모호한 관계(정보 부족)
- 함수 헤더

## Chapter5 - 형식 맞추기

프로그래머라면 형식을 깔끔하게 맞춰 코드를 짜야한다. 즉 규칙을 갖추고 작업해야한다는 것이다. 필요하다면 규칙을 자동으로 적용하는 도구를 활용한다.

- 적절한 행 길이를 유지하라
- 신문 기사처럼 작성하라(함수는 고차원에서 저차원으로)
- 개념을 빈 행으로 분리하라(개념은 빈행으로 구분된다)
- 서로 밀접한 코드행은 세로로 가까이 놓자(줄바꿈이 개념을 분리한다면 세로 밀집도는 연관성을 의미한다)
- 세로 밀집도에 이어, 서로 연관된 개념은 수직 거리가 가까워야한다.(인스턴스 변수는 클래스 맨 처음에, 일반 변수와 종속 함수는 사용처에서 최대한 가깝게, 개념적인 유사성을 가진 코드도 가깝게 배치)
- 일반적인 함수 호출 종속성은 아래로 유지, 다시 말해 호출되는 함수를 호출하는 함수보다 나중에 배치한다.(그러면 소스 코드 모듈이 고차원에서 저차원으로 자연스럽게 내려간다)
- 가로행은 최대한 간결하고 짧게 배치한다
- scope로 이뤄진 계층을 표현하기 위해 들어쓰기를 사용한다. if나 짧은 함수, 짧은 while문을 위해 들여쓰기를 무시하지 말자


## Chapter6 - 객체와 자료 구조

### 자료 추상화

아래의 두가지 예를 보도록 하자

```java
// 구체적인 Point 클래스
public class Point {
  public double x;
  public double y;
}

// 추상적인 Point 클래스
public interface Point {
  double getX();
  double getY();
  void setCartesian(double x, double y);
  double getR();
  double getTheta();
  void setPolar(double r, double theta);
}
```

구체적인 Point 클래스는 구현을 노출한다. 이는 변수를 private으로 선언했더라도 각 값을 getter와 setter로 노출 했으므로 구현을 외부로 노출하는 셈이다.

이에 반해 추상적인 Point 클래스는 사용자가 구현을 모른채 자료의 핵심을 조작하는 예제이다.

다른 사례를 보도록 하자

```java
// 구체적인 Vehicle 클래스
public interface Vehicle {
  double getFuelTankCapacityInGallons();
  double getGallonsOfGasoline();
}

// 추상적인 Vehicle 클래스
public interface Vehicle {
  double getPercentFuelRemaining();
}
```

구체적인 Vehicle 클래스는 자동차 연료 상태를 구체적인 숫자롱 ㅏㄹ려주지만 추상적인 Vehicle 클래스는 연료 상태를 백분율이라는 추상적인 개념으로 알려준다. 

이처럼 자료를 세세하게 공개하기 보다는 추상적인 개념으로 표현하는 편이 좋다. 아무 생각없이 조회/설정 함수를 추가하는 방법이 가장 나쁘다.

### 절차 지향 vs 객체 지향

> (자료 구조를 사용하는) 절차적인 코드는 기조 자료구조를 변경하지 않으면서 새 함수를 추가하기 쉽다. 반면, 객체 지향 코드는 기존 함수를 변경하지 않으면서 새 클래스를 추가하기 쉽다.

> 절차적인 코드는 새로운 자료를 구조를 추가하기 어렵다. 그러려면 도든 함수를 고쳐야한다. 객체지향 코드는 새로운 함수를 추가하기 어렵다. 그러려면 모든 클래스를 고쳐야한다.

위의 명제를 바탕으로 아래의 예제 코드를 보도록 하자. 예제 코드는 세 가지 도형에 대한 Geometry 클래스를 절차 지향으로 구현한 클래스이다.

```java
public class Square {
  public Point topLeft;
  public double side;
}

public class Rectangle {
  public Point topLeft;
  public double height;
  public double width;
}

public class Circle {
  public Point center;
  public double radius;
}

public class Geometry {
  public final double PI = 3.141592653589793;

  public double area(Object shape) throws NoSuchException {
    if(shape instanceof Square) {
      Square s = (Square)shape;
      return s.side * s.side;
    }
    else if (shape instanceof Rectangle) {
      Rectangle r = (Rectangle)shape;
      return r.height * r.width;
    }
    else if (shape instanceof Circle) {
      Circle c = (Circle)shape;
      return PI * c.radius * c.radius;
    }
    throw new NoSuchShapeException();
  }
}
```

아래는 객체 지향적 프로그래밍 방식이다

```java
public class Square implements Shape {
  private Point topLeft;
  private double side;

  public double area() {
    return side * side;
  }
}

public class Rectangle implements Shape {
  private Point topLeft;
  private double height;
  private double width;

  public double area() {
    return height * width;
  }
}

public class Circle implements Shape {
  private Point center;
  private double radius;
  public final double PI = 3.141592653589793;

  public double area() {
    return PI * radius * radius;
  }
}
```

### 디미터 법칙

> 모듈은 자신이 조작하는 객체의 속사정을 몰라야한다.

좀 더 정확히 표현하자면, "클래스 C의 메서드 f는 다음곽 ㅏㅌ은 객체의 메서드만 호출해야 한다"고 주장한다.

- 클래스 C
- f가 생성한 객체
- f 인수로 넘어온 객체
- C 인스턴스 변수에 저장된 객체

하지만 위 객체에서 허용된 메서드가 반환하는 객체의 메서드는 호출하면 안된다. 

### 기차 충돌(train wreck)

```java
final String outputDir = ctxt.getOptions().getScratchDir().getAbsolutePath();
```

다음 코드는 디미터 법칙을 어기는듯 보인다. 흔히 위와 같은 코드를 여러 객차가 한 줄로 이어진 기차처럼 보이기에, 기차 충돌이라고 한다. 일반적으로 조잡하다고 여겨지므로 피하는것이 좋다. 

위 코드는 다음과 같이 나누자

```java
Options opts = ctxt.getOptions();
File scratchDir = opts.getScratchDir();
final String outputDir = scratchDir.getAbsolutePate();
```

위의 코드가 디미터 법칙을 위반하는지 여부는 ctxt, Options, ScratchDir이 객체인지 자료 구조인지에 따라 다르다. 객체인 경우 내부 구조를 숨겨야하므로 디미터 법칙이 위반되지만, 자료 구조는 당연히 내부 구조를 노출하므로 디미터 법칙이 적용되지 않는다.

코드를 다음과 같이 공개 변수로 표현한다면 디미터 법칙을 거론할 필요가 없어진다.

```
final String outputDir = ctxt.options.scratchDir.absolutePath;
```

### 자료 전달 객체(Data Transfer Object - DTO)

자료 구조체의 전형적인 형태는 공개 변수가 있고 함수가 없는 클래스다. 이런 자료 구조체를 자료 전달 객체라고 한다.

좀 더 일반적인 형태는 빈(bean) 구조다. 빈은 비공개 변수를 조회/설정 함수로 조작한다. 일종의 사이비 캡슐화로, 별다른 이익을 제공하지 않는다.

### 활성 레코드

활성 레코드는 DTO의 특수한 형태다. 공개 변수가 있거나 비공개 변수에 조회/설정 함수가 있는 자료구조지만, 대개 save나 find 같은 탐색 함수도 제공한다.


## Chapter7 - 오류 처리

오류 처리는 입력이 이상하거나 디바이스가 실패할지도 모르는 상황에 사용된다. 이는 프로그램에 반드시 필요한 요소중 하나일 뿐이지만, 깨끗한 코드와 밀접한 연관성이 있다. 오류처리로 인해 프로그램 논리를 이해하기 어려워진다면 깨끗한 코드가 아니다. 따라서 우아한 오류처리 기법 및 고려사항을 숙지해야한다.

### 오류 코드보다 예외를 사용하라 

앞서 함수 챕터, '명령과 조회를 분리하라'에서 보았듯이 오류 코드 보다는 예외를 사용하는 것이 좋다. 예외를 사용하면 논리가 오류와 뒤섞이지 않으므로 호출자 코드가 더 깔끔해진다.

### Try-Catch-Finally 문 부터 작성하라

try 블록에 들어가는 코드를 실행하면 어느 시점에서든 실행이 중단된 후 catch 블록으로 넘어갈수 있다. try블록에서 무슨일이 생기든지 catch 블록은 프로그램 상태를 일관성 있게 유지해야한다. 그러므로 예외가 발생할 코드를 짤 때는 try-catch-finally 문으로 시작하는 편이 낫다.

다음 예제는 파일을 열어 직렬화된 객체 몇개를 읽어 들이는 코드의 단위테스트이다.

```java
// 테스트 코드
@Test(expected = StorageException.class)
public void retrieveSectionShouldThrowOnInvalidFileName() {
  sectionStore.retrieveSection("invalid - file")
}

// 실제 코드
public List<RecordedGrip> retrieveSection(String sectionName) {
  // 실제로 구현할 때까지 비어 있는 더미를 반환한다.
  return new ArrayList<RecordedGrip>();
}
```

그런데 코드가 예외를 던지지 않으므로 단위테스트는 실패한다. 잘못된 파일 접근을 시도하게 구현을 변경한다.

```java
public List<RecordedGrip> retrieveSecion(String sectionName) {
  try {
    FileInputStream stream = new FileInputStream(sectionName);
  } catch (Exception e) {
    throw new StorageException("retrieval error", e);
  }
  return new ArrayList<RecordedGrip>();
}
```

이제 코드는 예외를 던지므로 테스트가 성공한다. 예외 유형을 좁혀 Exception을 FileNotFoundException으로 변경해도 좋다. TDD를 기반으로 코드를 작성할때는, 먼저 예외를 일으키는 테스트 케이스를 작성한 후 테스트를 통과하게 코드를 작성하는 방법을 권장한다.

### 예외에 의미를 제공하라

자바는 모든 예외에 호출 스택을 제공하지만 실패한 코드의 의도를 파악하려면 호출 스택만으로 부족하다. 따라서 오류 메세지에 정보를 담아 예외와 함께 던지자. 로깅 기능을 사용하면 catch 블록에서 오류를 기록하도록 충분한 정보를 넘겨준다.

### 정상 흐름을 정의하라

앞의 지침을 잘 따르면 비즈니스 논리와 오류처리가 잘 분리된다. 그러나 때로는 중단이 적합하지 않은 때도 있다.
다음은 비용 청구 애플리케이션에서 총계를 계산하는 허술한 코드이다

```java
try {
  MealExpenses expenses = expenseReportDAO.getMeals(employee.getID());
  m_total += expenses.getTotal();
} catch(MealExpensesNotFound e) {
  m_total += getMealPerDiem();
}
```
조건은 다음과 같다

1. 위에서 식비를 비용으로 청구했다면 직원이 청구한 식비를 총계에서 더한다. 
2. 식비를 비용으로 청구하지 않았다면 일일 기본식비를 총계에서 더한다

그런데 예외가 논리를 따라가기 어렵게 만든다. 특수한 상황을 처리할 필요가 없다면 더 간결해 질 것이다

```java
  MealExpenses expenses = expenseReportDAO.getMeals(employee.getID());
  m_total += expenses.getTotal();
```

ExpenseReprtDAO를 고쳐 언제나 MealExpense 객체를 반환하고, 청구할 식비가 ㅇ벗다면 일일 기본 식비를 반환하는 MealExpense 객체를 반환하면 위의 간결한 코드는 가능해진다. 

```java
public class PerDiemMealExpenses implements MealExpenses {
  public int getTotal() {
    // 기본값으로 일일 기본 식비를 반환한다.
  }
}
```

이를 특수 사례 패턴이라고 부른다. 클래스를 만들거나 객체를 조작해 특수사례를 처리하는 방식이다. 그러면 클래스나 객체가 예외적인 상황을 캡슐화해서 처리하므로 클라이언트 코드가 예외 상황을 처리할 필요가 없어진다.

### null을 반환하지 마라

```java
List<Employee> employees = getEmployees();
if (employees != null) {
  for(Employee : employees) {
    totalPay += e.getPay();Ï
  }
}
```

위 코드에서는 getEmployees 는 null을 반환한다. 그러나 getEmployees가 빈 리스트를 반환한다면 코드가 훨씬 깔끔해진다

```java
List<Employee> employees = getEmployees();
for(Employee : employees) {
  totalPay += e.getPay();Ï
}
```

자바에는 Collections.emptyList()가 있어서 읽기 전용 리스트를 반환한다.

```java
List<Employee> employees = getEmployees() {
  if(...직원이 없다면...)
     return Collections.emptyList();
}
```

### null을 전달하지 마라

누군가 null을 전달하고, 그 값을 참조하려고 하면 nullPointerException이 발생한다. 따라서 애초에 null값을 넘기지 못하도록 정의하는게 합리적이다. 이런 정책을 따르면 그만큼 부주의한 실수를 저지를 확률도 작어진다.
 

## Chapter8 - 경계

이 장에서는 외부 코드와의 경계를 깔끔하게 처리하는 방법을 살펴본다.

### 외부코드 사용하기

인터페이스 제공자와 사용자 사이에는 특유의 긴장이 존재한다.

- 제공자는 더많은 환경에서 돌아가야 더 많은 고객이 구매하므로 적용성을 최대한 넓히려 애쓴다.
- 사용자는 자신의 요구에 집중하는 인터페이스를 바란다.

이러한 긴장으로 시스템 경계에서 문제가 생길 소지가 많다. 예를 들어 java.util.Map을 살펴보자

```java
Map sensors = new HashMap();
```

Sensor라는 객체를 담는 Map을 만들려면 다음과 같이 Map을 생성한다.

```java
Sensor s = (Sensor)sendsors.get(sensorId);
```

Sensor 객체가 필요한 코드는 위와 같이 Sensor 객체를 가져온다. 이러한 코드는 한번이 아니라 여러차례 나온다. 즉, Map이 반환하는 Object를 올바른 유형으로 변환할 책임은 클라이언트에게있다. 

이러한 맥락에서 위의 코드는 의도도 분명하지 않고 깨끗한 코드라고 보기 어렵다. 대신 다음과 같이 제네릭스를 사용하면 가독성이 크게 높아진다.

```java
Map<String, Sensor> sensors = new HashMap<Sensor>();
...
Sensor s = sensors.get(sensorId)
```

그렇지만 이 방법도 Map<String, Sensor>가 사용자에게 필요하지 않은 기능까지 제공한다는 문제를 해결하지 못한다.
Map<String, Sensor> 인터페이스를 여기저기 넘긴다면, Map 인터페이스가 변할 경우 수정할 코드가 상당히 많아진다.

다음은 Map을 좀더 깔끔하게 사용한 코드다.

```
public class Sensors {
  private Map sensors = new HashMap();

  public Sensor getById(String id) {
    return (Sensor) sensors.get(id)
  }
  // 생략
}
```

경계 인터페이스인 Map을 Sensors 안으로 숨긴다. 따라서 Map 인터페이스가 변경되더라도 나머지 프로그램에는 영향을 받지 않는다.
Map 클래스를 사용할 때마다 위와 같이 캡슐화하라는 것이 아니라 Map(혹은 유사한 경계인터페이스)을 여기저기 넘기지 말라는 뜻이다

### 경계 살피고 익히기

타사 라이브러리를 사용할때는 사용법이 분명치 않다. 대개는 하루나 이틀 문서를 읽으며 사용법을 결정한다. 외부코드를 익히기는 어렵고 통합하기는 더 어렵다. 다르게 접근하여 간단한 테스트 케이스를 작성해 외부코드를 익히는 방법도 있다. 짐 뉴커크는 이 방법을 **학습 테스트**라고 부른다.

### 학습 테스트는 공짜이상이다.

학습 테스트에 드는 비용은 없다. 오히려 필요한 지식만 확보해주는 손쉬운 방법이다. 패키지가 예상대로 도는지 검증하며 위험을 감소시킨다. 따라서 실제 코드와 동일한 방식으로 인터페이스를 사용하는 테스트 케이스가 필요하다.

### 아직 존재하지 않는 코드를 사용하기

예를 들어, 팀 간의 구현 범위가 다르고, 서로 병합하여 테스트할 정도의 범위가 아니라면 존재하지 않은 코드는 어림짐작으로 작성할 수 밖에 없다. 이때 우리가 바라는 인터페이스를 미리 구현하여 개발하다가, 상대방이 API를 정의 했을 때, Adapter 패턴을 구현해 간극을 메우면 된다.

## Chapter9 - 단위 테스트

### TDD 법칙 세가지

1. 실패하는 단위 테스트를 작성할 때까지 실제 코드를 작성하지 않는다.
2. 컴파일은 실패하지 않으면서 실행이 실패하는 정도로만 단위 테스트를 작성한다.
3. 현재 실패하는 테스트를 통과할 정도로만 실제 코드를 작성한다.

### 깨끗한 테스트 코드 유지하기

- 실제 코드가 진화하면 테스트 코드도 변해야한다.
- 테스트 코드가 복잡할수록 실제 코드를 짜는 시간보다 테스트 케이스를 추가하는 시간이 더 걸리기 십상이다.
- 실제 코드를 변경해, 기존 테스트 케이스가 실패하기 시작하면, 지저분한 코드로 인해, 실패하는 테스트 케이스를 점점 더 통과시키기 어려워진다.
- 테스트 슈트가 없으면 개발자는 자신이 수정한 코드가 제대로 도는지 확인할 방법이 없다.
- 그래서 결함율이 높아지고 의도하지 않은 결함 수가 많아지면 개발자는 변경을 주저한다.
- 변경하면 득보다 해가 크다고 생각해 코드를 정리하지 않고, 그러면서 코드가 망가지기 시작한다.
- 결국 테스트 코드는 실제 코드 못지 않게 중요하고, 항상 깨끗하게 유지해야한다.

### 깨끗한 테스트 코드

> 코드에 유연성, 유지보수성, 재사용성을 제공하는 버팀목이 바로 **단위테스트**이다. 이유는, 테스트 케이스가 있으면 변경이 두렵지 않기 때문이다.

> 깨끗한 테스트 코드를 만들려면 세가지가 필요하다. 가독성, 가독성, 가독성

### 테스트당 assert 하나, 테스트당 개념 하나

- JUnit으로 테스트 코드를 짤 때는 함수마다 assert 문을 단 하나만 사용해야한다. assert문이 하나인 함수는 결론이 하나라서 코드를 이해하기 쉽고 빠르다

- 테스트 함수마다 한 개념만 테스트하라. 이것저것 잡다한 개념을 연속으로 테스트 하는 긴 함수는 피한다.

### FIRST

- Fast : 테스트는 빨라야한다. 테스트가 느리면 자주 돌릴 엄두를 못내며, 자주 돌리지 못하면 초반에 문제를 찾아내 고치지 못한다.
- Independent : 각 테스트는 서로 의존하면 안된다. 한 테스트가 다음 테스트가 실행될 환경을 준비해서는 안된다. 각 테스트는 독립적으로, 그리고 어떤 순서로 실행해도 괜찮아야한다.
- Repeatable : 테스트는 어떤 환경에서도 반복 가능해야한다. 테스트가 돌아가지 않는 환경은 없어야한다.
- Self-validating : 테스트는 bool 값으로 결과를 내야한다. 성공 아니면 실패다. 테스트 스스로 성공과 실패를 가늠하지 않으면 판단은 주관적으로 변질된다
- Timely : 테스트는 적시에 작성해야한다. 단위 테스트는 테스트 하려는 실제 코드를 구현하기 직전에 구현한다.

## Chapter10 - 클래스

### 클래스 체계

표준 자바 관례에 따르면, 선언 순서는 다음과 같다.

1. 변수 목록
  1. 정적 공개 상수
  2. 정적 비공개 변수
  3. 비공개 인스턴스 변수
  4. 공개 변수
2. 함수 목록
  1. 공개함수
  2. 비공개 함수(자신을 호출하는 공개 함수 다음)

### 클래스는 작아야한다.

클래스 크기는 작아야한다. 클래스는 너무 많은 책임을 가지면 안되고, 클래스의 이름은 해당 클래스의 책임을 기술해야한다. 실제로 작명은 클래스 크기를 줄이는 첫 번째 관문이다.

### 단일 책임 원칙

- 단일 책임 원칙(Single Responsibility Principle)은 클래스나 모듈을 변경할 이유가 단, 하나 뿐 이어야 한다는 원칙이다.
- SRP는 '책임' 이라는 개념을 정의하며 적절한 클래스 크기를 제시한다. 클래스는 책임, 즉, 변경할 이유가 하나여야 한다는 의미이다.
- 책임의 크기가 너무 크다면, 클래스를 분리하여 여러 클래스로 세분화 하는 것이 좋다. 이 세분화의 기준은 역시 '책임'이다.
- 많은 개발자들이 자잘한 단일 책임 클래스가 많아지면 큰 그림을 이해햐기 어려워진다고 하지만, 작은 클래스가 많은 시스템이든 큰 클래스가 몇 개뿐인 시스템이든 돌아가는 부품은 그 수가 비슷하다.

> 도구 상자를 어떻게 관리하고 싶은가? 작은 서랍을 많이 두고 기능과 이름이 명확한 컴포넌트를 나눠 넣고 싶은가? 아니면 큰 서랍 몇 개를 두고 모두를 던져 넣고 싶은가?

- 다시 강조하자면 큰 클래스 몇 개가 아니라 작은 클래스 여럿으로 이뤄진 시스템이 더 바람직하다.

### 응집도(Cohesion)

> 응집도가 높다는 말은 클래스에 속한 메서드와 변수가 서로 의존하며 논리적인 단위로 묶인다는 의미이다.

- 클래스는 인스턴스 변수 수가 작아야한다. 클래스 메서드는 클래스 인스턴스 변수를 하나 이상 사용해야한다.
- 일반적으로 **메서드가 변수를 더 많이 사용 할수록 메서드와 클래스는 응집도가 높다.**

```java
public class Stack {
  private int topOfStack = 0;
  List<Integer> elements = new LinkedList<Integer>();

  public int size() {
    return topOfStack;
  }

  public void push(int element) {
    topOfStack++;
    elements.add(element);
  }

  public int pop() throw PoppedWhenEmpty {
    if(topOfStack == 0)
      throw new PoppedWhenEmpty();
    int element = elements.get(--topOfStack);
    elements.remove(topOfStack);
    return element;
  }
}
```

위 코드는 응집도가 아주 높다. size()를 제외한 다른 두 메서드는 두 변수를 모두 사용한다.

> '함수를 작게, 매개 변수 목록을 짧게'라는 전략을 따르다 보면 때때로 몇몇 메서드만이 사용하는 인스턴스 변수가 아주 많아진다. 이는 새로운 클래스를 쪼개야한다는 신호이다.

### 응집도를 유지하면 작은 클래스 여럿이 나온다

- 큰 함수를 작은 함수 여럿으로 나누기만 해도 클래스 수가 많아진다.
- 예를 들어, 변수가 아주 많은 큰 함수가 있을때 큰 함수를 작은 함수 하나로 빼내고 싶은데 빼내려는 코드가 큰 함수에 정의된 변수 넷을 사용한다.
- 이때 변수 네 개를 새 함수에 인수로 넘기지 않고 네 변수를 클래스 인스턴스 변수로 승격한다. 하지만 이러면 응집도가 낮아진다.
- 그럴때 독자적인 클래스를 분리하면 된다. 따라서 큰 함수를 작은 함수 여럿으로 쪼개다 보면 작은 클래스 여럿으로 쪼갤 기회가 생긴다.

### 변경하기 쉬운 클래스

- 대다수 시스템은 지속적인 변경이 가해진다.
- 깨끗한 시스템은 클래스를 체계적으로 정리해 변경에 수반하는 위험을 낮춘다.
- 따라서 작은 단위로 클래스를 나누고, 동일한 부분에 대해 상속 처리하는것이 좋다.

## Chapter11 - 시스템

> 복잡성은 죽임이다. 개발자에게서 생기를 앗아가며, 제품을 계획하고 제작하고 테스트하기 어렵게 만든다.

### 도시를 세운다면?

여러분이 도시를 세운다면 온갖 세세한 사항을 혼자서 관리하기 어렵다. 그럼에도 불구하고 도시는 잘돌아간다. 수도 관리팀, 전력관리팀, 고통관리팀, 치안관리팀, 건축물관리 팀 등 각 분야를 관리하는 팀이 있기 때문이다.

도시가 돌아가는 또 다른 이유는 적절한 추상화와 모듈화 때문이다. 그래서 큰 그림을 이해하지 못할지라도 개인과 개인이 관리하는 '구성요소'는 효율적으로 돌아간다.

소프트웨어 팀도 도시처럼 구성한다. 깨끗한 코드를 구현하면 낮은 추상화 수준에서 관심사를 분리하기 쉬워진다. 따라서 높은 추상화 수준, 시스템 수준에서도 깨끗함을 유지하는 방법을 살펴본다.

### 시스템 제작(construction)과 시스템 사용(use)을 분리하라

> 소프트웨어 시스템은 (애플리케이션 객체를 제작하고 의존성을 서로 '연결'하는 준비 과정과 (준비 과정 이후에 이어지는) 런타임 로직을 분리해야한다)

대다수 애플리케이션은 시작 단계라는 관심사를 분리하지 않고, 준비 과정 코드를 주먹구구식으로 구현하고 런타임 로직과 마구 뒤섞는다.

```java
public Service getService(){
  if (service == null)
    service = new MyServiceImpl(...); // 모든 상황에 적합한 기본값일까?
  return service;
}
```

이것은 초기화 지연 혹은 계산 지연 이라는 기법이다.

- 우선, 실제로 필요할 때 까지 객체를 생성하지 않으므로 불필요한 부하가 걸리지 않는다.
- 둘째, 어떤 경우에도 null 포인터를 반환하지 않는다.

하지만, getService 메서드가 MyServiceImpl과 생성자 인수에 명시적으로 의존한다. 런타임 로직에서 MyServicceImpl 객체를 전혀 사용하지 ㅇ낳더라도 의존성을 해결하지 않으면 컴파일이 안된다.

초기화 지연 기법을 한 번 정도 사용한다면 별로 심각하지 않으나, 많은 애플리케이션이 이와같은 설정 기법을 수시로 사용하면, 중복이 산재하고 모듈성이 저조해진다.

### Main 분리

시스템 생성과 시스템 사용을 분리하는 방법으로, 생성과 관련된 코드는 모두 main이나 main이 호출하는 모듈로 옮기고, 나머지 시스템은 모든 객체가 생성되었고 모든 의존성이 연결되었다고 가정한다.

흐름은 다음과 같다.

1. main 함수에서 시스템에 필요한 객체를 생성한 후 이를 애플리케이션에 넘긴다.
2. 애플리케이션은 그저 객체를 사용할 뿐이다.

애플리케이션은 main이나 객체가 생성되는 과정을 전혀 모르며 단지 모든 객체가 적절히 생성되었다고 가정한다.

### 팩토리

때로는 객체가 생성되는 시점을 애플리케이션이 결정할 필요도 생긴다. 이때는 팩토리 패턴을 사용한다.

### 확장

> 처음부터 올바르게 시스템을 만들수 있다는 믿음은 미신이다. 대신에 우리는 오늘 주어진 사용자 스토리에 맞춰 시스템을 구현해야한다.

하지만 시스템 수준에서는 어떨까? 소프트웨어 시스템은 물리적인 시스템과 다르다. 관심사를 적절히 분리해 관리한다면 소프트웨어 아키텍처는 점진적으로 발전할 수 있다. 소프트웨어 시스템은 **수명이 짧다**는 본질로 인해 아키텍처의 점진적인 발전이 가능하다.

### 의사 결정을 최적화하라

모듈을 나누고 관심사를 분리하면 지엽적인 관리와 결정이 가능해진다. 가장 적합한 사람에게 책임을 맡기면 좋다.

### 명백한 가치가 있을때 표준을 현명하게 사용하라.

건축을 예로들면, 여러세기 동안 압박 하에 발전한 최적화된 부품과 방법과 표준이 있다. 표준을 사용하면 아이디어와 컴포넌트를 재사용하기 쉽고, 적절한 경험을 가진 사람을 구하기 쉬우며, 좋은 아이디어를 캡슐화하기 쉽고, 컴포넌트를 엮기 쉽다. 하지만 때로는 표준을 만드는 시간이 너무 오래 걸려 업계가 기다리지 못한다. 어떤 표준은 원래 표준을 제정한 목적을 잊어버리기도 한다.

## Chapter12 - 창발성

착실하게 따르기만 하면 우수한 설계가 나오는 간단한 규칙 네 가지가 있다면? 네가지 규칙을 따르면 코드 구조와 설계를 파악하기 쉬워진다면? 네가지 규칙이 우수한 설계의 창발성을 촉진한다면?

켄트벡은 다음 규칙을 따르면 설계는 '단순하다'고 말한다.

- 모든 테스트를 실행한다.
- 중복을 없앤다
- 프로그래머의 의도를 표현한다
- 클래스와 메서드 수를 최소로 줄인다

### 단순한 설계 규칙 1: 모든 테스트를 실행하라

- 테스트를 철저히 거쳐 모든 테스트 케이스를 항상 통과하는 시스템은 '테스트가 가능한 시스템'이다.
- 테스트 케이스가 많을수록 테스트가 쉽게 코드를 작성한다.
- 결합도가 높으면 테스트 케이스를 작성하기 어렵다.

### 단순한 설계 규칙 2: 리팩터링

- 테스트 케이스를 모두 작성했다면 코드와 클래스를 정리하자.
- **테스트 케이스가 있으므로 시스템이 깨질까 걱정할 필요가 없다**

### 중복을 없애라. 

- 중복은 커다란 적이다. 깔끔한 시스템을 만들려면 단 몇 줄이라도 중복을 제거하겠다는 의지가 필요하다.
- 공통적인 코드를 새 메서드로 뽑다보면 클래스가 SRP를 위반하므로 메서드를 옮기거나 클래스를 만들고, 이로인해 가시성이 좋아진다.


### **표현하자**. 

시스템이 복잡해지면 코드를 오해할 가능성도 커지므로 코드는 개발자의 의도를 분명하게 표현해야한다. 표현 방법은 다음과 같다.

1. 좋은 이름을 선택한다.
2. 함수와 클래스 크기를 가능한 줄인다.
3. 표준 명칭을 사용한다.
4. 단위 테스트 케이스를 꼼꼼히 작성한다.

### 클래스와 메서드 수를 최소로 줄여라

** 중복을 제거하고, 의도를 표현하고, SRP를 준수한다는 기본적인 개념도 극단으로 치달으면 득보다 실이 많아진다. 클래스와 메스드 크기를 줄이자고 조그만 클래스와 메서드를 수없이 만드는 사례도 많다.**

목표는 함수와 클래스 크기를 작게 유지하면서 동시에 시스템 크기도 작게 유지하는 데 있다.

## Chapter13 - 동시성

> 객체는 처리의 추상화다. 스레드는 일정의 추상화다.

다중 스레드를 이용한 동시적인 처리는 많은 이점도 있지만 여러가지 오해도 안고있다. 다음은 동시성과 관련된 일반적인 미신과 오해이다

- 동시성은 항상 성능을 높여준다: 때로는 높여주지만 여러 프로세서가 동시에 처리할 독립적인 계산이 충분히 많을 경우에만 해당된다.
- 동시성을 구현해도 설계는 변하지 않는다 : 일반적으로 무엇과 언제를 분리하면 시스템 구조가 크게 달라진다
- 웹 또는 EJB 컨테이너를 사용하면 동시성을 이해할 필요가 없다.: 실제로 컨테이너가 어떻게 동작하는지, 어떻게 동시 수정, 데드락 등과 같은 문제를 피할 수 있는지를 알아야한다.

반대로 다음은 동시성과 관련된 타당한 생각 몇가지이다.

- 동시성은 다소 부하를 유발한다: 성능 측면에서 부하가 걸리며, 코드도 더 짜야한다.
- 동시성은 복잡하다: 간단한 문제라도 동시성은 복잡하다
- 일반적으로 동시성 버그는 재현하기 어렵다: 그래서 진짜 결함으로 간주하지 않고 일회성 문제로 여겨 무시하기 쉽다.
- 동시성을 구현하려면 흔히 근본적인 설계 전략을 재고해야한다