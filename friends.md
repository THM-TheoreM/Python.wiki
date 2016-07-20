```python
import requests
import re

class friends:
	
	def __init__(self,vertex,deep):
		self.vertex = vertex
		self.edge = []
		self.deep = deep
		self.outest = vertex

	def follow(self,name):
		r = requests.get('https://github.com/'+name+'/following')
		pattern = re.compile('<li class="follow-list-item">.*?<a href="/(.*?)">',re.S)
		content = re.findall(pattern,r.text)
		for item in set(content):
		    self.edge = self.edge + [(name,item)]
		return content
	
	def outer(self):
		while self.deep != 0 and self.outest != None:
			self.deep -= 1
			temp = self.outest
			for item in set(temp):
			    self.outest = self.outest + self.follow(item)
			self.outest = list(set(self.outest) - set(self.vertex))
			self.vertex = self.vertex + self.outest

friends = friends([u'isoantipode'],3)
friends.outer()
print friends.vertex
print friends.edge
```