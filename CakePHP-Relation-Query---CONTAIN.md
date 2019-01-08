```php
$this->Subscriptions
                ->find("all")
                ->select(
                    [
                        'id', 'account_id', 'ldap', 'mail_interval', 'day', 
                        'time'
                    ]
                )
                ->contain(
                    [
                        'DefenseCustomer' => ['fields' => ['acctId', 'name']], 
                        'SubscriptionReports' => ['Reports' => ['fields' => ['name']]]
                    ]
                )
                ->where(
                    [
                        'Subscriptions.ldap' => $data['ldap'],
                        'Subscriptions.account_id !=' => 'null'
                    ]
                )
                ->order(['Subscriptions.id'=>'DESC']);
```