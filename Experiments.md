> Note that this documentation should be moved to https://experimenter.info/ios-preview-testing/

## Pointing a local Focus iOS build to the Nimbus stage server

Since we will be using the stage server, we want Focus to look for experiments there. You can do that on a local build, which you can get running by following the [instructions on the focus-ios repository](TODO).

Once you have a local build and you can run it in either the Simulator or on a real device, you should update the project's `Info.plist` file to and make sure it has the following settings:

 - `NimbusServerURL` → `https://settings.stage.mozaws.net/v1/`
 - `NimbusAppName` → `focus_ios`
 - `NimbusAppChannel` → `release`

At this point when you start Focus, it will connect to the Nimbus staging server and fetch experiments from it.

## Accessing the Secret Menu

