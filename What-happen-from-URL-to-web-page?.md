# 从输入 URL 到页面加载完成的过程中都发生了什么事情？
这是一个非常经典的互联网问题，涉及面非常广泛。可以说，一千个程序员就有一千种答案。

为了整理思路，在此记录鄙见，错漏之处欢迎指正。

### 1.浏览器接收 URL

URL包含的信息：协议、网络地址:端口号、资源路径、查询字符串？、片段标识符#

### 2.将URL与缓存进行比对如果请求的页面在缓存中且未过期，则直接进行第九步

缓存分为彻底缓存和缓存协商，这里的确认是否过期是指彻底缓存（缓存失效之前不再需要跟服务器交互）。

2.1 彻底缓存的机制（http首部字段）：cache-control，Expires

  --Expires是一个绝对时间，即服务器时间。浏览器检查当前时间，如果还没到失效时间就直接使用缓存文件。但是该方法存在一个问题：服务器时间与客户端时间可能不一致。因此该字段已经很少使用，现在基本用cache-control进行判断。

  --cache-control中的max-age保存一个相对时间。例如Cache-Control: max-age = 484200，表示浏览器收到文件后，缓存在484200s内均有效。
如果同时存在cache-control和Expires，浏览器总是优先使用cache-control。

    cache-control还有其他指令：
    （请求/响应指令）
     no-cache,使用缓存前必须和服务器进行确认，也就是需要发起请求。
     no-store,不缓存；
    （响应指令）
     public，缓存文件保存在缓存服务器上，且其他用户也可以访问；
     private，只有特定用户才能访问该缓存资源。

2.2 当缓存过期时，浏览器会向服务器发起请求询问资源是否真正过期，这就是缓存协商。对应http首部字段：last-modified，Etag

  --last-modified是第一次请求资源时，服务器返回的字段，表示最后一次更新的时间。下一次浏览器请求资源时就发送if-modified-since字段。服务器用本地Last-modified时间与if-modified-since时间比较，如果不一致则认为缓存已过期并返回新资源给浏览器；如果时间一致则发送304状态码，让浏览器继续使用缓存。当然，用该方法也存在问题，比如修改时间有变化但实际内容没有变化，而服务器却再次将资源发送给浏览器。所以，使用Etag进行判断更好。

  --Etag：资源的实体标识（哈希字符串），当资源内容更新时，Etag会改变。服务器会判断Etag是否发生变化，如果变化则返回新资源，否则返回304。

    缓存协商的过程需要发起一起HTTP请求，如果返回304则继续使用缓存。对于移动端一次请求还是有代价的，所以我们需要避免304。
    对于很少进行更改的静态文件，可以在文件名中加入版本号，如get.v1.js，并且把Cache-Control的max-age设置成一年半载，这样就不会发送请求。
    需要注意的是，当这些文件更新的时候，我们需要更新其版本号，这样浏览器才会到服务器下载新资源。

