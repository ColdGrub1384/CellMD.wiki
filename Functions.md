#CellMD actions#

This is the `UIBarButtonItem` to add a command
```swift
    @IBAction func add(sender: AnyObject) {
         let alert = UIAlertController(title: "Add command", message: "Please type your command in the text field", preferredStyle: .Alert)
        alert.addTextFieldWithConfigurationHandler { (UITextField) in
            UITextField.placeholder = "Command to add"
        }
        
        let textfield = alert.textFields![0]
        
        let action = UIAlertAction(title: "Add", style: .Default) { (UIAlertAction) in
            self.commands.append(textfield.text!)
            self.tableView.reloadData()
            let commandssaved = NSUserDefaults.standardUserDefaults()
            commandssaved.setValue(self.commands, forKey: "commands")
            commandssaved.synchronize()
        }
        
        alert.addAction(action)
        self.presentViewController(alert, animated: true, completion: nil)
        
    }
```

This is the `UISwitch` to switch in dark mode
```swift    
   @IBAction func DarkVoid(sender: AnyObject) {
        var darksaved = NSUserDefaults.standardUserDefaults()
        if Dark.on == true {
            self.view.backgroundColor = .blackColor()
            darklabel.textColor = .whiteColor()
            switchview.backgroundColor = .blackColor()
            logtext.backgroundColor = .blackColor()
            logtext.textColor = .whiteColor()
            self.navigationController?.navigationBar.tintColor = .blackColor()
            self.tableView.reloadData()
            darksaved.setValue(Dark.on, forKey: "Dark")
            darksaved.synchronize()
        }else {
            self.view.backgroundColor = .whiteColor()
            darklabel.textColor = .blackColor()
            switchview.backgroundColor = .whiteColor()
            logtext.backgroundColor = .whiteColor()
            logtext.textColor = .blackColor()
            self.navigationController?.navigationBar.tintColor = button.currentTitleColor
            self.tableView.reloadData()
            darksaved.setValue(Dark.on, forKey: "Dark")
            darksaved.synchronize()
        }
    }
```

This is the `UIBarButtonItem` to clear log
```swift
    @IBAction func clear(sender: AnyObject) {
        logtext.text = ""
    }
```

This is the UIButton to send the command in `quickcmd.text`
```swift
    @IBAction func sendcommand(sender: AnyObject) {
        
        if quickcmd.text == "clear" || quickcmd.text == "clear;" {
            history.append(quickcmd.text!)
            var historysaved = NSUserDefaults.standardUserDefaults()
            historysaved.setValue(history, forKey: "History")
            historysaved.synchronize()
            logtext.text = ""
        }else {
        
            let fp = popen(quickcmd.text!, "r")
            var buf = Array<CChar>(count: 128, repeatedValue: 0)
        
            while fgets(&buf, CInt(buf.count), fp) != nil,
                let str = String.fromCString(buf) {
                   logtext.text = logtext.text+str
            }
            
            history.append(quickcmd.text!)
            var historysaved = NSUserDefaults.standardUserDefaults()
            historysaved.setValue(history, forKey: "History")
            historysaved.synchronize()
        }
        
        quickcmd.text = ""
        quickcmd.resignFirstResponder()
    }
```

This is the `UIBarButtonItem` to paste a command in `quickcmd`
```swift
    @IBAction func pastecmd(sender: AnyObject) {
        quickcmd.text = UIPasteboard.generalPasteboard().string
    }
```
This is the `UIBarButtonItem` to close the app
```swift
    @IBAction func close(sender: AnyObject) {
        system("killall CellMD")
    }
```

This is the `UIBarButtonItem` to edit the order, delete and edit the `UITableViewCell`s
```swift
   @IBAction func reorder(sender: AnyObject) {
        if tableView.editing == true {
            tableView.setEditing(false, animated: true)
        }else {
            tableView.setEditing(true, animated: true)
        }
    }
```

This is the `UIBarButtonItem` to empty the history or cells
```swift
    @IBAction func trash(sender: AnyObject) {
        let alert = UIAlertController(title: "Remove", message: "Remove, history or all commands?", preferredStyle: .Alert)
        alert.addAction(UIAlertAction(title: "Cancel", style: .Default, handler: nil))
        
        let rmhistory = UIAlertAction(title: "History", style: .Default) { (UIAlertAction) in
            self.history = []
            let historysaved = NSUserDefaults.standardUserDefaults()
            historysaved.setValue(self.history, forKey: "History")
            historysaved.synchronize()
        }
        
        let rmcells = UIAlertAction(title: "All commands", style: .Default) { (UIAlertAction) in
            self.commands = []
            self.tableView.reloadData()
            let commandssaved = NSUserDefaults.standardUserDefaults()
            commandssaved.setValue(self.commands, forKey: "commands")
            commandssaved.synchronize()
            
        }
        
        alert.addAction(rmhistory)
        alert.addAction(rmcells)
        
        self.presentViewController(alert, animated: true, completion: nil)
        
    }
```