```python
import requests
import re

content = []
pattern = re.compile('<a class="link f3" href="http://sh.meituan.com/shop/.*?" target="_blank">(.*?)</a>',re.S)

for x in range(3):
    r = requests.get('http://sh.meituan.com/category/meishi/wujiaochangdaxuequ/hot/page'+str(x+1)+'?mtt=1.index%2Fdefault%2Fpoi.0.0.imyi1deu')
    content = content+re.findall(pattern,r.text)

pattern = re.compile('amp;[a-z]*;',re.S)
for item in content:
    item = re.sub(pattern,'',item)
    print item
```