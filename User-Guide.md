# Quick Steps
1. Remember once you have created to artisan command for your application, you'll need to add it to the `schedule` method in `app/console/Kernel.php` - see **Code Changes** below.
2. Create a cron expression on the **Cron Expressions** page - see **Creating A Cron Expression** below.
3. Create a task for your command by linking the command to a desired cron on the **Tasks / Artisan Commands** page - see **Creating A Task** below.

**REMEMBER: This package is designed to work in conjunction with Laravel's Artisan Commands. If you are unfamiliar with these, you can learn more about them in Laravel's documentation found [here](https://laravel.com/docs/5.7/artisan).**

***

# Code Changes
For Laravel's `schedule:run` command to work with this package, you'll need to add the following bit of code
to the `schedule` method in your projects `app/Console/Kernel.php` file:
```
// Ensures the table that contains our tasks exists
$tasks = (Schema::hasTable('task_scheduler_tasks')) ? $tasks = Task::all() : $tasks = [];

// Loops through all the tasks and schedules the commands at the specified cron
if ( !empty($tasks) ) {
    foreach( $tasks as $task ) {
        switch ($task->command) {
            case 'test:command':
                $schedule->command('test:command')->cron( $task->cron->expression )->withoutOverlapping();
                break;
        }
    }
}
```

For each command your application has, you'll need to add another `case` to the switch statement. For example,
if my project has the command `create:posts`, I would need to add the follow:

```
case 'create:posts':
    $schedule->command('create:posts')->cron( $task->cron->expression )->withoutOverlapping();
    break;
```

**REMEMBER:** each time you create a new command in your Laravel project, you'll need to:
1. Link the command to a desired cron (and create a new cron if need be) - see both the **Crons** and **Tasks** sections below.
2. Add the command as a `case` in `app/Console/Kernel.php`.

# Crons

### Creating A Cron Expression
The first thing you'll want to do is create a [cron expression](https://en.wikipedia.org/wiki/Cron) you'll want to use for your artisan command. You can do this by navigating to the **Cron Expressions** tab, and adding a valid cron expression. Be sure you provide a useful description too so you can easily know what the expression means in the future.

In the example below, `* * * * *` was used as the expression, and `Every minute.` was the description:

![Crons Page](https://github.com/smeechos/laravel-task-scheduler/blob/master/images/crons-page.png?raw=true "Crons Page")

### Updating A Cron Expression
Under the **Cron Expressions** tab, as you can see in the above image, there is an edit button next to each expression. Clicking that will take you to a single page with a form to edit the values for that cron expression.

### Deleting A Cron Expression
Under the **Cron Expressions** tab, locate the desired cron expression. You'll notice the **Linked Tasks** column; **you can not delete a cron expression while it has tasks linked to it as it would cause errors in your application, therefore you must first ensure all tasks that use this cron expression have been removed. See Deleting A Task below.**

If the cron expression does not have any linked tasks, you'll see the delete button, which will take you to a single page confirming that you want to remove it.

# Tasks
### Creating Tasks
To create a task, you need to link an artisan command with a cron. You can do this on the **Tasks / Artisan Commands** tab. Here, you'll enter your artisan command name and choose a cron from the drop down.

In the example below, `create:posts` was used as the artisan command, and `Every minute.` was the selected as the cron:

![Tasks Page](https://github.com/smeechos/laravel-task-scheduler/blob/master/images/tasks-page.png?raw=true "Tasks Page")

### Updating a Task
Under the **Tasks / Artisan Commands** tab, as you can see in the above image, there is an edit button next to each task. Clicking that will take you to a single page with a form to edit the command name, and desired cron.

**NOTE:** if you change the command name, be sure to also make the change to the `app/Console/Kernel.php` file - see the Code Changes section above.

### Deleting a Task
Under the **Tasks / Artisan Commands** tab,

**NOTE:** if you change the delete a task name, you don't necessarily need to make any changes to the `app/Console/Kernel.php` file. If you are deleting the task because:
1. you are also deleting the command from your application, then you will need to remove the `case` for the command in the file - see the Code Changes section above.
2. you don't want the command to be running at this point in time but may want it to again in the future, and you are not deleting the command from your application, then you should just leave the file alone so when you add it again in the future, you will not need to make code changes.