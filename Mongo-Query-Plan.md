- https://docs.mongodb.com/manual/reference/explain-results/
- https://docs.mongodb.com/manual/core/query-plans/
- [대용량 데이터 처리를 위한 Real MongoDB](http://book.naver.com/bookdb/book_detail.nhn?bid=13240609)
- https://www.slideshare.net/mongodb/mongodb-world-2016-deciphering-explain-output

## 요약
..
 1. db.collection.explan()
 2. Stage

## 실행계획?
![msssql execution plan](http://blogs.lessthandot.com/wp-content/uploads/2015/03/VSActualExecPlan.png)

# MongodB
MongoDB에서는 Secondary Index를 지원합니다. 따라서 하나의 Collection은 최소 1개 이상의 인덱스를 가질 수 있습니다. 

컬렉션이 여러개의 인덱스를 가지고 있을 때 

1. Query를 실행 시, **어떤 인덱스를 사용하는 것이 최적**인지 확인하고 
2. **사용할 인덱스를 선별**하는 작업이 필요합니다.
3. 또한 sorting이나 grouping작업에 index를 이용할 것인지 결정합니다.
4. 최종적으로 Query 처리 절차를 수립하는 과정이 필요합니다.

그리고,

~~당연히~~ MongoDb도 동일 패턴의 쿼리는 같은 실행계획을 재활용할 수 있도록 cache합니다.

## 쿼리의 처리 과정
MongoDB는 실행계획을 확인하기 위해 explain 메소드를 제공합니다.
~~~
 db.collection.explain()
~~~
- **explain** command는 query plan과 execution statistics를 제공합니다.(상세 내용은 뒤에)
- The explain results present the query plans as a **tree of stages**. Each stage passes its results (i.e. documents or index keys) to the parent node. (like method call stack) The leaf nodes access the collection or the indices. The internal nodes manipulate the documents or the index keys that result from the child nodes. The root node is the final stage from which MongoDB derives the result set.

- Stages are descriptive of the operation; e.g.
  - COLLSCAN for a collection scan
  - IXSCAN for scanning index keys
  - FETCH for retrieving documents
  - SHARD_MERGE for merging results from shards

 - 실행 계획은 Tree 구조의 Stage로 구성됩니다.

![](https://image.slidesharecdn.com/indexingandperformancetuning-151020101932-lva1-app6891/95/indexing-and-performance-tuning-22-638.jpg)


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

![](https://image.slidesharecdn.com/200-250charlieswansondecipheringexplainoutput-160708201223/95/mongodb-world-2016-deciphering-explain-output-22-638.jpg?cb=1468008964)

이외에도 여러 stage가 있다.

* IXSCAN이나 COLLSCAN 등의 일부 스테이지는 항상 실행계획트리에서 가장 하위에 위치하므로 Leaf Stage라고도 한다.
* 결국 쿼리는 데이터베이스의 컬렉션에서 데이터를 읽어서 처리한 결과를 사용자에게 반환하는 것이 목적임
* 그러므로 실행 계획의 각 트리에서 가장 하위에 위치한 스테이지가 가장 먼저 실행된다. 이들은 주로 데이터베이스의 컬렉션에 접근하는 스테이지다.
* 데이터베이스의 실행 계획에서 성능을 결정하는 가장 첫번째 요소가 컬렉션의 도큐먼트를 어떤 방법으로 읽는지에 대한 것이다.
* 따라서 실행 계획상에 가장 마지막 스테이지인 Leaf Stages는 주의 깊게 살펴봐야 한다.


### Execution Stats
![](https://image.slidesharecdn.com/200-250charlieswansondecipheringexplainoutput-160708201223/95/mongodb-world-2016-deciphering-explain-output-59-638.jpg)

- 실행 계획의 트리는 최상의 스테이지를 root 스테이지라고 한다.
- 쿼리 실행이 시작 되면 root 스테이지는 자기 자신의 자식 스테이지를 호출한다.
- 각 스테이지를 호출하는 api의 이름이 work() 이다.(실행계획에서는 "works"라는 단어로 표현한다.)
- 결국 몽고DB의 쿼리는 각 스테이지들이 자신의 자식 스테이지의 work()함수를 호출하면서 쿼리를 처리한다.

각 스테이지의 work() 함수 호출은 3종류의 값을 return한다.
 - ADVANCE : 스테이지의 처리 결과. 한건의 document or ID(primary Key) 값
 - NEED_TIME : 스테이지의 처리는 완료 됐지만, 결과 도큐먼트나 ID가 반환되지 않음. 주로 Blocking Stage일 경우 발생함. 대표적인 경우는 인덱스를 사용하지 못하는 정렬이나 그룹핑 스테이지가 있다. 또는 인덱스를 사용하지 못하는 필터링 스테이지에서도 발생한다. (인덱스를 이용해서 document 한건을 읽었는데, 다른 인덱스를 사용하지 못해 버려지는 경우이다.)
 - IS_EOF : 스테이지의 처리는 완료됐으며, 더이상 읽을 document나 Id or Pk값이 없음

- 상위 스테이지에서 하위 스테이지의 work() 함수를 호출하는 것은 하나의 단위 작업이다
- work() 함수의 호출은 주로 도큐먼트 단위로 호출이 이뤄진다.

![](https://image.slidesharecdn.com/indexingandperformancetuning-151020101932-lva1-app6891/95/indexing-and-performance-tuning-27-638.jpg)

~~~
mongo> db.users.find({name:"0000"}).sort({score:1}).explain("excutionStats")
...
"excutionStats" : {
  "excutionSuccess" : true;
  "nReturned" : 4,
...
  "excutionStages" : {
    "stage" : SORT" ,
    "nReturned" : 4, //4건의 document를 가져옴
    "excutionTimeWillisEstimate" : 0,
    "works" : 11,     //work() 함수의 호출의 11번 실행됨
    "advanced" : 4,    //ADVANCE 반환은 4번
    "needTime" : 6,    //NEED_TIME 반환은 6번
    "needYield" : 0,
    "saveStatus" : 0,
    "restoreState" : 0,
    "isEOF" : 1,       //IS_EOF 반환은 1번
...
~~~
 - SORT 스테이지는 자식 스테이지를 통해서 4건의 document를 가져왔음
 - 정렬 작업은 인덱스를 사용하지 못하고, 정렬을 직접 수행해서 결과를 만듬
 - work와 advanced, NeedTime를 통해 실행 계획 상 각 스테이지의 어떤 단계에서 얼마나 도큐먼트를 읽고 버렸는지, 정렬을 얼마나 수행했는지 확인



## 실행계획 수립
 - Cache : 한번 실행됐던 쿼리의 실행 계획은 캐시에 저장해두고, 같은 패턴의 쿼리가 다시 요청되면 캐시를 재사용한다.
 - Cache와 같은 패턴인지 비교하기 위해 Query Shape(3가지 정보)를 사용한다.
    - 쿼리 조건(Query predicate)
    - 정렬 조건(Sort)
    - 조회 필드(Projection)

~~~
 db.users.find({user_id:100}).sort({name:1})
 db.users.find({user_id:121}).sort({name:1})
 db.users.find({user_id:121}).sort({name:1}).limit(10)

: 검색과 정렬조건에 사용된 필드가 같음 = 같은 Query Shape

db.users.find({user_id:100})
db.users.find({user_id:100}).sort({name:1})
db.users.find({user_id:100}).sort({age:1})
db.users.find({user_id:100} ,{_id:1, age:1}).sort({age:1})
: 조회하는 필드가 다르거나, 정렬 or 검색 조건에 사용된 필드가 다르면 다른 Query Shape

~~~

<img width=500 src="https://docs.mongodb.com/manual/_images/query-planner-diagram.bakedsvg.svg">

~~~
1. 쿼리가 요청되면 Optimizer는 plan cache 에서 같은 패턴의 쿼리가 이미 캐시되어 있는지 확인

2.1. 일치하는 실행계획이 없으면 새롭게 실행 계획 수립
2.2. 이 때 성능과 관계 없이 가능한 모든 실행 계획을 준비
2.3. 실제로 각 후보 실행 계획들을 이용해서 쿼리를 실행
2.4. 실행된 쿼리 중 실행 완료되거나 지정된 도큐먼트 건수를 가장 먼저 반환하는 실행 계획을 선택 
 -> "Winning Plan"
 -> 버려진 plansㅠ= "Rejected Plan"
2.5. 선택된 실행 계획은 plan cache에 저장

3.1. 일치하는 실행계획이 잇는 경우, 캐시된 plan의 성능을 재확인
3.2. 통과 시, 바로 쿼리 실행단계로 넘어감. 
3.3 실패하게 되면, 캐시된 계획이 없을 때와 동일하게 흘러감
~~~

![](https://image.slidesharecdn.com/200-250charlieswansondecipheringexplainoutput-160708201223/95/mongodb-world-2016-deciphering-explain-output-59-638.jpg)

![](https://image.slidesharecdn.com/200-250charlieswansondecipheringexplainoutput-160708201223/95/mongodb-world-2016-deciphering-explain-output-60-638.jpg)

![](https://image.slidesharecdn.com/200-250charlieswansondecipheringexplainoutput-160708201223/95/mongodb-world-2016-deciphering-explain-output-61-638.jpg)

- 컬렉션이 삭제되거나 해당 컬렉션의 인덱스가 추가 생성/삭제되는 경우
  - 해당 컬렉션의 캐시된 실행계획은 모두 삭제
  - 이후 실행되는 되는 쿼리에 대해서만 실행 계획이 다시 수립되어서 캐시됨(당연)

## Optimizer Option
- MongoDB는 각 컬렉션에 대한 통계정보가 거의 없다.
- collstats
https://docs.mongodb.com/manual/reference/command/collStats/
- 그나마 있는 전체 Document Count는 효율적인 index를 선택하는데 도움이 되지 않음
- Rule-Based Optimizer(거의 "기계적"인)
   - 준비된 실행 계획 후보들을 모두(...) 실행 (쿼리의 일부만..)해서 단점을 보완
   - client로 반환할 도큐먼트를 검색하기 위함이 아니라, 더 나은 실행 게획을 선택하기 위한 선택.

- Optimizer options(3.6 default)
   - internalQueryPlanEvaluationCollFraction(0.3)
   - internalQueryPlanEvaluationMaxResults(101)
   - interanlQueryPlanEvaluationWorks(10000)
   - internalQueryPlanOrChildrenIndependently(true)
   - interanlQueryPlannerEnableHashIntersection(false)
   - interanlQueryPlannerEnableIndexIntersection(true)
   - interanlQueryPlannerMaxIndexedSolution(64)

- 쿼리 처리는 각 스테이지를 통해서 이뤄진다.
- 각 부모 스테이지는 자식 스테이지의 work() 함수를 호출하면서 처리된다
- MongoDB 서버는 works 상태 값과 advance 상태 값의 비율을 이용해서 최적의 실행 계획을 수립한다.
- 실행 계획에서 사용할 수 있는 최대 works 횟수를 결정하고, maxResult의 건수만큼 document를 먼저
반환(=advance 수) 하는 실행계획을 최적 실행 계획으로 판단한다.

- ...MaxResults는 최적의 실행 계획을 선택할 때 얼마나 많은 document가 반환될 때까지 실행할 것인지 결정하는 옵션.
- 여러개의 예비 실행 계획 중에서 101건을 먼저 반환하는 실행 계획을 최적의 실행 계획으로 선택한다.
- 기본 값은 101. 매 쿼리마다 실행계획의 재평가가 부담된다면? (서비스의 형태에 따라)
~~~
db.runCommane({setParameter:1, internalQueryPlanEvaluationMaxResult:51})
~~~

-  ..EnableIndexIntersection : 하나의 인덱스로 최적화가 어려운 경우에 2개 이상의 인덱스를 이용해서 쿼리를 실행
- 성능 별로에요.ㅠ

- 가능하면 기본값을 그대로 유지하라.

### 플랜 캐시
- 플랜 캐시가 삭제되는 경우는 아래와 같습니다.
   - 컬렉션의 인덱스가 생성되거나 삭제
   - 컬렉션의 reindex() 명령어
   - MongoDB 재시작

- Write Operation이 일정 이상 실행되면 데이터 분포도가 변경되어서, 실행 계획을 다시 평가할 필요가 있습니다.
(3.0 이전 버전에서는 1,000번 이상 쓰기가 실행되면 실행 계획을 초기화 하였음)
- 따라서, 매번 쿼리가 플랜 캐시의 실행 계획을 평가해서(pass or not pass), 성능이 나쁜 경우는 실행 계획을 다시 수집합니다.
- 실행 계획의 재 평가는 ..MaxResult 옵션에 정의한 수만큼 가져오는지를 기준으로 합니다.

- MongoDB 3.6버전의 플랜캐시는 최대 5천개의 실행 계획을 저장할 수 있습니다.
~~~
db.runCommand({setParameter:1, internalQueryCacheSize:6000})
~~~

- 플랜 캐시의 내용은 PlanChace객체의 lisQueryShape() 명령을 이용해서 확인할 수 있습니다.
- 실행 계획이 단 하나밖에 없는 경우(e.g. index가 단 하나) 플랜 캐시에 저장하지 않습니다. 
~~~
db.users.getPlanCache().listQueryShapes()
db.users.getPlanCache().getPlansByQuery({name:"Lara"},{},{})
~~~

### 실행 계획 스테이지
- MongoDB에서의 실행 계획은 요청된 쿼리에 맞게 Stage가 Tree형태로 구성 되는 것입니다.
- 따라서, 쿼리의 성능을 가늠하기 위해서는 각 스테이지가 어떤 역할을 수행하는지 알아야 합니다.
   - COLLSCAN : 컬렉션 Full scan stage. 주어진 collection으로부터 데이터를 읽어서 출력만 할뿐
   - IXSCAN : 컬렉션의 인덱스를 이용한 Index Range Scan



[Mongo-Query-Plan(2)](/Mongo-Query-Plan(2))


  
