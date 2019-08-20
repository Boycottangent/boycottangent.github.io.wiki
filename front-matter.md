强迫症警告 ⚠️

请按照以下规范定义`front-matter`
```YAML
/_post/post.md

---
title: XXX # 如有系列名需加上，采用英文括号与大写数字 如“回溯(三)”
date: yyyy-mm-dd # 时分秒可以不加
category: 
  - XXX
  - XXXX # 子分类分行写，一个级别只能属于一类，使用英文
tag: 
  - XX
  - XX # tag尽量简短，不超过4个字，不使用英文
toc: true # or false
top: X 
thumbnail: 'URL' #尽量引自https://github.com/Boycottangent/Gitalk
navbar: 
    menu:
        text_1: /XXXX
        text_2: /XXXX
        text_3: /XXXX
widgets:
    -
        type: widget_1
        position: left # or right
        attributes: XXXX
    -
        type: widget_2
        position: left

```
`front-matter`分为两部分，文章的meta date和页面的自定义