1. create file **PedantHandlers.py** in your wirking directory

2. Put code into **PedantHandlers.py** (see **test_project/PedantHandlers.py** for example) :

```python
from PedantStandartHandlers import PedantStandartHandlers

class PedantHandlers(PedantStandartHandlers):

	def before_screenshot(self,item):
		self.wait_js( "return document.readyState != 'complete'", 5000 )
		#print self.run_js( "return document.readyState == 'complete'" )
```

**before_screenshot** - its function called before taking screenshot, after opening page

*Class reference*:

self.browser['instance'] - standart selenium browser instance

self.wait_js( js,timeout = 300, period = 500 ) - wait "timeout" milisecond while "js" code return True

self.run_js( js ) - function for running "js" code