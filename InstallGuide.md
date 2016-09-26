### `SRKUtility` - Install guide

**Step 1.** Add following line to install `SRKUtility` under your project's [`Podfile`](https://guides.cocoapods.org/syntax/podfile.html).

```
pod 'SRKUtility', 
	:git => "https://github.com/sag333ar/SRKUtility.git", 
	:branch => 'master'
```

![CocoaPods ScreenShot](https://github.com/sag333ar/ReadingSwiftProLang/blob/master/Others/CocoaPods/SRKUtility_InstallGuide.png?raw=true)

**Step 2.** Use `pod install` or `pod update` command to install `SRKUtility` pod. Once installation is complete, please open generated `yourProject.xcworkspace`. As soon as you open it using `XCode8.0`, it may ask you to migrate your code to `swift3.0` as depicted in following screen-shot. Click on `Convert` button.

![update to swift3](https://github.com/sag333ar/ReadingSwiftProLang/blob/master/Others/CocoaPods/Step2_OpenWorkspace.png?raw=true)

**Step 3.** Please make sure you choose `Swift3.0` for conversion & hit next, `Xcode` will select necessary frameworks/files by default - untick as per need. Once complete, it will show following message with number of errors. 

![Errors with no changes](https://github.com/sag333ar/ReadingSwiftProLang/blob/master/Others/CocoaPods/Step3_AfterConvertingToSwift3.png?raw=true)

**Step 4.** Please ignore those errors. `Clean` and `build` again your project. You will notice that your project will compile successfully as indicated here.

![Build Sample](https://github.com/sag333ar/ReadingSwiftProLang/blob/master/Others/CocoaPods/Step4_CleanAndBuild.png?raw=true)

**Step 5.** Import `SRKUtility` as per need.

```
import SRKUtility
```

That's it for install guide. 
Cheers, Enjoy & Happy Coding.