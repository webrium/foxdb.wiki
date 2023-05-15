

Example: Get the number of rows along with the total value of the percent field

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