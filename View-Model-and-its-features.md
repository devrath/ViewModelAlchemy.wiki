## `About View-Model`
In Android development, a ViewModel is a part of the Android Architecture Components that is designed to store and manage UI-related data in a lifecycle-conscious way. ViewModels are primarily used to handle the communication between the UI (User Interface) components, such as activities or fragments, and the underlying data sources, like databases or repositories.

## `Features offered by view-model`

1. **Lifecycle Awareness:**
   ViewModels are designed to be lifecycle-aware, meaning they are associated with a specific lifecycle (usually that of an activity or fragment). This awareness allows ViewModels to survive configuration changes (like screen rotations) and helps prevent memory leaks by automatically cleaning up resources when the associated UI component is destroyed.

2. **Creation and Retention:**
   ViewModels are typically created using a ViewModelFactory and are retained as long as their associated UI component is alive. The first time a ViewModel is requested, it is created. Subsequent requests for the same ViewModel return the existing instance, ensuring data consistency and avoiding unnecessary resource recreation.

3. **Communication with UI:**
   ViewModels expose data to the UI components through LiveData or other observable patterns. LiveData is an observable data holder class that allows UI components to subscribe to changes in the underlying data. When the data in the ViewModel is updated, it automatically notifies the UI, and the UI can react accordingly.

4. **Separation of Concerns:**
   ViewModels help separate the UI-related logic from the UI components themselves. This follows the MVVM (Model-View-ViewModel) architectural pattern, where the ViewModel serves as an intermediary between the UI and the underlying data. This separation makes the code more modular, maintainable, and testable.

5. **Persistence and Caching:**
   ViewModels can be used to cache and manage data, reducing the need to repeatedly fetch data from the underlying data sources. This can lead to improved performance and a better user experience, especially in scenarios where the same data is used across multiple UI components or screens.

6. **No Direct Reference to UI:**
   A crucial aspect of ViewModels is that they should not hold direct references to UI components, such as activities or fragments. This helps avoid memory leaks, as the ViewModel is independent of the specific instances of UI components.