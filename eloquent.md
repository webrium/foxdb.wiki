## Introduction

Foxdb includes Eloquent, an object-relational mapper (ORM) that makes it enjoyable to interact with your database. When using Eloquent, each database table has a corresponding "Model" that is used to interact with that table. In addition to retrieving records from the database table, Eloquent models allow you to insert, update, and delete records from the table as well.

<br>

## Eloquent model contracts

Models are placed in the app/Models folder. Let's examine a basic model class and discuss some key Eloquent conventions:

```PHP
<?php
namespace App\Models;

use Foxdb\Model;

class Flight extends Model
{
   //
}
```

<br>

## Table Names

After glancing at the example above, you may have noticed that we did not tell Eloquent which database table corresponds to our Flight model.
So, in this case, Eloquent will assume the Flight model stores records in the flights table, while an AirTrafficController model would store records in an air_traffic_controllers table.

If your model's corresponding database table does not fit this convention, you may manually specify the model's table name by defining a table property on the model:

```PHP
<?php
 
namespace App\Models;
 
use Foxdb\Model;
 
class Flight extends Model
{
    /**
     * The table associated with the model.
     *
     * @var string
     */
    protected $table = 'my_flights';
}
```