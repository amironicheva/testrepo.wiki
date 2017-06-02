# gow.sdk.ios.native

### Step 1

Add ```gow.framework``` to ```Embedded Binaries``` XCODE section of your project. 

### Step 2
Add ```GWGameKey``` parameter to ```info.plist``` and specify your [game key](http://www.gameofwhales.com/#/documentation/game).
 

## SWIFT

### Step 3
Call a method ```launchWithOptions``` when you launch your game.

```swift
import gow
...

func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool
{
 ...
 GWManager.shared().launch(options: launchOptions)
```

## Special Offers

### Step 4

If you want to use [special offers](http://www.gameofwhales.com/#/documentation/so), you need to release some methods of ```GWManagerDelegate``` protocol and call ```GWManager.shared().add``` method.

```swift
class ViewController: UIViewController, GWManagerDelegate
...
     override func viewDidLoad() {
        super.viewDidLoad()
        
        GWManager.shared().add(self)
...
   
   
     override func viewDidDisappear(_ animated: Bool) {
     
        //remove self from delegates
        GWManager.shared().remove(self)

```
