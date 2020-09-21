### The audit was done using developers tools in google chrome browser
### System specs - 64 bit windows 10 pro laptop.

#  LOADING
* Page loading time: 493ms
* Number of requests sent: 14
* Amount of data transferred: 7.6kb
* DOM content loading time: 195ms

![loading info](https://github.com/Empharez/Enhance-An-Existing-Project/blob/master/Performance_Audit_Images/loading_info.jpg)

# MEMORY
* Total amount of memory used: 4.8MB

![memory info](https://github.com/Empharez/Enhance-An-Existing-Project/blob/master/Performance_Audit_Images/memory-info.jpg)

# USER ACTIONS
### Adding new task to list: 621ms

![adding new task](https://github.com/Empharez/Enhance-An-Existing-Project/blob/master/Performance_Audit_Images/add_new_task_info.jpg)

### Removing task from list: 652ms

![remove task info](https://github.com/Empharez/Enhance-An-Existing-Project/blob/master/Performance_Audit_Images/removing_task.jpg)

### Marking a task as complete: 661ms

![marking completed task](https://github.com/Empharez/Enhance-An-Existing-Project/blob/master/Performance_Audit_Images/completed_task.jpg)

### Marking multiple tasks as complete: 758ms

![multi task](https://github.com/Empharez/Enhance-An-Existing-Project/blob/master/Performance_Audit_Images/multi_completed-task.jpg)

## Overall Performance

![](https://github.com/Empharez/Enhance-An-Existing-Project/blob/master/Performance_Audit_Images/overall_perform.jpg)

# IMPROVEMENT THAT SHOULD BE MADE:
* Minifying JavaScript files can reduce payload sizes and script parse time. 
* Remove unused JavaScript to reduce bytes consumed by network activity.
* A long cache lifetime can speed up repeat visits to your page.
* Avoid chaining critical requests. 10 chains found.
* Form elements do not have associated labels.
* Does not have a <meta name="viewport"> tag with width or initial-scale. No `<meta name="viewport">` tag found.
* Document doesn't use legible font sizes. Text is illegible because there's no viewport meta tag optimized for mobile screens.
* Document does not have a meta description.
* Current page does not respond with a 200 when offline.