```json
  "KeyPath": "..\\keys",
  "ApplicationName": "__bd__",
  "ApplicationDiscriminator": "BootstrapAdmin",
  "DisableAutomaticKeyGeneration": false
```  

KeyPath:&#160; &#160;单点登录Key保存路径MacOS设置为
```json
  "KeyPath": "../keys",
```  

ApplicationName:&#160; &#160;应用程序名称，与第三方系统配置文件内的ApplicationName值保持一致  
ApplicationDiscriminator:&#160; &#160;应用程序名称，与第三方系统配置文件内的ApplicationDiscriminator值保持一致  
DisableAutomaticKeyGeneration:&#160; &#160;第三方系统配置文件设置为true，后台管理系统设置为false，这样第三方系统登录自动导航到后台管理系统内实现单点登录入口统一  

#### 前台系统配置
```json
  "AuthHost": "http://localhost:50852",
  "ApplicationName": "__bd__",
  "ApplicationDiscriminator": "BootstrapAdmin",
  "DisableAutomaticKeyGeneration": true,
```  

AuthHost:&#160; &#160;配置为本系统地址，如果发布成应用程序，如BA，此处配置应配置成包括PathBase的形式，http://localhost/BA  

```json
  "CookieExpiresDays": 7,
```  

#### CookieExpiresDays  
登录信息Cookie保存时间，默认为7天
