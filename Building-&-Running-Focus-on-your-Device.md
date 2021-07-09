> 🚨 The information in this wiki page is not up to date anymore.

💡 *Note: In order to run Focus on your device, your email must be added to the Mozilla organization so you have code signing privileges. This is something we can hopefully get around in the future.*

## Getting Focus Running on your Device

1. Click on the project file, and select the General tab
2. Enable "Automatically Manage Signing"
3. Select your email under the "Team" drop down (if it doesn't appear, press "Add account" and enter your credentials)
4. Select "ContentBlocker" from the targets drop down in the top left of the pane (should currently say "Blockzilla")
5. Repeat steps 1-3
6. Select "ShareExtension" from the targets drop down in the top left of the pane
7. Repeat steps 1-3
8. Select "Build Settings" 
9. Search for "Code signing"
10. Change every value that has "iOS Distribution" to "iOS Developer"
11. Compile the project 🎉

## Other Helpful Notes
This process is quite a pain to do every time you want to run on device, but it's also imperative we do **not** push these changes to Github. Because of this, I recommend you simply stash these changes before making any changes on your branch. You can do so with the following command in the focus-ios directory: 

``` git stash save "runFocus"```

 and any time you want to test on device in the future, simply run:

 ``` git stash apply ```

💡 *Keep in mind this will only work if you don't stash any changes in between these commands. If you are regularly using git stash, you may find it useful to use* ```git stash list``` *followed by* ```git stash apply stash@{stashNumberOfRunFocus}```


## Questions or Issues? 🤔
Feel free to reach out to **sblatz** on Slack or Github!