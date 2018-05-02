Database schema migrations are managed by migration tasks that are defined by `SQLiteUpdateTask` derived classes. You can define an update tasks set:
* By code, typically in `Application#onCreate` method.
* By annotation, in [@BindDataSourceOptions](@BindDataSourceOptions) annotation used in a data source definition.

```java
@BindDataSourceOptions(updateTasks = {
  @BindDataSourceUpdateTask(version = 2, task = PersonUpdateTask.class) 
})
@BindDataSource(daoSet = { DaoPerson.class }, fileName = "app.db")
public interface AppDataSource {

}
```

`@BindDataSourceUpdateTask(version = 2, task = PersonUpdateTask.class) ` will use the class `PersonUpdateTask` to migrate from version **1** to version **2**. Migration tasks support database migration from version n to version n+1. No gap versions are allowed. For this reason, you need only to specify target version, since star version is always defined as `target version - 1`.

```java
public class PersonUpdateTask implements SQLiteUpdateTask {
  @Override
  public void execute(SQLiteDatabase database, int previousVersion, int currentVersion) {
    ...		
  }
}
```