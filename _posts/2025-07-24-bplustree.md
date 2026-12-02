---
title: "[데이터베이스] RDB에서 인덱스는 어떻게 구현될까?"
date: 2025-07-24 22:58:00 +0900
last_mod: 2026-12-02
categories: [데이터베이스]
tags:
  [
    데이터베이스,
    인덱스,
    B+Tree,
    MySQL,
    InnoDB,
    Clustered Index,
    Secondary Index,
    Covering Index,
  ]
---

[[데이터베이스] DB에서 인덱스는 왜 필요할까?](https://dosp74.github.io/%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4/why-db-index)<br>

앞서 살펴본 해시 인덱스는 평균 `O(1)`의 빠른 검색이 가능하지만, 다음과 같은 한계가 있었다.

- 키의 순서 정보가 없기 때문에 범위 검색(Range Query)에 활용하기 어려움
- `<`, `>`, `BETWEEN` 같은 조건에서 효율적인 탐색이 어려움
- 키의 정렬 순서를 이용한 `ORDER BY`, `GROUP BY` 최적화가 어려움

이러한 한계를 보완할 수 있는 인덱스 구조가 바로 **B+Tree 인덱스** 이다.

## B+Tree 인덱스란?

**B+Tree** 는 **균형 잡힌 다진 트리(Balanced M-ary Tree)** 구조이다.
대부분의 **관계형 데이터베이스(RDBMS)** 에서는 B+Tree와 같은 B-Tree 계열의 자료구조를 일반적인 인덱스로 사용한다.

> `MySQL`, `PostgreSQL`, `Oracle`, `SQL Server` 등 거의 모든 DBMS에서 기본 인덱스로 채택하고 있다.

### 주요 특징

- 모든 **데이터(실제 값)는 리프 노드** 에만 저장됨
- 리프 노드는 **오름차순으로 정렬** 되어 있으며, **연결 리스트** 형태로 리프 노드끼리 연결되어 있음
- 리프 노드가 아닌 내부 노드(Internal Node)는 탐색을 위한 키 값과 자식 노드를 가리키는 포인터를 저장
- 트리 전체가 **균형(Balanced)** 을 유지하므로, 모든 리프 노드의 깊이가 동일함 → 탐색 시간 복잡도 `O(logn)`

## B+Tree 구조 살펴보기

[B+Tree Visualization](https://www.cs.usfca.edu/~galles/visualization/BPlusTree.html)<br>

위 사이트에서 B+Tree를 조작해볼 수 있다.

![Image](/assets/images/2025-07-24/2025-07-10-bplustree-1.png)

위 트리 구조에서 여러 노드 중 실제 데이터를 가지는 노드는 리프 노드밖에 없다.

그 외의 노드들은 내부 노드로, 탐색을 위한 키 값과 키 값에 따른 분기 방향만을 제시할 뿐이다. 또한 리프 노드 간에는 **오른쪽으로 연결된** 포인터가 존재하고, 이 포인터로 인해 범위 탐색에 유리해진다.<br>

리프 노드에서 실제 값의 용량이 큰 경우 실제 값을 가리키는 주소(포인터)만 저장해서 사용하기도 한다.

> 이러한 구조 덕분에 정렬된 순서로 데이터를 순회할 수 있게 된다.

## B+Tree 인덱스의 작동 방식

### ✅ 탐색(Search)

- 루트 노드부터 시작하여 내부 노드를 타고 내려간다. 각 내부 노드에는 여러 개의 키 값이 저장되어 있으며, 찾으려는 키와 비교하여 적절한 자식 노드로 이동한다.
- 찾는 값이 현재 키보다 작으면 왼쪽 자식으로, 같거나 크면 오른쪽 자식으로 이동한다.
- B+Tree는 **이진 트리가 아닌 다진 트리** 이므로, 한 번에 더 많은 범위를 탐색할 수 있다.
- 리프 노드에 도달하면 해당 키를 찾고, 필요한 값을 가져온다.

### ✅ 삽입(Insert)

- 새로운 키를 리프 노드에 삽입한다.
- 리프 노드가 꽉 차면 **Split(분할)** 이 발생하고, 부모 노드에 분기 기준이 되는 중간 키를 전달한다.
- 만약 부모 노드도 꽉 차면 상위 노드로 재귀적인 Split이 발생한다.

루트 노드까지 분할되면 새로운 루트 노드가 생성되면서 트리의 높이가 증가한다.

### ✅ 삭제(Delete)

- 리프 노드에서 키를 제거한다.
- 제거하기 전에 노드 안에 키 값이 절반 이상 차있는지 확인 후 절반 이상 차있으면 바로 삭제가 일어나고, 절반 이상 차있지 않으면 형제 노드(sibling)로부터 노드를 빌리거나 빌릴 수 없는 경우 병합(merge)하여 항상 정렬된 상태와 노드의 균형을 유지한다.

위 내용은 일반적인 B+Tree 자료구조의 동작 방식이며, 실제 DBMS에서는 페이지 분할 및 병합 정책이나 삭제 처리 방식이 다를 수 있다.

## DB에서는 왜 B+Tree를 사용할까?

### 디스크 I/O 감소

데이터베이스는 모든 데이터를 메모리에 저장할 수 없기 때문에 디스크에 데이터를 저장하고, 필요한 데이터를 메모리로 읽어와 사용한다.

이때 DB는 데이터를 하나의 레코드씩 읽는 것이 아니라 **페이지(Page)** 단위로 관리한다.

MySQL의 InnoDB에서는 기본적으로 16KB 크기의 페이지를 사용한다.

만약 트리의 분기 수가 작다면 데이터가 많아질수록 트리의 높이가 높아지고, 원하는 데이터를 찾기 위해 더 많은 노드에 접근해야 한다.

반면 B+Tree는 하나의 페이지에 여러 개의 키와 자식 페이지의 위치를 저장할 수 있다. <br>

예를 들어 하나의 내부 노드가 최대 100개의 자식 노드를 가질 수 있다고 가정해보자.

```
Level 0:           1개의 노드
Level 1:         100개의 노드
Level 2:      10,000개의 노드
Level 3:   1,000,000개의 노드
```

모든 노드가 최대 분기 수를 가진다고 가정한 예시이지만, 분기 수가 커질수록 낮은 트리 높이로 많은 노드를 관리할 수 있다는 것을 알 수 있다.

이러한 분기 수를 **Fan-out** 이라고 한다. <br>

트리의 높이가 낮으면 데이터를 탐색하기 위해 접근해야 하는 페이지의 수도 줄어든다.

물론 필요한 페이지가 이미 메모리(Buffer Pool)에 존재한다면 디스크에서 다시 읽어올 필요는 없다.

결국 DB에서 B+Tree를 사용하는 이유는 단순히 탐색 시간 복잡도가 `O(logn)`이기 때문만은 아니다.

**낮은 트리 높이를 유지하여 페이지 접근 횟수와 디스크 I/O를 줄일 수 있기 때문이다.**

### B-Tree와 B+Tree의 차이

그렇다면 B-Tree 대신 B+Tree를 사용하는 이유는 무엇일까?

B-Tree는 내부 노드에서도 데이터 엔트리를 저장할 수 있다. 반면 B+Tree는 내부 노드를 탐색 용도로 사용하고 데이터 엔트리는 리프 노드에 저장한다.

| 구분                    | B-Tree                 | B+Tree            |
| ----------------------- | ---------------------- | ----------------- |
| 데이터 엔트리 저장 위치 | 내부 노드 및 리프 노드 | 리프 노드         |
| 내부 노드의 역할        | 탐색 및 데이터 저장    | 탐색              |
| 리프 노드 간 연결       | 기본 구조에서는 없음   | 있음              |
| 동등 검색               | 가능                   | 가능              |
| 범위 검색               | 가능                   | 상대적으로 효율적 |

B+Tree는 내부 노드에 실제 데이터 대신 탐색을 위한 정보를 저장하므로, 같은 크기의 페이지에 더 많은 분기 정보를 저장할 수 있다.

또한 리프 노드가 연결되어 있어 범위 검색 시 트리를 반복해서 탐색할 필요가 없다.

이러한 특징 때문에 디스크 기반의 데이터베이스 인덱스로 적합하다.

## B+Tree 인덱스가 실제 데이터를 찾는 방법

앞에서는 B+Tree의 리프 노드에 실제 데이터 또는 데이터를 참조하기 위한 정보가 저장된다고 설명했다.

그렇다면 실제 DB에서는 리프 노드에 어떤 정보가 저장될까?

MySQL의 InnoDB를 기준으로 살펴보자.

### Clustered Index

InnoDB에서는 일반적으로 Primary Key를 기준으로 Clustered Index(클러스터드 인덱스)를 구성한다.

Clustered Index의 특징은 **리프 노드에 실제 Row 데이터가 저장된다는 점** 이다.

다음과 같은 테이블이 있다고 가정하자.

```sql
CREATE TABLE member (
    id BIGINT PRIMARY KEY,
    name VARCHAR(50),
    age INT
) ENGINE=InnoDB;
```

| id  | name | age |
| --- | ---- | --- |
| 10  | Kim  | 26  |
| 20  | Park | 24  |
| 30  | Lee  | 28  |
| 40  | Choi | 30  |

Primary Key를 기준으로 구성된 Clustered Index의 구조를 간단하게 나타내면 다음과 같다.

```
                  [30]
                 /    \
                /      \
    [10, Kim, 26]    [30, Lee, 28]
    [20, Park, 24]   [40, Choi, 30]
```

리프 노드에는 Primary Key뿐만 아니라 해당 Row의 데이터도 저장되어 있다.

따라서 다음과 같이 Primary Key를 이용하여 조회하면,

```sql
SELECT *
FROM member
WHERE id = 20;
```

Clustered Index를 탐색하여 리프 노드에 도달했을 때 필요한 Row 데이터를 얻을 수 있다.

즉 InnoDB에서는 **테이블 데이터 자체** 가 Clustered Index 구조로 관리되는 것이다.

참고로 **Primary Key가 없는 경우** 에는 적절한 `UNIQUE NOT NULL` 인덱스를 Clustered Index로 사용하며, 이마저 없다면 InnoDB가 내부적으로 생성한 Row ID를 사용한다.

### Secondary Index

그렇다면 Primary Key가 아닌 Column에 인덱스를 생성하면 어떻게 될까?

```sql
CREATE INDEX idx_name ON member(name);
```

이렇게 생성한 인덱스를 Secondary Index(보조 인덱스)라고 한다.

InnoDB의 Secondary Index는 리프 노드에 실제 Row 전체를 저장하는 것이 아니라 **인덱스 Column의 값과 Primary Key 값** 을 저장한다.

위에서 생성한 `idx_name` 인덱스의 리프 노드에 저장되는 정보를 간단하게 나타내면 다음과 같다.

| name | id (PK) |
| ---- | ------- |
| Choi | 40      |
| Kim  | 10      |
| Lee  | 30      |
| Park | 20      |

이때 다음과 같은 쿼리를 실행한다고 가정하자.

```sql
SELECT *
FROM member
WHERE name = 'Kim';
```

`idx_name` 인덱스를 이용한다면 탐색 과정은 다음과 같다.

1. Secondary Index에서 `name = 'Kim'`을 탐색한다.
2. 리프 노드에서 Primary Key 값인 `10`을 얻는다.
3. Primary Key `10`을 이용하여 Clustered Index를 탐색한다.
4. 리프 노드에서 실제 Row 데이터를 가져온다.

```
Secondary Index (name)
          |
          v
      [Kim, 10]
          |
          | PK = 10
          v
Clustered Index (id)
          |
          v
    [10, Kim, 26]
```

Primary Key를 이용한 조회와 달리, Secondary Index를 이용하여 전체 Row를 조회하려면 Clustered Index를 한 번 더 탐색해야 한다.

또한 Secondary Index마다 Primary Key 값이 저장되기 때문에 Primary Key의 크기가 커지면 Secondary Index가 차지하는 저장 공간도 증가할 수 있다.

### Covering Index

다만 Secondary Index를 사용한다고 해서 항상 Clustered Index를 다시 탐색해야 하는 것은 아니다.

앞서 생성한 인덱스를 그대로 사용해보자.

```sql
CREATE INDEX idx_name ON member(name);
```

다음 두 쿼리는 어떤 차이가 있을까?

```sql
-- Query 1
SELECT *
FROM member
WHERE name = 'Kim';

-- Query 2
SELECT id, name
FROM member
WHERE name = 'Kim';
```

첫 번째 쿼리는 `age` 컬럼의 값도 필요하기 때문에 Secondary Index만으로는 결과를 반환할 수 없다.

따라서 Clustered Index를 다시 탐색해야 한다.

반면 두 번째 쿼리에서 필요한 `id`와 `name`은 모두 Secondary Index에 저장되어 있다.

따라서 일반적으로 Clustered Index를 다시 탐색하지 않고도 결과를 반환할 수 있다.

이처럼 **쿼리 처리에 필요한 모든 Column을 포함하고 있는 인덱스** 를 Covering Index(커버링 인덱스)라고 한다.

| 구분                   | Query 1       | Query 2           |
| ---------------------- | ------------- | ----------------- |
| 조회 Column            | id, name, age | id, name          |
| Secondary Index 탐색   | 필요          | 필요              |
| Clustered Index 재탐색 | 필요          | 일반적으로 불필요 |

Covering Index는 별도의 인덱스 자료구조가 아니라 특정 쿼리를 처리하는 데 필요한 데이터를 기존 인덱스가 모두 포함하고 있는 경우를 의미한다.

## B+Tree 인덱스의 장점

| 장점               | 설명                                                                |
| ------------------ | ------------------------------------------------------------------- |
| 정렬 유지          | 키가 정렬되어 있어 범위 및 정렬 기반 쿼리에 유리함                  |
| 빠른 탐색          | `O(logn)`의 탐색 시간 복잡도                                        |
| 범위 탐색          | 연결된 리프 노드를 순차적으로 탐색할 수 있음                        |
| 디스크 접근 최적화 | 높은 Fan-out으로 트리의 높이를 낮춰 페이지 접근 횟수를 줄일 수 있음 |

## B+Tree 인덱스가 사용되는 예시

```sql
-- 이름이 '박'씨인 사람들 검색
SELECT *
FROM users
WHERE name LIKE '박%';

-- 날짜 범위 조회
SELECT *
FROM orders
WHERE created_at >= '2025-07-01' AND created_at < '2025-08-01';

-- 정렬 기반 페이징
SELECT *
FROM posts
ORDER BY create_at LIMIT 10 OFFSET 20;

-- 이상, 이하 조건
SELECT *
FROM employees
WHERE salary >= 5000;
```

위 쿼리들은 조건이나 정렬에 사용되는 Column에 적절한 인덱스가 존재할 경우 B+Tree의 정렬된 구조를 활용할 수 있다.

다만 인덱스가 존재한다고 해서 DB가 반드시 해당 인덱스를 사용하는 것은 아니다.

조회해야 하는 데이터가 전체 테이블의 상당 부분을 차지한다면 인덱스를 탐색하고 실제 데이터를 가져오는 것보다 테이블 전체를 읽는 것이 더 효율적일 수도 있다.

이러한 경우 옵티마이저(Optimizer)는 Full Table Scan을 선택할 수 있다.

## 인덱스는 많을수록 좋을까?

인덱스가 조회 성능을 향상시켜 준다면 모든 Column에 인덱스를 생성하는 것이 좋지 않을까?

하지만 인덱스 역시 별도로 관리해야 하는 자료구조이기 때문에 다음과 같은 비용이 발생한다.

### 쓰기 작업에 대한 비용

- `INSERT`: 새로운 Row뿐만 아니라 관련 인덱스에도 데이터를 추가해야 함
- `UPDATE`: 인덱스 Column의 값이 변경되면 해당 인덱스도 수정해야 함
- `DELETE`: 삭제된 Row에 대응하는 인덱스 엔트리도 제거해야 함

B+Tree에 새로운 데이터를 삽입하는 과정에서 페이지에 여유 공간이 부족하면 Page Split(페이지 분할)이 발생할 수도 있다.

이 경우 새로운 페이지를 할당하고 데이터를 재배치하는 등의 추가 작업이 필요하다.

따라서 인덱스가 많을수록 데이터를 변경할 때 관리해야 하는 인덱스도 많아진다.

### 저장 공간에 대한 비용

인덱스는 테이블의 데이터 외에도 키와 데이터를 참조하기 위한 정보를 저장하므로 추가적인 저장 공간을 필요로 한다.

결국 인덱스를 설계할 때는 조회 성능뿐만 아니라 쓰기 작업의 빈도와 저장 공간도 함께 고려해야 한다.

## B+Tree vs Hash Table

| 기준      | B+Tree 인덱스              | 해시 인덱스              |
| --------- | -------------------------- | ------------------------ |
| 동등 검색 | O(logn)                    | 평균 O(1), 최악 O(n)     |
| 정렬 유지 | 가능                       | 불가능                   |
| 범위 검색 | 효율적                     | 부적합                   |
| 구조 관리 | 트리 균형 유지             | 해시 충돌 및 부하율 관리 |
| 주요 용도 | 동등 검색, 범위 검색, 정렬 | 동등 검색                |

해시 인덱스는 동등 비교(`=`)에 특화되어 있지만, 키 사이의 순서 정보가 없어 범위 검색이나 정렬에는 적합하지 않다.

반면 B+Tree 인덱스는 동등 검색뿐만 아니라 범위 검색, 정렬 등 다양한 SQL 연산에 활용할 수 있다는 장점이 있다.

## 마무리

B+Tree는 균형 잡힌 다진 트리 구조로, 높은 Fan-out을 통해 트리의 높이를 낮추고 리프 노드 간 연결을 통해 범위 검색을 효율적으로 수행할 수 있다.

특히 MySQL InnoDB에서는 Clustered Index의 리프 노드에 실제 Row 데이터가 저장되고, Secondary Index의 리프 노드에는 인덱스 Column의 값과 Primary Key 값이 저장된다.

인덱스는 조회 성능을 향상시키지만 데이터를 변경할 때 추가적인 작업과 저장 공간이 필요하다.

따라서 단순히 인덱스를 많이 생성하기보다는 실제 쿼리에서 어떤 Column을 조회하고 어떤 조건으로 데이터를 검색하는지 고려하여 인덱스를 설계해야 한다.

## 참고 자료

- [MySQL - Clustered and Secondary Indexes](https://dev.mysql.com/doc/refman/8.0/en/innodb-index-types.html)
- [MySQL - The Physical Structure of an InnoDB Index](https://dev.mysql.com/doc/refman/8.0/en/innodb-physical-structure.html)
- [MySQL - Comparison of B-Tree and Hash Indexes](https://dev.mysql.com/doc/refman/8.0/en/index-btree-hash.html)
- [MySQL - How MySQL Uses Indexes](https://dev.mysql.com/doc/refman/8.0/en/mysql-indexes.html)
- [MySQL - Avoiding Full Table Scans](https://dev.mysql.com/doc/refman/8.0/en/table-scan-avoidance.html)
