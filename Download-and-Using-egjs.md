# Download and Using egjs
## Table of Contents
1. [How to download](#1-egjs-download)
2. [How to use](#%EC%82%AC%EC%9A%A9-%ED%95%98%EA%B8%B0)

## How to download
### 1. egjs Download
For latest version, check out    
https://egjs.github.io/latest/dist/

#### Uncompressed (for development)
  - Latest : https://egjs.github.io/latest/dist/eg.js  
  - For specific version :  `https://egjs.github.io/[VERSION]/dist/eg.js  `

#### Compressed (for production)
  - Latest : https://egjs.github.io/latest/dist/eg.min.js
  - For specific version : `https://egjs.github.io/[VERSION]/dist/eg.min.js`

#### Downloading egjs using Bower
egjs is registered as a package with Bower. You can install the latest version of egjs with the command.
```bash
# Intall bower (if not installed)
# install bower globally (admin account required)
$ npm install bower -g

# then intall egjs using bower
$ bower install egjs
```

#### Downloading egjs using Npm
egjs is registered as a package with Npm. You can install the latest version of egjs with the command.
```bash
# intall egjs using npm
$ npm install egjs
```

#### Using egjs-cli
egjs is composed of many components and they have many dependencies.
if you want to create custom build, use `egjs-cli`

For more information, please check following link.  
https://oss.navercorp.com/egjs/egjs-cli

### 2. Download dependency library
egjs has following dependencies.

|[jQuery](https://jquery.com/)|[hammer.js](http://hammerjs.github.io/)|[Outlayer](https://github.com/metafizzy/outlayer/)|
|---|---|---|---|
|1.7.0+ |2.0.4+|1.4.1+|
- Except `jQuery`, others are not mandatory. Required dependencies may differ according components.

 
#### jQuery
egjs requires `jQuery` library before using.
For more information about jQuery download, please check following link.  
http://jquery.com/download/

you can see following message when you didn't include jQuery library.
```
[egjs] The 1st argument of eg is missing.
Download jQuery from [http://jquery.com/].
```

#### hammerjs
`eg.MovableCoord` and `eg.Flicking` components require `hammerjs` library before using.

For more information about Hammerjs download, please check following link.  
http://hammerjs.github.io/getting-started/

- uncompressed (for development) : http://hammerjs.github.io/dist/hammer.js
- compressed (for production) : http://hammerjs.github.io/dist/hammer.min.js 
- downloading hammer.js using bower
```
bower install hammer.js
```

you can see following message when you didn't include hammer.js library.
```
[egjs] The 3rd argument of movableCoord is missing.
Download Hammer from [http://hammerjs.github.io/].
```

> Suppot IE8
hammerjs support IE9+ [link](http://hammerjs.github.io/browser-support/)  
if you want to use hammer.js in IE8, you should include `hammerjs-compatible` before using
For more information about hammerjs-compatible, please check following link.  
https://oss.navercorp.com/egjs/hammerjs-compatible

#### outlayer
egjs의 `eg.infiniteGrid`를 사용할 경우 `outlayer`를 다운로드 후 추가한다.  
bower나 npm을 이용하여 outlayer를 설치한다.  
https://github.com/metafizzy/outlayer#install
```
bower install outlayer
npm install outlayer
```

outlayer를 추가하지 않을 경우, 개발자 도구에서 다음과 같은 콘솔 메시지를 볼 수 있다.
```
[egjs] The 4th argument of infiniteGrid is missing.
Download Outlayer from [https://github.com/metafizzy/outlayer/].
```
> 만약, egjs를 사용하는 서비스에서 eg.infiniteGrid를 사용하지 않을 경우,
egjs-cli의 선택 다운로드를 이용하여 제거 할수 있다.

## How to use
### 1. Load dependency library before eg.js(or eg.min.js) load.
#### 1) Load jQuery
```html
<!-- jQuery -->
<script src="bower_components/jquery/jquery.js"></script>
```
#### 2) Load hammer.js when you use eg.MovableCoord or eg.Flicking
```html
<!-- hammerjs (When you use eg.MovableCoord or eg.Flicking) -->
<!--[if IE 8]>
<script type="text/javascript" src="hammerjs.compatible.js"></script>
<![endif]-->
<script src="bower_components/hammer.js/hammer.js"></script>
```
#### 3) Load outlayer when you use eg.InfiniteGrid.
```html
<!-- outlayer (When you use eg.InfiniteGrid) -->
<script src="bower_components/get-style-property/get-style-property.js"></script>
<script src="bower_components/get-size/get-size.js"></script>
<script src="bower_components/matches-selector/matches-selector.js"></script>
<script src="bower_components/eventEmitter/EventEmitter.js"></script>
<script src="bower_components/eventie/eventie.js"></script>
<script src="bower_components/doc-ready/doc-ready.js"></script>
<script src="bower_components/fizzy-ui-utils/utils.js"></script>
<script src="bower_components/outlayer/item.js"></script>
<script src="bower_components/outlayer/outlayer.js"></script>
```
### 2. Load egjs
```html
<script src="dist/eg.js"></script>
```