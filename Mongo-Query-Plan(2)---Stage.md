### 실행 계획 스테이지
- MongoDB에서의 실행 계획은 요청된 쿼리에 맞게 Stage가 Tree형태로 구성 된다.
- 따라서, 쿼리의 성능을 가늠하기 위해서는 각 스테이지가 어떤 역할을 수행하는지 알아야 한다.

  - COLLSCAN : 컬렉션 Full scan stage. 주어진 collection으로부터 데이터를 읽어서 출력만 합니다.
  - IXSCAN : 컬렉션의 인덱스를 이용한 Index Range Scan 입니다. COLLCAN과 더불어 Leaf Stage라고 불립니다.
  - GROUP : 그룹핑 필드별로 전체 결과를 모아서 한 번에 부모 스테이지로 넘겨줍니다. db.collection.group()명령 등
  - SORT : 인덱스를 이용하지 못하는 정렬 처리의 경우에 쿼리 실행 시점에 정렬을 수행하는 스테이지 입니다.
  - QUEUED_DATA : 컬렉션 없이 자체적으로 임시 데이터를 만드는 스테이지
  - FETCH : IXSCNA으로 읽은 인덱스 키와 RecordId를 이용해서 document를 읽는 스테이지입니다. 
실제 컬렉션의 데이터를 읽어 Document를 출력으로 반환합니다.
  - AND_SORTED : 인덱스 인터섹션 실행 계획에서 사용합니다. 각 인덱스를 통해서 읽은 Document의 교집합을 찾는 Stage입니다. 각 Index를 통해 읽은 결과가 RecordId로 정렬된 경우에만 이 스테이지를 사용할 수 있습니다.

  > e.g.
  > 
  > "{name:1}"과 "{user:1}" 인덱스를 가진 컬렉션에서 
  > find({"name":"matt", "userid":100})를 Index Intersection 실행계획으로 처리할 때
  > { "name":1} 인덱스를 이용해서 찾은 결과가 RecordId로 정렬되어 있으며
  > { "userid":1} 인덱스를 찾은 결과도 RecordId로 정렬되어 있습니다.
  >
  > 따라서, AND_SORTED를 사용할 수 있습니다.
  >
  >   만약, {"name":1, "birthdate":1} 인덱스를 사용하게 된다면 이 결과는 RecordId로 정렬되어 있지 않은 결과를 반환합니다
  >   AND_SORTED를 사용할 수 없습니다.
  > 

  - COUNT : 자식 스테이지에서 반환한 document의 건수를 누적하는 스테이지 입니다. 실행 계획 상 최상위 스테이지에 존재합니다.
  - SORT_MERGE : 두개 이상의 자식 스테이지에서 반환된 결과 집합을 병합하는 스테이지 입니다.


  > e.g.
  > 
  > {"name":1,"userid":1}와 {"birthdate":1, "userid":1} 인덱스를 가진 컬렉션이 있습니다.
  > db.user.find({$or:[{"name":"matt"}, {"birthdate":"2018-01-01"} ]})와 인덱스 조건이 or로 연결되면
  > SORT_MERGE 스테이지에서 name 필드의 조건과, birthdate 필드 조건에서 중복을 제거하고 병합 작업을 최적화 합니다.
  > 두 결과 집합이 userid 필드로 정렬되어 있기 때문에, 추가 정렬과정 없이 중복을 제거할 수 있습니다.
  >

(ENSURE_SORTED Stage 예제)
- 기본적으로 IXSCAN, COLLSCAN, SORT, GROUP 정도가 성능에 영향을 미친다.

## 쿼리 실행 계획 해석
`cursor.explain()` 명령으로 제공하는 3가지 모드

- queryPlanner : default모드. 해당 쿼리를 위해 선택된 최적의 실행 계획만 보여줍니다. 가장 단순한 실행 계획 결과.
  - 커리가 의도 했던 인덱스를 제대로 활용 했는가?
  - 쿼리가 정렬작업을 인덱스를 활용해서 처리하는가? 아니면 별도의 정렬작업을 수행하는가?
  - 커버링 인덱스 처리 여부(쿼리의 프로젝션이 인덱스를 이용해서 처리되는가?)

