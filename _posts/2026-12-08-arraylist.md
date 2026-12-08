---
title: "[Java] 컬렉션 프레임워크 - ArrayList"
date: 2026-12-08 20:51:00 +0900
last_mod: 2026-12-08
categories: [Java]
tags: [Java, 컬렉션 프레임워크, ArrayList, 제네릭, 자료구조]
---

## 컬렉션 프레임워크(Collection Framework)

Java의 컬렉션 프레임워크는 여러 데이터를 효율적으로 저장하고 관리할 수 있도록 다양한 자료구조와 관련 인터페이스, 알고리즘을 제공한다.

대표적으로 `List`, `Set`, `Map`이 있으며 각 인터페이스의 특징은 다음과 같다.

| 인터페이스 | 특징                                                 | 대표 구현체           |
| ---------- | ---------------------------------------------------- | --------------------- |
| List       | 순서가 있고 중복을 허용                              | ArrayList, LinkedList |
| Set        | 중복을 허용하지 않음                                 | HashSet, TreeSet      |
| Map        | Key-Value 형태로 저장하며 Key의 중복을 허용하지 않음 | HashMap, TreeMap      |

참고로 `List`, `Set`은 `Collection`의 하위 인터페이스이지만 `Map`은 `Collection`을 상속하지 않는 별도의 인터페이스이다.

## ArrayList

Java의 ArrayList는 내부적으로 배열을 사용하는 동적 배열(dynamic array) 기반의 `List` 구현체이다. C++ STL의 `vector`와 유사하게 저장 공간이 부족해지면 내부 배열의 크기를 자동으로 확장한다.

일반 배열은 생성할 때 크기를 정해야 하며 생성한 이후에는 배열 자체의 크기를 변경할 수 없다.
반면 ArrayList는 저장할 데이터의 개수를 미리 알지 못하더라도 데이터를 추가하거나 삭제할 수 있다.

### 기본 정의

```java
import java.util.ArrayList;
import java.util.List;

ArrayList<Integer> list = new ArrayList<>();

List<Integer> numbers = new ArrayList<>(); // List 인터페이스를 통한 선언
```

Java에서는 제네릭의 타입 인자로 기본형(primitive type)을 사용할 수 없으므로 `int` 대신 래퍼 클래스(wrapper class)인 `Integer`를 사용한다.

또한 구현체에만 존재하는 기능이 필요하지 않다면 `List` 인터페이스를 타입으로 선언하는 것이 좋다. 이후 다른 List 구현체로 변경하더라도 사용하는 코드의 변경을 줄일 수 있기 때문이다.

### 주요 특징

| 특징                   | 설명                                                     |
| ---------------------- | -------------------------------------------------------- |
| 동적 배열              | 저장 공간이 부족하면 내부 배열을 자동으로 확장           |
| 순서 유지 및 중복 허용 | 인덱스를 통해 원소의 순서를 관리하며 같은 값도 저장 가능 |
| 임의 접근 지원         | `get(index)`, `set(index, value)`를 통해 O(1)에 접근     |
| 배열 기반 구조         | 내부 배열에 객체의 참조를 인덱스 순서대로 저장           |
| 타입 안전성            | 제네릭을 통해 저장할 원소의 타입을 컴파일 시점에 검사    |
| null 허용              | null도 원소로 저장 가능                                  |

C++의 `vector<int>`는 정수 값을 직접 저장하지만 Java의 `ArrayList<Integer>`는 `Integer` 객체의 참조를 저장한다. 따라서 참조를 담는 내부 배열과 실제 객체의 메모리 배치를 구분해야 한다.

### 주요 메서드

| 메서드             | 설명                                                     |
| ------------------ | -------------------------------------------------------- |
| add(value)         | 맨 뒤에 value 추가                                       |
| add(index, value)  | 지정한 인덱스에 value 삽입                               |
| addAll(collection) | 다른 컬렉션의 원소들을 추가                              |
| get(index)         | 지정한 인덱스의 원소 반환                                |
| set(index, value)  | 지정한 인덱스의 원소 변경, 기존 원소 반환                |
| remove(index)      | 지정한 인덱스의 원소 삭제 및 반환                        |
| remove(Object o)   | 일치하는 첫 번째 원소 삭제, 삭제 여부 반환               |
| size()             | 현재 리스트의 원소 개수 반환                             |
| isEmpty()          | 리스트가 비어 있으면 true 반환                           |
| contains(value)    | 해당 원소가 존재하는지 확인                              |
| indexOf(value)     | 처음 일치하는 원소의 인덱스 반환, 없으면 -1 반환         |
| clear()            | 모든 원소 제거                                           |
| ensureCapacity(n)  | 내부 배열이 최소 n개의 원소를 저장할 수 있도록 공간 확보 |
| trimToSize()       | 내부 배열의 크기를 현재 size에 맞게 줄임                 |

