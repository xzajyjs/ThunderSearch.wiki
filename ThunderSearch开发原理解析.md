[开发文档](https://www.zoomeye.org/doc#user)，上面介绍了一些api的使用。我们只需要调用我们想要的api就可以获取到想要的数据。

### 1. 登陆

根据文档，登陆方式分为两种，`api-key`和`账号/密码`，我这里使用了账号密码登陆的方式，主要是获取api-key需要登陆到网页比较麻烦。登陆的目的是为了拿到`access-token`，在后期的api调用过程中需要将其作为请求头发送。我们先来看access-token的获取。

![](https://serverless-page-bucket-lv779z7b-1307395653.cos-website.ap-shanghai.myqcloud.com/thundersearch_explain/1.png)

文档中使用`curl`制造http请求，在python中可以使用`requests`

```python
import requests
import json
url = "https://api.zoomeye.org/user/login"
login_info = {
    "username" : "xxxxx",
    "password" : "xxxxx"
}
encoded_data = json.dumps(login_info)
resp = requests.post(url,encoded_data)
access_token = resp.json()['access_token']
print(access_token)
```

> 这里需要注意的是发送的data数据必须是json格式，因此需要把字典格式的info进行一个转化
>
> 再通过`resp.jgon()['access_token']`就能拿到token数据了。
>
> 在这个token前加上`JWT(空格)`作为`Authorization`提交。

![](https://serverless-page-bucket-lv779z7b-1307395653.cos-website.ap-shanghai.myqcloud.com/thundersearch_explain/2.png)

```python3
headers = {
    'Authorization':'JWT ' + access_token
}
```

---

### 2.调用api

以主机设备搜索为例

![](https://serverless-page-bucket-lv779z7b-1307395653.cos-website.ap-shanghai.myqcloud.com/thundersearch_explain/3.png)

请求的url为`https://api.zoomeye.org/host/search`，请求方式为`GET`，四个参数中query(查询语句)为必填项

那么就可以创造如下函数

```python3
def host_search(query, page):       # 主机设备搜索
    url = f'https://api.zoomeye.org/host/search?query={query}&page={page}&sub_type=v4&facets=app,os'
    matches = requests.get(url, headers=headers).json()
```

文档中提供的返回json数据样例如下：(在上面的例子中就是matches)

```python3
{ "matches": [ {
    "geoinfo": {
        "asn": 45261,
        "city": {
            "names": {
                "en": "Brisbane",
                "zh-CN": "\u5e03\u91cc\u65af\u73ed"
            }
        },
        "continent": {
            "code": "OC",
            "names": {
                "en": "Oceania",
                "zh-CN": "\u5927\u6d0b\u6d32"
            }
        },
        "country": {
            "code": "AU",
            "names": {
                "en": "Australia",
                "zh-CN": "\u6fb3\u5927\u5229\u4e9a"
            }
        },
        "location": {
            "lat": -27.471,
            "lon": 153.0243
        }
    },
    "ip": "192.168.1.1",
    "portinfo": {
        "app": "",
        "banner": "+OK Hello there.\r\n-ERR Invalid command.\r\n\n",
        "device": "",
        "extrainfo": "",
        "hostname": "",
        "os": "",
        "port": 110,
        "service": "",
        "version": ""
    },
    "timestamp": "2016-03-09T16:14:04"
    }, ... ...],
   "facets": {
   },
    "total": 28731397
}
```

按照如下方式就可以拿到数据了

```python3
for each in matches['matches']:
        ip = each['ip']
        port = each['portinfo']['port']
        country = each['geoinfo']['country']['names']['en']
        os = each['portinfo']['os']
        hostname = each['portinfo']['hostname']
```

![](https://serverless-page-bucket-lv779z7b-1307395653.cos-website.ap-shanghai.myqcloud.com/thundersearch_explain/4.png)

---

### 3. 图形化

这里主要使用到了`tkinter`。按照如下通过面向对象的方式就能建立一个基础的GUI界面

```python3
from tkinter import *
class Application(Frame):
	def __init__(self,master):
		super().__init__(master)
		self.master=master
		self.createWidget()
		self.pack()
		
	def createWidget(self):
		pass
		
if __name__=="__main__":
	root = Tk()
	root.title("TEST")
	root.geometry('400x300+200+100')
	Application(root)
	root.mainloop()
```

---

### 4. 整合

结合多线程并发技术，最终能够实现ThunderSearch这样一个小公举