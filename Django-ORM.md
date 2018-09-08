#### Django操作数据库
* 首先在settings中的INSTALLED_APPS中添加指定APP的路径:
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'myApp.apps.MyappConfig',
    'cmdb' #添加的路径
]

```
* 在指定APP下的models.py中添加表结构,默认不写的话也会有id列
```python
class UserInfo(models.Model): #默认表名为 APP名_类名,要继承Model类
    user_name = models.CharField(max_length=32)
    password = models.CharField(max_length=64)
```
* 命令行中`python manage.py makemigrations`创建表结构
* 命令行中`python manage.py migrate`添加表至数据库
* 更新表也要走这两步,特别的，如果要增加列需要设置为非空或默认值
* 如果要更换数据库，在settings中将DATABASES更改为:
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'mydatabase', #数据库要提前创建
        'USER': 'mydatabaseuser',
        'PASSWORD': 'mypassword',
        'HOST': '127.0.0.1',
        'PORT': '3306',
    }
}
```
* 支持以下几种数据库引擎
```
'django.db.backends.postgresql'
'django.db.backends.mysql'
'django.db.backends.sqlite3'
'django.db.backends.oracle'
```
* 另外因为python3不支持MySQLDB，所以要在工程同名目录下的__init__.py中加入:
```python
import pymysql
pymysql.install_as_MySQLdb()
```

* 创建数据库记录：有三种方式, 先导入App的models模块
1. `models.UserInfo.objects.create(user_name='downtiser',password='123123')`
2. 
```python
user_info = {'user_name': 'noob', 'password': '123abc'}
models.UserInfo.objects.create(**user_info)
```
3.
```python
obj = models.UserInfo(user_name='idiot', password='123456')
obj.save()
```

#### 查找记录：查找到的记录作为一个对象组成一个列表返回
* 查找所有记录
```python
res = models.UserInfo.objects.all() # 将每条记录作为一个对象，组成一个列表返回
res2 = models.UserInfo.objects.all().values("id", "user_name") #获取记录中指定字段的数据，组成一个字典存储在列表中返回
# res2 -> [{'id':1, 'user_name': 'noob'}, {'id': 2, 'user_name': 'downtiser'}]
res3 = models.UserInfo.objects.all().values_list("id", "user_name") #获取指定字段数据，组成元组存在列表中返回
# res3 -> [(1, 'noob'), (2, 'downtiser')]
for obj in res:
    print(obj.user_name, obj.password) # 通过.来取出记录中的特点字段的数据
```
* 筛选：用filter()进行筛选，也可以传字典
```python
res = models.UserInfo.objects.filter(user_name='root', password='lol152') 
res = models.UserInfo.objects.filter(**dic)
models.UserInfo.objects.filter(id__gt=1) # 表示匹配id大于1的记录
# 类似的双下划线有 __lt(小于), __gte(大于等于), __lte(小于等于)
```
* 获取记录: `.first()`获取列表中的第一个对象或者`models.UserInfo.objects.get(id=1)`获取指定对象，但这种方式如果不存在会报错
* delete删除：
```python
models.UserInfo.objects.filter(id=5).delete()
```
* update修改，也可以**dic传字典
```python
models.UserInfo.objects.filter(id=5).update(password='pop221')
```

