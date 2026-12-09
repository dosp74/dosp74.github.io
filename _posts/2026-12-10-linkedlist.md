---
title: "[Java] 컬렉션 프레임워크 - LinkedList"
date: 2026-12-10 04:26:00 +0900
last_mod: 2026-12-10
categories: [Java]
tags: [Java, 컬렉션 프레임워크, LinkedList, 연결 리스트, 제네릭, 자료구조]
---

Java의 `LinkedList`는 이중 연결 리스트(doubly linked list)를 구현한 컬렉션으로 `ArrayList`와 마찬가지로 `List` 인터페이스를 구현한다. 따라서 요소의 순서를 유지하고 중복을 허용한다.

## 기본 개념

`ArrayList`는 내부적으로 배열을 사용하기 때문에 다음과 같은 단점이 있다.

- 실제 데이터의 개수(size)보다 내부 배열의 크기(capacity)가 크면 사용하지 않는 공간이 발생한다.
- 내부 배열이 가득 차면 더 큰 배열을 생성하고 기존 데이터를 복사해야 한다.
- 앞이나 중간에 데이터를 삽입하거나 삭제하면 기존 요소들을 이동시켜야 한다.

이러한 문제를 다른 방식으로 해결하는 자료구조가 바로 **연결 리스트(Linked List)** 이다.

연결 리스트는 배열 대신 각각의 데이터를 노드(Node)에 저장하고 노드 간의 참조를 통해 연결하는 자료구조이다.

### 단일 연결 리스트와 이중 연결 리스트

- **단일 연결 리스트(Singly Linked List)** : 각 노드가 다음 노드에 대한 참조(next)만 가지며 한 방향으로 탐색할 수 있다.
- **이중 연결 리스트(Doubly Linked List)** : 각 노드가 이전 노드(prev)와 다음 노드(next)에 대한 참조를 모두 가지며 양방향으로 탐색할 수 있다.

```plaintext
단일 연결 리스트
first -> [A] -> [B] -> [C] -> null

이중 연결 리스트
        first           last
        ↓               ↓
null <- [A] <-> [B] <-> [C] -> null
```

Java의 `LinkedList`는 이중 연결 리스트를 사용하며 첫 번째 노드와 마지막 노드의 참조를 각각 `first`, `last`로 관리한다.

OpenJDK 21의 내부 구조를 간략하게 표현하면 다음과 같다.

```java
class MyLinkedList<E> {
    private Node<E> first;
    private Node<E> last;
    private int size;

    private static class Node<E> {
        E item;
        Node<E> next;
        Node<E> prev;
    }
}
```

- `item` : 저장할 데이터에 대한 참조
- `next`, `prev` : 다음 노드와 이전 노드에 대한 참조
- `first`, `last` : 첫 번째 노드와 마지막 노드에 대한 참조
- `size` : 현재 리스트의 요소 개수

Node는 LinkedList 내부에서 사용하는 클래스이므로 정적 중첩 클래스로 선언한다. 제네릭을 사용하여 다양한 타입을 저장하면서 타입 안전성을 확보할 수 있다.

### 빠른 삽입/삭제 (O(1))

LinkedList는 삽입하거나 삭제할 노드의 위치를 알고 있다면 주변 노드의 참조만 변경하면 되므로 O(1)의 시간 복잡도를 가진다.

예를 들어 A와 B 사이에 X를 삽입하는 경우 다음과 같이 연결 관계만 변경하면 된다.

```plaintext
삽입 전: [A] <-> [B] <-> [C]
삽입 후: [A] <-> [X] <-> [B] <-> [C]
삭제 후: [A] <-> [B] <-> [C]
```

ArrayList와 달리 뒤에 있는 요소들을 한 칸씩 이동할 필요가 없다. 또한 `first`와 `last`를 관리하기 때문에 맨 앞과 맨 뒤의 삽입/삭제도 O(1)에 가능하다.

다만 `add(index, element)`나 `remove(index)`처럼 인덱스로 중간 위치를 지정하는 경우에는 해당 노드까지 탐색하는 과정이 필요하다. 따라서 **중간 삽입/삭제의 전체 시간 복잡도는 O(n)** 이다.

