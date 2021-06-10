### Activity
```
fun Activity.hideKeyboard(mView: View? = null) {
    val imm = this.getSystemService(Context.INPUT_METHOD_SERVICE) as InputMethodManager
    var view: View? = mView ?: this.currentFocus
    if (view == null) {
        view = this.findViewById<View>(android.R.id.content)?.rootView
    }
    if (view == null) {
        view = View(this)
    }
    imm.hideSoftInputFromWindow(view.windowToken, 0)
    view.clearFocus()
}
```
### Context
```
@Suppress("DEPRECATION")
fun Context.getDeviceIp(): String {
    val wm = this.getSystemService(Context.WIFI_SERVICE) as WifiManager
    return Formatter.formatIpAddress(wm.connectionInfo.ipAddress)
}
```

```
@SuppressLint("HardwareIds")
fun Context.getDeviceId(): String {
    return Settings.Secure.getString(contentResolver, "android_id")
}
```

```
private val outValue by lazy { TypedValue() }

fun Context.selectableItemBackgroundResId(): Int {
    theme.resolveAttribute(android.R.attr.selectableItemBackground, outValue, true)
    return outValue.resourceId
}
```

```
fun Context.isWriteExternalStoragePermissionGranted(): Boolean {
    return getNotGrantedPermissions(listOf(Manifest.permission.WRITE_EXTERNAL_STORAGE)).isEmpty()
}
```

```
fun Context.getNotGrantedPermissions(neededPermissions: Collection<String>): List<String> {
    if (Build.VERSION.SDK_INT < Build.VERSION_CODES.M) {
        return emptyList()
    }
    return neededPermissions.filter { this.checkSelfPermission(it) != PackageManager.PERMISSION_GRANTED }
}
```

```
fun Context.restartApp() {
    val packageManager = packageManager
    val intent = packageManager.getLaunchIntentForPackage(packageName)
    intent?.component?.let { componentName ->
        val mainIntent = Intent.makeRestartActivityTask(componentName)
        this.startActivity(mainIntent)
        exitProcess(0)
    }
}
```

```
fun Context.openAnotherApp(packageName: String, tag: String = "openAnotherApp()") {
    packageManager.getLaunchIntentForPackage(packageName.trim())?.let { launchIntent ->
        try {
            startActivity(launchIntent)
        } catch (e: Exception) {
            Kex.loggE(tag, "exception: ${e.message}", e)
        }
    }.logIfNull("launch intent null!", tag)
}
```

```
fun Context.getApplicationName(packageName: String = this.packageName, tag: String = "getApplicationName(): "): String {
    val pm = applicationContext.packageManager
    val applicationInfo: ApplicationInfo? = try {
        pm.getApplicationInfo(packageName, 0)
    } catch (e: PackageManager.NameNotFoundException) {
        Kex.loggE("package manager null", tag, e)
        null
    }
    return applicationInfo?.let {
        pm.getApplicationLabel(applicationInfo) as String
    }.orIfNull {
        "(unknown)"
    }
}
```

```
fun Context.getAppVersion(packageName: String, withHash: Boolean = false): String? {
    return packageManager?.getPackageInfo(packageName, 0)?.versionName.let {
        if (withHash) {
            it
        } else {
            it?.split(".")?.dropLast(1)?.joinToString(".")
        }
    }
}
```

```
fun Context.getAppInfo(packageName: String = this.packageName, withHash: Boolean = true): String {
    return "${getApplicationName(packageName)} v${getAppVersion(packageName, withHash = withHash)}"
}
```

### EditText
```
fun EditText.showKeyboard() {
    val imm = this.context.getSystemService(Context.INPUT_METHOD_SERVICE) as InputMethodManager
    imm.showSoftInput(this, InputMethodManager.SHOW_FORCED)
}
```
```
fun EditText.disable() {
    enable(false)
}
```
```
fun EditText.enable() {
    enable(true)
}
```
```
fun EditText.enable(enabled: Boolean) {
    isFocusable = enabled
    isEnabled = enabled
    isFocusableInTouchMode = enabled
    isCursorVisible = enabled
    isClickable = enabled
    isActivated = enabled
    isCursorVisible = enabled
    setSelectAllOnFocus(enabled)
    setTextIsSelectable(enabled)
}
```
### Fragment
```
fun <T : ViewModel> Fragment.provideViewModel(clazz: Class<T>): T {
    return ViewModelProvider(this).get(clazz)
}
```