#### 数据库字段类型:
* `CharFiled()`:字符串类型,传参`null=true`允许为空,`max_length=..`设置最大长度,`default=...`设置默认值,`primary_key=True`设置主键
* `EmailField()`:邮箱类型，用于在admin中进行验证,对数据库无限制
* `URLField()`：url类型，同上
```
AutoField(Field)
        - int自增列，必须填入参数 primary_key=True

    BigAutoField(AutoField)
        - bigint自增列，必须填入参数 primary_key=True

        注：当model中如果没有自增列，则自动会创建一个列名为id的列
        from django.db import models

        class UserInfo(models.Model):
            # 自动创建一个列名为id的且为自增的整数列
            username = models.CharField(max_length=32)

        class Group(models.Model):
            # 自定义自增列
            nid = models.AutoField(primary_key=True)
            name = models.CharField(max_length=32)

    SmallIntegerField(IntegerField):
        - 小整数 -32768 ～ 32767

    PositiveSmallIntegerField(PositiveIntegerRelDbTypeMixin, IntegerField)
        - 正小整数 0 ～ 32767
    IntegerField(Field)
        - 整数列(有符号的) -2147483648 ～ 2147483647

    PositiveIntegerField(PositiveIntegerRelDbTypeMixin, IntegerField)
        - 正整数 0 ～ 2147483647

    BigIntegerField(IntegerField):
        - 长整型(有符号的) -9223372036854775808 ～ 9223372036854775807

    自定义无符号整数字段

        class UnsignedIntegerField(models.IntegerField):
            def db_type(self, connection):
                return 'integer UNSIGNED'

        PS: 返回值为字段在数据库中的属性，Django字段默认的值为：
            'AutoField': 'integer AUTO_INCREMENT',
            'BigAutoField': 'bigint AUTO_INCREMENT',
            'BinaryField': 'longblob',
            'BooleanField': 'bool',
            'CharField': 'varchar(%(max_length)s)',
            'CommaSeparatedIntegerField': 'varchar(%(max_length)s)',
            'DateField': 'date',
            'DateTimeField': 'datetime',
            'DecimalField': 'numeric(%(max_digits)s, %(decimal_places)s)',
            'DurationField': 'bigint',
            'FileField': 'varchar(%(max_length)s)',
            'FilePathField': 'varchar(%(max_length)s)',
            'FloatField': 'double precision',
            'IntegerField': 'integer',
            'BigIntegerField': 'bigint',
            'IPAddressField': 'char(15)',
            'GenericIPAddressField': 'char(39)',
            'NullBooleanField': 'bool',
            'OneToOneField': 'integer',
            'PositiveIntegerField': 'integer UNSIGNED',
            'PositiveSmallIntegerField': 'smallint UNSIGNED',
            'SlugField': 'varchar(%(max_length)s)',
            'SmallIntegerField': 'smallint',
            'TextField': 'longtext',
            'TimeField': 'time',
            'UUIDField': 'char(32)',

    BooleanField(Field)
        - 布尔值类型

    NullBooleanField(Field):
        - 可以为空的布尔值

    CharField(Field)
        - 字符类型
        - 必须提供max_length参数， max_length表示字符长度

    TextField(Field)
        - 文本类型

    EmailField(CharField)：
        - 字符串类型，Django Admin以及ModelForm中提供验证机制

    GenericIPAddressField(Field)
        - 字符串类型，Django Admin以及ModelForm中提供验证 Ipv4和Ipv6
        - 参数：
            protocol，用于指定Ipv4或Ipv6， 'both',"ipv4","ipv6"
            unpack_ipv4， 如果指定为True，则输入::ffff:192.0.2.1时候，可解析为192.0.2.1，开启刺功能，需要protocol="both"

    URLField(CharField)
        - 字符串类型，Django Admin以及ModelForm中提供验证 URL

    SlugField(CharField)
        - 字符串类型，Django Admin以及ModelForm中提供验证支持 字母、数字、下划线、连接符（减号）

    CommaSeparatedIntegerField(CharField)
        - 字符串类型，格式必须为逗号分割的数字

    UUIDField(Field)
        - 字符串类型，Django Admin以及ModelForm中提供对UUID格式的验证

    FilePathField(Field)
        - 字符串，Django Admin以及ModelForm中提供读取文件夹下文件的功能
        - 参数：
                path,                      文件夹路径
                match=None,                正则匹配
                recursive=False,           递归下面的文件夹
                allow_files=True,          允许文件
                allow_folders=False,       允许文件夹

    FileField(Field)
        - 字符串，路径保存在数据库，文件上传到指定目录
        - 参数：
            upload_to = ""      上传文件的保存路径
            storage = None      存储组件，默认django.core.files.storage.FileSystemStorage

    ImageField(FileField)
        - 字符串，路径保存在数据库，文件上传到指定目录
        - 参数：
            upload_to = ""      上传文件的保存路径
            storage = None      存储组件，默认django.core.files.storage.FileSystemStorage
            width_field=None,   上传图片的高度保存的数据库字段名（字符串）
            height_field=None   上传图片的宽度保存的数据库字段名（字符串）

    DateTimeField(DateField)
        - 日期+时间格式 YYYY-MM-DD HH:MM[:ss[.uuuuuu]][TZ]

    DateField(DateTimeCheckMixin, Field)
        - 日期格式      YYYY-MM-DD

    TimeField(DateTimeCheckMixin, Field)
        - 时间格式      HH:MM[:ss[.uuuuuu]]

    DurationField(Field)
        - 长整数，时间间隔，数据库中按照bigint存储，ORM中获取的值为datetime.timedelta类型

    FloatField(Field)
        - 浮点型

    DecimalField(Field)
        - 10进制小数
        - 参数：
            max_digits，小数总长度
            decimal_places，小数位长度

    BinaryField(Field)
        - 二进制类型字段
```
#### 字段参数
* max_length: 最大字符长度
* null:是否为空
* default：默认值
* primary_key:是否为主键
* db_column:字段名
* db_index(True/False)：是否设置为字段索引
* unique：唯一索引
* unique_for_date:只对时间索引
* unique_for_month:只对月份做索引
* unique_for_year:只对年份做索引
* auto_now:更新记录时是否自动生成时间，注：只有通过特定的方法更新数据才会生效
    * `obj = models.UserInfo.filter(..).first() obj.user_name='lol' obj.save()`这样更新数据才会生效，用update不会生效
* auto_now_add:创建时是否自动生成时间
* choices: 用于在admin显示下拉框，避免连表查询，可以通过一个数字代表一个选项存储在数据库中
```python
role_choices = (
(1, 'root'),
(2, 'admin'),
(3, 'normal')
)
IntergerField(choices = role_choices)
```   
这样在数据库表中存储的是整型值，而在admin中显示的则是具体的内容
* blank: 在admin中是否为空
* verbose_name: 让admin中的选项显示中文
* editable: admin中是否能被编辑
* error_message: 在admin中输入不符合时，返回指定的值
* help_text:admin输入时提示指定的帮助信息
* validators: 自定义验证机制,自己写正则表达式匹配输入

#### 外键：
* `f_key = models.ForeignKey(to="UserInfo", to_field='uid', on_delete='models.DO_NOTHING')` 第一个参数指定要关联的表，第二个参数指定要关联的字段, 第三个参数指定当删除相关联的表的数据被删除时执行的操作
```
ondelete = 
- models.CASCADE，删除关联数据，与之关联也删除
- models.DO_NOTHING，删除关联数据，引发错误IntegrityError 
- models.PROTECT，删除关联数据，引发错误ProtectedError
- models.SET_NULL，删除关联数据，与之关联的值设置为null（前提FK字段需要设置为可空）
- models.SET_DEFAULT，删除关联数据，与之关联的值设置为默认值（前提FK字段需要设置默认值）
- models.SET，删除关联数据，
  a. 与之关联的值设置为指定值，设置：models.SET(值)
  b. 与之关联的值设置为可执行对象的返回值，设置：models.SET(可执行对象)
```
* f_key代表的就是相关联的表对象，可以用.获取具体数据
* f_key_id能够获取存储在数据库中的实际的值
* 添加关联：`f_key_id=1` 或 `f_key=models.UserInfo.objects.filter(uid=1).first()`