`ensureCapacity()`와 `trimToSize()`는 `List` 인터페이스가 아닌 `ArrayList`에서 제공하는 메서드이다.

### 예시 코드

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<Integer> list = new ArrayList<>();

        // add
        list.add(10);
        list.add(20);
        list.add(30);
        System.out.println("After add(): " + list);

        // size, get
        System.out.println("size: " + list.size());
        System.out.println("list.get(1): " + list.get(1));

        // set
        list.set(1, 50);
        System.out.println("After set(1, 50): " + list);

        // add(index, value)
        list.add(1, 99);
        System.out.println("After add(1, 99): " + list);

        // remove(index)
        list.remove(2);
        System.out.println("After remove(2): " + list);

        // remove(Object)
        list.remove(Integer.valueOf(99));
        System.out.println("After remove(Integer.valueOf(99)): " + list);

        // contains, indexOf
        System.out.println("contains(30): " + list.contains(30));
        System.out.println("indexOf(30): " + list.indexOf(30));

        // clear, isEmpty
        list.clear();
        System.out.println("After clear(): size = " + list.size() + ", empty = " + list.isEmpty());
    }
}
```

🔽 출력 :

```plaintext
After add(): [10, 20, 30]
size: 3
list.get(1): 20
After set(1, 50): [10, 50, 30]
After add(1, 99): [10, 99, 50, 30]
After remove(2): [10, 99, 30]
After remove(Integer.valueOf(99)): [10, 30]
contains(30): true
indexOf(30): 1
After clear(): size = 0, empty = true
```

주의할 점으로는 `ArrayList<Integer>`에서 `remove()`를 사용할 때 인덱스와 값을 구분해야 한다는 점이다.

```java
list.remove(1);                  // 인덱스 1의 원소 삭제
list.remove(Integer.valueOf(1)); // 값이 1인 첫 번째 원소 삭제
```

## 내부 동작

### size와 capacity

ArrayList의 내부 구조를 이해하기 위해서는 **size** 와 **capacity** 의 차이를 알아야 한다.

- `size`: 실제 저장된 원소의 개수
- `capacity`: 내부 배열에 저장할 수 있는 원소의 개수(현재 배열의 길이)

```java
ArrayList<String> list = new ArrayList<>(5);

list.add("a");
list.add("b");
list.add("c");
```

내부 배열의 상태를 간단하게 표현하면 다음과 같다.

```plaintext
인덱스       0     1     2     3      4
elementData ["a"] ["b"] ["c"] [null] [null]

size = 3, capacity = 5
```

내부 배열의 길이가 5이더라도 실제 원소는 3개이므로 `list.size()`는 3을 반환한다. `list.get(3)`은 내부 배열에 공간이 남아 있더라도 `IndexOutOfBoundsException`을 발생시킨다.<br>

참고로 C++의 vector와 달리 Java의 ArrayList는 현재 capacity를 직접 반환하는 공개 메서드를 제공하지 않는다.

### 내부 배열의 확장

배열 자체는 크기를 변경할 수 없다. 그렇다면 ArrayList는 어떻게 저장 공간을 늘릴 수 있을까?

내부 배열이 가득 찬 상태에서 새로운 원소를 추가하면 다음과 같은 과정이 진행된다.

1. 기존 배열보다 큰 배열을 새로 생성한다.
2. 기존 배열에 저장된 참조를 새로운 배열에 복사한다.
3. ArrayList가 가리키는 내부 배열의 참조를 새로운 배열로 변경한다.
4. 새로운 원소를 추가하고 size를 증가시킨다.

예를 들어 capacity가 4인 ArrayList에 다섯 번째 원소를 추가한다고 가정해보자.

```plaintext
추가 전 (size = 4, capacity = 4)
[10] [20] [30] [40]

새로운 배열 생성 및 기존 참조 복사
[10] [20] [30] [40] [null] [null]

