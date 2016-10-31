### `SRKUtility` - Install guide

**Step 1.** Add following line to install `SRKUtility` under your project's [`Podfile`](https://guides.cocoapods.org/syntax/podfile.html).

```
pod 'SRKUtility', 
	:git => "https://github.com/sag333ar/SRKUtility.git", 
	:branch => 'master'
```

![CocoaPods ScreenShot](http://sagarrkothari.com/projects/publicwikipages/repository/revisions/master/entry/Others/CocoaPods/SRKUtility_InstallGuide.png "CocoaPods ScreenShot")

**Step 2.** Use `pod install` or `pod update` command to install `SRKUtility` pod. Once installation is complete, please open generated `yourProject.xcworkspace`. As soon as you open it using `XCode8.0`, it may ask you to migrate your code to `swift3.0` as depicted in following screen-shot. Click on `Convert` button.

![update to swift3](http://sagarrkothari.com/projects/publicwikipages/repository/revisions/master/entry/Others/CocoaPods/Step2_OpenWorkspace.png "update to swift3")

**Step 3.** Please make sure you choose `Swift3.0` for conversion & hit next, `Xcode` will select necessary frameworks/files by default - untick as per need. Once complete, it will show following message with number of errors. 

![Errors with no changes](http://sagarrkothari.com/projects/publicwikipages/repository/revisions/master/entry/Others/CocoaPods/Step3_AfterConvertingToSwift3.png "Errors with no changes")

**Step 4.** Please ignore those errors. `Clean` and `build` again your project. You will notice that your project will compile successfully as indicated here.

![Build Sample](http://sagarrkothari.com/projects/publicwikipages/repository/revisions/master/entry/Others/CocoaPods/Step4_CleanAndBuild.png "Build Sample")

**Step 5.** Import `SRKUtility` as per need.

```
import SRKUtility
```

That's it for install guide. 
Cheers, Enjoy & Happy Coding.