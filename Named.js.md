# Named.js

次のライブラリに依存しています。

+ [Zepto](http://zeptojs.com/ )
+ [Shell.js](https://github.com/Ikagaka/Shell.js/ )
+ [Balloon.js](https://github.com/Ikagaka/Balloon.js/ )

```html
<script src="./node_modules/ikagaka.shell.js/node_modules/ikagaka.nar.js/node_modules/encoding-japanese/encoding.js"></script>
<script src="./node_modules/ikagaka.shell.js/node_modules/ikagaka.nar.js/vender/jszip.min.js"></script>
<script src="./node_modules/ikagaka.shell.js/node_modules/ikagaka.nar.js/vender/XHRProxy.min.js"></script>
<script src="./node_modules/ikagaka.shell.js/node_modules/ikagaka.nar.js/vender/WMDescript.js"></script>
<script src="./node_modules/ikagaka.shell.js/node_modules/ikagaka.nar.js/Nar.js"></script>
<script src="./node_modules/ikagaka.shell.js/node_modules/surfaces_txt2yaml/lib/surfaces_txt2yaml.js"></script>
<script src="./node_modules/ikagaka.shell.js/node_modules/underscore/underscore-min.js"></script>
<script src="./node_modules/ikagaka.shell.js/node_modules/zepto/zepto.min.js"></script>
<script src="./node_modules/ikagaka.shell.js/SurfaceUtil.js"></script>
<script src="./node_modules/ikagaka.shell.js/Surface.js"></script>
<script src="./node_modules/ikagaka.shell.js/Shell.js"></script>
<script src="./node_modules/ikagaka.balloon.js/BalloonSurface.js"></script>
<script src="./node_modules/ikagaka.balloon.js/Balloon.js"></script>
<script src="./Scope.js"></script>
<script src="./Named.js"></script>
```

## Usage
```js
var named = new Named(shell, balloon);
$(named.element).appendTo("body");
named.scope(0); // \0
named.scope().surface(0); // \s[0]
named.scope().blimp(0); // \b[0]
named.scope().blimp().clear(); // \c
named.scope().blimp().talk("Hallo world"); // Hallo world (play animation timing is "talk")
named.scope().blimp().br(); // \n
named.scope().surface().YenE(); // \e (play animation timing is "yen-e")
```

