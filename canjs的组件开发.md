#1、前期准备

##依赖管理steal

   steal是一个js模块加载器，可以支持ES6, AMD, CommonJS, LESS和CSS等模块的加载。使用它能够进行方便快速的开发。它是StealJS工程的的一部分，StealJS提供了强大的构建能力。看个例子就知道它很简单了：
   引入steal:
   
    <script src="../../lib/steal/steal.js"></script>

   使用steal管理依赖：

    steal("can/util", "can/component", "can/map/setter", "can/util/fixture", "can/model", function (can) {
        //write you code here.
    });


## 模板引擎Mustache

   模板引擎Mustache不仅支持js,同时也支持其他多种语言。

    {{ }} 转义后输出
    {{{ }}} 非转义输出
    {{! }} 注释

# 2、定义map
canjs中的map是一个可观察对象，支持对map中的属性变化的监视。如果一个属性使用attr来设置取值，而这个取值和之前的不一样，则会触发事件名称为change的事件和名称为属性的事件。同时map中的属性支持set和get方法，以自己定义规则来触发取值变化：

    can.Map.extend({
        count: Infinity,
        offset: 0,
        limit: 5,
        next: function () {
            this.attr('offset', this.offset + this.limit);
        },
        setOffset: function (newOffset) {
            return newOffset < 0 ?0 :Math.min(newOffset, !isNaN(this.count - 1) ? this.count - 1 : Infinity);
        }
    }

通过定义map，我们可以封装一个简单的分页对象中的涉及到的几个属性：总页数、记录游标和每页记录数。

    var Paginate = can.Map.extend({
      count: Infinity,
      offset: 0,
      limit: 5,
      next: function () {
        this.attr('offset', this.offset + this.limit);
      },
      prev: function () {
        this.attr('offset', this.offset - this.limit);
      },
      setOffset: function (newOffset) {
        return newOffset < 0 ?
          0 :
          Math.min(newOffset, !isNaN(this.count - 1) ?
            this.count - 1 :
            Infinity);
      },
      setCount: function (newCount, success, error) {
        return newCount < 0 ? 0 : newCount;
      }
    });

# 3、定义模板

Mustache的模板引入机制和React非常类似，使用如下方式即可：

    <div id='out'></div>
	<script id="appMustache" type='text/mustache'>
	  <app>
		<grid deferredData='websitesDeferred'>
		  {{#each items}}
			<tr>
			  <td width='40%'>{{name}}</td>
			  <td width='70%'>{{url}}</td>
			</tr>
		  {{/each}}
		</grid>
		<next-prev paginate='paginate'></next-prev>
		<page-count page='paginate.page' count='paginate.pageCount'></page-count>
	  </app>
	</script>