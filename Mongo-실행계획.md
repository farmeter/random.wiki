#### https://docs.mongodb.com/manual/reference/explain-results/
몽고 DB는 실행계획을 확인하기 위한 메소드를 제공합니다.
~~~
 db.collection.explain()
 
~~~

## MongoDB에서 실행계획이란..
하나의 컬렉션은 최소 1개 이상의 인덱스를 가질 수 있습니다.
(Secondary Index 지원)

1. 컬렉션이 여러개의 인덱스를 가지고 있을 때 
 - Query를 실행할 때 **어떤 인덱스를 사용하는 것이 최적**인지 확인하고 
 - **사용할 인덱스를 선별**하는 작업이 필요합니다.

2. sorting이나 grouping작업에 index를 이용할 것인지 결정합니다.
3. Query 처리 절차를 수립하는 과정에 필요합니다.

당연히 MongoDb도 같은 패턴의 쿼리는 같은 실행계획을 재활용할 수 있도록 실행 계획을 cache하는 기능이 있습니다.

## 쿼리의 처리 과정
 - 실행 계획은 Tree 구조의 Stage로 구성됩니다.
(image)

실행계획 example
 - FETCH -> IXSCAN
   - 인덱스 레인지 스캔을 실행한 다음, 컬렉션 데이터 파일에서 document를 읽음
 - SORT -> COLLSCAN
   - 컬렉션 풀 스캔으로 조건에 일치하는 document를 읽은 다음 정렬을 수행
 - SORT -> FETCH -> IXSCAN
   - 인덱스 레인지 스캔을 실행한 다음, 컬렉션 데이터 파일에서 document를 읽고 그 결과를 정렬
 - FETCH -> SORT_MERGE -> IXSCAN, IXSCAN
   - 인덱스 인터섹션(2개의 서로 다른 인덱스에 대해서 레인지 스캔을 실행한 다음 결과를 병합)으로 
레인지 스캔을 실행한 다음 컬렉션 데이터 파일에서 document를 읽음

이외에도 여러 stage가 있다.
* IXSCAN이나 COLLSCAN 등의 일부 스테이지는 항상 실행계획트리에서 가장 하위에 위치함
*