50 추가 (size = 5, capacity = 6)
[10] [20] [30] [40] [50] [null]
```

여기서 숫자는 Integer 객체에 대한 참조를 간략하게 표현한 것이다. 기존 배열을 더 이상 참조하는 곳이 없다면 해당 배열은 GC(Garbage Collection)의 대상이 된다. 이때 기존 원소 객체 자체를 새로 복사하는 것은 아니다.

OpenJDK 21의 ArrayList는 일반적인 확장 상황에서 기존 capacity의 약 50%만큼 저장 공간을 늘린다. 다만 필요한 최소 용량이나 배열 크기 제한에 따라 달라질 수 있으며, 확장 비율 자체가 Java의 API 명세로 보장되는 것은 아니다.

또한 `new ArrayList<>()`로 생성하면 OpenJDK 21에서는 처음에 빈 내부 배열을 사용하고, 별도의 용량 확보 없이 첫 원소를 추가할 때 기본 용량인 10을 확보한다.

### 왜 add()의 시간 복잡도는 O(1)일까?

내부 배열에 여유 공간이 있다면 `size`를 인덱스로 사용하여 맨 뒤에 원소를 추가하면 되므로 O(1)의 시간이 소요된다.

하지만 내부 배열이 가득 찬 경우 새로운 배열을 생성하고 기존 원소의 참조를 복사해야 하므로 한 번의 추가에 O(n)의 시간이 소요될 수 있다.<br>

그렇다고 모든 추가 연산에서 배열을 새로 생성하는 것은 아니다. 배열의 크기를 일정 비율로 증가시키면 배열을 확장하는 빈도가 점점 줄어들고, n개의 원소를 연속해서 추가할 때 발생하는 전체 복사 비용도 O(n)이 된다.

따라서 맨 뒤에 데이터를 추가하는 `add()`의 시간 복잡도는 O(1)이다.

### 중간 삽입 및 삭제

ArrayList의 중간에 원소를 추가하거나 삭제할 때는 인덱스에 접근하는 것 자체는 O(1)이지만, 원소를 이동하는 과정이 필요하다.

```plaintext
기존 배열
[10] [20] [30] [40] [null]

add(1, 99): 인덱스 1 이후의 원소를 오른쪽으로 이동
[10] [99] [20] [30] [40]

remove(2): 인덱스 2 이후의 원소를 왼쪽으로 이동
[10] [99] [30] [40] [null]
```

OpenJDK에서는 이러한 참조 이동에 `System.arraycopy()`를 사용한다. 삭제 이후 사용하지 않는 마지막 위치는 `null`로 변경하여 불필요한 객체 참조가 남지 않도록 한다.

따라서 앞이나 중간에서 원소를 삽입하거나 삭제할 때는 최악의 경우 O(n)의 시간이 소요된다. 반면 마지막 원소를 삭제할 때는 다른 원소를 이동할 필요가 없으므로 O(1)이다.

### 초기 용량 설정

많은 데이터를 추가할 것이 예상된다면 생성자 또는 `ensureCapacity()`를 통해 미리 저장 공간을 확보할 수 있다.

```java
int n = 10000;

ArrayList<Integer> list = new ArrayList<>(n);

// 이미 생성된 ArrayList의 용량 확보
// list.ensureCapacity(n);
```

C++ STL vector의 `reserve()`와 유사한 역할을 한다. 초기 용량을 설정한다고 해서 리스트에 원소가 추가되는 것은 아니므로, 위 코드에서 `list.size()`는 0이다.

반대로 데이터를 삭제하거나 `clear()`를 호출하더라도 내부 배열의 크기는 자동으로 줄어들지 않는다. 필요하다면 `trimToSize()`를 통해 남는 저장 공간을 줄일 수 있다.

## ArrayList와 제네릭

### 제네릭이 필요한 이유

만약 ArrayList가 제네릭 없이 `Object`를 통해 모든 객체를 저장하도록 구현되어 있다면 어떤 문제가 발생할까?

```java
ArrayList<Object> list = new ArrayList<>();
list.add(10);
list.add("hello");

Integer number = (Integer) list.get(1); // ClassCastException 발생
```

`Object`는 여러 타입의 객체를 저장할 수 있지만, 값을 조회할 때 원하는 타입으로 직접 다운 캐스팅해야 한다. 또한 개발자가 의도하지 않은 타입을 저장하더라도 컴파일 시점에 막을 수 없다.

제네릭을 사용하면 이러한 문제를 해결할 수 있다.

```java
ArrayList<Integer> list = new ArrayList<>();
list.add(10);
// list.add("hello"); // 컴파일 오류

