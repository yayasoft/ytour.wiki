This service was created to support all the common message dialogs in the system.
You can inject this service to a controller or other services in order to open common dialogs like message dialog, error message dialog, loading dialog, confirmation dialog etc.

* Some dialogs returns a promise so you can get the result of the dialog when the user has choosed how to continue
* Note that some old code may not use the common dialogs service if you see such case feel free to refactor it to use this service
* for more information check out /Modules/Common/Services/CommonDialogs.js
