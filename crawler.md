There are many crawler modules, such as scrapy and pyspider. However, in this project, we focus on the request module. And we use regular expression to get target data.

## content

- [notation](https://github.com/THM-TheoreM/Python/tree/library/crawler#notation)

- [http request](https://github.com/THM-TheoreM/Python/tree/library/crawler#http-request)

  - [request](https://github.com/THM-TheoreM/Python/tree/library/crawler#request)
  
  - [response](https://github.com/THM-TheoreM/Python/tree/library/crawler#response)

  - [session and cookie](https://github.com/THM-TheoreM/Python/tree/library/crawler#session-and-cookie)

- [request module](https://github.com/THM-TheoreM/Python/tree/library/crawler#request-module)

  - [get method](https://github.com/THM-TheoreM/Python/tree/library/crawler#get-method)

  - [post method](https://github.com/THM-TheoreM/Python/tree/library/crawler#post-method)

  - [session](https://github.com/THM-TheoreM/Python/tree/library/crawler#session)

  - [response class](https://github.com/THM-TheoreM/Python/tree/library/crawler#response-class)

- [re module](https://github.com/THM-TheoreM/Python/tree/library/crawler#re-module)

  - [how to get](https://github.com/THM-TheoreM/Python/tree/library/crawler#how-to-get)
  
  - [how to manipulate](https://github.com/THM-TheoreM/Python/tree/library/crawler#how-to-manipulate)

- [example](https://github.com/THM-TheoreM/Python/tree/library/crawler#example)

  - [meituan](https://github.com/THM-TheoreM/Python/tree/library/crawler#meituan)

  - [trainstation](https://github.com/THM-TheoreM/Python/tree/library/crawler#trainstation)

  - [friends](https://github.com/THM-TheoreM/Python/tree/library/crawler#friends)

  - [Todo](https://github.com/THM-TheoreM/Python/tree/library/crawler#todo)

## notation

- `crawler` illustrates our project name instead of the crawler concept.

- `requests` illustates request module instead of the http requests.

## http request

Http is a communication protocol between web client and web server. Under this framework, client sends requests to web server, then web server responds client. Specifically, both request and response messages have the same structure:

- line

- header

- body

In this chapter, we discuss these concepts in detail.  

### request

Due to space, see [request.rst](https://github.com/THM-TheoreM/Python/blob/library/crawler/http%20request/request.rst).

### response

Due to space, see [response.rst](https://github.com/THM-TheoreM/Python/blob/library/crawler/http%20request/response.rst).

### session and cookie

Session and cookie are used to check client identity. However, they differ in the store place. Session is placed in server, while cookie is placed in client.

## request module

`crawler` is based on `requests` module. Actually urllib and httplib are both alternatives, so why do we insist on `requests`? The answer is simple. Because it is more elegant!
  
In addition, this chapter refers to [Requests: HTTP for Humans](http://www.python-requests.org/en/master). If you want to know more about `requests`, we advise you to read the official document.

### get method

- [basic](https://github.com/THM-TheoreM/Python/blob/library/crawler/request%20module/get%20method/basic.py)

- [query string parameters](https://github.com/THM-TheoreM/Python/blob/library/crawler/request%20module/get%20method/params.py)

- [custom headers](https://github.com/THM-TheoreM/Python/blob/library/crawler/request%20module/get%20method/headers.py)

- [cookies](https://github.com/THM-TheoreM/Python/blob/library/crawler/request%20module/get%20method/cookies.py)

### post method

- [basic](https://github.com/THM-TheoreM/Python/blob/library/crawler/request%20module/post%20method/basic.py)

- [data](https://github.com/THM-TheoreM/Python/blob/library/crawler/request%20module/post%20method/data.py)

- [code](https://github.com/THM-TheoreM/Python/blob/library/crawler/request%20module/post%20method/code.py)

- [file](https://github.com/THM-TheoreM/Python/tree/library/crawler/request%20module/post%20method/file)

- [json](https://github.com/THM-TheoreM/Python/blob/library/crawler/request%20module/post%20method/jso_n.py)

### session

``` python
 s = requests.Session()
 s.headers.update({'x-test': 'true'})
 r = s.get('http://httpbin.org/headers')
 print r.text
 
 r = s.get('http://httpbin.org/headers',headers={'x-test2': 'true'})
 print r.text
```

``` python
 s = requests.Session()
 r = s.get('http://httpbin.org/cookies',cookies={'from-my': 'browser'})
 print r.text

 r = s.get('http://httpbin.org/cookies')
 print r.text 
```
Try to figure out the difference between two codes.

### response class

`Requests` is cored on the response class. Below are the members in it.

- [url](https://github.com/THM-TheoreM/Python/blob/library/crawler/request%20module/response%20class/url.py)

- [requst.headers](https://github.com/THM-TheoreM/Python/blob/library/crawler/request%20module/response%20class/request_headers.py)

- [status_code](https://github.com/THM-TheoreM/Python/blob/library/crawler/request%20module/response%20class/status_code.py)

- [headers](https://github.com/THM-TheoreM/Python/blob/library/crawler/request%20module/response%20class/headers.py)

- [text](https://github.com/THM-TheoreM/Python/blob/library/crawler/request%20module/response%20class/text.py)

- [history](https://github.com/THM-TheoreM/Python/blob/library/crawler/request%20module/response%20class/history.py)

- [cookies](https://github.com/THM-TheoreM/Python/blob/library/crawler/request%20module/response%20class/cookies.py)

- [encoding](https://github.com/THM-TheoreM/Python/blob/library/crawler/request%20module/response%20class/encoding.py)

## re module

What is the function of regular expression in crawler? Except for target data, regular expression can also manipulate data. So this chapter is divided into two sections: how to get and how to manipulate.

### how to get

Findall and search are two powerful weapons in re module. Findall can find all datas, which statisfy the pattern, while search searches the first string, that matches the pattern. Both of them accept two arguments: pattern and string.  

- findall

To use this function, the first thing we should know is that its return value is a list. And you can read [git_repo_name.py](https://github.com/THM-TheoreM/Python/blob/library/crawler/re%20module/get/git_repo_name.py) for further information.

- search

You can replace the findall in [git_repo_name.py](https://github.com/THM-TheoreM/Python/blob/library/crawler/re%20module/get/git_repo_name.py) like this:

``` python
 pattern = re.compile('itemprop="name codeRepository">(.*?)</a>.*?<p>(.*?)</p>',re.S) 
 content = re.search(pattern,str)
 print content.group(1).strip()
 print content.group(2)
```
Try to get the answer: what is `content.group(0)`?

### how to manipulate

- sub

Sub accepts three arguments: pattern, string and string. Sub replaces the pattern with the second string, and returns the changed third string. You can find an example in [no_blue_movie.py](https://github.com/THM-TheoreM/Python/blob/library/crawler/re%20module/manipulate/no_blue_movie.py).  

## example

### meituan

- [meituan.py](https://github.com/THM-TheoreM/Python/blob/library/crawler/example/meituan/meituan.py)

### trainstation

- [trainstation.py](https://github.com/THM-TheoreM/Python/blob/library/crawler/example/trainstation/trainstation.py)

### friends

- [friends.py](https://github.com/THM-TheoreM/Python/blob/library/crawler/example/friends/friends.py)