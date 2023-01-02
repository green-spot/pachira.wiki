`$options["autoload"]`を渡すと、classのautoloadが設定されます。

```php
Pachira::run([
  "autoload" => [
    "App\\Model" => __DIR__ . "/models/"
  ],
]);
```

```php
get("/", function(){
  // appdir/models/Users.php が自動でrequireされる。
  $users = App\Model\Users::find_many();
});
```
