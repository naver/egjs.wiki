# Download and Using egjs
## Table of Contents
1. [How to download](#how-to-download)
2. [How to use](#how-to-use)

## How to download
### 1. egjs Download
For latest version, check out    
https://naver.github.io/egjs/latest/dist

#### Uncompressed (for development)
  - Latest : https://naver.github.io/egjs/latest/dist/eg.js 
  - For specific version :  `https://naver.github.io/egjs/[VERSION]/dist/eg.js  `

#### Compressed (for production)
  - Latest : https://naver.github.io/egjs/latest/dist/eg.min.js
  - For specific version : `https://naver.github.io/egjs/[VERSION]/dist/eg.min.js`

#### Downloading egjs using Bower
egjs is registered as a package with Bower. You can install the latest version of egjs with the command.
```bash
# Intall bower (if not installed)
# install bower globally (admin account required)
$ npm install bower -g

# then intall egjs using bower
$ bower install egjs
```

#### Using egjs-cli
egjs is composed of many components and they have many dependencies.
if you want to create custom build, use `egjs-cli`

For more information, please check following link.  
https://github.com/naver/egjs-cli

### 2. Download dependency library
egjs has following dependencies.

|[jQuery](https://jquery.com/)|[hammer.js](http://hammerjs.github.io/)|
|---|---|---|
|1.7.0+ |2.0.4+|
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
- downloading hammerjs using bower
```
bower install hammer.js
```

you can see following message when you didn't include hammerjs library.
```
[egjs] The 3rd argument of movableCoord is missing.
Download Hammer from [http://hammerjs.github.io/].
```

> Suppot IE8  
hammerjs support IE9+ [link](http://hammerjs.github.io/browser-support/)  
if you want to use hammer.js in IE8, you should include `hammerjs-compatible` before using  
For more information about hammerjs-compatible, please check following link.  
https://github.com/naver/hammerjs-compatible  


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
### 2. Load egjs
```html
<script src="dist/eg.js"></script>
```