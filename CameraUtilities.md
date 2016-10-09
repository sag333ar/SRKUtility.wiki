### Camera Utilities


```
import SRKUtility
```

#### How to open crop camera controller?

On Click of button add following code - for Crop Camera

```swift
@IBAction func btnTakePhotoTapped(_ sender: AnyObject) {
	SRKCamera.openCropCameraController(self, 
		sourceType: UIImagePickerControllerSourceType.camera, 
		cameraDevice: UIImagePickerControllerCameraDevice.front, 
		cropSize: CGSize(width: 300, height: 300), 
		allowResize: false) { (response: SRKCameraResponse) in
		switch response {
		case .cancelled:
			self.btnTakePhoto.setImage(nil, for: UIControlState.normal)
		case .success(let image):
			self.btnTakePhoto.setImage(image.resizeWith(width: 300), 
									for: UIControlState.normal)
		}
	}
}
```

