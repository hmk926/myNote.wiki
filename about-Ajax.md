##关于Ajax##

一直不明白ajax是什么，看到网上有什么Ajax网页不清楚什么原理，今天学一下Ajax，也怕忘记所以写下这篇笔记

**Ajax = Asynchronous JavaScript and XML（异步的JavaScript和Xml），它不是新的编程语言，而是一种使用现有的标准新方法**

那么Ajax到底有什么用，是为了解决什么而产生的？所以先从浏览器开始研究

1、什么是浏览器的同步

**步骤：**

 客户发出HTTP请求 -> 服务器接受客户的请求并处理客户的请求 -> 服务器将相应客户的请求，返回客户所需要的页面

**缺点：**

(1)、每一次客户端提交请求的时候，提交的都是整个页面，不管这个页面数据量有多少，统统上交国家，都要经过网络的传输，这样一来就给网络造成了很大的压力。<br/>
(2)、因为客户要提交请求的时候，就要刷新整个页面，而对于前端来说，前端是个怎样的定位，**前端就是网站和用户的联结者，是用户体验的创造者！**刷新页面时候整个页面就成白板了，你能的做的只有等等等等！这对于用户的交互性来说差评。<br/>
(3)、在每次进行提交请求的时候，用户有可能让服务器处理的数据很少，比如系统的登陆，服务器端实际上只需要用户名和密码就可以了，没有必要把其他数据也传输到服务器上。但是同步是做不到这点。

2、什么是浏览器的异步交互

客户端不再是发送http请求，而是用JS调用Ajax引擎来发送数据,且服务端返回的也不在时整个页面,而是处理请求后的客户端所需要的数据。

**优点:**

1.不用提交整个页面，而是用JavaScript提交具体的数据，这样就使一些没有必要在网络上传输的数据不用传输了。<br/>
2.因为只提交数据，所以每天提交请求的数据库不是很大，这样可以减轻网络传输数据的压力。<br/>
3.由于不用刷新整个页面，所以即便提交以后，展现在客户面前的页面还是不会消失的，这样对于客户的交互性特别好。<br/>

3.Ajax的产生

现在，允许浏览器与服务器通信而无须刷新当前页面的技术都被叫做Ajax.

Ajax并不是一项新技术,其实是多种技术的综合，包括Javascript、XHTML和CSS、DOM、XML和XMLHttpRequest

服务器端语言：服务器需要具备向浏览器发送特定信息的能力。**Ajax与服务器端语言无关。**

###Ajax的核心XmlHttpRequest###

XmlHttpRequest是对 JavaScript 的一个扩展，可使网页与服务器进行通信。是创建 Ajax 应用的最佳选择。实际上通常把 Ajax 当成 XMLHttpRequest对象的代名词. 该对象在Internet Explorer 5中首次引入，它是一种支持异步请求的技术。简而言之，XmlHttpRequest使您可以使用JavaScript向服务器提出请求并处理响应，而不阻塞用户。

所以,IE4及其以前版本是不支持Ajax的。

XMLHttpRequest是XMLHTTP组件的对象，通过这个对象，AJAX可以像桌面应用程序一样只同服务器进行数据层面的交换，而不用每次都刷新界面，也不用每次将数据处理的工作都交给服务器来做；这样既减轻了服务器负担又加快了响应速度、缩短了用户等待的时间。

ajax的核心XMLHttpRequest

   	`var xhr = new XMLHttpRequest();
		 xhr.onreadystatechange = function(){  //onreadystatechange 事件处理异步请求的响应
			if(xhr.readyState == 4){
				if(xhr.status >= 200 && xhr.status<300 || xhr.status == 304){
					console.log(xhr.responseText); //responseText或responseXML使属性获得响应
				}else{
					console.log("request was unsuccessful:"+xhr.status)
				}
			}
		};

	 xhr.open("post","xx.jsp",true)  //使用 XMLHttpRequest 对象的 open() 和 send() 方法发送请求
	 xhr.setRequestHeader("content-Type","url");
	 xhr.send(返回数据Data);
`

有了 Ajax 和 XMLHttpRequest 对象,就可以使用不必让用户等待服务器响应的请求模型了，只是针对局部请求作出响应即可，客户端与服务端交互的只是数据,而不再是整个页面，这样如果页面加载的数据很大的时候，使用Ajax实现局部刷新就OK<br/>

**缺点:如果数据长时间的驻留在浏览器上，随着时间的增长，数据越来越多，会导致越来越慢。**

以上笔记整理from知乎，csdn的大神们！敬礼！