插件
加载插件不仅仅可以被用来管理脚本依赖，也可以用于其他方面的加载需求。例如CodeMirror需要样式在内置编辑器之前呈现出来。
依赖名可以包含感叹号（!），用来表示哪个插件在工作-css!codemirror/styles.css表示css插件会加载codemirror/styles.css文件。
为了简化所有的外部依赖，甚至是脚本，我们要一个插件前缀（require.js没有这个限制）。加载插件本身将通过使用js插件来初始化，因为所有的插件都是脚本。
最新优化后的代码需要修改的唯一地方就是当依赖在初次请求的时候加载插件，然后去处理请求
<pre><code>function addLoadListener(listener, name) {
    if (name in resolves) {
        // value is already loaded, call listener immediately
        listener(name, resolves[name]);
    } else if (listeners[name]) {
        listeners[name].push(listener);
    } else {
        listeners[name] = [ listener ];

        // first time this dependency is requested
        // get the loader name from string before ! character
        req([ 'js!' + name.split('!')[0] ], function (loader) {
            loader(name);
        });
    }
}</code></pre>
下面的代码定义了两个插件：
js-通过添加<script>标签，用来加载外部js模块.这些模块会包含define方法，因此这个加载器很简单。
css — 用于样式。在返回这个插件之前，会校验是否所有样式已经生效。全部生效后，会返回。
<pre><code>(function(document, define, setTimeout) {

function addElement(name, properties) {
    var element = document.createElement(name);
    for (var item in properties) {
        element[item] = properties[item];
    }
    document.head.appendChild(element);
}

define('js!js', function(name) {
    var fileName = name.split('!')[1];
    addElement('SCRIPT', {
        src: fileName
    });
});

define('js!css', function(name) {
    var fileName = name.split('!')[1];
    addElement('LINK', {
        href: fileName,
        rel: 'stylesheet',
        onload: function check() {
            for (var i = 0, sheet; sheet = document.styleSheets[i]; i++) {
                if (sheet.href && (sheet.href.indexOf(fileName) > -1)) {
                    return define(name);
                }
            }
            // style is loaded but not being applied yet
            setTimeout(check, 50);
        }
    });
});

// require dependencies specified in <body data-load attribute
setTimeout(require.bind(0,
    document.body.getAttribute('data-load').split(' '), Date), 0);

}(document, define, setTimeout));</code></pre>