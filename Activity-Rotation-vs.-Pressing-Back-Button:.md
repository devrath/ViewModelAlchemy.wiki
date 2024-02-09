## `Activity Rotation`
* When the activity is rotated the activity is destroyed and recreated.
* During this process the `ViewModelStore` survives the destruction cycle.
* When the new activity is created, It uses the existing `VidelModelStore`

## `Pressing Back Button`
* When you press the back button the UI-Controller invokes `finish()`
* Due to this the `ViewModelStore` is also destroyed
* When you navigate to this activity again, It will be recreated.
