## basic

```python
r = requests.post('http://httpbin.org/post')
print r.text
```

## data

```python
payload = {'some': 'data'}
r = requests.post('http://httpbin.org/post',data=payload)
print r.text
```

## code

```python
def gen():
    yield 'hi'
    yield 'there'
r = requests.post('http://httpbin.org/post',data=gen())
print r.text
```

## file

```python
files = {'file': open('test.txt','rb')}
r = requests.post('http://httpbin.org/post',files=files)
print r.text

files = {'file': ('lgd.txt', 'some data to send')}
r = requests.post('http://httpbin.org/post',files=files)
print r.text

files = {'file': ('report.xls', open('report.xls','rb'), {'Expires': '0'})}
r = requests.post('http://httpbin.org/post',files=files)
print r.text

multiple_files =  [('images', ('image_1.png', open('image_1.png', 'rb'), 'image/png')),
                   ('images', ('image_2.png', open('image_2.png', 'rb'), 'image/png'))]
r = requests.post('http://httpbin.org/post',files=multiple_files)
print r.text
```

## json

```python
json = {'some': 'data'}
r = requests.post('http://httpbin.org/post',json=json)
print r.text
```