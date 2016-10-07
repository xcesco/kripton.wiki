
# Persist with SQLite
There are many ORM or ORM-light libraries. But i need a *really* simple method to work with SQLite. To work with SQLite means that you need to define the database and methods, grouped by DAO to work with bean types supported. 

Kritpon uses an annotation processor to generate boilerplate code necessary to interact with SQLite database.

The bean to persist with SQLite database is defined in this manner:

```java
@BindType
public class User  {
    public long id;
    public String email;
    public String name;
    public String surname;
    public String username;
}
```

The SQLite data source definition is done a simple interface like:

```java
@BindDataSource(fileName = "security.db" , value={DaoUser.class})
public interface SecurityDataSource {

}
```

In the datasource definition there is a DAO definition named DaoUser. This DAO have to define methods to do CRUD operations: read, write, insert and update a bean in the SQLite database. 

```java
@BindDao(User.class)
public interface DaoUser {
	@BindInsert
	public long insert(User bean);
	
	@BindUpdate
	public long update(User bean);
	
	@BindDelete(where="id=${id}")
	public long delete(long id);
	
	@BindSelect(where="id=${id}")
	public User selectById(long id);
	
	@BindSelect(where =" name=${name}")
	public List<User> selectById(String name);
}
```

The Kripton Annotation Processor will generate for us classes `BindDaoUsercode` and `BindSecurityDataSource` to work with SQLite database. In this way, after run annotation processor to generate classes associated to data source and dao, to work with database we will use this code:

```java
final User user=new User();
...
BindSecurityDataSource dataSource=BindSecurityDataSource.instance();
dataSource.getDaoUser().insert(user);		
```

Or, if you need to work with transaction:

```java
final User user=new User();
		
BindSecurityDataSource dataSource=BindSecurityDataSource.instance();		
dataSource.execute(new Transaction() {			
  @Override
  public boolean onExecute(BindSecurityDaoFactory daoFactory) {
    daoFactory.getDaoUser().insert(user);
    return true;
  }
			
  @Override
  public void onError(Throwable e) {
  }
});
```