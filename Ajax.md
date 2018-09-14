#### Ajax用于向后台提交数据，可以实现在不刷新页面的情况下向页面提交数据, 具体通过jQuery来实现
* `$.ajax({url:'要提交到的url', type:'GET或POST'，data:{'k1':'v1','k2':v2}}, succeess: function(data){...})`success为执行成功后自动执行的函数,并且会接受服务端返回的数据
* 前端
```html
$('#ajax_submit').click(function () {
                $.ajax({
                    url: '/ajax_submit/',
                    type: 'POST',
                    data: {'host_name': $('#host-name').val(),
                        'host_ip': $('#ip').val(),
                        'port': $('#port').val(),
                        'business_id': $('#business-id').val()
                    },
                    success: function (data) {
                        if (data === 'OK') {
                            location.reload() //刷新页面 location.href = '/index/' 进行跳转
                        } else {
                            alert(data)
                        }
                    }
                })
            })
```
* 后台
```python
def ajax_submit(request):
    host_name = request.POST.get('host_name')
    ip = request.POST.get('host_ip')
    port = request.POST.get('port')
    business_id = request.POST.get('business_id')
    if host_name and len(host_name) < 3:
        return HttpResponse('Invalid Input!')
    else:
        models.Host.objects.create(
            host_name=host_name,
            host_ip=ip,
            port=port,
            business_id=business_id
        )
        return HttpResponse('OK')
```
* `$.get(url:'', data:..., success:...)`内部也是调用ajax，只不过把type改为get
* `$.post(..)`类似

#### 用ajax接受服务端异常: 在前端要用到js的json序列化和反序列化:`JSON.stringify(对象)`将对象序列化为字符串,`JSON.parse(字符串)`将字符串转化为对象
* 前端
```html
             $.ajax({
                    url: '/ajax_submit/',
                    type: 'POST',
                    data: {'host_name': $('#host-name').val(),
                        'host_ip': $('#ip').val(),
                        'port': $('#port').val(),
                        'business_id': $('#business-id').val()
                    },
                    success: function (response) {
                        var response_dict = JSON.parse(response)
                        if (response_dict.statue) {
                            location.reload()
                        } else {
                            $('#error-msg').text(response_dict.error_msg)
                        }
                    }
```
* 后台
```python
def ajax_submit(request):
    import json
    response_dict = {
        'statue': True,
        'error_msg': None,
        'data': None
    }
    try:
        host_name = request.POST.get('host_name')
        ip = request.POST.get('host_ip')
        port = request.POST.get('port')
        business_id = request.POST.get('business_id')
        if host_name and len(host_name) < 3:
            response_dict['statue'] = False
            response_dict['error_msg'] = 'Invalid Input!'
        else:
            models.Host.objects.create(
                host_name=host_name,
                host_ip=ip,
                port=port,
                business_id=business_id
            )
    except Exception as e:
        response_dict['statue'] = False
        response_dict['error_msg'] = 'Server abnormal!'
    return HttpResponse(json.dumps(response_dict))
```
* ajax提交数据还有一个简便的写法：`data: $('....').serialize()`会将匹配到的**form表单**的中的数据全部打包上传,这样不用一个个写数据了
* ajax添加属性：`dataType: 'JSON'`，那么在回调函数中就不需要解析字符串了
* ajax添加属性： `error: function (data){}`则会在发生未知错误时执行
* 添加属性:`traditional: true`可以向后台发送列表,后台通过getlist()获取
* ajax后台返回数据建议只用HTTPResponse,用其他返回可能出错