Integer number = list.get(0); // 명시적인 다운 캐스팅 불필요
```

즉, 제네릭은 타입별로 별도의 ArrayList 클래스를 구현할 필요 없이 코드를 재사용하면서도 **타입 안전성** 을 확보할 수 있도록 한다.

### 왜 내부적으로 Object[]을 사용할까?

ArrayList는 제네릭 클래스이지만 실제 내부 배열은 `Object[]`로 구현되어 있다.

아래는 내부 구조를 이해하기 위해 핵심만 단순화한 예시이다. 실제 OpenJDK 소스 코드와 동일하지는 않다.

```java
class MyArrayList<E> {
    private Object[] elementData = new Object[10];
    private int size = 0;

    public void add(E e) {
        if (size == elementData.length) {
            int newCapacity = size + Math.max(1, size / 2);
            elementData = java.util.Arrays.copyOf(elementData, newCapacity);
        }

        elementData[size++] = e;
    }

    @SuppressWarnings("unchecked")
    public E get(int index) {
        if (index < 0 || index >= size) {
            throw new IndexOutOfBoundsException();
        }

        return (E) elementData[index];
    }
}
```

여기서 `E`는 Element의 약자로, 리스트에 저장할 원소의 타입을 나타내는 타입 매개변수이다.

그런데 왜 `Object[]` 대신 `E[]`를 생성해서 사용하지 않을까?

```java
E[] elementData = new E[10]; // 컴파일 오류
```

Java의 제네릭은 **타입 이레이저(Type Erasure)** 방식으로 구현된다. 컴파일러는 컴파일 시점에 제네릭 타입을 검사하고 상한이 지정되지 않은 타입 매개변수의 소거 타입은 `Object`가 된다. 반면 배열은 런타임에도 원소의 타입 정보를 필요로 한다. 따라서 타입 매개변수 `E`를 사용하여 `new E[10]`과 같이 배열을 직접 생성할 수 없다.

ArrayList는 이를 해결하기 위해 내부적으로 `Object[]`에 원소의 참조를 저장하고, 원소를 조회할 때 `E` 타입으로 반환하도록 구현한다. 컴파일러는 호출하는 코드에 필요한 타입 변환을 추가한다.

```java
Integer number = list.get(0);

// 타입 이레이저 이후의 동작을 개념적으로 표현한 코드
// Integer number = (Integer) list.get(0);
```

정상적으로 제네릭을 사용하면 `add(E e)`를 통해 허용된 타입의 원소만 저장되므로 조회할 때도 타입을 안전하게 사용할 수 있다. 단, 로 타입(raw type)이나 검사되지 않은 형변환을 통해 타입 검사를 우회하지 않아야 한다.

## 시간 복잡도

| 연산                               | 시간 복잡도 |
| ---------------------------------- | ----------- |
| 인덱스 조회 및 변경(`get`, `set`)  | O(1)        |
| 맨 뒤 삽입(`add`)                  | O(1)        |
| 앞, 중간 삽입(`add(index, value)`) | O(n)        |
| 마지막 원소 삭제                   | O(1)        |
| 앞, 중간 원소 삭제                 | O(n)        |
| 값 검색(`contains`, `indexOf`)     | O(n)        |
| 값으로 삭제(`remove(Object)`)      | O(n)        |

## 요약

| 장점                                   | 단점                                     |
| -------------------------------------- | ---------------------------------------- |
| 인덱스를 통한 빠른 조회 및 변경 (O(1)) | 앞, 중간 삽입 및 삭제가 느림 (O(n))      |
| 크기를 미리 정하지 않아도 됨           | 내부 배열 확장 시 복사 비용 발생         |
| 맨 뒤 삽입이 효율적임 (O(1))           | 사용하지 않는 저장 공간이 남을 수 있음   |
| 제네릭을 통한 타입 안전성              | 자체적으로 스레드 안전성을 보장하지 않음 |

ArrayList는 인덱스를 통한 조회가 많거나, 데이터를 순서대로 추가하고 순회하는 경우에 효율적인 자료구조이다. 반면 앞이나 중간의 데이터를 빈번하게 추가하고 삭제하는 경우에는 원소 이동 비용이 발생하므로 사용 패턴에 따라 다른 자료구조를 고려할 필요가 있다.

### 참고 자료

- [Java SE 21 ArrayList API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayList.html)
- [OpenJDK 21 ArrayList 소스 코드](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/ArrayList.java)
