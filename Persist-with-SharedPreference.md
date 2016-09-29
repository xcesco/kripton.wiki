If we decorate User class with @BindSharedPreference, we can obtain the following class from annotatio processor to support persistence of User entities in the a shared preference.

```java
public class BindUserSharedPreference extends AbstractSharedPreference {
  private static BindUserConfig instance;

  private final UserConfig defaultBean;

  private BindUserSharedPreference () {
    // no name specified, using default shared preferences
    prefs=PreferenceManager.getDefaultSharedPreferences(KriptonLibrary.context());
    defaultBean=new UserConfig();
  }

  public BindEditor edit() {
    return new BindEditor();
  }

  public void reset() {
    UserConfig bean=new UserConfig();
    write(bean);
  }

  public UserConfig read() {
    UserConfig bean=new UserConfig();
    bean.id=prefs.getLong("id",bean.id);
    bean.email=prefs.getString("email", bean.email);
    bean.name=prefs.getString("name", bean.name);
    bean.surname=prefs.getString("surname", bean.surname);
    bean.username=prefs.getString("username", bean.username);

    return bean;
  }

  public void write(UserConfig bean) {
    SharedPreferences.Editor editor=prefs.edit();
    editor.putLong("id", bean.id);
    editor.putString("email", bean.email);
    editor.putString("name", bean.name);
    editor.putString("surname", bean.surname);
    editor.putString("username", bean.username);

    editor.commit();
  }

  public long id() {
    return prefs.getLong("id",defaultBean.id);
  }

  public String email() {
    return prefs.getString("email", defaultBean.email);
  }

  public String name() {
    return prefs.getString("name", defaultBean.name);
  }

  public String surname() {
    return prefs.getString("surname", defaultBean.surname);
  }

  public String username() {
    return prefs.getString("username", defaultBean.username);
  }

  /**
   *
   * instance
   */
  public static BindUserConfig instance() {
    if (instance==null) {
      instance=new BindUserConfig();
    }
    return instance;
  }

  public class BindEditor extends AbstractEditor {
    private BindEditor() {
    }

    public BindEditor putId(long value) {
      editor.putLong("id", value);
      return this;
    }

    public BindEditor putEmail(String value) {
      editor.putString("email", value);
      return this;
    }

    public BindEditor putName(String value) {
      editor.putString("name", value);
      return this;
    }

    public BindEditor putSurname(String value) {
      editor.putString("surname", value);
      return this;
    }

    public BindEditor putUsername(String value) {
      editor.putString("username", value);
      return this;
    }
  }
}
```