```
fun <T> Fragment.wakeUpLiveData(liveData: LiveData<T>) {
    liveData.activate(viewLifecycleOwner)
}
```

```
fun <T> Fragment.wakeUpLiveData(listOfLD: List<LiveData<T>>) {
    listOfLD.forEach(::wakeUpLiveData)
}
```

### LiveData
```
fun MutableLiveData<Boolean>.revert() {
    try {
        value?.let {
            value = !it
        }
    } catch (e: IllegalStateException) {
        Kex.loggE("KEXception: posting value in background thread!", "revert()", e)
        revertAsync()
    }
}
```
```
fun MutableLiveData<Boolean>.revertAsync() {
    value?.let {
        postValue(!it)
    }
}
```
```
inline fun <X, Y> LiveData<X>.mutableSwitchMap(
    crossinline transform: (X) -> LiveData<Y>
): MutableLiveData<Y> = this.switchMap(transform) as MutableLiveData<Y>
```
```
fun <T> LiveData<T>.activate(viewLifecycleOwner: LifecycleOwner) {
    this.observe(viewLifecycleOwner, {})
}
```

### View
```
fun View.setVisible(visibility: Boolean = true) {
    this.visibility = if (visibility) View.VISIBLE else View.GONE
}
```
```
fun View.setVisibleGone(isGone: Boolean = true) {
    setVisible(!isGone)
}
```
```
fun View.setInvisible(invisible: Boolean = true) {
    visibility = if (invisible) View.INVISIBLE else View.VISIBLE
}
```

### ViewModel
```
fun ViewModel.launchUITryCatch(
    start: CoroutineStart = CoroutineStart.DEFAULT,
    catchBlock: ((Throwable) -> Unit)? = null,
    tryBlock: suspend CoroutineScope.() -> Unit
) {
    try {
        viewModelScope.launch(viewModelScope.coroutineContext, start, tryBlock)
    } catch (e: Throwable) {
        Kex.loggE(message = e.getNameAndMessage(), "launchUITryCatch", e)
        catchBlock?.invoke(e)
    }
}
```
```
fun ViewModel.launchAsyncTryCatch(
    dispatcher: CoroutineDispatcher = Dispatchers.IO,
    start: CoroutineStart = CoroutineStart.DEFAULT,
    catchBlock: ((Throwable) -> Unit)? = null,
    tryBlock: suspend CoroutineScope.() -> Unit
) {
    try {
        launchAsync(dispatcher, start, tryBlock)
    } catch (e: Throwable) {
        Kex.loggE(message = e.getNameAndMessage(), "launchAsyncTryCatch", e)
        catchBlock?.invoke(e)
    }
}
```
```
fun ViewModel.launchAsync(
    dispatcher: CoroutineDispatcher = Dispatchers.IO,
    start: CoroutineStart = CoroutineStart.DEFAULT,
    block: suspend CoroutineScope.() -> Unit
) {
    viewModelScope.launch(viewModelScope.coroutineContext + dispatcher, start, block)
}
```
```
inline fun <reified T> ViewModel.asyncLiveData(
    dispatcher: CoroutineDispatcher = Dispatchers.IO,
    noinline block: suspend LiveDataScope<T>.() -> Unit
) = liveData(context = viewModelScope.coroutineContext + dispatcher, block = block)
```
```
fun <T> ViewModel.asyncTryCatchLiveData(
    dispatcher: CoroutineDispatcher = Dispatchers.IO,
    catchBlock: ((Throwable) -> Unit)? = null,
    tryBlock: suspend () -> T
) = liveData(context = viewModelScope.coroutineContext + dispatcher) {
    try {
        emit(tryBlock())
    } catch (e: Throwable) {
        Kex.loggE(message = e.getNameAndMessage(), "asyncTryCatchLiveData", e)
        catchBlock?.invoke(e)
    }
}
```
```
fun <T> ViewModel.asyncTryCatchMutableLiveData(
    dispatcher: CoroutineDispatcher = Dispatchers.IO,
    catchBlock: ((Throwable) -> Unit)? = null,
    tryBlock: suspend () -> T
) = liveData(context = viewModelScope.coroutineContext + dispatcher) {
    try {
        emit(tryBlock())
    } catch (e: Throwable) {
        Kex.loggE(message = e.getNameAndMessage(), "asyncTryCatchLiveData", e)
        catchBlock?.invoke(e)
    }
} as MutableLiveData<T>
```