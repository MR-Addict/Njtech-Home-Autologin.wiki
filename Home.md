# 版本说明

下面是此项目的所有版本，我简要说明每个版本的情况。

|版本|适用平台|
|:--:|:--:|
|[Selenium版本](https://github.com/MR-Addict/Njtech-Home-Autologin/tree/Selenium)|Windows|
|[Requests版本](https://github.com/MR-Addict/Njtech-Home-Autologin/tree/Requests)|Windows和Linux|
|[Powershell版本](https://github.com/MR-Addict/Njtech-Home-Autologin/tree/Powershell)|Windows|
|[Bash版本](https://github.com/MR-Addict/Njtech-Home-Autologin/tree/Bash)|Linux|
|[iPhone版本](https://github.com/MR-Addict/Njtech-Home-Autologin/tree/iPhone)|IOS(iPhone/iPad/MAC/apple watch)|

### 1. 基于Python的Selenium版本

Selenium版本是我尝试校园网登录的第一个版本，基于Selenuim。

Selenium是python下一个自动化浏览器操作的包，该包实现的原理是通过脚本自动点击浏览中对应的按钮和自动填充相关输入框等。

简单点说就是`按键精灵`这些工具，不涉及有关API分析和抓包等功能，傻瓜式操作。

### 2. 基于Python的Requests版本

Requests版本是我尝试校园网登录的第二个版本，基于Requests包。

该版本之后就都是抓包和API分析了，所以完全可以在终端运行，不需要任何UI。

使用Python的原因也是由于Python相关包非常丰富和强大，比如`BeautifulSoup`。

因为所有的校园网登录都是基于我的Windows系统，所以这个版本有一个`autologin.ba`t文件，但是如果你是Linux用户，直接可以直接使用`autologin.py`。BAT文件是我用来实现检查网络，连接网络等等使用的，不需要BAT文件也是完全可以的。

### 3. Powershell版本

Powershell版本是尝试的第三个版本，也是我极力推荐给Windows用户的一个版本，也是我花了最长时间维护的版本。

这个版本功能是最为丰富和完善的，主要功绩还是Powershell这个脚本语言之强大，Powershell也是我认为目前Windows下最好用的脚本语言，其功能之强大令人难以置信，非常建议Windows用户学习和使用。

### 4. Bash版本

Bash版本是我尝试的第四个版本，主要是用于路由器登录，使用起来非常简单，我也非常推荐Linux用户使用Bash版本。

使用非常简单，复制代码，更改用户名和密码就可以了。

### 5. iPhone版本

iPhone版本也是处于自己用写着玩，但是原理和前面的都是一样的。只要是支持Shortcut的IOS系统我想应该都是支持的，里面没有什么特别的命令。

哦，此快捷命令只在IOS16的系统上测试过。
