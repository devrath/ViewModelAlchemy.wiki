* The internal working of `viewmodel` involves the use of `ViewModelStore` and the `ViewModelStoreOwner`
* They provide the `viewModelInstance` when needed and manage the lifecycle and data retention

# `ViewModelStore`
* It is a container class in Android that is used to hold and manage the ViewModel instances.
* It is associated with the lifecycle of the UI controller (activity/fragment).
* It is responsible for managing the instance of ViewModel across the configuration change.

### `Steps involved`
* `Creation`
  * A view-model store is created when the corresponding UI-Controller is created.
  * Ex: When the Activity is created, a Corresponding view-model store is created and used to manage the view-models created in the future in this UI controller.
* Lifecycle Association
  * View-Model store is closely tied to the life cycle of the UI controller. 
  * The `ViewModelStore` is created during the `onCreate` of the UI controller and cleared during the `onDestroy` of the UI controller.
* ViewModel Retention
  * View models generated from the `ViewModelStore` are retained across the configuration changes.
  * This ensures that the view model is retained on the configuration change.
* Access
  * We can access the `ViewModelStore` through `ViewModelStoreOwner`.
  * The store owner is typically the UI-controller itself `fragment/activity`.

#### `Using ViewModel store example`
* [Demo](https://github.com/devrath/ViewModelAlchemy/wiki/Code-:-Demo-of-using-ViewModel-Store)

_**We don't need to explicitly create a `view-model-store` or implement `view-model-store-owner`, Instead if we call the `view-model-provider` and the android framework creates it for us.**_

# `ViewModelOwner`
* Actually, `ViewModelOwner` represents the interface that provides access to `ViewModelStore`.
* Typically it is represented by `activity/fragment`.

# `ViewModelStore + ViewModelStoreOwner in combination`
* `ViewModelStore` is a container that stores `view models` and `ViewModelOwner` is an interface that provides access to the `ViewMpdelStore`
* Together, They facilitate the creation, Retention, and access of view-models