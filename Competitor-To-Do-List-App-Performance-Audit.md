#### The audit was performed by using Chrome browser
#### It has been done using Developer Tools.
#### System specs - 64 bit windows 10 pro laptop.
### Competitor application is hosted at :
[http://todolistme.net/](http://todolistme.net/)

![competitor's homepage](https://github.com/Empharez/Enhance-An-Existing-Project/blob/master/Performance_Audit_Images/competitor_homepage.jpg)

# LOADING
* Page loading time: 8.08s
* Number of requests: 115
* Amount of data transferred: 1.3MB
* DOM content loading time: 1.22s

![competitor loading info](https://github.com/Empharez/Enhance-An-Existing-Project/blob/master/Performance_Audit_Images/competitor_loading_info.jpg)

# MEMORY
* Total amount of memory used: 10MB

![competitor memory usage](https://github.com/Empharez/Enhance-An-Existing-Project/blob/master/Performance_Audit_Images/comp_memory_new.jpg)

# USER ACTION

### Adding a new task to the list: 1.67s

![](https://github.com/Empharez/Enhance-An-Existing-Project/blob/master/Performance_Audit_Images/comp_ad_new.jpg)

### Removing task from the list: 3.31s

![](https://github.com/Empharez/Enhance-An-Existing-Project/blob/master/Performance_Audit_Images/comp-remove.jpg)

### Marking a task as complete: 2.68s

![](https://github.com/Empharez/Enhance-An-Existing-Project/blob/master/Performance_Audit_Images/comp_completed_task.jpg)

### Marking multiple tasks as complete: 5.43s

![](https://github.com/Empharez/Enhance-An-Existing-Project/blob/master/Performance_Audit_Images/comp_multi_completed.jpg)

# OVERALL PERFORMANCE

![](https://github.com/Empharez/Enhance-An-Existing-Project/blob/master/Performance_Audit_Images/COMP_OVERALL.jpg)

## IMPROVEMENT THAT SHOULD BE MADE:
* Background and foreground colors do not have a sufficient contrast ratio.
* Names and labels. These are opportunities to improve the semantics of the controls in your application. This may enhance the experience for users of assistive technology, like a screen reader.
* <frame> or <iframe> elements do not have a title
* Image elements do not have [alt] attributes
* Form elements do not have associated labels
* Heading elements are not in a sequentially-descending order
* <html> element does not have a [lang] attribute
* Displays images with inappropriate size
* Does not have a <meta name="viewport"> tag with width or initial-scale. No `<meta name="viewport">` tag found
* Includes front-end JavaScript libraries with known security vulnerabilities. Some third-party scripts may contain known security vulnerabilities that are easily identified and exploited by attackers. Library-Version - jQuery@2.2.4 / Vulnerability Count - 2.
* Document doesn't use legible font sizesText is illegible because there's no viewport meta tag optimized for mobile screens.
* Page load is not fast enough on mobile networksYour page loads too slowly and is not interactive within 10 seconds. Look at the opportunities and diagnostics in the "Performance" section to learn how to improve. Interactive at 11.9 s