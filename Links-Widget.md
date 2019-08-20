主题提供的Links Widget不能自定义label，但是本身widget中显示的链接却可以自定义。实际上links widget完全可以发挥除了展示友联之外的作用，因此可以修改代码自定义widget的label，比如改成`reference`或`related post`之类的

Step 1: 修改`layout/widget/links.ejs`
```Javascript
/layout/widget/links.ejs

        <h3 class="menu-label">
-            <%= __('widget.links') %>
+            <%= get_config_from_obj(widget, 'label') %>
        </h3>
```

Step 2: 在主题的`_config.yml`中增加label属性
```YAML
-
    # Widget name
    type: links
    # Where should the widget be placed, left or right
    position: left
    # Links to be shown in the links widget
    label: 链接
```

**DONE!**

后续需要在post中自定义links中显示的链接时还可以进一步自定义label啦！比如在我的乐评文中就可以放上该专辑在各平台的链接