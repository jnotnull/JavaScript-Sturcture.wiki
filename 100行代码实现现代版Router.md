原文：http://tech.pro/tutorial/1889/a-modern-javascript-router-in-100-lines

Nowadays the popular single page applications are everywhere. Having such application means that you need a solid routing mechanism. Frameworks like Emberjs are truly build on top of a Router class. I'm still not sure that this is a concept which I like, but I'm absolutely sure that AbsurdJS should have a build-in Router. And, as with everything in this little library, it should be small, simple class. Let's see how such a module may look like.

当前到处可见单页应用。对于单页应用来说我们必须有一个坚固的路由机制。像Emberjs就是建立在一个Router类上的框架。虽然我不是太确信这个是不是我喜欢的东东，但是肯定的是AbsurdJS必须有一个内置的Router。和这个框架中的其他功能一样，这个Router应该非常小巧简单的。让我们看下这个模块应该是什么样子呢。

Requirements

需求

The router should ...

router应该是这样的：

be less then 100 lines
supports hash typed URLs like http://site.com#products/list
work with the History API
provide easy-to-use API
not run automatically
listen for changes only if we want to
The Singleton

少于100行代码
支持散列输入的URL，比如http://site.com#products/list
能够支持History API
提供简单可用的API
不会自动运行
可以监听变化
采用单例模式

I decided to have only one instance of the router. This may be a bad choice, because I had project where I need several routers, but this was unusual application. If we implement the Singleton pattern we will not need to pass the router from object to object and we don't have to worry about creating it. We want only one instance, so we may create it automatically.

我决定只用一个router实例。这个可能是一个糟糕的选择，因为我曾经做过需要几个router的项目，但是反过来说着毕竟不常见。如果我们采用单例模式来实现我们将不用再对象和对象之间传递router，同时我们也不担心创建它。我们只需要一个实例，那我们就自然而然这样创建了：

var Router = {
    routes: [],
    mode: null,
    root: '/'
}

There are three properties which we need.

这里有3个属性。

routes - it keeps the current registered routes
mode - could be 'hash' or 'history' showing if we use the History API or not
root - the root URL path of the application. It is needed only if we use pushState.

routes-它用来保存当前已经注册的路由。
mode-取值有hash和history两个选项，用来判断是否使用History API
root-应用的根路径。只有当我们使用pushState我们才需要它。

Configuration

配置

We need a method which will set up the router. We have only two things to pass, but it is good to do this within a function.

我们需要一个方法去启动router。虽然只要设定两个属性，但是我们最好还是使用一个方法来封装下。

var Router = {
    routes: [],
    mode: null,
    root: '/',
    config: function(options) {
        this.mode = options && options.mode && options.mode == 'history' 
                    && !!(history.pushState) ? 'history' : 'hash';
        this.root = options && options.root ? '/' + this.clearSlashes(options.root) + '/' : '/';
        return this;
    }
}
The mode is equal to 'history' only if we want to and of course only if the pushState is supported. Otherwise we are going to work with the hash in the URL. The root by default is set to a single slash '/'.

只有在支持pushState的情况下才会支持history模式，否则我们就运行于hash模式下。root默认被设定为‘/’。

Getting the current URL

获得当前URL
This is an important part of our router, because it will tell us where we are at the moment. We have two modes so we need a if statement.

这是rooter中非常重要的一部分，因为它告诉我们当前我们在哪里。因为我们有两个模式，所以我们要一个if判断。

