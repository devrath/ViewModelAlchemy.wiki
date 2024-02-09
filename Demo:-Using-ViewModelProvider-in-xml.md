**Activity**
```kotlin
class ViewModelProviderActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.view_model_provider_activity)
        Log.d("Superman", "OnCreate function of Activity is triggered")

        // Use the ViewModelProvider with this Activity.
        val myViewModel = ViewModelProvider(this)[ViewModelProviderVM::class.java]

        // Access the viewModel method
        myViewModel.demo()
    }

    override fun onDestroy() {
        super.onDestroy()
        Log.d("Superman", "OnDestroy function of Activity is triggered")
        // Clear the ViewModelStore when the Activity is destroyed.
    }
}
```
**ViewModel**
```kotlin
class ViewModelProviderVM : ViewModel() {

    fun demo() {
        Log.d("Superman", "Demo is running")
    }

    override fun onCleared() {
        super.onCleared()
        Log.d("Superman", "OnCleared of ViewModel function is triggered")
    }

}
```