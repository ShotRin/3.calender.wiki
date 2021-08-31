
### ArrayList란
- 배열과 같은 개념
- 가변적 배열 사용가능  

### how to use
```
import java.util.ArrayList;
```
을 필수적으로 입력해주어야 한다.  

### 선언 방법
```java
ArrayList<Integer> integers1 = new ArrayList<Integer>(); // 타입을 지정해 선언
ArrayList<Integer> integers2 = new ArrayList<>(); // 타입을 생략할 수 있음
ArrayList<Integer> integers3 = new ArrayList<>(10); // 초기 용량(Capacity) 설정
ArrayList<Integer> integers4 = new ArrayList<>(integers1); // 다른 Collection값으로 초기화
ArrayList<Integer> integers5 = new ArrayList<>(Arrays.asList(1, 2, 3, 4, 5)); // Arrays.asList()
```

와 같이 타입을 지정 및 생략 할 수 있으며, 초기 용량을 미리 설정해 놓을 수 있다.  
4번째의 경우는 1번의 내용을 4번에 넣어 초기화 시켜주고  
마지막은 Arrays.asList( ... ) 를 통해 기본 값으로 초기화 해준다.  

### 요소 추가하기 / 변경
```java
ArrayList<String> animals = new ArrayList<>();

animals.add("Giraffe");
animals.add("Lion");
animals.add("Tiger");
animals.add("Hippo");
animals.add("Cat");
```
add()를 사용해 animals의 리스트에 끝에 값을 추가한다.

```animals.add(0,"Human");```  
와 같은 코드를 사용해 .add( Index, Value ) 로 Index로 Value 값을 추가하며  
나머지 값들은 하나 씩 밀려 저장된다.

#### 결과
```java
ArrayList<String> animals = new ArrayList<>();

animals.add("Giraffe");
animals.add("Lion");
animals.add("Tiger");
animals.add("Hippo");
animals.add("Cat");
animals.add(0,"Human");

System.out.println(animals);
```
```
[**Human**, Giraffe, Lion, Tiger, Hippo, Cat ]
```  
와 같이 출력된다.  

### 요소 삭제
```java
//animals 에 Giraffe, Lion, Tiger, Hippo, Cat 요소가 추가되어있는 상태
 //ArrayList<String> colors = new ArrayList<>(Arrays.asList("Giraffe", "Lion", "Tiger", "Hippo", "Cat")); 와 같음

animals.remove("Lion");
//animals.remove(1);
```
remove(Index) 혹은 remove(Value)를 사용하여 값을 삭제 시킬 수 있다.  
clear()를 사용하는 경우 ArrayList 내용을 전체 삭제할 수 있다.  

####결과
```
[ Giraffe, Tiger, Hippo, Cat ]
```

### 요소 전체 확인
- 전체 값을 차례대로 출력하고 싶은 경우
```java
public class ArrayListTest {
    public static void main(String[] args) {
        ArrayList<String> animals = new ArrayList<>(Arrays.asList("Giraffe", "Lion", "Tiger", "Hippo", "Cat"));
        // for-each loop
        for (String animal : animals) {
            System.out.print(animal + "  ");
        }
        System.out.println();

        // for loop
        for (int i = 0; i < animals.size(); ++i) {
            System.out.print(animals.get(i) + "  ");
        }
        System.out.println();

        // using iterator
        Iterator<String> iterator = animals.iterator();
        while (iterator.hasNext()) {
            System.out.print(iterator.next() + "  ");
        }
        System.out.println();

        // using listIterator
        ListIterator<String> listIterator = animals.listIterator(animals.size());
        while (listIterator.hasPrevious()) {
            System.out.print(listIterator.previous() + "  ");
        }
        System.out.println();
    }
}
```
- .get(Index) 를 이용하여 Index에 해당하는 요소를 불러올 수 있다.
-  [Iterator 사용법](https://vaert.tistory.com/108)

[참고 페이지](https://psychoria.tistory.com/765)  [https://psychoria.tistory.com/765]  
<https://vaert.tistory.com/107?category=801159>  
<https://vaert.tistory.com/108>