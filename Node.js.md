Node.js에 대한 이것 저것 정리하기

***

## pkg를 이용한 express standalone 실행 파일 만들기

**초기 셋팅**

1. express.js generator 설치  
```
$ npm install -g express-generator
```
```
npm WARN deprecated mkdirp@0.5.1: Legacy versions of mkdirp are no longer supported. Please update to mkdirp 1.x. (Note that the API surface has changed to use Promises in 1.x.)
/usr/local/bin/express -> /usr/local/lib/node_modules/express-generator/bin/express-cli.js
+ express-generator@4.16.1
added 10 packages from 13 contributors in 0.715s
```  
2. 기본 express App 생성  
```
$ npx express .
```
``` 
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
3. pkg 설치  
```
$ npm install --save-dev pkg
또는 
$ npm install -D pkg
```
```
npm WARN deprecated request@2.88.2: request has been deprecated, see https://github.com/request/request/issues/3142
npm WARN deprecated har-validator@5.1.5: this library is no longer supported
npm notice created a lockfile as package-lock.json. You should commit this file.
+ pkg@4.4.9
added 125 packages from 155 contributors and audited 125 packages in 3.693s

8 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
```
4. pkg 명령어 사용을 위한 package.json 스크립트 추가  
```
  "scripts": {
    "build": "pkg ."
  }
```
5. pkg가 binary를 생성하기 위한 package.json 엔트리 포인터 지정
> 엔트리 포인터 : express application의 실행하는 파일, 즉 시작 파일
```
  "bin": {
    "app": "./bin/www"
  }
```
6. Jade 템플릿 사용시에는 view Directory를 binary 파일에 넣을 수 있도록 직접 지정 필요
```
  "pkg": {
    "assets": "views/**/*"
  }
```

## pkg를 이용한 express website 실행 파일 만들기 2

**초기 셋팅**

1. 프로젝트 디렉토리 생성
2. 초기 설치
```
$ npm init -y

$ npm install express
$ npm install ejs
$ npm install body-parser
$ npm install request
$ npm install open
# npm install axios

$ npm install --save-dev pkg
또는  
$ npm install -D pkg
```
3. pkg 관련 셋팅
```
  "scripts": {
    "start": "node server.js",
    "build": "pkg . --out-path exec"
  },
  "pkg": {
    "assets": [
      "node_modules/**/*",
      "views/**/*",
      "public/**/*"
    ]
  },
  "bin": {
    "app": "server.js"
  }
```