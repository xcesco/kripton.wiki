This annotation allow to customize binding from Java bean's field to SQLite table's columns.
### Attributes

 * **enabled**: if `false` means that associated field is not binded to SQLite database table. Default value is `true`.
 * **value**: name of the column. If not present, the column name is same of field. It must be specified in java style naming conventions.
 * **nullable**: if `true`, column can be set to `null`. Default value is `true`.
 * **foreignKey**: link to entity/class linked by this field if it is a foreign key. It can be used only on long/Long column type.
 * **columnType**: specifty if column is a **PRIMARY_KEY**, **UNIQUE**, or **STANDARD**. Default value is **STANDARD**.
 * **fieldType**: type of field. It's used for enum type field with value **ENUM**. Otherwise it can set to its default value (**NONE**).
