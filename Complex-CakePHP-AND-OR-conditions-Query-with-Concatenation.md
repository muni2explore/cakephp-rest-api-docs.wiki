#

```php
$query = $this->find('all'); 
return $query
    ->select(
        [
            'id', 'first_name', 'last_name'
        ]
    )
    ->select(['fullname' => $query->func()->concat(['first_name' => 'identifier', ': ', 'last_name' => 'identifier'])])
    ->where(
        [
            'status' => 'user',
            'OR' => [
                ['LOWER(first_name) LIKE' => $name.'%'],
                ['last_name LIKE' => $name.'%']
            ]
        ]
    )
    ->limit(25);
```
Result will be
```sql
SELECT User.id, User.first_name, User.last_name, (CONCAT(first_name, ': ', last_name)) AS `fullname` FROM user User WHERE (status = 'user' AND (LOWER(first_name) like 'f%' OR last_name like 'f%')) LIMIT 25
```