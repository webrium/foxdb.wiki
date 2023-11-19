# `Schema` Class Documentation

The `Schema` class in the `Foxdb` namespace provides a simple and intuitive interface for creating and modifying database tables. It offers various methods for defining different types of table columns, indices and constraints. Here is the documentation for the available public methods:

## `__construct($table)`

The constructor method accepts a single argument `$table`, which is the name of the database table to create or modify.

```php
// ...
use Foxdb\Schema;
// ...
```

```PHP
$schema = new Schema('users');
```

## `id($name='id')`

This method adds an auto-incrementing integer column with the specified name `$name`, defaulting to `'id'`. It also declares the column as the primary key of the table.

```php
$schema->id(); // creates an 'id' column
$schema->id('user_id'); // creates a 'user_id' column
```

## `increments($name='id')`

This method is identical to `id()`.

## `integer($name)`

This method adds an integer column with the specified name `$name`.

```php
$schema->integer('age');
```

## `bigInt($name)`

This method adds an big integer column with the specified name `$name`.

```php
$schema->integer('age');
```

## `string($name, $length=255)`

This method adds a string column with the specified name `$name` and length `$length`, defaulting to `255`.

```php
$schema->string('name');
$schema->string('email', 100);
```

## `text($name)`

This method adds a text column with the specified name `$name`.

```php
$schema->text('bio');
```

## `longText($name)`

This method adds a long text column with the specified name `$name`.

```php
$schema->longText('description');
```

## `json($name)`

This method adds a JSON column with the specified name `$name`.

```php
$schema->json('data');
```

## `timestamps()`

This method adds two timestamp columns named `'created_at'` and `'updated_at'` to the table.

```php
$schema->timestamps();
```

## `default($value)`

This method sets the default value of the last column added to `$value`.

```php
$schema->string('name')->default('John Doe');
```

## `nullable()`

This method sets the nullable property of the last added column to `true`.

```php
$schema->string('phone')->nullable();
```

## `time($name)`

This method adds a time column with the specified name `$name`.

```php
$schema->time('duration');
```

## `date($name)`

This method adds a date column with the specified name `$name`.

```php
$schema->date('birthday');
```

## `float($name, $length='10,2')`

This method adds a float column with the specified name `$name` and length `$length`, defaulting to `'10, 2'`.

```php
$schema->float('price', '8,2');
```

## `year($name)`

This method adds a year column with the specified name `$name`.

```php
$schema->year('born_year');
```

## `double($name, $length='10,2')`

This method adds a double-precision float column with the specified name `$name` and length `$length`, defaulting to `'10, 2'`.

```php
$schema->double('salary', '15, 2');
```

## `enum($name, array $values)`

This method adds an enumeration column named `$name` with the allowed values specified in the `$values` array.

```php
$schema->enum('gender', ['male', 'female', 'other']);
```

## `boolean($name)`

This method adds a boolean column with the specified name `$name`.

```php
$schema->boolean('is_active');
```

## `create($engine='InnoDB', $charset='utf8mb4', $collate='utf8mb4_unicode_ci')`

This method generates and executes an SQL query to create the table using the columns and constraints defined previously.

```php
$sql = $schema->create();
```

## `drop()`

This method generates and executes an SQL query to drop the table if it exists.

```php
$sql = $schema->drop();
```

## `change()`

This method generates and executes an SQL query to alter the table by adding or modifying columns and constraints.

```php
$schema->addColumn('age', 'INT')->nullable()->default(18);
$sql = $schema->change();
```

## `addColumn($name, $type, $after=null)`

This method adds a new column named `$name` of the specified SQL data type `$type`. The optional parameter `$after` specifies the column to add this one after.

```php
$schema->addColumn('email', 'VARCHAR', 'name');
```

## `dropColumn($name)`

This method drops the column with the specified name `$name`.

```php
$schema->dropColumn('phone');
```

## `renameColumn($name, $new_name, $type)`

This method renames the column with the specified name `$name` to `$new_name` and changes its SQL data type to `$type`.

```php
$schema->renameColumn('old_name', 'new_name', 'INT');
```

## `modifyColumn($name, $type)`

This method modifies the SQL data type of the column with the specified name `$name` to `$type`.

```php
$schema->modifyColumn('name', 'VARCHAR(50)');
```

## `addIndex($name, $columns, $type='INDEX')`

This method adds an index with the specified name `$name` on the columns specified in the `$columns` array. The optional parameter `$type` specifies the type of index, defaulting to `INDEX`.

```php
$schema->addIndex('age_index', ['age', 'created_at'], 'UNIQUE');
```

## `dropIndex($name)`

This method drops the index with the specified name `$name`.

```php
$schema->dropIndex('email_index');
```

## `addForeign($name, $column, $table, $references, $onDelete='CASCADE', $onUpdate='CASCADE')`

This method adds a foreign key constraint with the specified name `$name` that references the column `$references` in the table `$table`, for the column `$column`. The optional parameters `$onDelete` and `$onUpdate` specify the actions to take when the referenced row is deleted or updated, respectively.

```php
$schema->addForeign('user_id_foreign', 'user_id', 'users', 'id', 'CASCADE', 'NO ACTION');
```

## `dropForeign($name)`

This method drops the foreign key constraint with the specified name `$name`.

```php
$schema->dropForeign('user_id_foreign');
```

## `utf8mb4($collation='utf8mb4_unicode_ci')`

This method sets the collation of the last added column to `utf8mb4` and the specified `$collation`.

```php
$schema->string('name')->utf8mb4();
```

## `utf8($collation='utf8_unicode_ci')`

This method sets the collation of the last added column to `utf8` and the specified `$collation`.

```php
$schema->string('email')->utf8();
```

## Examples

Here are some usage examples for the `Schema` class:

```php
// create a table with id, name, email and password columns
$schema = new Foxdb\Schema('users');
$schema->id()
       ->string('name')
       ->string('email')
       ->string('password')
       ->create();

// add an age column to the table
$schema->addColumn()->integer('age')->after('name')->nullable()->default(18)->change();

// rename the email column to login_email
$schema->renameColumn('mail')->string('email')->change();

// drop the password column from the table
$schema->dropColumn('password')->change();

// add an index on the name column
$schema->addIndex('name_index', ['username'])->change();

// add a foreign key constraint on the user_id column
$schema->addForeign('user_id_foreign', 'user_id', 'users', 'id')->change();

// drop the users table
$sql = $schema->drop();
```
