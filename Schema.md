This is a PHP class called "Schema" which is used to generate SQL queries for creating, altering and dropping database tables. The class has various methods to define different types of table columns such as "id", "integer", "string", "text", "json", "timestamps" and many more. 

### Constructor

```PHP
__construct($table)
```

This method is the constructor of the class which takes the name of the table as an argument.

### id()

```PHP
id($name='id')
```
For Example:

```PHP
$schema = new Foxdb\Schema('users');
$schema->id();
```

This method adds an "id" column to the table with the specified name and sets it as the primary key.

### increments()

```PHP
increments($name='id')
```

This method adds an "id" column to the table with the specified name and sets it as the primary key. It is similar to the "id()" method.

### integer()

```PHP
integer($name)
```
This method adds an integer column to the table with the specified name.

### boolean()

```PHP
boolean($name)
```
Creates a boolean column with the specified name.



### string()

```PHP
string($name,$length=255)
```

This method adds a string column to the table with the specified name and length.

### text()

```PHP
text($name)
```

This method adds a text column to the table with the specified name.

### longText()

```PHP
longText($name)
```

This method adds a long text column to the table with the specified name.

### json()

```PHP
json($name)
```

This method adds a JSON column to the table with the specified name.

### timestamps()

```PHP
timestamps()
```

This method adds "created_at" and "updated_at" columns to the table with the default timestamp values.

### create()

```PHP
create()
```

This method generates a SQL query to create a new table with the defined columns.

### drop()

```PHP
drop()
```

This method generates a SQL query to drop an existing table.

### change()

```PHP
change()
```

This method generates a SQL query to alter an existing table by adding, dropping or modifying columns.

### addColumn()

```PHP
addColumn($name,$type,$after=null)
```

This method adds a new column to the table with the specified name and data type. It can also specify the position of the new column using the "after" parameter.

### dropColumn()

```PHP
dropColumn($name)
```

This method drops the column with the specified name from the table.

### renameColumn()

```PHP
renameColumn($name,$new_name,$type)
```

This method renames the column with the specified name to the new name and changes its data type.

### modifyColumn()

```PHP
modifyColumn($name,$type)
```

This method modifies the data type of the column with the specified name.

### addIndex()

```PHP
addIndex($name,$columns,$type='INDEX')
```

This method adds an index to the table with the specified name and columns.

### dropIndex()

```PHP
dropIndex($name)
```

This method drops the index with the specified name from the table.

### addForeign()

```PHP
addForeign($name,$column,$table,$references,$onDelete='CASCADE',$onUpdate='CASCADE')
```

This method adds a foreign key constraint to the table with the specified name, column, referenced table, and references. It can also specify the actions to perform on update and delete.

### dropForeign()

```
dropForeign($name)
```

This method drops the foreign key constraint with the specified name from the table.

### default()

```PHP
default($value)
```

This method sets the default value for the most recently added column.

### nullable()

```PHP
nullable()
```

This method sets the "NULL" attribute for the most recently added column.

### time()

```PHP
time($name)
```

This method adds a time column to the table with the specified name.

### date()

```PHP
date($name)
```

This method adds a date column to the table with the specified name.

### float()

```PHP
float($name,$length='10,2')
```

This method adds a float column to the table with the specified name and length.

### year()

```PHP
year($name)
```

This method adds a year column to the table with the specified name.

### double()

```PHP
double($name,$length='10,2')
```

This method adds a double column to the table with the specified name and length.

### enum()

```PHP
enum($name,array $values)
```

This method adds an enum column to the table with the specified name and values.

### Examples

1. Create a new table called "users" with id, name and email , password, created_at, updated_at columns:

```PHP
$schema = new Foxdb\Schema('users');
$schema->id()
       ->string('name')
       ->string('email')
       ->string('password')
       ->timestamps()
       ->create();
```

2. Add a new column called "age" to the "users" table:

```PHP
$schema = new Foxdb\Schema('users');
$schema->addColumn('age', 'INT')
       ->change();
```

3. Drop the "age" column from the "users" table:

```PHP
$schema = new Foxdb\Schema('users');
$schema->dropColumn('age')
       ->change();
```

4. Rename the "name" column to "full_name" in the "users" table:

```PHP
$schema = new Foxdb\Schema('users');
$schema->renameColumn('name', 'full_name', 'VARCHAR(255)')
       ->change();
```

5. Add a foreign key constraint to the "users" table referencing the "id" column in the "posts" table:

```PHP
$schema = new Foxdb\Schema('users');
$schema->addForeign('posts_fk', 'post_id', 'posts', 'id')
       ->change();
```

Overall, this class provides a convenient way to generate SQL queries for creating, altering and dropping database tables without having to write the queries manually.