Wox naturally support C# plugins.  

* Create a plugin.json file  
This file is used to config your plugin infos. The format of config file uses json format.
**remove comments in plugin.json when writing your config**
```
{
    "ID":"D2D2C23B084D411DB66FE0C79D6C2A6H",   //Plugin Unique ID
    "ActionKeyword":"wpm",                     //Plugin action keyword that user used to trigger your plugin
    "Name":"Wox.Plugin.WPM",                   //Plugin name
    "Description":"Wox Package Management",    //Plugin description
    "Author":"qianlifeng",                     //Author name
    "Version":"1.0",                           //Plugin version. should be a double
    "Language":"csharp",                       //Plugin type. In csharp case, you should use "csharp"
    "Website":"http://www.getwox.com",         //Plugin website
    "IcoPath": "Images\\pic.png",              //Your plugin Ico, This Ico will displayed in Plugin setting dialog.
    "ExecuteFileName":"Wox.Plugin.PluginManagement.dll"                //your plugin dll
}
```  
  

* Create your plugin project
  1. Create a new c# library project  (make sure to target .NET 3.5).
  2. Add `Wox.Plugin.dll` as the reference (Normally, you can get this dll by searching wox in nuget)
  3. Create a new class and implement `IPlugin` interface. like this  
```csharp
 public class Main : IPlugin
 {
      public void Init(PluginInitContext context){}
      public List<Result> Query(Query query){}
 }
```  
`Init` method will be invoked when Wox try to init this plugin. You can do some prepare staff here. `PluginInitContext` will hold all Wox public APIs that you can invoke.  
`Query` method will be invoked when user active this plugin and did some query. You should return a list of Result object. Here is a simple example of `Query`:  

```csharp
public List<Result> Query(Query query){
  List<Result> results = new List<Result>();
  results.Add(new Result()
                {
                    Title = "Item Title",
                    SubTitle = "Item subTitle",
                    IcoPath = "Images\\plugin.png",  //Relative path to plugin directory
                    Action = e =>
                    {
                        // do your staff here

                        //return false to tell wox don't hide wox after action this item.
                        //return true will hide wox after action this item.
                        return false;
                    }
                });
  return results;
}
```  


***

After you complete your plugin. You can copy the plugin into `<WoxDirectory>\Plugins\<YourPluginDirectory> `and restart Wox to take effect. Or you can share your plugin using [Wox Plugins](http://www.getwox.com/plugin/upload)