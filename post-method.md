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
```

## json

```python
json = {'some': 'data'}
r = requests.post('http://httpbin.org/post',json=json)
print r.text
```