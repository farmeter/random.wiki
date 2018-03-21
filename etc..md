## Form tag의 enctype 속성
 - enctype 속성은 어떻게 form-data가 서버로 전송될 때 encode 되어야 하는지를 나타냅니다.
 - enctype 속성은 post일 경우만 사용됩니다.
 - 종류는 크게 3가지 입니다.
    - applcation/x-www-form-urlencoded : Default로, 
    - multipart/form-data : character는 encode하지 않습니다. 파일이나 이미지를 서버로 전송할 경우에 사용합니다.
    - text/plain : 인코딩을 하지 않은 문자 그래돌 전송합니다.

 - https://www.w3schools.com/tags/att_form_enctype.asp
~~~html
<form action="..." method="post" enctype="multipart/form-data">
~~~

## cursor in MongoDB
- A **pointer** to the **result set** of a query. 
- Clients can **iterate** through a cursor to **retrieve** results. 
- By default, cursors timeout after 10 minutes of inactivity.
- https://docs.mongodb.com/manual/reference/glossary/#term-cursor
- https://docs.mongodb.com/manual/reference/method/js-cursor/ 