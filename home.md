# RoCry's Wiki
## Menu
* [SoftwareDevelopment](#dev)
  * [Cocoa/Cocoa Touch](#dev-cocoa)
  * [Objective-C](#dev-objectivec) 
  * [Tools](#dev-tools)
* [Tips](#tips)
  * [Mac](#tips-mac)
  * [Other Tips](#tips-other)

----
## <a id="dev">SoftwareDevelopment

### <a id="dev-cocoa">Cocoa/Cocoa Touch

### <a id="dev-objectivec">Objective-C
* OC代码风格
  * [https://github.com/github/objective-c-conventions](https://github.com/github/objective-c-conventions)
  * [https://github.com/NYTimes/objective-c-style-guide](https://github.com/NYTimes/objective-c-style-guide)
  * [http://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/CodingGuidelines/CodingGuidelines.pdf](http://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/CodingGuidelines/CodingGuidelines.pdf)
  * 在Compiler Flags里面加上**-w**可以ignore warnings, 同理还有类似-Wno-unused-parameter之类的

### <a id="dev-tools"> Tools/Tips
* [https://github.com/thoughtbot/liftoff](https://github.com/thoughtbot/liftoff)
* 打印所有方法

```
#import <objc/runtime.h>
instrumentObjcMessageSends(YES);
tail -f /tmp/msgSends-83278
```
* 切换ChildViewController的步骤
	1. Current detail controller: [current willMoveToParentViewController:nil]
	2. Next detail controller: [container addChildViewController:next]
	3. Next detail controller: [container.view addSubview:next.view]
	4. Current detail controller: [current.view removeFromSuperView]
	5. Current detail controller: [current removeFromParentViewController]
	6. Current detail controller: [current didMoveToParentViewController:nil]
	7. Next detail controller: [next didMoveToParentViewController:self]


## <a id="tips">Tips

### <a id="tips-mac">Mac

#### QuickLook Plugins
把文件放在/Library/QuickLook即可, qlmanage -r可以重启quicklook
* [https://github.com/whomwah/qlstephen](https://github.com/whomwah/qlstephen)
* [https://code.google.com/p/qlcolorcode/](https://code.google.com/p/qlcolorcode/)
* [https://code.google.com/p/cert-quicklook/](https://code.google.com/p/cert-quicklook/)
* [http://www.macmation.com/blog/2011/10/quicklook-plugin-for-mobile-provision-files/](http://www.macmation.com/blog/2011/10/quicklook-plugin-for-mobile-provision-files/)
* [https://github.com/toland/qlmarkdown](https://github.com/toland/qlmarkdown)
* [https://github.com/Nyx0uf/qlImageSize](https://github.com/Nyx0uf/qlImageSize)
* [http://www.sagtau.com/quicklookjson.html](http://www.sagtau.com/quicklookjson.html)

#### 重新打开系统自带的sites功能
```
sudo vi /etc/apache2/users/`whoami`.conf
<Directory "/Users/rocry/Sites/">
Options Indexes MultiViews
AllowOverride All
Order allow,deny
Allow from all
</Directory>

sudo apachectl restart

http://localhost/~rocry

sudo apachectl start
sudo apachectl stop
sudo apachectl restart
```


#### Misc
* /Library/Dictionaries //字典保存的地方
* ~/Library/Application Support/ //iPhone 模拟器路径
* finder显示完整路径
  * defaults write com.apple.finder _FXShowPosixPathInTitle -bool YES
* 显示隐藏文件
  * defaults write com.apple.finder AppleShowAllFiles -bool true
* KeyRemap4MacBook可以改键盘的键位

禁止spotlight对一个移动设备进行索引
```
# Mac OS X下在终端，进入到移动硬盘根目录：
touch .metadata_never_index
```

### <a id="tips-other">Other Tips
#### 保留微信上的语音
使用HexEdit.app（16进制文件编辑器）打开aud文件，在文件头增加如下代码：
0x2321414d520a
实际上就是在文件头增加了#!AMR\n，表明这是一个AMR文件。
然后把文件后缀由aud改为amr即可正常播放。
如果需要批量命名，可以打开终端程序（应用程序-实用工具-终端），找到文件位置，输入如下批量shell命令：
for var in *.aud; do mv “$var” “${var%}.amr”;done

#### Git
```
// 新建一个没有commits的分支
git checkout --orphan NEW_BRANCH_NAME
```
### Git Daemon
```
cd .git/
touch git-daemon-export-ok
git daemon --reuseaddr --base-path=SUPER_PROJECT_PATH SUPER_PROJECT_PATH
```