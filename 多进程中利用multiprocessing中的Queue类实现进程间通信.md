## 进程与线程一个不同点在于，线程之可以共享一块内存空间，而进程的内存空间是互相独立的，进程之间要共享数据，互相访问，需要依靠“中间人”，而Queue类能够提供这个功能
### 下面这个程序使用的是普通queue模块实例化的队列，通过父进程向子进程传递了一个普通队列，并在`run`函数中向队列添加了一个列表元素，用于检验父进程能否`get`到这个元素.
```python
#Downtiser
import multiprocessing, queue

def run(q):
    q.put(['a', 1, 'bcd'])


if __name__ == '__main__':
    q1 = queue.Queue()  #实例化普通队列
    p = multiprocessing.Process(target=run, args=(q1,))
    p.start()
    p.join()
    print(q1.get())
```  
结果抛出了一个异常>>>`TypeError: can't pickle _thread.lock objects`
### 于是使用多进程`Queue`做同样操作  
```python
#Downtiser
import multiprocessing, queue

def run(q):
    q.put(['a', 1, 'bcd'])

if __name__ == '__main__':
    q1 = multiprocessing.Queue()  #实例化多进程队列
    p = multiprocessing.Process(target=run, args=(q1,))
    p.start()
    p.join()
    print(q1.get())
```  
此时主进程能正常`get`到队列中的元素>>>`['a', 1, 'bcd']`  
难道是多进程队列实现了不同进程之间共享数据? 于是修改程序，打印队列本身，如果是共享的话，在主进程和子进程里打印的队列应该拥有同一块内存地址。程序修改如下：  
```python
#Downtiser
import multiprocessing, queue

def run(q):
    print('这是子进程的队列>>>',q)
    q.put(['a', 1, 'bcd'])


if __name__ == '__main__':
    q1 = multiprocessing.Queue()  #实例化多进程队列
    print('这是主进程的队列>>>',q1)
    p = multiprocessing.Process(target=run, args=(q1,))
    p.start()
    p.join()
    print(q1.get())
```  
得结果如下:  
```
这是主进程的队列>>> <multiprocessing.queues.Queue object at 0x04A3EC50>
这是子进程的队列>>> <multiprocessing.queues.Queue object at 0x04CEDC30>
['a', 1, 'bcd']
```  
可以发现两个队列的内存地址并不同，所以两个进程实际上并没有共享一个队列，而是子进程复制了一份主进程的队列。查阅资料了解到，多进程队列实际上是将原队列先存储在一个"中间人"处，通过pickle序列化，反序列化，中间人将队列信息传递到另一个进程处，另一个进程将队列修改后，再传递给中间人，其他进程调用时就会发现队列被修改了，表面上达到了共享数据的效果