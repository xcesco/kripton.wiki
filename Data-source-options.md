Datasource behaviours can be modified by data source options. When data-source is created, usually at application startup, it is possible to define some features: 
* if data-source it is in-memory
* if DDL log is enabled
* the populator launched when the database is created
* the migration-version tasks
* error handler
* database lifecycle handler
* cursor factory

It is possible to define these options in two ways:

1. Specifying options with an instance of `DataSourceOptions` and using it with build method of generated data source.

```
DataSourceOptions.Builder optionsBuilder=DataSourceOptions.builder();			
  optionsBuilder.inMemory(false);
  optionsBuilder.databaseLifecycleHandler(new DatabaseLifecycleHandler() {
			
  @Override
  public void onUpdate(SQLiteDatabase database, int oldVersion, int newVersion, boolean upgrade) {
    Logger.info("databaseLifecycleHandler - onUpdate");
  }

  @Override
  public void onCreate(SQLiteDatabase database) {
    Logger.info("databaseLifecycleHandler - onCreate "+database.getVersion());
    ...
  }

  @Override
  public void onConfigure(SQLiteDatabase database) {
   Logger.info("databaseLifecycleHandler - onConfigure");
    ...
  }
});
optionsBuilder.addUpdateTask(1, new SQLiteUpdateTask() {
  @Override
  public void execute(SQLiteDatabase database, int previousVersion, int currentVersion) {
    ...
  }
});

// create data source		
BindAppWithConfigDataSource ds=BindAppWithConfigDataSource.build(optionsBuilder.build());
```

2. Using the [@BindDataSourceOptions](@BindDataSourceOptions) directly to data source definition.

```
@BindDataSourceOptions(logEnabled = true, populator = PersonPopulator.class, cursorFactory = PersonCursorFactory.class, databaseLifecycleHandler = PersonLifecycleHandler.class, updateTasks = {
 		@BindDataSourceUpdateTask(version = 2, task = PersonUpdateTask.class) })
  @BindDataSource(daoSet = { DaoPerson.class }, fileName = "app.db")
  public interface AppWithConfigDataSource {
 
}
```