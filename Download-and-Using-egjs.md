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

#### with Bower
```bash
# Intall bower (if not installed)
# install bower globally (admin account required)
$ npm install bower -g

# then intall egjs using bower
$ bower install egjs
```

#### with Npm
```bash
# intall egjs using npm
$ npm install egjs
```

#### Using egjs-cli
For more information, please check following link.  
https://oss.navercorp.com/egjs/egjs-cli

```
egjs create
```

### 2. Download dependency library
egjs has following dependencies.

|[jQuery](https://jquery.com/)|[hammer.js](http://hammerjs.github.io/)|[Outlayer](https://github.com/metafizzy/outlayer/)|
|---|---|---|---|
|1.7.0+ |2.0.4+|1.4.1+|
- Except `jQuery`, others are not mandatory. Required dependencies may differ according components.

 
#### jQuery
egjs는 jQuery 기반으로 작성됐으며, jQuery 라이브러리를 다운로드 후 추가해야한다.  
jQuery 설치에 대해서는 다음 url을 참조한다.  
http://jquery.com/download/

jQuery를 추가하지 않았을 경우, 개발자 도구에서 다음과 같은 콘솔 메시지를 볼 수 있다.
```
[egjs] The 1st argument of eg is missing.
Download jQuery from [http://jquery.com/].
```

#### hammerjs
egjs의 `eg.MovableCoord, eg.Flicking`을 사용할 경우에는 `hammerjs`를 다운 받아서 추가해야한다.
hammerjs 설치에 대해서는 다음 url을 참조한다.  
http://hammerjs.github.io/getting-started/

- Uncompressed (for development) : http://hammerjs.github.io/dist/hammer.js
- compressed (for production) : http://hammerjs.github.io/dist/hammer.min.js 
- bower 이용
```
bower install hammer.js
```

hammerjs를 추가하지 않을 경우, 개발자 도구에서 다음과 같은 콘솔 메시지를 볼 수 있다.
```
[egjs] The 3rd argument of movableCoord is missing.
Download Hammer from [http://hammerjs.github.io/].
```

> 1. egjs-cli의 선택다운로드  
만약, egjs를 사용하는 서비스에서 eg.MovableCoord이나 eg.Flicking을 사용하지 않을 경우,
`egjs-cli의 선택 다운로드를 이용해 제거 할 수 있다.
> 2. IE8 지원  
hammerjs는 IE9부터 정식지원 한다. [링크](http://hammerjs.github.io/browser-support/)  
하지만, IE8에서 사용하고자 한다면, hammerjs-compatible을 추가로 다운로드 한다.
hammerjs-compatible에 대한 상세한 내용은 다음 링크를 참조한다.  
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
#### 2) If you use eg.MovableCoord or eg.Flicking, you should load hammer.js 
```html
<!-- hammerjs (When you use eg.MovableCoord or eg.Flicking) -->
<!--[if IE 8]>
<script type="text/javascript" src="hammerjs.compatible.js"></script>
<![endif]-->
<script src="bower_components/hammer.js/hammer.js"></script>
```
#### 3) If you use eg.InfiniteGrid, you should load outlayer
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
### 2. Load jQuery
```html
<script src="dist/eg.js"></script>
```