### 느린 인덱스 접근 (O(n))

ArrayList는 배열의 인덱스를 사용하여 원하는 위치의 요소에 O(1)로 접근할 수 있다.

반면 LinkedList는 노드가 배열처럼 연속적인 위치에 저장된다는 보장이 없기 때문에 `get(index)`를 호출하면 노드의 참조를 따라 이동해야 한다.<br>

Java의 LinkedList는 이중 연결 리스트이므로 지정한 인덱스가 앞쪽에 가까우면 `first`부터, 뒤쪽에 가까우면 `last`부터 탐색한다. 하지만 최악의 경우 시간 복잡도는 여전히 O(n)이다.

## 기본 정의

```java
import java.util.LinkedList;
import java.util.List;

LinkedList<Integer> list = new LinkedList<>();
List<Integer> numbers = new LinkedList<>();
```

LinkedList는 제네릭을 사용하므로 `int`와 같은 기본형 대신 `Integer`와 같은 래퍼 클래스를 사용한다.

List의 기능만 필요한 경우 `List<Integer>`로 선언하면 이후 ArrayList 등 다른 구현체로 변경하기 쉽다. LinkedList는 `Deque` 인터페이스도 구현하므로 큐(Queue)나 덱(Deque)으로도 사용할 수 있다.

## 주요 메서드

| 메서드                           | 설명                                       |
| -------------------------------- | ------------------------------------------ |
| add(value)                       | 맨 뒤에 요소 추가                          |
| add(index, value)                | 지정한 위치에 요소 삽입                    |
| addFirst(value) / addLast(value) | 맨 앞 / 뒤에 요소 추가                     |
| get(index)                       | 지정한 위치의 요소 반환                    |
| getFirst() / getLast()           | 맨 앞 / 뒤의 요소 반환                     |
| set(index, value)                | 지정한 위치의 요소 변경, 기존 값 반환      |
| remove(index)                    | 지정한 위치의 요소 삭제 및 반환            |
| remove(Object o)                 | 일치하는 첫 번째 요소 삭제, 성공 여부 반환 |
| removeFirst() / removeLast()     | 맨 앞 / 뒤의 요소 삭제 및 반환             |
| size() / isEmpty()               | 요소 개수 반환 / 비어 있는지 확인          |
| contains(value) / indexOf(value) | 존재 여부 확인 / 첫 번째 일치 위치 반환    |
| clear()                          | 모든 요소 제거                             |
| iterator() / listIterator()      | 반복자 / 양방향 리스트 반복자 반환         |

## 사용 예시

```java
import java.util.LinkedList;

public class Main {
    public static void main(String[] args) {
        LinkedList<Integer> list = new LinkedList<>();

        list.add(10);
        list.add(20);
        list.add(30);

        list.addFirst(5);
        list.addLast(40);
        System.out.println(list);

        list.add(2, 15);
        System.out.println(list);

        System.out.println("get(2): " + list.get(2));
        System.out.println("remove(2): " + list.remove(2));

        list.removeFirst();
        list.removeLast();

        System.out.println("첫 번째 요소: " + list.getFirst());
        System.out.println("마지막 요소: " + list.getLast());
        System.out.println("리스트 요소: " + list);
    }
}
```

🔽 출력 :

```plaintext
[5, 10, 20, 30, 40]
[5, 10, 15, 20, 30, 40]
get(2): 15
remove(2): 15
첫 번째 요소: 10
마지막 요소: 30
리스트 요소: [10, 20, 30]
```

`LinkedList<Integer>`에서 `remove(2)`는 인덱스 2에 있는 요소를 삭제한다. 값이 2인 요소를 삭제하려면 `remove(Integer.valueOf(2))`를 사용해야 한다.

### 반복자를 이용한 삽입/삭제

C++ STL의 list에서 반복자를 사용하듯, Java에서는 `ListIterator`를 활용하여 현재 탐색 중인 위치의 요소를 삽입하거나 삭제할 수 있다.

