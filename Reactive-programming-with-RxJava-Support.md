Reactive programming is one of trend of this moment. If you want to get more information about it just visit the following site:

[RxJava](https://github.com/ReactiveX/RxJava)
[Vogella tutorial](http://www.vogella.com/tutorials/RxJava/article.html)

The main scope of Rx library is simplify asynchronous tasks. In Android platform development, Rx library is a valid replacement of AsynchTask.

Kripton library contains suppports AsyncTask and Rx too. When you want to enable Rx supports in SQLite you have to:

* add in gradle configuration Rx library references:
```
dependencies {
 implementation 'io.reactivex.rxjava2:rxjava:2.1.5'
 implementation 'io.reactivex.rxjava2:rxandroid:2.0.1'
}
```
* enable in data source generation with attribute `rx=true` in `@BindDataSource`.

```
@BindDataSource(daoSet = {ContactDao.class}, fileName = "contact.db", rx = true)
public interface ContactDataSource {
}
```

## And now?
Once Rx Kripton support is enabled, when a datasource is generated, 



