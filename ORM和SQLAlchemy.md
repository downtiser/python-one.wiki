### ORM(object relational mapping),就是对象映射关系程序,简单来说是这样的:实现了将数据库实例化，使得用户在操作数据时无需使用数据库原生语句来操作数据库，而是通过ORM将原生语句进行封装后的方法，使得用户能够方便高效的管理操作数据库。

#### SQLAlchemy是python上最知名的ORM框架，在使用前要先安装SQLAlchemy模块

#### SQLAlchemy基本使用方法: 
*  
```python
#Downtiser
import sqlalchemy
from sqlalchemy import create_engine   #导入连接生成方法
from sqlalchemy.ext.declarative import declarative_base  #导入基类生成方法
from sqlalchemy import Column, Integer, String  #导入数据类型
from sqlalchemy.orm import sessionmaker  #导入游标生成器
engine = create_engine('mysql+mysqlconnector://root:365225@localhost/test',encoding='utf-8', echo=True)
# 连接数据库，指定数据库+数据库驱动://用户名:密码@主机/数据库,并指定字符编码，echo指定是否返回创建过程

BaseClass = declarative_base() #生成ORM基类

class User(BaseClass): #继承基类
    __tablename__='user1'
    id = Column(Integer, primary_key=True) #生成字段并指定字段类型
    name = Column(String(32))
    password = Column(String(64))

# BaseClass.metadata.create_all(engine)  #创建表结构 基类下的metaclass.create_all会将继承基类的所有类全部创建
Session_class = sessionmaker(bind=engine)  #和连接实例绑定，生成一个游标类
session = Session_class() #生成游标实例，相当于mysql中的cursor
user_obj = User(name='downtiser',password='365225') #生成数据实例
user_obj2 = User(name='noob',password='123abc')
session.add(user_obj) #将要写入的数据添加到游标实例中
session.add(user_obj2)

session.commit() #将数据提交
```
* 查找及修改删除数据:  
```python
#Downtiser
import sqlalchemy
from sqlalchemy import create_engine
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy import Column, Integer, String
from sqlalchemy.orm import sessionmaker
engine = create_engine('mysql+mysqlconnector://root:gu996080@localhost/test', encoding='utf-8',)

Basic = declarative_base()

class User(Basic):
    __tablename__ = 'user1'
    id = Column(Integer, primary_key=True)
    name = Column(String(32))
    password = Column(String(64))
    def __repr__(self):  #将返回值转成指定格式
        return "<ID:[%s] Name:[%s] password:[%s]>"%(self.id, self.name, self.password)

#Basic.metadata.create_all(engine)
Session_class = sessionmaker()
session = Session_class(bind=engine)
res = session.query(User).filter_by(id=2).all() #查找filter_by(相当于where)指定的数据，并返回一个数据列表,里面存着数据实例,相等用'='
# res = session.query(User).filter_by().first() #也可以用.first()返回匹配到的第一个数据实例
res2 = session.query(User).filter(User.id<3).filter(User.name=='downtiser').all() # 可以用filter()进行多条件判断,注意等于要用'=='
res3 = session.query(User).filter(User.name.in_(['idiot', 'loser', 'noob'])).first()  #可以从指定范围中过滤,注意：MySQL不区分大小写
counter = session.query(User).filter(User.name.in_(['noob', 'idiot', 'downtiser'])).count()  #统计匹配到的数据量
session.query(User).filter(User.name=='lol').delete()  #删除匹配到的数据
print(res,)
print(res2)
print(res3)
print(counter)
# res3.name = 'idiot'
# res3.password = '65535'  #修改匹配到的数据
session.rollback()  #若进行回滚，则之前修改的数据都不会写入
session.commit()
```
* 分组及统计：  
```python
#Downtiser
import sqlalchemy
from sqlalchemy import create_engine, func #导入函数
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy import Column, Integer, String, CHAR, Date
from sqlalchemy.orm import sessionmaker
engine = create_engine('mysql+mysqlconnector://root:gu996080@localhost/test', encoding='utf-8',)

Basic = declarative_base()

class Student(Basic):  #映射数据库中的同名表
    __tablename__ = 'student'
    id = Column(Integer, primary_key=True)
    name = Column(CHAR(32), nullable=False)
    age = Column(Integer, nullable=False)
    register_date = Column(Date, nullable=False)
    gender = Column(CHAR(32), nullable=False)
    def __repr__(self):
        return "<%s %s %s %s %s>"%(self.id, self.name, self.age,self.register_date, self.gender)

Session_class = sessionmaker()
session = Session_class(bind=engine)
res = session.query(Student.age, func.count('*')).group_by(Student.age).all()
# group_by()进行分组，同时调用func.count()聚合函数对每组数据量进行统计
print(res)
```
* 连表：
```python
#Downtiser
from sqlalchemy import create_engine, func
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy import Column, Integer, String, CHAR, Date
from sqlalchemy.orm import sessionmaker
engine = create_engine('mysql+mysqlconnector://root:gu996080@localhost/test', encoding='utf-8',)

Basic = declarative_base()
class User(Basic):
    __tablename__ = 'user1'
    id = Column(Integer, primary_key=True)
    name = Column(String(32))
    password = Column(String(64))
    def __repr__(self):  #将返回值转成指定格式
        return "<ID:[%s] Name:[%s] password:[%s]>"%(self.id, self.name, self.password)

class Student(Basic):
    __tablename__ = 'student'
    id = Column(Integer, primary_key=True)
    name = Column(CHAR(32), nullable=False)
    age = Column(Integer, nullable=False)
    register_date = Column(Date, nullable=False)
    gender = Column(CHAR(32), nullable=False)
    def __repr__(self):
        return "<%s %s %s %s %s>"%(self.id, self.name, self.age,self.register_date, self.gender)

Session_class = sessionmaker()
session = Session_class(bind=engine)
res = session.query(User, Student).filter(User.name == Student.name).all()   #按照匹配条件进行连表
# session.query(User).join(Student).all() 当两张表之间有外键关联时可以这样连表
print(res)
```  
* 添加外键关联:

