## url

```python
r = requests.get('http://httpbin.org/get')
print r.url
```

## request.headers

```python
r = requests.get('http://httpbin.org/get')
print r.request.headers
```

## status_code

```python
r = requests.get('http://httpbin.org/get')
print r.status_code
```

## headers

```python
r = requests.get('http://httpbin.org/get')
print r.headers
```

## text

```python
r = requests.get('http://httpbin.org/get')
print r.text
```

## history

```python
r = requests.get('http://github.com')
print r.history
```

## cookies

```python
r = requests.get('http://www.baidu.com')
for item in r.cookies:
    print item
```

## encoding

```python
r = requests.get('http://www.baidu.com')
print r.encoding
```