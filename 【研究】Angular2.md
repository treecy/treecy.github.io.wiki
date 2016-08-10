## 学习官方 Quickly Start

首先，在 `index.html` 中加载 `system.src.js` 和 `systemjs.config.js`

```html
<!-- @FileName: index.html -->
<script src="node_modules/systemjs/dist/system.src.js"></script>
<script src="systemjs.config.js"></script>
<script>
   System.import('app').catch(function(err){ console.error(err); });
</script>

```

```javascript
/**
 * @FileName: systemjs.config.js
 * 
 * System configuration for Angular 2 samples
 * Adjust as necessary for your application needs.
 */
(function(global) {
  // map tells the System loader where to look for things
  var map = {
    'app':                        'app', // 'dist',
    '@angular':                   'node_modules/@angular',
    'angular2-in-memory-web-api': 'node_modules/angular2-in-memory-web-api',
    'rxjs':                       'node_modules/rxjs'
  };
  // packages tells the System loader how to load when no filename and/or no extension
  var packages = {
    'app':                        { main: 'main.js',  defaultExtension: 'js' }, //这里配置启动文件
    'rxjs':                       { defaultExtension: 'js' },
    'angular2-in-memory-web-api': { main: 'index.js', defaultExtension: 'js' },
  };

   //... 以下省略

})(this);

```



### main.ts

```javascript
import { bootstrap }   from '@angular/platform-browser-dynamic';
import { AppComponent }from './app.component';

bootstrap(AppComponent);
```
