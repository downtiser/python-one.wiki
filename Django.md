#### web框架:
* MVC型:Model(数据库操作模块)，View(视图模板)，Controller(业务处理)
* MTV型:Model(数据库),Template(模板)，View(业务处理)

#### Django是一个强大的MTV型web框架,使用前要先pip3 django模块，将python3下的Scripts目录加入到系统环境变量中，然后在任意盘中cmd执行:`django-admin startproject Myweb`创建工程，进入工程文件夹下执行`python manage.py runserver 127.0.0.1:6080`默认是本地主机的8000端口，可以指定主机和端口,然后就启动Django服务了 PS:用pycharm直接创建Django工程也可以
#### Django工程目录:
* YourProject:
    1. YourProject(子目录和工程名相同)
        * __ init __.py
        * settings.py 配置文件
        * urls.py 存储url和模板的对应关系
        * wsgi.py 用于制定规则，提供一个接口，用于配置遵循wsgi规则的socket服务的模块,要由用户自己配置
        * wsgi支持的socket服务模块:
```
server_names = {
    'cgi': CGIServer,
    'flup': FlupFCGIServer,
    'wsgiref': WSGIRefServer,
    'waitress': WaitressServer,
    'cherrypy': CherryPyServer,
    'paste': PasteServer,
    'fapws3': FapwsServer,
    'tornado': TornadoServer,
    'gae': AppEngineServer,
    'twisted': TwistedServer,
    'diesel': DieselServer,
    'meinheld': MeinheldServer,
    'gunicorn': GunicornServer,
    'eventlet': EventletServer,
    'gevent': GeventServer,
    'geventSocketIO':GeventSocketIOServer,
    'rocket': RocketServer,
    'bjoern' : BjoernServer,
    'auto': AutoServer,
}
```
    2. manage.py 管理Django程序
        * python manage.py 运行该程序
        * python manage.py startapp myapp 创建app
        * python manage.py makemigrations ORM框架
        * python manage.py makemigrate ORM框架

#### 创建自己的页面:
* 导入返回数据的模块`from django.shortcuts import HttpResponse`,定义返回数据函数`def index(request): return HttpResponse('<h1>index</h1>')`，在urls.py中加入新的页面:
```python
urlpatterns = [
    path('admin/', admin.site.urls),
    path('index/', index) #新加的页面，第一个参数输入的是url，后一个参数是返回数据的函数
]
```
#### 创建APP:`python manage.py startapp YourApp`

#### 处理请求的自定义函数建议放在每个app文件夹下的views.py下
* 文件结构：
* YourApp：
    1. migration文件夹:存储数据库修改记录
    2. __init__.py 
    3. admin.py  Django为我们提供的后台管理页面
    4. apps.py 配置当前app
    5. models.py 创建数据库表,ORM,通过写指定的类创建表
    6. tests.py 对功能进行测试
    7. views.py 业务逻辑代码
#### Django中为客户端发送模板：在views中进行配置,先从django.shorecuts中导入render,配置完成后去urls中加入对应url
```python
def login(request):
    # request中包含了用户发送过来的所有信息
    return render(request,'login.html')
```
#### 当模板中引用了静态文件如css或jQuery时，先在根目录下创建static文件夹，然后去settings中在末尾配置文件路径
```python
STATICFILES_DIRS = (
os.path.join(BASE_DIR, 'static'),)
```
然后在静态文件夹中放入静态文件，然后在模板中按照指定路径导入这些文件即可

#### 如果提交表单时出现`CSRF verification failed. Request aborted.`去settings下将MIDDLEWARE下的`django.middleware.csrf.CsrfViewMiddleware`一行注释即可

#### 如果urls中的path如下:`path('index/',views.login)`即第一个参数末尾加了**/**，那么在提交表单时action末尾也要加上/，否则会报错

#### Django实现用户名密码认证：
1. 在模板中添加如下标签：`<span>{{ your_msg }}</span>`，该类标签在Django中默认不会显示标签内的内容，而是会根据内部的自定义参数`your_msg`替换为指定内容,另外，为了获取用户输入的数据，要为每个input标签设置name属性，以便服务端通过该属性获取用户输入的数据
2. 在接受用户请求的函数中，默认会接受一个参数，该参数包含用户发送过来的所有信息，设该参数为`request`,`request.method`可以获取用户请求的类型，一般来说，获取页面是用`GET`类型，提交数据使用`POST`类型
* views中功能具体实现如下:
```python
from django.shortcuts import render
from django.shortcuts import HttpResponse
from django.shortcuts import redirect
def CMDBIndex(request):
    return HttpResponse('<h2>The CMDB Index!</h2>')

def login(request):
    error_msg = ""  #默认错误提示信息为空
    if request.method == 'POST': #当用户以POST方式提交数据时进行指定操作
        user_name = request.POST.get('user_name', None) 
        #获取用户输入的数据，根据name属性的值，可以用索引的方式获取，但最好用get方法获取，并将默认值设置为None，避免找不到该索引而报错
        password = request.POST.get('password', None)
        if user_name == 'downtiser' and password == '123123': #判断用户输入是否正确
            return redirect('http://www.baidu.com') 
            #redirect会将用户界面重定向到指定url,要先导入redirct:
        else:
            error_msg = "用户名或密码错误!"
            #如果验证失败，则将错误提示信息赋值
    return render(request,'login.html', {'Error_msg':error_msg})
    # 第三个参数就是用于替换指定模板中的{{ xxx }}的，将模板中的{{ Error_msg }}替换为指定错误信息error_msg
```

#### Django实现用户前台登录进入后台管理并动态添加数据:
* 要用到Django的for循环表达式:从字典中取值不能用索引，要用到`.`, 列表需要在处理函数中传入
```
{% for dict in user_list %}
   <tr>
      <td>{{ dict.user_name }}</td>
      <td>{{ dict.gender }}</td>
      <td>{{ dict.email }}</td>
   </tr>
{% endfor %}
```
* 处理函数：
```python
user_list = [{'user_name': 'downtiser', 'gender': 'male', 'email': '123@163.com'},] #可以用数据库代替
def background(request):
    if request.method == 'POST':
        user_name = request.POST.get('user_name', None)
        gender = request.POST.get('gender', None)
        email = request.POST.get('email', None)
        new_dict = {'user_name': user_name, 'gender': gender, 'email': email}
        user_list.append(new_dict)

    return render(request, 'background.html', {'user_list': user_list})
```
* 还要将该页面加入到urls中