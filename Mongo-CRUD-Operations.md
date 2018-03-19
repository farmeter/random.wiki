#### https://docs.mongodb.com/manual/crud/ 에 더 상세한 정보가 있습니다.

## Create Operations
- 새로운 document를 생성하는 Create Operations 예제는 다음과 같습니다.
- limit cursor를 사용할 수 있습니다.
~~~
 db.collection.insertOne()
 db.collection.insertMany()
~~~

![link](https://docs.mongodb.com/manual/_images/crud-annotated-mongodb-insertOne.bakedsvg.svg)

## Read Operations
- collection 으로부터 document를 읽기 위한 기본적인 기능입니다.
- query filter(혹은 criteria)를 통해 필요한 document를 identify할 수 있습니다.
~~~
 db.collection.find()
~~~
![link](https://docs.mongodb.com/manual/_images/crud-annotated-mongodb-find.bakedsvg.svg)

## Update Operations
- 이미 저장된 데이터를 수정하는 명령어 입니다. 몇가지 method들을 제공합니다.
- filter와 set옵션을 통해 필요한 creteria를 설정할 수 있습니다.
~~~
 db.collection.updateOne()
 db.collection.updateMany()
 db.collection.replaceOne()
~~~
![Alt alt](https://docs.mongodb.com/manual/_images/crud-annotated-mongodb-updateMany.bakedsvg.svg)

## Delete Operations
- collection에서 document를 삭제하는 명령어입니다.
~~~
 db.collection.deleteOne()
 db.collection.DeleteMany()
~~~
![](https://docs.mongodb.com/manual/_images/crud-annotated-mongodb-deleteMany.bakedsvg.svg)