## `SRKUtility` Usage Guide


### 1. Easy way of showing and hiding `ProgressHUD` 

#### 1.1 Showing progress HUD in one line

```swift
SRKUtility.showProgressHUD(viewController: self,
							title: "Loading Data",
						 subtitle: "Please wait",
						titleFont: nil, // customized font if any
					 subtitleFont: nil) // customized font if any
```

#### 1.2 Hiding progress hud is simple too.

```swift
SRKUtility.hideProgressHUD()
```

-----

### 2. Other useful Utilities

#### 2.1 Is it iOS Simulator?

```swift
if SRKUtility.isRunningSimulator {
	print("Hey! This is Simulator")
}
```

#### 2.2 Calculate height for a String

```swift
let height = SRKUtility.heightForView(text: "Sagar Rajeshbhai Kothari",
                                 font: UIFont.boldSystemFont(ofSize: 13),
                                 width: 320)
```

#### 2.3 Convert RGB String values to Color

```swift
// 0.0510,0.9686,0.5373 - return `UIColor`
let color = SRKUtility.colorWithString(string: "0.0510,0.9686,0.5373")
```

#### 2.4 Showing Alert message in one line

```swift
SRKUtility.showErrorMessage(title: "Message",
							message: "Oh God! The error.",
					 viewController: self)
```

----

### 3. `UserDefaults`

#### 3.1 Load `UserDefauls` from `Settings.bundle` in one line

```swift
SRKUtility.registerDefaultsFromSettingsBundle()
```

#### 3.2 Store values to `UserDefaults`

```swift
let hasSynced = 
		SRKUtility.saveValueForKey(value: "ValueHere" as AnyObject,
								  forKey: "KeyHere")
```

#### 3.3 Discarding values from `UserDefaults`

```swift
let hasSynced = SRKUtility.deleteValueForKey(forKey: "KeyHere")
```

#### 3.4 Retriving values from `UserDefaults`

```swift
let value = SRKUtility.getValueForKey(forKey: "KeyHere")
```

----

### 4. Checking Reachability

Use `SRKUtility.isReachableToNetwork` check internet reachability.

```swift
if SRKUtility.isReachableToNetwork {
	print("Reachable to internet")
} else {
	print("Not Reachable to internet")
}
```

----

### 5. Base64 Data to String & String to Data Conversion

#### 5.2 Base64 - Data from String

```swift
let data = SRKUtility.base64DataFromString(string: "c2FnYXI=")
```

#### 5.3 Base64 - String from data

```swift
let string = SRKUtility.base64StringFromData(data: data)
```
