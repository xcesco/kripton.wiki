About Architecture Components, Live Data and View Model you will find tons of documentation and tutorials. A good place to start is always the [official documentation](https://developer.android.com/topic/libraries/architecture/).

Kripton since version 4, can generate live data and so it can be used with the other architectural components. If you want to generate a live data from a DAO simple define a method returning `LiveData` type.

```java
@BindDao(Person.class)
public interface DaoPerson0 {
  @BindSqlSelect(where="name=${name}")
  LiveData<List<Person>> select(String name);
	
  @BindSqlInsert
  void insert(Person bean);
	
  @BindSqlUpdate(where ="id=${bean.id}")
  void update(Person bean);	
}
```

And its usage:

```java
LiveData<List<Person>> liveData = ds.getDaoPerson0().select("Manero");
liveData.observeForever(new Observer<List<Person>>() {
			
  @Override
  public void onChanged(List<Person> t) {
    System.out.println("*********** "+t.size());				
  }
});
```

Kripton, at compile time, will generate all necessary code to manage live data. Note that there is a default executor thread pool to manage async task for live data. If you want to override this behaviour, at application startup, you can setup your executor using the right `init` method.

```java
KriptonLibrary.init(contextValue, executorService);
```