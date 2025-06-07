当您使用了**中华田园犬**框架后，您的ViewModel必须要继承`TuDogViewModelBase`类，否则您将无法使用许多特性并且会出现未知的错误。

# TuDogViewModelBase提供的能力

## 页面加载回调
当View被初始化的时候，您可能需要做一些初始化的操作，比如去加载数据等，您可以重写`virtual Task OnLoaded()`方法。

## 页面销毁回调
当View从窗口中移除的时候，您可能需要做一些操作，比如销毁一些数据等，您可以重写`virtual Task OnUnLoaded()`方法。