- executionStats : queryPlanner 모드의 모든 내용을 포함한 상세모드. 선택된 최적 실행 계획을 실행하고 그 내역을 상세히 보여줍니다. 
  - 인덱스의 Selectvity가 좋은가 나쁜가?
  - 실행 계획의 각 처리 단계에서 어떤 스테이지가 가장 느린가?

- allPlansExecution : 옵티마이저가 최적으로 선택한 실행 계획과 그 실행 계획의 상세 내역을 포함. 최적의 실행 계획을 선택하기 위해서 평가 했던 나머지 **후보 실행 계획**들의 내용도 모두 포함해서 보여줌.
  - 옵티마이저가 어떤 실행 계획들을 검토했는가?
  - 여러 실행 계획 중에서 왜 최적 실행 계획이 선택 됐는가? 

1. QueryPlanner 
  - queryPlanner 모드에서는 queryplanner 필드가 최상위에 나타나며, 하위에 winningPlan 필드가 표시된다
  - winningPlan 하위에는 트리 형태의 스테이지 구성이 표시된다. 
  - 어떤 인덱스를 왜 사용하는지, 어떤 정렬을 왜 사용하는지 표시된다.
  - rejectedPlans 에는 후보 실행 계획이 2개 이상인 경우 버려진 실행 계획 들이 나타난다. 

```
mongo> db.users.find({name:"6094"}).sort({score:1}).explain("queryPlanner")
{
  //queryPlanner
  "queryPlanner" : { 
    "winningPlan" : {
      "stage" : "SORT",
      "inputStage" : {
        "stage" : "SORT_KEY_GENERATOR",
        "inputStage" : {
          "stage" : "IXSCAN",
       }
      }
     }
    },

    //rejectedPlans
    "rejectedPlans" : [...]
  }
}

```

2. executionStats
   - executionStats는 queryPlanner 필드를 포함한다.
   - executionStages 하위 필드를 가지고 있으며 queryPlaner와 동일한 스테이지들이 표시된다.
   - 각 스테이지를 처리하기 위한 work() 함수가 몇번 호출 됐는지, 그 응답으로 ADVANCED, NEED_TIME 등이 몇번 반환 됐는지 표시.

```
mongo> db.users.find(...).explain("executionStats")
{
  "queryPlanner: {
    "winningPlans" : {...},
    "rejectedPlans" : [...]  
  },
  "executionStats" : {
     "executionStages" : {
       "stage" : "SORT",
       "inputStage" : {
        "stage" : "SORT_KEY_GENERATOR",
        "inputStage" : {
          "stage" : "FETCH",
          "inputStage" : {
            "stage" : "IXSCAN",
          }
        }
      }
    }
  }
}

```

3. allPlansExecution
  - queryPlanner, executionStats, allplansExecution 필드가 모두 표시된다.
  - allPlansExecition 필드 하위에는 각 후보 실행 계획들의 실행 상태 정보가 출력된다.
  - 여러 실행 계획 중에서 왜 특정 실행 계획이 선정됐는지 확인 가능하다.


