# Local Environment
To work on this project, you'll need to first clone the repository by following the below steps: 
1. Create a `package` directory within your Laravel application's root directory. It is recommended that you use a new Laravel project for package development only.
2. Open your terminal and `cd` into the `package` directory.
3. Run `git clone https://github.com/smeechos/laravel-task-scheduler.git`.

Now you have the a copy of the package repo locally. However, you still need to tell your Laravel project about the package. To do you, you must open the project's `composer.json` file and add the following within the `autoload-dev` section so it looks something like this:
```
"autoload-dev": {
    "psr-4": {
        "Tests\\": "tests/",
        "Smeechos\\TaskScheduler\\": "package/laravel-task-scheduler/src/"
    }
}
```
Once that is complete, just run `composer dump-autoload`.

The final step is to register the package's service provider, by adding the following to `config/app.php`:
```
'providers' => [
    /*
     * Package Service Providers...
     */
     Smeechos\TaskScheduler\TaskSchedulerServiceProvider::class,
]
```
You'll then need to run the migrations for the package in the terminal:
```
php artisan migrate
```
You can test that setup was successful by visiting the task manager UI:
```
http://your-project/task-scheduler
```
That's it! You should be able to use the package now locally and begin your work.

# Running Tests
### Step 1
`cd` into your projects root directory.

### Step 2
Run the following command 