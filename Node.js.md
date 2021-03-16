Node.js에 대한 이것 저것 정리하기

***

## pkg를 이용한 express standalone 실행 파일 만들기

**초기 셋팅**

1. express.js generator 설치  
```
$ npm install -g express-generator
```  
2. 기본 express App 생성  
```
$ npx express .
 
  warning: the default view engine will not be jade in future releases
  warning: use `--view=jade' or `--help' for additional options


   create : public/
   create : public/javascripts/
   create : public/images/
   create : public/stylesheets/
   create : public/stylesheets/style.css
   create : routes/
   create : routes/index.js
   create : routes/users.js
   create : views/
   create : views/error.jade
   create : views/index.jade
   create : views/layout.jade
   create : app.js
   create : package.json
   create : bin/
   create : bin/www

   install dependencies:
     $ npm install

   run the app:
     $ DEBUG=pkgtest:* npm start
```
3. 