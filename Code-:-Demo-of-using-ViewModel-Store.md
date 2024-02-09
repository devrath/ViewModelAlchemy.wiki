We are creating `ViewModelStore` and `ViewModelStoreOwner` explicitly.

You don’t need to manually create a `ViewModelStore` or implement the `ViewModelStoreOwner` interface. The Android framework provides this for you automatically when you use `ViewModelProvider`.


**Activity.kt**
```kotlin
class ViewModelStoreActivity : AppCompatActivity() {
    override lateinit var viewModelStore: ViewModelStore

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.view_model_store_activity)

        // Create ViewModelStore associated with this Activity.
        viewModelStore = ViewModelStore()

        // Access the ViewModelStoreOwner, which is this Activity.
        val viewModelStoreOwner: ViewModelStoreOwner = this

        // Now you can use the viewModelStore to create and retrieve ViewModels.
        val myViewModel = ViewModelProvider(viewModelStoreOwner)[ViewModelStoreVM::class.java]

        Log.d("VM", "OnCreate function of Activity is triggered")
    }

    override fun onDestroy() {
        super.onDestroy()

        Log.d("VM", "OnDestroy function of Activity is triggered")
        // Clear the ViewModelStore when the Activity is destroyed.
        viewModelStore.clear()
        
    }
}
```

**ViewModel.kt**
```kotlin
class ViewModelStoreVM : ViewModel() {
    override fun onCleared() {
        super.onCleared()
        Log.d("Superman", "OnCleared of ViewModel function is triggered")
    }
}
```