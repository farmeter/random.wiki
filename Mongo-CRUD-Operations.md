## Create Operations
- https://docs.mongodb.com/manual/crud/ 에 더 상세한 정보가 있습니다.
- 새로운 document를 생성하는 Create Operations 예제는 다음과 같습니다.
~~~
 db.collection.insertOne()
 db.collection.insertMany()
~~~

(https://docs.mongodb.com/manual/_images/crud-annotated-mongodb-insertOne.bakedsvg.svg)
~~~
 db.users.insertOne(
  {
    name:"sue",
    age: 26,
    status: "pending"
  }
)
~~~ 
