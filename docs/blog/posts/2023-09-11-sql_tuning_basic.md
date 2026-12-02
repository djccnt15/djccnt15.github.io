---
slug: sql-tuning-basic-tip
title: SQL 조회 튜닝 팁
date:
    created: 2023-09-11
description: >
    SQL 조회 쿼리 튜닝 기초 팁
categories:
    - Data Engineering
tags:
    - database
    - rdb
    - sql
---

SQL 조회 쿼리 튜닝 기초 팁  

<!-- more -->

---

## SQL 조회 쿼리 튜닝 기초 팁

- `INDEX` 설정
    - 기초 중에 기초로, 조건절에 사용될 칼럼에 index를 설정할 것
- `WHERE` 절 칼럼 변형 금지
    - 칼럼을 `SUBSTR`, `TO_CHAR` 등으로 변형하여 조회할 경우 해당 칼럼의 index를 사용할 수 없게 됨
- 칼럼과 변수의 데이터 타입은 동일하게 사용할 것
    - `VARCHAR`로 지정된 숫자 칼럼의 경우 변수를 숫자로 사용하게 되면 내부적으로 칼럼에 `TO_NUMBER` 함수로 형변환을 하기 때문에 마찬가지로 index를 사용할 수 없게 됨
- 한 테이블은 한번만 조회
    - 테이블에 여러 번 조회할수록 조회 성능이 저하됨
    - [SQL문의 수행 순서](./2022-08-13-sql_where_groupby.md/#5-sql문-실행-순서)는 `FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY`이기 때문에 한 테이블의 데이터는 한번에 가져오는 것이 IO 비용이 절감됨

### 인덱스와 ORDER BY

인덱스를 활용하면, 데이터가 이미 정렬되어 있기 때문에 `ORDER BY`를 위한 `filesort` 연산을 생략할 수 있다.  

!!! note
    인덱스는 역방향 스캔(Backward Index Scan)이 가능하기 때문에 단일 컬럼 인덱스라면 `DESC` 처럼 내림차순 정렬을 사용하더라도 `filesort`가 발생하지 않는다.  

!!! tip
    CPU 자체적으로 `Prefetching`을 제공하기 때문에 정방향 스캔이 역방향 스캔보다 미세하게 빠르다. 이를 더 최적화하기 위해 인덱스 생성 시 내림차순 인덱스(Descending Index)를 생성할 수 있도록 제공하는 DB도 있다.  

## 인덱스를 사용하지 못하는 경우

- 칼럼의 형 변화
- `NULL`, `NOT NULL` 연산
- 부정연산
- `LIKE` 연산[^1]
- `OR` 조건 연산 사용

[^1]: 단, `%`가 뒤에만 있을 때는 인덱스를 사용할 수 있음. `LIKE String%`

!!! tip
    인덱스 칼럼 형을 변화 하면서 인덱스를 사용해야 한다면 형을 변화한 인덱스를 만들어 두고 해당 인덱스를 사용하면 된다.  

## Full-Text Search

`LIKE '%키워드%'`처럼 앞에 `%`가 붙은 검색은 인덱스를 사용할 수 없는데, 이때 대안으로 Full-Text Search를 사용할 수 있다.  
Full-Text Search는 텍스트를 단어(토큰) 단위로 쪼개서 "단어 → 해당 단어가 포함된 행" 형태의 역색인(Inverted Index)을 만들기 때문에 텍스트 중간의 단어도 빠르게 검색할 수 있다.  

```sql
-- MySQL
CREATE FULLTEXT INDEX ft_posts_content ON posts (content);

SELECT * FROM posts WHERE MATCH(content) AGAINST('인덱스');
```

!!! warning
    Full-Text Search는 부분 문자열이 아니라 **토큰 단위**로 검색하기 때문에 `LIKE '%...%'`와 결과가 완전히 같지는 않다. 특히 MySQL 기본 파서는 공백 기준으로 토큰을 나누기 때문에 조사가 붙는 한국어는 `ngram` 파서 사용을 고려해야 한다.  

!!! note
    형태소 분석, 검색 결과의 관련도(Relevance) 튜닝, 대용량 텍스트 검색 등이 필요하다면 Elasticsearch 등의 검색 엔진을 사용하는 방법도 있다.  

---
## Reference
- [SQL 이렇게 작성하면 안돼요!](https://youtu.be/NZE-FmpV__M)  
    <iframe src="https://www.youtube.com/embed/NZE-FmpV__M" title="SQL 이렇게 작성하면 안돼요! 😵" frameborder="0" allowfullscreen></iframe>
- [MySQL 8.0 Reference Manual - Full-Text Search Functions](https://dev.mysql.com/doc/refman/8.0/en/fulltext-search.html)
- [MySQL 8.0 Reference Manual - ngram Full-Text Parser](https://dev.mysql.com/doc/refman/8.0/en/fulltext-search-ngram.html)
