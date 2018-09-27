### Step 1
Open the terminal and `cd` into your Laravel project's root directory, and run the following command:
```
composer require smeechos/task-scheduler
```

### Step 2
Laravel should automatically register the service provider, however if it does not, you'll need to manually register it inside `config/app.php`, specifically within the `providers` array:
```
'providers' => [
    /*
     * Package Service Providers...
     */
     Smeechos\TaskScheduler\TaskSchedulerServiceProvider::class,
]
```

### Step 3
You'll then need to run the package's migrations by running the following command in the terminal:
```
php artisan migrate
```

### Step 4
To confirm that setup was successful, you can visit the package's UI:
```
http://your-project/task-scheduler
```

You should be taken to a place like this:

![Settings Page](https://github.com/smeechos/laravel-task-scheduler/blob/master/images/settings-page.png?raw=true "Settings Page")

That's it! Everything should be properly setup at this point.