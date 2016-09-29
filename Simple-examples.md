Consider the follow java class definition:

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
## XML and JSON format
The annotation @BindType allow to persist the class User in the follow xml format

```xml
<?xml version="1.0" encoding="utf-8"?>
<user>
    <email>dummy@test.org</email>
    <name>Tonj</name>
    <surname>Manero</surname>
    <username>1234</username>
</user>
```

And in the follow json format

```json
{
    "email": "dummy@test.org",
    "name": "Tonj",
    "surname": "Manero",
    "username": "1234
}
```

# Persistence with SQLite
There are many ORM or ORM-light libraries. But i need a *really* simple method to work with SQLite. So if you define the follow interfaces:

```java
@BindDao(User.class)
public interface DaoUser {

    @BindSelect(where =" id = ${id}")
    List<User> selectById(long id);

    @BindUpdate(where=" id = ${bean.id}")
    boolean updateById(User bean);

    @BindInsert
    void insert(User bean);
}
```

```java
@BindDataSource(value={DaoUser.class}, fileName = "dummy", version = 1)
public interface DummyDataSource {
}
```

The Kripton Annotation Processor will generate for you necessary code to create a SQLite database and all the necessary code to store and retrieve User entity from/to database.

```java
public class BindDummyDataSource extends AbstractDataSource implements BindDummyDaoFactory {
  private static BindDummyDataSource instance;

  public static final String name = "dummy";

  public static final int version = 1;

  protected BindDaoUser daoUser = new BindDaoUser(this);

  protected BindDummyDataSource(Context context) {
    super(context, name, null, version);
  }

  @Override
  public BindDaoUser getDaoUser() {
    return daoUser;
  }

  public synchronized void execute(Transaction transaction) {
    SQLiteDatabase connection=openDatabase();
    try {
      connection.beginTransaction();
      if (transaction!=null && transaction.onExecute(this)) {
        connection.setTransactionSuccessful();
      }
    } finally {
      connection.endTransaction();
      close();
    }
  }

  public static BindDummyDataSource instance() {
    if (instance==null) {
      instance=new BindDummyDataSource(KriptonLibrary.context());
    }
    return instance;
  }

  @Override
  public void onCreate(SQLiteDatabase database) {
    // generate tables
    Logger.info("DDL: %s",com.abubusoft.whisper.client.entities.UserTable.CREATE_TABLE_SQL);
    database.execSQL(com.abubusoft.whisper.client.entities.UserTable.CREATE_TABLE_SQL);
  }

  @Override
  public void onUpgrade(SQLiteDatabase database, int oldVersion, int newVersion) {
    // drop tables
    Logger.info("DDL: %s",com.abubusoft.whisper.client.entities.UserTable.DROP_TABLE_SQL);
    database.execSQL(com.abubusoft.whisper.client.entities.UserTable.DROP_TABLE_SQL);

    // generate tables
    Logger.info("DDL: %s",com.abubusoft.whisper.client.entities.UserTable.CREATE_TABLE_SQL);
    database.execSQL(com.abubusoft.whisper.client.entities.UserTable.CREATE_TABLE_SQL);
  }

  public interface Transaction extends AbstractTransaction<BindDummyDaoFactory> {
  }
}
```

And

```java
public class BindDaoUser extends DaoBase implements DaoUser {
  public BindDaoUser(BindDummyDataSource dataSet) {
    super(dataSet);
  }

  @Override
  public List<User> selectById(long id) {
    // build where condition
    String[] args={String.valueOf(id)};

    Logger.info(StringUtil.formatSQL("SELECT id, email, name, surname, username FROM user WHERE  id = '%s'"),(Object[])args);
    Cursor cursor = database().rawQuery("SELECT id, email, name, surname, username FROM user WHERE  id = ?", args);
    Logger.info("Rows found: %s",cursor.getCount());

    LinkedList<User> resultList=new LinkedList<User>();
    User resultBean=null;

    if (cursor.moveToFirst()) {

      int index0=cursor.getColumnIndex("id");
      int index1=cursor.getColumnIndex("email");
      int index2=cursor.getColumnIndex("name");
      int index3=cursor.getColumnIndex("surname");
      int index4=cursor.getColumnIndex("username");

      do
       {
        resultBean=new User();

        if (!cursor.isNull(index0)) { resultBean.id=cursor.getLong(index0); }
        if (!cursor.isNull(index1)) { resultBean.email=cursor.getString(index1); }
        if (!cursor.isNull(index2)) { resultBean.name=cursor.getString(index2); }
        if (!cursor.isNull(index3)) { resultBean.surname=cursor.getString(index3); }
        if (!cursor.isNull(index4)) { resultBean.username=cursor.getString(index4); }

        resultList.add(resultBean);
      } while (cursor.moveToNext());
    }
    cursor.close();

    return resultList;
  }

  @Override
  public boolean updateById(User bean) {
    ContentValues contentValues=contentValues();
    contentValues.clear();

    if (bean.email!=null) {
      contentValues.put("email", bean.email);
    } else {
      contentValues.putNull("email");
    }

    if (bean.name!=null) {
      contentValues.put("name", bean.name);
    } else {
      contentValues.putNull("name");
    }

    if (bean.surname!=null) {
      contentValues.put("surname", bean.surname);
    } else {
      contentValues.putNull("surname");
    }

    if (bean.username!=null) {
      contentValues.put("username", bean.username);
    } else {
      contentValues.putNull("username");
    }

    String[] whereConditions={String.valueOf(bean.id)};

    Logger.info(StringUtil.formatSQL("UPDATE user SET email='"+StringUtil.checkSize(contentValues.get("email"))+"', name='"+StringUtil.checkSize(contentValues.get("name"))+"', surname='"+StringUtil.checkSize(contentValues.get("surname"))+"', username='"+StringUtil.checkSize(contentValues.get("username"))+"' WHERE  id = %s"), (Object[])whereConditions);
    int result = database().update("user", contentValues, " id = ?", whereConditions);
    return result!=0;
  }

  /**
   * <p>Insert query:</p>
   * <pre>INSERT INTO user (email, name, surname, username) VALUES (${bean.email}, ${bean.name}, ${bean.surname}, ${bean.username})</pre>
   * <p><code>bean.id</code> is automatically updated because it is the primary key</p>
   *
   * @param bean
   * 	used as updated field and in where condition
   */
  @Override
  public void insert(User bean) {
    ContentValues contentValues=contentValues();
    contentValues.clear();

    if (bean.email!=null) {
      contentValues.put("email", bean.email);
    } else {
      contentValues.putNull("email");
    }

    if (bean.name!=null) {
      contentValues.put("name", bean.name);
    } else {
      contentValues.putNull("name");
    }

    if (bean.surname!=null) {
      contentValues.put("surname", bean.surname);
    } else {
      contentValues.putNull("surname");
    }

    if (bean.username!=null) {
      contentValues.put("username", bean.username);
    } else {
      contentValues.putNull("username");
    }


    Logger.info(StringUtil.formatSQL("SQL: INSERT INTO user (email, name, surname, username) VALUES ('"+StringUtil.checkSize(contentValues.get("email"))+"', '"+StringUtil.checkSize(contentValues.get("name"))+"', '"+StringUtil.checkSize(contentValues.get("surname"))+"', '"+StringUtil.checkSize(contentValues.get("username"))+"')"));
    long result = database().insert("user", null, contentValues);
    bean.id=result;
  }
}
```java