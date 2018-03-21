http://webframeworks.kr/getstarted/expressjs/ 에서 발췌하였습니다.

# Express.js

- Express는 Routing 기능을 갖춘 Middleware Web Library입니다.
- Node 상에서 동작합니다. 
- 가볍고 유연하게 Web Server를 최소한의 기능으로 구성할 수 있습니다.
- Javascript Code로 작성된 다양한 Middleware와 결합해 사용할 수 있습니다.

***

- **node**는 Node 실행을 위한 명령어 입니다.
- **npm**은 Node 모듈 설치를 위한 명령어 입니다.
- -g 옵션을 추가하여 Global 모듈로 설치가 가능합니다.(command line에서 express 명령어를 사용할 수 있습니다.)
~~~
 $ node install express -g

 $ express my-app
~~~

- 폴더 구조는 아래와 같습니다.
~~~
/myapp
  ⌊ /bin
      ⌊ www
  ⌊ /public
      ⌊ /images
      ⌊ /javascripts
      ⌊ /stylesheets
  ⌊ /routes
      ⌊ index.js
      ⌊ users.js
  ⌊ /views
      ⌊ index.jade
  ⌊ app.js
  ⌊ package.json
~~~

package.json