```java
import java.util.LinkedList;
import java.util.List;
import java.util.ListIterator;

public class Main {
    public static void main(String[] args) {
        LinkedList<Integer> list = new LinkedList<>(List.of(1, 2, 3));
        ListIterator<Integer> it = list.listIterator();

        while (it.hasNext()) {
            int value = it.next();

            if (value == 2) {
                it.remove(); // 방금 반환한 요소 2 삭제
                it.add(10); // 현재 반복자 위치에 10 삽입
            }
        }

        System.out.println(list);
    }
}
```

🔽 출력 :

```plaintext
[1, 10, 3]
```

`ListIterator`는 현재 위치에 대한 정보를 유지하므로 노드를 다시 탐색하지 않고 삽입/삭제할 수 있다. 따라서 위치를 알고 있는 상태에서 각각의 삽입/삭제는 O(1)이며, 위 코드 전체는 리스트를 한 번 순회하므로 O(n)이다.

### LinkedList 순회 시 주의할 점

```java
for (int i = 0; i < list.size(); i++) {
    System.out.println(list.get(i));
}
```

ArrayList에서는 이러한 방식으로 전체 요소를 O(n)에 순회할 수 있다. 그러나 LinkedList에서는 `get(i)`를 호출할 때마다 노드를 탐색하므로 전체 시간 복잡도가 O(n²)이 된다.

따라서 LinkedList를 순회할 때는 반복자 또는 향상된 for 문을 사용하는 것이 좋다.

```java
for (int value : list) {
    System.out.println(value);
}
```

향상된 for 문은 내부적으로 반복자를 이용하므로 다음 노드로 차례대로 이동하면서 O(n)에 전체 요소를 순회할 수 있다.

## ArrayList와의 차이점

| 항목                        | ArrayList                | LinkedList                  |
| --------------------------- | ------------------------ | --------------------------- |
| 내부 구조                   | 동적 배열                | 이중 연결 리스트            |
| 인덱스 조회/변경            | O(1)                     | O(n)                        |
| 값 검색                     | O(n)                     | O(n)                        |
| 맨 앞 삽입/삭제             | O(n)                     | O(1)                        |
| 맨 뒤 삽입                  | O(1)                     | O(1)                        |
| 맨 뒤 삭제                  | O(1)                     | O(1)                        |
| 중간 삽입/삭제(인덱스 기준) | O(n)                     | O(n)                        |
| 메모리 사용                 | 여유 배열 공간 발생 가능 | 노드 객체 및 참조 공간 필요 |
| 캐시 효율                   | 상대적으로 좋음          | 상대적으로 낮음             |

LinkedList는 필요한 만큼 노드를 생성하기 때문에 ArrayList처럼 내부 배열을 확장하거나 복사할 필요가 없다. 다만 각 요소마다 노드 객체를 생성하고 이전/다음 노드의 참조를 저장해야 하므로 일반적으로 ArrayList보다 메모리 사용량이 많다.

또한 ArrayList는 요소의 참조가 배열에 연속적으로 저장되어 있지만 LinkedList의 노드는 메모리 곳곳에 배치될 수 있다. 따라서 순차 탐색의 시간 복잡도가 동일한 O(n)이더라도 캐시 효율 등의 차이로 실제 실행 성능은 ArrayList가 더 좋은 경우가 많다.

## 마무리

- 인덱스 조회가 많거나 맨 뒤에 데이터를 추가하는 일반적인 리스트 용도라면 ArrayList가 적합하다.
- 맨 앞/뒤 삽입 및 삭제가 빈번하거나, 반복자로 탐색하면서 현재 위치의 요소를 자주 변경하는 경우 LinkedList를 고려할 수 있다.
- LinkedList의 중간 삽입/삭제가 항상 O(1)인 것은 아니다. 인덱스로 위치를 찾는 시간까지 고려해야 한다.
- 단순히 큐나 덱이 필요하고 null을 저장하지 않는다면 일반적으로 ArrayDeque를 우선 고려하는 것이 좋다.

## 참고 자료

- [Java 21 공식 API - LinkedList](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/LinkedList.html)
- [OpenJDK 21 - LinkedList.java](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/LinkedList.java)