2.3 贴一个缓存机制的图（来自[浅谈web缓存](http://www.alloyteam.com/2016/03/discussion-on-web-caching/#prettyPhoto)）

<img src="https://github.com/Mqleaf/Notes/blob/master/what_happen.img/cache%20process.png" alt="缓存流程图" width="70%" height="70%">

2.4 除了http首部设置缓存，HTML5的manifest文件也可以设置缓存。但现在已经被标准舍弃，也就没有讨论的必要。

### 3.如果网络地址不是一个 IP 地址，通过DNS解析域名返回一个IP地址

3.1 DNS协议：

  DNS数据库是域名和IP地址相互映射的一个分布式数据库，DNS协议用来将域名转换为IP地址，它运行在UDP协议之上。为什么选择UDP而非TCP？原因如下：UDP无需连接，时效性更好，进行一次查询只需要两个DNS包。而TCP需要先用3个包建立连接，再用2个DNS包进行查询，最后用4个包断开连接，连接成本远大于查询本身，容易让DNS服务器不堪重负。

3.2 DNS查询：

  操作系统会先检查本地hosts文件是否有这个网址映射关系，如果有就调用这个IP地址映射，完成域名解析。

  否则，查找本地DNS解析器缓存，如果查找到则返回。

  否则，查找本地DNS服务器，如果查找到则返回。

  否则，1）未用转发模式，按根域服务器 ->顶级域,.com->第二层域，example.com ->子域，www.example.com的顺序找到IP地址。2）用转发模式，按上一级DNS服务器->上上级->....逐级向上查询找到IP地址。

### 4.浏览器与服务器通过三次握手(SYN,SYN/ACK,ACK)建立TCP 连接
<img src="https://github.com/Mqleaf/Notes/blob/master/what_happen.img/tcp_connect.png" alt="TCP连接" width="90%" height="90%">

为什么需要进行三次握手，而不是两次握手？

原因是两次握手不可靠。比如，浏览器发送一个连接请求包A，但包A在半路上堵车了，浏览器就认为包A丢失了，所以重新发生一个请求包B给服务器。服务器收到请求，建立连接。两端进行通信，结束后关闭连接。但是这时候，包A到达了服务器，服务器不知道这是一个无效的包，所以进行响应。这时两次握手已经完成，两端就建立起一个无效的连接。但浏览器认为自己没发出请求，所以不会回应，这样就让服务器白白等待回应，浪费了服务器资源。而三次握手的机制下，浏览器知道自己并没有请求连接，会发送拒绝包给服务器，服务器收到回应后也会结束这次无效的连接。

### 5.浏览器向服务器发送HTTP请求。

  数据经过应用层(为应用进程提供服务；加应用层首部，协议数据单元)，传输层（端到端通信；加TCP首部，数据包；控制了数据包的发送序列的产生，不断的调整发送序列，实现流控和数据完整），网络层（转发分组并选择路由；加IP首部），数据链路层（相邻的节点间的数据传输；加首部（mac地址）和尾部，帧），物理层（传送比特流到物理媒体）进行传输。

  下一个目的地接受到数据后，从物理层得到数据然后经过逐层的解包 到 链路层 到 网络层，然后开始上述的处理，在经网络层 链路层 物理层将数据封装好继续传往下一个地址。

  到达最终目的地，再经过5层结构，逐层剥离，最终将数据送到目的主机的目的端口。

### 6.服务器收到请求，从它的文档空间中查找资源并返回HTTP响应。

### 7.浏览器接受 HTTP 响应。

### 8.检查 HTTP header 里的状态码，并做出不同的处理方式。比如404显示错误页面，304使用缓存，200下一步解码和渲染， 204页面不会发生更新。

  200 ok, 204 no content, 206 partial content

  301 moved permanently(资源已分配新的uri)，302 found(本次使用新uri访问)，303 see other(以get定向到另一个uri)，304 not modified, 307 temporary redirect(不会从post改为get)

  400 bad request，402 unauthorized，403 forbidden, 404 not found

  500 internal server error，503 service unavailable

### 9.如果是可以缓存的，这个响应则会被存储起来。

  根据首部字段判断是否进行缓存。例如，Cache-Control, no-cache(每次使用缓存前和服务器确认)，no-store 绝对禁止缓存

### 10.解码

  10.1 浏览器拿到index.html文件后，就开始解析其中的html代码，遇到js/css/image等静态资源时，就向服务器端去请求下载

  10.2 解析成对应的树形数据结构DOM tree， CSSOM tree ，Javascript脚本，通过DOM API和CSSOM API来操作DOM Tree和CSS Rule Tree

### 11.渲染

  11.1 计算CSS样式（JS可动态修改dom或css,进一步改变渲染树和分布）

  11.2 构建渲染树（Repaint——屏幕的一部分要重画，比如某个CSS的背景色变了，元素的几何尺寸没有变。Reflow——几何尺寸变了，我们需要重新验证并计算Render Tree。）

  11.3 确认布局（定位坐标和大小，是否换行，各种position, overflow, z-index属性 ……）

  11.4 绘制（调用操作系统Native GUI的API绘制，将每个节点转化为实际像素绘制到视口上）

### 12.关闭TCP连接或继续保持连接

  通过四次挥手关闭连接(FIN ACK,** ACK, FIN ACK,** ACK)。
<img src="https://github.com/Mqleaf/Notes/blob/master/what_happen.img/tcp_disconnect.png" alt="TCP连接" width="90%" height="90%">

为什么需要进行四次挥手？

第一次挥手是浏览器发完数据后，发送FIN请求断开连接。第二次挥手是服务器发送ACK表示同意，如果在这一次服务器也发送FIN请求断开连接似乎也没有不妥，但考虑到服务器可能还有数据要发送，所以服务器发送FIN应该放在第三次挥手中。这样浏览器需要返回ACK表示同意，也就是第四次挥手。

简而言之，一端断开连接需要两次挥手（请求和回应），两端断开连接就需要四次挥手了。


参考资料：

[涵盖软硬件的回答](http://fex.baidu.com/blog/2014/05/what-happen/)

[简练又较全面的回答](https://segmentfault.com/a/1190000002611809)

[浅谈web缓存](http://www.alloyteam.com/2016/03/discussion-on-web-caching/#prettyPhoto)

[DNS原理及其解析过程](http://369369.blog.51cto.com/319630/812889)

[浏览器渲染原理的简介](http://coolshell.cn/articles/9666.html)

《图解Http协议》

《Wireshark网络分析就是这么简单》