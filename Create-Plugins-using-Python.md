It's easy to create a python plugin for Wox.

* Create a plugin.json file  
This file is used to config your plugin infos. The format of config file uses json format. 
**remove comments in plugin.json when writing your config**
```
{
    "ID":"D2D2C23B084D411DB66FE0C79D6C2A6H",   //Plugin Unique ID
    "ActionKeyword":"v2ex",                    //Plugin action keyword that user used to trigger your plugin
    "Name":"Wox.Plugin.v2ex",                  //Plugin name
    "Description":"v2ex viewer",               //Plugin description
    "Author":"qianlifeng",                     //Author name
    "Version":"1.0.0",                         //Plugin version. 
    "Language":"python",                       //Plugin type. In python case, you should use "python"
    "Website":"http://www.getwox.com",         //Plugin website
    "IcoPath": "Images\\pic.png",              //Your plugin Ico, This Ico will displayed in Plugin setting dialog.
    "ExecuteFileName":"main.py"                //Main Python Execute file
}
```  
  

* Create a python file which will handle the query  
```
#encoding=utf8

import requests
from bs4 import BeautifulSoup
import webbrowser
from wox import Wox,WoxAPI

class HackerNews(Wox):

    def request(self,url):
        if self.proxy and self.proxy.get("enabled") and self.proxy.get("server"):
            proxies = {"http":"http://{}:{}".format(self.proxy.get("server"),self.proxy.get("port")),
                       "https": "http://{}:{}".format(self.proxy.get("server"),self.proxy.get("port"))}
            return requests.get(url,proxies = proxies)
        else:
            return requests.get(url)

    def query(self,key):
        r = self.request('https://news.ycombinator.com/')
        bs = BeautifulSoup(r.text)
        results = []
        for i in bs.select(".comhead"):
            title = i.previous_sibling.text
            url = i.previous_sibling["href"]
            results.append({"Title": title ,"SubTitle":title, "IcoPath":"Images/app.ico","JsonRPCAction":{"method": "openUrl","parameters":[url],"dontHideAfterAction":True}})

        return results

    def openUrl(self,url):
        webbrowser.open(url)
        WoxAPI.change_query(url)

if __name__ == "__main__":
    HackerNews()

```
Your python class must inherit from [Wox object](https://github.com/qianlifeng/Wox/blob/master/PythonHome/wox.py). Wox class is a built-in module inside python environment(Wox packed the whole python environment, so users don't need to install python anymore).   

Currently, we pre-installed the requests and beautifulsoup4 module. We will also allow users to install custom modules with pip in the following releases.  

In your python class, you **must** implement the query funciton and return a list of results to Wox.
```
results.append({"Title": title ,"SubTitle":title, "IcoPath":"Images/app.ico","JsonRPCAction":{"method": "openUrl","parameters":[url],"dontHideAfterAction":True}})
```
look at this line, the `JsonRPCAction` was the action when user select this item. You can set the method to a python function name inside your class or a Wox public API like `Wox.ChangeQuery`  

In your main python file, you **must** have the following lines, making your python code is executable.
```
if __name__ == "__main__":
    HackerNews()
```

* After you complete your plugin. You can copy the plugin into `<WoxDirectory>\Plugins\<YourPluginDirectory> `and restart Wox to take effect. Or you can share your plugin using [Wox Plugins](http://www.getwox.com/plugin)