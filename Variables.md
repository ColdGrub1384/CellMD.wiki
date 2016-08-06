#CellMD variables#

This variable contain all commands, by default: `killall SpringBoard` and `uicache`

```swift
    var commands = ["killall SpringBoard","uicache"]
```

This variable contain all history
```swift
    var history: [String] = []
```

#CellMD outlets#

This is the switch to enable or disable dark mode.
```swift
   @IBOutlet weak var Dark: UISwitch!
```

This is the label with string `"Dark mode"`.
```swift
   @IBOutlet weak var darklabel: UILabel!
```

The view containing `darklabel`, `Dark` and `button`.
```swift
   @IBOutlet weak var switchview: UIView!
```

This is a hidden button to backup blue color.
```swift
   @IBOutlet weak var button: UIButton!
```

This is a `UITextView` with the reponse of commands.
```swift
   @IBOutlet weak var logtext: UITextView!
```

This is the `UITextField` to run commands.
```swift
   @IBOutlet weak var quickcmd: UITextField!
```