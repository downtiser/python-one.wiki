#### 模板继承用于让某一类型的模板能够继承母版的特定框架，当要对这些相同的结构框架进行修改时，只要对母版进行修改即可
* 母版html:master.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    {% block title %}{% endblock %}  <!--用模板语言的block设置要继承的结构区域-->
    {% block css %}{% endblock %}
</head>
<body>
    <h3 style="color: #436aff">后台管理页面</h3>
    {% block content %}{% endblock %}
    {% block js %}{% endblock %}
</body>
</html>
```
* 子版HTML:
```html
{% extends 'master.html' %} <!--指明要继承的母版名-->

{% block title %}<title>tpl1</title>{% endblock %} <!--在特定的block内添加自定制内容-->

{% block content %}
    <span>tpl1</span>
{% endblock %}

{% block js %}
    <script>
        alert('tpl1')
    </script>
{% endblock %}
```

#### 导入模板，当一些页面都要使用到某种组件时，可以将这个组件集成为一个小的模板，然后在其他模板中调用该模板即可，可以减少代码量
* 组件模板:module.html
```html
<div>
    <form>
        <input type="text" placeholder="user name">
        <input type="submit" value="submit">
    </form>
</div>
```
* 引用组件:`{% include 'module.html' %}`