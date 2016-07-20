```python
#coding=utf-8
import requests
import re

#dict
r = requests.get('http://www.huoche.net/station')
pattern = re.compile('<dl>(.*?)</dl>',re.S)
content = re.findall(pattern,r.text)
for x in range(12):
    del content[0]
		
dict = {}		
sheng = re.compile(u'<dt.*?>.*?<a.*?>(.*?)省</a>.*?</dt>|<dt.*?>.*?<a.*?>(.*?)自治区</a>.*?</dt>',re.S)
shi = re.compile(u'<dd.*?>.*?<a.*?>(.*?)市</a>.*?</dd>',re.S)
for item in content:
    key = re.findall(sheng,item)
    value = re.findall(shi,item)
    dict[key[0][0]+key[0][1]] = value
	
dict[u'安徽'][8] = u'黄山'
dict[u'内蒙古'] = dict[u'内蒙古']+[u'兴安',u'额济纳']
dict[u'湖北'] = dict[u'湖北']+[u'施恩',u'仙桃',u'潜江',u'天门']
dict[u'海南'] = dict[u'海南']+[u'陵水']
dict[u'云南'] = dict[u'云南']+[u'楚雄',u'大理']
dict[u'西藏'] = dict[u'西藏']+[u'日喀则',u'那曲']
dict[u'新疆维吾尔'] = dict[u'新疆维吾尔']+[u'吐鲁番',u'哈密',u'阿克苏',u'喀什',u'和田']
dict[u'北京'] = [u'北京']
dict[u'天津'] = [u'天津']
dict[u'上海'] = [u'上海']
dict[u'重庆'] = [u'重庆']

#num
def from_to_shi(fromCn,toCn):
	fromCn = fromCn.decode('utf-8').encode('gbk')
	toCn = toCn.decode('utf-8').encode('gbk')
	payload = {'fromCn': fromCn, 'toCn': toCn, 'day': '2'}
	r = requests.get('http://trains.ctrip.com/TrainBooking/Search.aspx',params=payload)
	pattern = re.compile('<strong class=\'railway_num\'>(.*?)</strong>',re.S)
	return re.findall(pattern,r.text)
	
def from_to_sheng(start,end):
	s = []
	for itema in set(start):
	    for itemb in set(end):
		s += from_to_shi(itema.encode('utf-8'),itemb.encode('utf-8'))
	return len(set(s))

#graph
vertex = [key for key in dict]

edge = []
for keya,valuea in dict.items():
    for keyb,valueb in dict.items():
	if keya != keyb:
		edge += [(keya,keyb,from_to_sheng(valuea,valueb))]
```