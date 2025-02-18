# Project Report: Email Notifications and Membership Expiration Reminders

## Objective
The objective of this task was to implement automated email notifications for users for events like membership creation, desk booking confirmation, or membership expiration. Additionally, a scheduled Artisan command was required to check for memberships ending soon and send reminder emails automatically.

***

## 1. Configuring Mail

### Steps Taken:
- Updated the `.env` file with Mailtrap SMTP credentials.
- Ensured that the `MAIL_FROM_ADDRESS` was set correctly.

### Screenshot:
- _(Insert Screenshot: Mailtrap SMTP Configuration)_  

![Mailtrap SMTP Configuration](https://github.com/MariaGena/Images/blob/main/task16/Mailtrap%20SMTP%20Configuration.jpg?raw=true)

***

## 2. Creating the Mailable Class

### Steps Taken:
- Created the `MembershipCreated` Mailable class using:
` `
`php artisan make:mail MembershipCreated`

- Defined the email subject and template.

### Screenshot:
- _(Insert Screenshot: MembershipCreated.php Class)_  

![MembershipCreated.php Class](https://github.com/MariaGena/Images/blob/main/task16/MembershipCreated.php%20Class.jpg?raw=true)

***

## 3. Sending Email on Membership Creation

### Steps Taken:
- Updated the `MembershipController@store` method to send an email after successfully saving a membership.
- Used:

  ```php
  Mail::to($membership->user->email)->send(new MembershipCreated($membership));
  ```

### Screenshot:
- _(Insert Screenshot: MembershipController.php)_  

![Method store in MembershipController](https://github.com/MariaGena/Images/blob/main/task16/Method%20store%20in%20MembershipController.jpg?raw=true)

- _(Insert Screenshot: Membership creation message)_

![Membership Creation Message](https://github.com/MariaGena/Images/blob/main/task16/The%20creation%20membership%20letter%20was%20sent.jpg?raw=true)

***

## 4. Implementing Membership Expiration Reminders

### Steps Taken:
- Created a new Artisan command:

`php artisan make:command SendMembershipExpirationReminder`


- Implemented logic to fetch memberships expiring in 3 days and send emails.
- Registered the command in the scheduler.

### Screenshot:
- _(Insert Screenshot: SendMembershipExpirationReminder.php)_  

![SendMembershipExpirationReminder.php code](https://github.com/MariaGena/Images/blob/main/task16/SendMembershipExpirationReminder.php%20code.jpg?raw=true)

- _(Insert Screenshot: Membership expiration reminder was sent)_

![Membership expiration reminder ](https://github.com/MariaGena/Images/blob/main/task16/Warning%20that%20the%20membership%20will%20past%20soon.jpg?raw=true)

***

## 5. Resolving Timezone Issues

### Steps Taken:
- Changed the application timezone to `Europe/Kyiv` in `config/app.php`.
- Cleared and cached the configuration:

`php artisan config:clear`

`php artisan cache:clear`

`php artisan config:cache`

- Verified timezone alignment between Laravel and MySQL.

### Screenshots:
- _(Insert Screenshot: Laravel Timezone in Tinker)_  

![Laravel Timezone in Tinker](https://github.com/MariaGena/Images/blob/main/task16/Laravel%20Timezone%20in%20Tinker.jpg?raw=true)

- _(Insert Screenshot: MySQL Timezone Check)_  

![MySQL Timezone Check](https://github.com/MariaGena/Images/blob/main/task16/MySQL%20Timezone%20Check.jpg?raw=true)

  _Скриншоты вывода команды `now()` в Laravel Tinker и SQL-запроса `SELECT NOW();` в MySQL._  

***

## 6. Pushing the Project to GitHub

### Steps Taken:
- Checked the repository status:

`git status`

- Committed changes:

`git add .`

`git commit -m "Implemented email notifications and membership expiration reminders"`

- Switched to the `develop` branch:

`git checkout develop`

- Pushed changes to GitHub:

`git push origin develop`


### Screenshot:
- _(Insert Screenshot: Git Push Output)_  

![Git Push Output](https://github.com/MariaGena/Images/blob/main/task16/Git%20Push%20Output.jpg?raw=true) 

***

## Conclusion
- Successfully implemented email notifications for membership creation and expiration reminders.
- Resolved timezone discrepancies between Laravel and MySQL.
- Pushed the project to GitHub in the `develop` branch.



