```html
<h3 class="repo-list-name">
      <a href="/THM-TheoreM/creeper" itemprop="name codeRepository">
        creeper</a>
      <p>python</p>
    </h3>


<h3 class="repo-list-name">
      <a href="/THM-TheoreM/Algorithm" itemprop="name codeRepository">
        Algorithm</a>
      <p>java</p>
    </h3>


<h3 class="repo-list-name">
      <a href="/THM-TheoreM/DataAnalysis" itemprop="name codeRepository">
        DataAnalysis</a>
      <p> </p>
    </h3>


<h3 class="repo-list-name">
      <a href="/THM-TheoreM/SAS" itemprop="name codeRepository">
        SAS</a>
      <p> </p>
    </h3>


<h3 class="repo-list-name">
      <a href="/THM-TheoreM/Calculator" itemprop="name codeRepository">
        Calculator</a>
      <p>java</p>
    </h3>


<h3 class="repo-list-name">
      <a href="/THM-TheoreM/Java" itemprop="name codeRepository">
        Java</a>
      <p>java</p>
    </h3>


<h3 class="repo-list-name">
      <a href="/THM-TheoreM/Interview" itemprop="name codeRepository">
        Interview</a>
      <p>java</p>
    </h3>


<h3 class="repo-list-name">
      <a href="/THM-TheoreM/SQL" itemprop="name codeRepository">
        SQL</a>
      <p>java</p>
    </h3>


<h3 class="repo-list-name">
      <a href="/THM-TheoreM/Python" itemprop="name codeRepository">
        Python</a>
      <p>python</p>
    </h3>
```

```python
#read in
file = open('git_repo.txt','r+')
str = file.read()

#findall
pattern = re.compile('itemprop="name codeRepository">(.*?)</a>.*?<p>(.*?)</p>',re.S)
content = re.findall(pattern,str)
for item in content:
	print item[0].strip(),item[1]
```