getFragment: function() {
    var fragment = '';
    if(this.mode === 'history') {
        fragment = this.clearSlashes(decodeURI(location.pathname + location.search));
        fragment = fragment.replace(/\?(.*)$/, '');
        fragment = this.root != '/' ? fragment.replace(this.root, '') : fragment;
    } else {
        var match = window.location.href.match(/#(.*)$/);
        fragment = match ? match[1] : '';
    }
    return this.clearSlashes(fragment);
} 

In both cases we are using the global window.location object. In the 'history' mode version we need to remove the root part of the URL. We should also delete all the GET parameters and this is done with a regex (/\?(.*)$/). The getting of the hash value is a little bit more easier. Notice the usage of the clearSlashes function. It's job is to remove the slashes from the beginning and from the end of the string. This is necessary, because we don't want to force the developer to use a specific format of the URLs. Whatever he passes it is translated to a same value.

两种条件下我们都是用了全局对象window.location。在history模式下我们需要删除掉URL中的root部分，同时还需要通过正则(/\?(.*)$/)去删除所有get的参数。hash模式下比较简单。注意下接口clearSlashes，它是用来删除斜线的。这非常有必要，因为我们不想强制开发者使用固定格式的URL。所有他传递进去后都转换为一个值。

clearSlashes: function(path) {
    return path.toString().replace(/\/$/, '').replace(/^\//, '');
}

Adding and removing routes

增加和删除route

While I'm working on AbsurdJS I'm always trying to give as much control as possible to the developers. In almost every router implementation the routes are defined as strings. However I prefer to pass directly a regular expression. It's much more flexible, because we may do really crazy matches.

设计AbsurdJS的时候，我是尽量把控制权交给开发者。在大多数router实现中，路由一般被涉及成字符串，但是我倾向于正则表达式。这样通过传递疯狂的正则表达式，可以使系统的可扩展性更强。

add: function(re, handler) {
    if(typeof re == 'function') {
        handler = re;
        re = '';
    }
    this.routes.push({ re: re, handler: handler});
    return this;
}

The function fills the routes array. If only a function is passed then it is considered as a handler of the default route which is just an empty string. Notice that most of the functions return this. This will help us to chain the methods of the class.

这个方法用来填充routes数组。如果只传递了一个方法，那我们就把它当成一个默认路由处理器，并且把它当成一个空字符串。注意这里大多数方法返回了this，这是为了方便级联调用。

remove: function(param) {
    for(var i=0, r; i<this.routes.length, r = this.routes[i]; i++) {
        if(r.handler === param || r.re === param) {
            this.routes.splice(i, 1); 
            return this;
        }
    }
    return this;
}

The deletion of a route could happen only if we pass a matching regular expression or the handler passed to add method.

如果我们传递一个合法的正则表达式或者handler给删除方法，那就可以执行删除了。

flush: function() {
    this.routes = [];
    this.mode = null;
    this.root = '/';
    return this;
}

Sometimes we may need to reinitialize the class. So the flush method above could be used in such cases.

有时候我们需要重置类，那我们就需要一个flush方法来执行重置。

Check-in

check-in

Ok, we have an API for adding and removing URLs. We are also able to get the current address. So, the next logical step is to compare the registered entries.
当前我们已经有增加和删除URL的API了，同时也要可以获得当前的地址。那么接下来的逻辑就是去比对注册了的实体。

check: function(f) {
    var fragment = f || this.getFragment();
    for(var i=0; i<this.routes.length; i++) {
        var match = fragment.match(this.routes[i].re);
        if(match) {
            match.shift();
            this.routes[i].handler.apply({}, match);
            return this;
        }           
    }
    return this;
}

We are getting the fragment by using the getFragment method or accepting it as a parameter to the function. After that we perform a normal loop through the routes and try to find a match. There is a variable match which value is null if the regular expression doesn't match. Otherwise its value is something like

["products/12/edit/22", "12", "22", index: 1, input: "/products/12/edit/22"]
It's array-like object, which contains the matched string and all remembered substrings. This means that if we shift the first element we will get an array of the dynamic parts. For example:
我们使用getFragment来创建fragment或者直接把函数的参数赋值给fragment。然后我们使用了一个循环来查找这个路由。如果没有匹配上，那match就为null，否则match的只应该是下面这样的["products/12/edit/22", "12", "22", index: 1, input: "/products/12/edit/22"]。他是一个对象数组，包含了匹配上的字符串和子字符串。这意味着如果我们能够匹配第一个元素的话，我们就可以通过正则匹配动态的URL。例如：

Router
.add(/about/, function() {
    console.log('about');
})
.add(/products\/(.*)\/edit\/(.*)/, function() {
    console.log('products', arguments);
})
.add(function() {
    console.log('default');
})
.check('/products/12/edit/22');
This script outputs:

products ["12", "22"]

That's how we could handle dynamic URLs.

这就是我们能够处理动态URL的原因。

Monitoring for changes

监控变化

Of course we can't run the check method all the time. We need a logic which will notify us for changes in the address bar. And by changes I mean even hitting the back button of the browser. Those of you which play with the History API know that there is a popstate event. It is triggered when the URL is changed. However I found that some browser dispatch this event on page load. This with some other differences makes me think for another solution. And because I wanted to have monitoring even if the mode is set to hash I decided to use setInterval

我们不能一直运行check方法。我们需要一个在地址栏发生变化的时候通知我们的逻辑。我这里说的变化包括触发浏览器的返回按钮。如果你接触过History API的话你肯定会知道这里有个popstate 事件。它是当URL发生变化时候执行的一个回调。但是我发现一些浏览器在页面加载时候不会触发这个事件。这个浏览器处理不同让我不得不去寻找另一个解决方案。及时在mode被设定为hash的时候我也去执行监控，所以我决定使用setInterval。

listen: function() {
    var self = this;
    var current = self.getFragment();
    var fn = function() {
        if(current !== self.getFragment()) {
            current = self.getFragment();
            self.check(current);
        }
    }
    clearInterval(this.interval);
    this.interval = setInterval(fn, 50);
    return this;
}

We need to keep the latest URL so we are able to compare it to the new one.
我需要保存一个最新的URL用于执行比较。

Changing the URL
改变URL
At the end our router needs a function which changes the current address and of course fires the route's handler.
在我们router的最后，我们需要一个方法可以改变当前的地址，同时也可以触发路由的回调。

navigate: function(path) {
    path = path ? path : '';
    if(this.mode === 'history') {
        history.pushState(null, null, this.root + this.clearSlashes(path));
    } else {
        window.location.href.match(/#(.*)$/);
        window.location.href = window.location.href.replace(/#(.*)$/, '') + '#' + path;
    }
    return this;
}
Again, we are doing different things depending on the mode property. If the History API is available we are using pushState. Otherwise the good old window.location is on the line.
同样，我么能这对不同的模式做了分支判断。如果History API当前可用的话，我们就是用pushState，否则我们我们就是用window.location。

Final source code

最终代码

And here is the finished version of the router with a little example:
下面是最终版本的router，并附了一个小例子：

var Router = {
    routes: [],
    mode: null,
    root: '/',
    config: function(options) {
        this.mode = options && options.mode && options.mode == 'history' 
                    && !!(history.pushState) ? 'history' : 'hash';
        this.root = options && options.root ? '/' + this.clearSlashes(options.root) + '/' : '/';
        return this;
    },
    getFragment: function() {
        var fragment = '';
        if(this.mode === 'history') {
            fragment = this.clearSlashes(decodeURI(location.pathname + location.search));
            fragment = fragment.replace(/\?(.*)$/, '');
            fragment = this.root != '/' ? fragment.replace(this.root, '') : fragment;
        } else {
            var match = window.location.href.match(/#(.*)$/);
            fragment = match ? match[1] : '';
        }
        return this.clearSlashes(fragment);
    },
    clearSlashes: function(path) {
        return path.toString().replace(/\/$/, '').replace(/^\//, '');
    },
    add: function(re, handler) {
        if(typeof re == 'function') {
            handler = re;
            re = '';
        }
        this.routes.push({ re: re, handler: handler});
        return this;
    },
    remove: function(param) {
        for(var i=0, r; i<this.routes.length, r = this.routes[i]; i++) {
            if(r.handler === param || r.re === param) {
                this.routes.splice(i, 1); 
                return this;
            }
        }
        return this;
    },
    flush: function() {
        this.routes = [];
        this.mode = null;
        this.root = '/';
        return this;
    },
    check: function(f) {
        var fragment = f || this.getFragment();
        for(var i=0; i<this.routes.length; i++) {
            var match = fragment.match(this.routes[i].re);
            if(match) {
                match.shift();
                this.routes[i].handler.apply({}, match);
                return this;
            }           
        }
        return this;
    },
    listen: function() {
        var self = this;
        var current = self.getFragment();
        var fn = function() {
            if(current !== self.getFragment()) {
                current = self.getFragment();
                self.check(current);
            }
        }
        clearInterval(this.interval);
        this.interval = setInterval(fn, 50);
        return this;
    },
    navigate: function(path) {
        path = path ? path : '';
        if(this.mode === 'history') {
            history.pushState(null, null, this.root + this.clearSlashes(path));
        } else {
            window.location.href.match(/#(.*)$/);
            window.location.href = window.location.href.replace(/#(.*)$/, '') + '#' + path;
        }
        return this;
    }
}

// configuration
Router.config({ mode: 'history'});

// returning the user to the initial state
Router.navigate();

// adding routes
Router
.add(/about/, function() {
    console.log('about');
})
.add(/products\/(.*)\/edit\/(.*)/, function() {
    console.log('products', arguments);
})
.add(function() {
    console.log('default');
})
.check('/products/12/edit/22').listen();

// forwarding
Router.navigate('/about');

Summary

总结

The router is around 90 lines. It supports hash typed URLs and the new History API. It could be really helpful if you don't want to use a whole framework only because of the routing capabilities.

router大概有90行代码。它支持散列输入的RUL和History API。如果你不想用整个框架的话我想这个是非常有用的。

This class is part of AbsurdJS library. Checkout the documentation page of the class here.
这个累世AbsurdJS类的一部分，你可以在这里查看到这个类的说明。


The original source for this post can be found here.
源代码可以在这里下载到