

Example: Get the number of rows along with the total value of the percent field



```PHP
$result = UserActivity::select(function($s){
            $s->sum('percent')->as('sum');
            $s->count()->as('count');
          })
          ->where('client_id', $client->id)
          ->first();
```

```SQL
SELECT SUM(`percent` as 'sum'), count(*) as 'count' WHERE `client_id` = :client_id 
```

Output:
```JSON
{"sum": 160, "count": 3}
```





### Complex conditions

Examples for creating more complex and nested conditions

```PHP
DB::table('messages')->where('credit', '<', 0)
  ->where(function($w){
    $w->where(function($s){
      $s->where('from_user_id',$user_a_id)->or('to_user_id', $user_b_id);
    });

    $w->or(function($s){
      $s->where('from_user_id',$user_a_id)->or('to_user_id', $user_b_id);
    });
  })
```

```SQL
SELECT FROM `messages` where `credit` < 0 AND  ((`from_user_id` = :user_a_id  OR `to_user_id` = :user_b_id) or (`from_user_id` = :user_b_id  OR `to_user_id` = :user_a_id))
```