# Foxdb\Schema Class Documentation

The `Foxdb\Schema` class provides a simple interface for creating and modifying database tables in PHP. It uses the fluent interface pattern to allow for easy chaining of methods.

## Creating a new table:

To create a new table, simply instantiate the `Schema` class with the desired table name, and then chain together the desired field definitions using the provided methods. Finally, call the `create()` method to generate the SQL query for creating the table.

Example:

```php
use Foxdb\Schema;

$schema = new Schema('users');

$schema->id()
       ->string('name')
       ->string('email')
       ->timestamps()
       ->create();
```

This will generate the following SQL query:

```
CREATE TABLE IF NOT EXISTS `users` (
  `id` INT(10) UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  `name` VARCHAR(255),
  `email` VARCHAR(255),
  `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  `updated_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```


## Modifying an existing table:

To modify an existing table, instantiate the `Schema` class with the desired table name, and then chain together the desired modifications using the provided methods. Finally, call the `change()` method to generate the SQL query for modifying the table.

Example:

```php
use Foxdb\Schema;

$schema = new Schema('users');

$schema->addColumn('phone', 'VARCHAR(20)')
       ->addIndex('email')
       ->dropColumn('address')
       ->change();
```

This will generate the following SQL query:

```
ALTER TABLE `users`
ADD COLUMN `phone` VARCHAR(20),
ADD INDEX `email` (`email`),
DROP COLUMN `address`;
```


Available field types:

- `id($name='id')`
- `increments($name='id')`
- `integer($name)`
- `string($name, $length=255)`
- `text($name)`
- `longText($name)`
- `json($name)`
- `timestamps()`
- `time($name)`
- `date($name)`
- `float($name, $length='10,2')`
- `year($name)`
- `double($name, $length='10,2')`
- `enum($name, array $values)`Available field modification methods:

- `addColumn($name, $type, $after=null)`
- `dropColumn($name)`
- `renameColumn($name, $new_name, $type)`
- `modifyColumn($name, $type)`
- `addIndex($name, $columns, $type='INDEX')`
- `dropIndex($name)`
- `addForeign($name, $column, $table, $references, $onDelete='CASCADE', $onUpdate='CASCADE')`
- `dropForeign($name)`
- `default($value)`
- `nullable()` 
```