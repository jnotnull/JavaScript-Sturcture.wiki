# 1、前期准备
   ## 依赖管理steal
   steal是一个js模块加载器，可以支持ES6, AMD, CommonJS, LESS和CSS等模块的加载。使用它能够进行方便快速的开发。它是StealJS工程的的一部分，StealJS提供了强大的构建能力。看个例子就知道它很简单了：
   引入steal:
   
    <script src="../../lib/steal/steal.js"></script>

   使用steal管理依赖：

    steal("can/util", "can/component", "can/map/setter", "can/util/fixture", "can/model", function (can) {
        //write you code here.
    });
   
   ## 模板引擎Mustache
   模板引擎Mustache不仅支持js,同时也支持其他多种语言。
    `{{ }} 转义后输出`
    `{{{ }}} 非转义输出`
    `{{! }} 注释`