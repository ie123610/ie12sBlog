# IE 浏览器 throbber 动画提取

2026.12.7  

## 关于加载动画

在早期的 IE 浏览器 右上角有一个小的加载动画  
其会在网页加载过程中播放 网页加载完成后回到静止状态  

这个加载动画一般被称为 throbber 或者 Spinner 其实也就是加载动画的意思  
其本质类和我们现在常见的 转圈加载动画 是一样的  

微软之称为 BrandBitmap 或 Branding Bitmap（品牌位图）  
在Windows注册表中 控制这个动画的键值就叫 BrandBitmap  

当然这个东西也不是 IE 浏览器的首创 最早应该是由 [NCSA Mosaic](https://en.wikipedia.org/wiki/NCSA_Mosaic) 浏览器所引入  
其动画为 字母“S”穿过一个旋转的地球的图案  

<img src="../../images/ie-throbber/mosaic.gif"/>

不过让其流行的则是 [Netscape Navigator](https://en.wikipedia.org/wiki/Netscape_Navigator) （网景浏览器）“N” 字加载动画  
其也后来成为这类加载图标的代称  

<img src="../../images/ie-throbber/netscap.gif"/>

---

## IE 中的加载动画

IE 浏览器在 1.0 中就已经有这个加载动画了 当然早期的 IE 浏览器也不是微软从头自己写的  
而是在买了 Spyglass Mosaic 浏览器授权后进行修改 和 MS DOS 的情况类似  

### IE 1.x-2

其为 Win 9X logo 加上动态的蓝天白云背景  
背景大概取自同时代的 [CLOUDS.BMP](https://windowswallpaper.miraheze.org/wiki/Clouds) 内置壁纸  

动画有x23 和 x50 两个尺寸  
IE 1 1.5 和 2 中的动画在颜色上略有不同  

**IE 1**  
<img src="../../images/ie-throbber/animated/ie1/ie1_x50.gif" alt="ie1_x50" width="50" height="50" data-no-inject />
<img src="../../images/ie-throbber/animated/ie1/ie1_x23.gif" alt="ie1_x23" width="23" height="23" data-no-inject />

**IE 1.5**  
<img src="../../images/ie-throbber/animated/ie1.5/ie1.5_x50.gif" alt="ie1.5_x50" width="50" height="50" data-no-inject />
<img src="../../images/ie-throbber/animated/ie1.5/ie1.5_x23.gif" alt="ie1.5_x50" width="23" height="23" data-no-inject />

**IE 2**  
<img src="../../images/ie-throbber/animated/ie2/ie2_x50.gif" alt="ie2_x50" width="50" height="50" data-no-inject />
<img src="../../images/ie-throbber/animated/ie2/ie2_x23.gif" alt="ie2_x50" width="23" height="23" data-no-inject />

### IE 3.x

最经典的 IE 浏览器加载动画  
也是 IE 浏览器开始引入 蓝色的 "e" 图标  

动画为 地球与 IE 浏览器图标之间的旋转渐变切换  
具有 x38 x26 x22 三种尺寸  (x22的版本是从 IE 4.01 中提取的)  

<img src="../../images/ie-throbber/animated/ie3/ie3_x38.gif" alt="ie3_x38" width="38" height="38" data-no-inject />
<img src="../../images/ie-throbber/animated/ie3/ie3_x26.gif" alt="ie3_x26" width="26" height="26" data-no-inject />
<img src="../../images/ie-throbber/animated/ie3/ie3_x22.gif" alt="ie3_x22" width="22" height="22" data-no-inject />


#### CD 特别内容

在 CD 光盘 Microsoft Internet Explorer Starter Kit V3.0 中  
有一个名为 ANIM.AVI 的安装动画 其前半部分和浏览器中的加载动画是一致的  
相当于提供了一个分辨率更高的版本  

原始 AVI 文件：<a href="../../images/ie-throbber/CD/ANIM.AVI">链接</a>  
转换后的MP4：  

<video width="288" height="260" controls preload="metadata" >
  <source src="../../images/ie-throbber/CD/ANIM.mp4" type="video/mp4"/>
  您的浏览器不支持 HTML5 video 标签。
</video>


### IE 4.x

IE 4.x 的加载动画应该和 3.x 时期是一样的  
不过在提取时似乎发现了一种未使用的动画  

其与未来 5.x 版本中的样式非常接近但不完全一样  
由于是从 IE 4.01 中提取出来的 这里依然算在 IE 4.X 中  

<img loading="lazy" src="../../images/ie-throbber/animated/ie4/ie4_x38.gif" alt="ie4_x38" width="38" height="38" data-no-inject />
<img loading="lazy" src="../../images/ie-throbber/animated/ie4/ie4_x26.gif" alt="ie4_x26" width="26" height="26" data-no-inject />
<img loading="lazy" src="../../images/ie-throbber/animated/ie4/ie4_x22.gif" alt="ie4_x22" width="22" height="22" data-no-inject />

### IE 5.x

与 IE 3 基本相同 但将动画中的 IE logo 部分替换成了win 9x logo  

<img loading="lazy" src="../../images/ie-throbber/animated/ie5/ie5_x38.gif" alt="ie5_x38" width="38" height="38" data-no-inject />
<img loading="lazy" src="../../images/ie-throbber/animated/ie5/ie5_x26.gif" alt="ie5_x26" width="26" height="26" data-no-inject />
<img loading="lazy" src="../../images/ie-throbber/animated/ie5/ie5_x22.gif" alt="ie5_x22" width="22" height="22" data-no-inject />

### IE 6

到了 IE 6 动画变成了 飘动的 Win XP logo  
观感上和 IE 1.x-2.0 时期更像 也是最后一个带 加载动画的版本  

APNG版本：  

<img loading="lazy" src="../../images/ie-throbber/animated/ie6/ie6_x38_24bit.apng" alt="ie6_x38" width="38" height="38" data-no-inject />
<img loading="lazy" src="../../images/ie-throbber/animated/ie6/ie6_x26_24bit.apng" alt="ie6_x26" width="26" height="26" data-no-inject />
<img loading="lazy" src="../../images/ie-throbber/animated/ie6/ie6_x22_24bit.apng" alt="ie6_x22" width="22" height="22" data-no-inject />

WEBP版本：

<img loading="lazy" src="../../images/ie-throbber/animated/ie6/ie6_x38_24bit.webp" alt="ie6_x38" width="38" height="38" data-no-inject />
<img loading="lazy" src="../../images/ie-throbber/animated/ie6/ie6_x26_24bit.webp" alt="ie6_x26" width="26" height="26" data-no-inject />
<img loading="lazy" src="../../images/ie-throbber/animated/ie6/ie6_x22_24bit.webp" alt="ie6_x22" width="22" height="22" data-no-inject />


### IE 7+

从 IE 7 开始 这种右上角的加载动画就不再被显示了 原因也很简单  

在 IE 7 中引入了原生多标签机制 就和现代浏览器一样  
多个标签页面显示在一个窗口中 每个标签前面都配备了独立的也更现代的转圈加载动画   
窗口右上角的加载动画就没有必要了  

---

## 动画文件提取与动图制作

### 动画存储位置

在 IE 1.x-3.x 中动画 BMP 图片是直接放在主程序 exe 中的  
除了 IE 1.5 是拆分后的多张图片 其他都是以精灵图的形式存在  

到了 IE 4-5.x 动画转移到了 BROWSEUI.DLL 中  
而在 IE 6 应该直接使用 shell32.dll 中的动画  


### IE 下载

可以从 OldVersion.com 下载  
[Download Old Versions of Internet Explorer - OldVersion.com](https://www.oldversion.com/software/internet-explorer/)  


或者安装 Utilu IE Collection  
[Utilu IE Collection - Utilu.com](https://utilu.com/IECollection/#download)  


### 提取工具

使用 Resource Hacker 即可从 exe 文件和 dll 中提取原始的 BMP 文件  
值得注意的是 有些版本的 IE 是 16位的  

Resource Hacker 无法打开这些 16 位程序 可以换 32 位版本的 IE  
或者用 Borland Resource Workshop 其可以打开 16位程序 下载地址：[链接](http://old-dos.ru/index.php?page=files&mode=files&do=show&id=2335)  


### 已提取的原始资源

除了 IE 2.0 中的动画只有 4bit 色深外 其他的版本都至少有 8 bit  
IE 6 使用的 XP logo 动画则能达到 24 bit  

此处附上已经提取的原始资源:  

* IE 1  
帧数量：18  
<a href="../../images/ie-throbber/raw_bitmap/ie1/Bitmap336.bmp">IE1_x50_BMP</a>  
<a href="../../images/ie-throbber/raw_bitmap/ie1/Bitmap337.bmp">IE1_x23_BMP</a>  

* IE 1.5  
帧数量：18  
<a href="../../images/ie-throbber/raw_bitmap/ie1.5.7z">IE1.5_x50_x23_BMP_7z</a>  

* IE 2  
帧数量：18  
<a href="../../images/ie-throbber/raw_bitmap/ie2/336.bmp">IE2_x50_BMP</a>  
<a href="../../images/ie-throbber/raw_bitmap/ie2/337.bmp">IE2_x23_BMP</a>  

* IE 3.x  
帧数量：46  
<a href="../../images/ie-throbber/raw_bitmap/ie3/ie3_x38.bmp">IE2_x38_BMP</a>  
<a href="../../images/ie-throbber/raw_bitmap/ie3/ie3_x26.bmp">IE2_x26_BMP</a>  
<a href="../../images/ie-throbber/raw_bitmap/ie3/ie3_x22.bmp">IE2_x22_BMP</a>  

* IE 4.x  
帧数量：43  
<a href="../../images/ie-throbber/raw_bitmap/ie4/ie4_x38.bmp">IE4_x38_BMP</a>  
<a href="../../images/ie-throbber/raw_bitmap/ie4/ie4_x26.bmp">IE4_x26_BMP</a>  
<a href="../../images/ie-throbber/raw_bitmap/ie4/ie4_x22.bmp">IE4_x22_BMP</a>  

* IE 5.x  
帧数量：41  
<a href="../../images/ie-throbber/raw_bitmap/ie5/ie5_x38.bmp">IE5_x38_BMP</a>  
<a href="../../images/ie-throbber/raw_bitmap/ie5/ie5_x26.bmp">IE5_x26_BMP</a>  
<a href="../../images/ie-throbber/raw_bitmap/ie5/ie5_x22.bmp">IE5_x22_BMP</a>  

* IE 6  
帧数量：50  
<a href="../../images/ie-throbber/raw_bitmap/ie6/x38_24bit.bmp">IE5_x38_24bit_BMP</a>  
<a href="../../images/ie-throbber/raw_bitmap/ie6/x26_24bit.bmp">IE5_x26_24bit_BMP</a>  
<a href="../../images/ie-throbber/raw_bitmap/ie6/x22_24bit.bmp">IE5_x22_24bit_BMP</a>  



### 制作动图

可以使用 [Ezgif](https://ezgif.com) 在线编辑工具来制作动图 支持精灵图切分  
也能输出 GIF APNG WEBP 等多种格式的动图  

不过这些动画播放速度不是很确定 上文中展示的动图 填写的是自行推测的值  
可能和原版的效果不完全一样 但至少在观感上不会太差  

IE 1.X -2.X 版本间隔为 10 约 6.7 FPS  
IE 3.x-5.X 版本为 10 FPS  
IE 6 版本为 25 FPS  


---

## 参考

* [Microsoft Internet Explorer Starter Kit V3.0](https://archive.org/details/microsoft-internet-explorer-starter-kit-v3)
* [Classic Shell • View topic - Windows XP Beta Flag Animation Start Button](https://coddec.github.io/Classic-Shell/www.classicshell.net/forum/viewtopic81a3.html?f=18&t=5801&p=35765#p35765)
* [Several versions of IE in parallel on one pc](https://web.archive.org/web/20151116154117/https://blechtrottel.net/en/iepara.html)
* [Classic Shell • View topic - Throbber for internet explorer request](https://coddec.github.io/Classic-Shell/www.classicshell.net/forum/viewtopic4fa6.html?p=35766)
* [Add effects to animated GIFs](https://ezgif.com/effects)
* [Internet Explorer 4 01 with SP1 Install and Hands On - YouTube](https://www.youtube.com/watch?v=gDtJqrFJdiA)
* [An Introduction to the World Wide Web Using NCSA Mosaic (1080p Upscale) - YouTube](https://www.youtube.com/watch?v=1_zZzGCG2Y8)
* [VP - Branding/Internet Explorer](http://www.virtualplastic.net/html/logo_thr.html)
* [Animated GIF Images - Browsers](https://madsenworld.dk/anigif/browsers.htm)
* [Download Old Versions of Internet Explorer - OldVersion.com](https://www.oldversion.com/software/internet-explorer/)