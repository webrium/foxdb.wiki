

Example: Get the number of rows along with the total value of the percent field

``
SELECT SUM(`percent` as 'sum'), count(*) as 'count' WHERE `client_id` = :client_id 
``

```PHP
$result = UserActivity::select(function($s){
            $s->sum('percent')->as('sum');
            $s->count()->as('count');
          })
          ->where('client_id', $client->id)
          ->first();
```
Output:
```JSON
{"sum": 160, "count": 3}
```