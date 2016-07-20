## basic

```python
r = requests.get('http://httpbin.org/get')
print r.text
```

## query string parameters

```python
payload = {'key': 'value'}
r = requests.get('http://httpbin.org/get',params=payload)
print r.text
```

## custom headers

```python
headers = {'user-agent': 'my-app/0.0.1'}
r = requests.get('http://httpbin.org/get',headers=headers)
print r.text
```

## cookies

```python
cookies = {'cookies_are': 'working'}
r = requests.get('http://httpbin.org/cookies',cookies=cookies)
print r.text
```


