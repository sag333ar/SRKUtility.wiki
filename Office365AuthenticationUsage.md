### Office365 Authentication Usage

#### How to import?

```
import SRKUtility
```

#### How to use?

**Step 1.** Create instance of by adding following statement.

```swift
let unifiedEndpointOperations = O365UnifiedEndpointOperations(
								baseURL: "https://graph.microsoft.com/v1.0/", 
								resourceID: "https://graph.microsoft.com/", 
								tenantString: "x.onmicrosoft.com/")
```

**Step 2.** Set Client ID, Authority and Redirect URL (*`IMPORTANT STEP`*)

```swift
AuthenticationManager.setClientID("Your-Microsoft-client-aplication-id")
AuthenticationManager.setAuthority("https://login.microsoftonline.com/common")
AuthenticationManager.setRedirectURL("http://localhost/connect")
```

**Step 3.** To Fetch Basic user info, add following code.

```swift
func o365LoginAndFetchingBasicInfo() {
	AuthenticationManager.sharedInstance().acquireAuthToken(
	withResourceId: "https://graph.microsoft.com/") { (result: ADAuthenticationResult?,
														error: Error?) in
		if result != nil {
			if let userID = SRKUtility.getValueForKey(forKey: "LogInUser") as? String {
				self.unifiedEndpointOperations?.fetchBasicUserInfo(
					forUserId: userID,
					completionHandler: { (userInfo: BasicUserInfo?,
											 error: Error?) in
						print("Object ID is \(userInfo?.objectId)")
						print("Display name is \(userInfo?.displayName)")
					}
				)
			}
		}
	}
}
```