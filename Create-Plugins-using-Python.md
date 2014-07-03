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
    "Version":"1.0",                           //Plugin version. should be a double
    "Language":"python",                       //Plugin type. In python case, you should use "python"
    "Website":"http://www.getwox.com",         //Plugin website
    "IcoPath": "Images\\pic.png",              //Your plugin Ico, This Ico will displayed in Plugin setting dialog.
    "ExecuteFileName":"main.py"                //Main Python Execute file
}
```  
  

* Create a python file which will handle the query  
**In your python file, you must implement a function named `query(key)`**, Wox will invoke this function when doing the query. The result of the `query` should return a json object. The format of the returns should be like this:
```
[{
Title:ItemTitle,
SubTitle:ItemSubTitle,
ActionName:"python function name callback when user select this item",
ActionPara:"function parameters, should be a string, and only support one parameter. If you need multiple parameters, you should jsonify your python object",
IcoPath:"Item Icon path, this should be a relative path"
},
{...},{...}
]
```  
Following is demo codes.  

```
#encoding=utf8

from __future__ import unicode_literals
import requests
from bs4 import BeautifulSoup
import json
import webbrowser

def safeSelectText(s,path):
    return s.select(path)[0].text if len(s.select(path)) > 0 else ""

def query(key):
    r = requests.get('http://v2ex.com/?tab=all')
    bs = BeautifulSoup(r.text)
    results = []
    for i in bs.select(".box div.item"):
        res = {}
        title = safeSelectText(i,".item_title")
        subTitle = safeSelectText(i,".fade")
        url = "http://v2ex.com" + i.select(".item_title a")[0]["href"]

        res["Title"] = title
        res["SubTitle"] = subTitle
        res["ActionName"] = "openUrl"
        res["IcoPath"] = "Images\\app.ico"
        res["ActionPara"] = url
        results.append(res)
    return json.dumps(results)

def openUrl(context,url):
    webbrowser.open(url)

if __name__ == "__main__":
    print query("movie geo")

```  

Now, the file structure should be like this:
```
--- Plugin Directory
    ---plugin.json
    ---main.py
    ---Images
         --app.ico
```  
  

* Additional notes  
  1. Python file name **should not** use Chinese name, please use English name.
  2. Currently, you can't invoke Wox public APIs(like changeQuery,showMsg...) in python plugin.
  3. About python thridparty packages, If your python plugin uses thirdparty packages, you must tell users to install those packages before using your plugin. Currently, Wox will not handle this kind of works.  


***

After you complete your plugin. You can copy the plugin into `<WoxDirectory>\Plugins\<YourPluginDirectory> `and restart Wox to take effect. Or you can share your plugin using [Wox Plugins](http://www.getwox.com/plugin/upload)