```
mongo>db.users.find()
{"_id":ObjectId("..."), "name":"00000", "score":00}
{"_id":ObjectId("..."), "name":"00000", "score":00}
{"_id":ObjectId("..."), "name":"00000", "score":00}
{"_id":ObjectId("..."), "name":"00000", "score":00}
{"_id":ObjectId("..."), "name":"00000", "score":00}

mongo> db.users.find({name:"0000"}).sort({scrore:1}).explain("queryPlanner")
{
  "queryPlanner" : {
   ...
  },
  "winningPlan" : {
    "stage" : "SORT" ,
    "sortPattern" : {
      "score" : 1
    },
    "inputStage" : {
      "stage" : "SORT_KEY_GENERATOR" ,
      "inputStage" : {      
        "stage" :"FETCH",
        "inputStage" : {
          "stage" : "IXSCAN"
          "keyPattern" : {
            "name" : 1
          },
          "indexName" : "name_1",
          "isMultiKey" : false,
          "multiKeyPaths" : {
            "name" : []
          }
          "isUnique" : false,
          "isSparse" : false,
          "isPartial" : false,
          "indexVersion" : 2,
          "direction" : "forward",
          "indexBounds" : {
            "name" : [
              "[0000, 0000]"
            ]
          }
          
        }
     }
    }
  }
}

//실행계획은 SORT -> SORT_KEY_GENERATOR -> FETCH -> IXSCAN 스테이지가 트리 형태로 구성됨
//즉, SORT 스테이지는 SORT_KEY_GENERATOR를 포함. SORT스테이지가 부모스테이지, SORT_KEY_GENERATOR는 자식 스테이지
//호출순서는 부모 -> 자식 실행되는 순서는 자식 -> 부모.

//가장 먼저 실행된 IXSCAN 스테이지
//결과로 Documnet Id가 반환됨

//읽어온 document에 대해서 SORT_KEY_GENERATOR 가 정렬 키를 생성함

// 마지막 최상의 SORT 스테이지는 정렬 키를 이용해서 정렬을 수행
// 최종 정렬된 결과를 클라이언트로 반환


```
```

//CASE-1
 "indexBounds" : {
  "score" : [
    "[MinKey, MaxKey]"
  ],
  "name" : [
    "[MinKey, MaxKey]"
  ]
 }

//CASE-2
  "indexBounds" : {
    "score" : [
      "name" : [
        "[MinKey, MaxKey]"
      ]
    ]
  }

//case-1은 score와 name 필드가 모두 Min, Max까지 검색. => 인덱스 풀스캔
//case-2 score만 범위 검색하기 위한 조건으로 사용



```

```
rejectedPlans : [
  {
    stage : FETCH
    filter : {... }
    inputStage : {
      stage : IXSCAN
      keypattern : {
        score : 1
        name : 1
      },
      indexName : score_1_name_1
      isMultiKey : false
      isUnique : false
      isSparse : false
      isPartial : false
      direction : forward
      indexBounds : {
        score : [MinKey, MaxKey],
        name : [MinKey, MaxKey]
      }
    }
  ...
]

//FETCH -> IXSCAN 두개의 스테이지로 구성
//IXSCAN에서 scroe, name 으로 구성된 Index를 읽어 id를 반환
//FETCG에서 실제 도큐먼트의 모든 내용을 읽어 클라이언트로 반환

//score, name 필드로 구성된 인덱스를 정순으로 읽음(direction)
//옵티마이저가 이미 score필드의 값으로 정렬된 결과로 판단 => 별도의 SORT 스테이지 없음

```
- 위의 예제에서 최적으로 선택된 실행계획과 버려진 실행 계획의 차이는
- 인덱스를 조금 많이 읽더라도 정렬을 피하는 실행계획 vs 인덱스를 조금 덜 읽는 실행 계획

- 이유는? 정확히 몰라요..
- 단지 인덱스 전체를 모두 스캔하는 것은 너무 많은 도큐먼트를 가져와야 한다고 판단했을 것.

- 조금더 살펴보자

```
mongo> db.users.find({name:"0000"}).sort({scrore:1}).explain("executionStats")
{
  queryPlanner : ...
  rejectedPlans : ...
  executionStats : {
    executionSuccess : true
    nReturned : 4,  //실제 클라이언트로 반환된 도큐먼트 건수
    executiontilemillis: 0, //전체 쿼리 실행 시간
    totalKeysExamined : 4,  //쿼리를 처리하기 위해 인덱스에서 읽은 인덱스 키의 개수
    totalDocsExamined : 4,  //쿼리를 처리하기 위해 컬렉션에서 읽은 도큐먼트 건수
    ..
    advanced : ADVANCED를 반환한 횟수 (도큐먼트를 반환한 횟수)
    needTime : NEED_TIME을 반환한 횟수 (현재 스테이지가 도큐먼트를 반환하지 못한 횟수)
  }


  

}


```


















