```html
<p>blue movie Zootopia</p>
<p>Mermaid</p>
<p>blue movie Kung Fu Panda 3</p>
<p>blue movie Kung Fu Panda 2</p>
<p>Martian</p>
```

```python
#read in
file = open('blue_movie.txt','r+')
str = file.read()

#findall
pattern = re.compile('<p>(.*?)</p>',re.S)
content = re.findall(pattern,str)

#sub
pattern = re.compile('blue movie ',re.S)
for item in content:
    item = re.sub(pattern,'',item)
    print item
```