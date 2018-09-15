#### 通过视图函数的request参数能够获取访问用户的终端的具体信息:
* `request.environ`，获取全部用户信息，返回一个字典， 遍历这个字典可以获取所有信息
* 例如要获取用户的设备和浏览器信息：`request.environ['HTTP_USER_AGENT']`