**REMEMBER: This package is designed to work in conjunction with Laravel's Artisan Commands. If you are unfamiliar with these, you can learn more about them in Laravel's documentation found [here](https://laravel.com/docs/5.7/artisan).**

***

# Quick Steps
1. Remember once you have created to artisan command for your application, you'll need to add it to the `schedule` method in `app/console/Kernel.php`.
2. Create a cron expression on the **Cron Expressions** page.
3. Create a task for your command by linking the command to a desired cron on the **Tasks / Artisan Commands** page.

# Crons

### Creating A Cron Expression
The first thing you'll want to do is create a [cron expression](https://en.wikipedia.org/wiki/Cron) you'll want to use for your artisan command. You can do this by navigating to the **Cron Expressions** tab, and adding a valid cron expression. Be sure you provide a useful description too so you can easily know what the expression means in the future.

In the example below, `* * * * *` was used as the expression, and `Every minute.` was the description.:

![Crons Page](https://github.com/smeechos/laravel-task-scheduler/blob/master/images/crons-page.png?raw=true "Crons Page")

### Updating A Cron Expression
Under the **Cron Expressions** tab, as you can see in the above image, there is an edit button. Clicking that will take you to a single page with a form to edit the values for that cron expression.

### Deleting A Cron Expression
Under the **Cron Expressions** tab, locate the desired cron expression. You'll notice the **Linked Tasks** column; **you can not delete a cron expression while it has tasks linked to it as it would cause errors in your application, therefore you must first ensure all tasks that use this cron expression have been removed. See Deleting A Task below.**

If the cron expression does not have any linked tasks, you'll see the delete button, which will take you to a single page confirming that you want to remove it.

# Tasks
### Creating Tasks
You'll then create a task by linking an artisan command with a cron. You can do this on the
**Tasks / Artisan Commands** tab. Here you'll enter your artisan command name, and choose a
cron from the drop down:

![Tasks Page](./images/tasks-page.png?raw=true "Tasks Page")

### Updating a Task

### Deleting a Task
