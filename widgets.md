widgets是我认为icarus主题做的最棒的地方，因为连widgets都可以在post中自定义

## 自定义某个post中的Widgets

在post的`front-matter`中定义`widgets`字段，可以自定义某篇文章内的widgets
```YAML
widgets:
    -
        type: toc
        position: left
    -
        type: links
        position: left
        label: some links
        links:
            Apple Music: 'URL'
            Spotify: 'URL'
            网易云音乐: 'https://music.163.com/#/album?id=2762328'
    -
        type: archive
        position: left
```

* links和profile这个widgets的其他属性还可以进一步自定义
* toc widgets的定义必须在meta data中开启`toc: true`的前提下进行
* position的定义不能与layout的栏数设置冲突，即不能在双栏的page中同时指定左右两侧的widget

## 自定义widgets栏的滚动

在post中也可以覆盖主题配置文件中定义的widgets栏滚动
```YAML
sidebar:
    right:
        sticky: true
```

## 取消显示某一类widget

参考[这个issue](https://github.com/ppoffice/hexo-theme-icarus/issues/379#issuecomment-450670279)，通过在特定widget的ejs文件中修改代码可以指定某个widget在不同类别的page中的显示情况，但是这种方法不能回避单片post作为例外

如果你取消了在post页中显示A widget，那么即使你在某篇post中自定义Awidget，它也不会显示。一种办法是将你在大部分情况下不想显示的widget指定到另一侧

## botlog中的widget

在一般的post中，widget显示在左侧，按顺序如下
* toc（optional）
* links（optional）: 常见的label有`相关链接`、`专辑在这听`
* archive （widget可以看到具体月份的文章，导航栏的archive页面不行）

置顶的关于博客的文章中，左侧的widget为`profile`和`recent post`。about页面的右侧widget为`profile`和`category`

