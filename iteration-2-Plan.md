## Goal
Other objectives include adding an end date to polls, improving the navigation and page layout, and adding some useful methods so that views can query a poll using methods instead of testing attributes directly. Another objective is to externalise data for security and portability.  

## Feature 
1. Polls have an end date, and voting is not allowed after that date.
2. Set a default value for `pub_date` to the current date and time.
3. Improve navigation: visitors can easily return to the polls list or view results without voting from any page.
4. The polls index provides a direct link to the poll results.
5. Enhance the formatting of poll detail and result pages.
6. If a visitor enters an unpublished poll's URL, redirect them to the polls list.
7. Keep sensitive configuration data separate from the code.
8. Run unit tests automatically.
9. Measure code coverage automatically to assess test comprehensiveness.

## Milestone 
1. A poll's end date is added.  
2. Added Back button.
3. When a visitor inputs a URL for an unreleased poll, they are automatically redirected to the polls list page.

## Task  
All tasks were recorded on the [Project Board for Iteration 2](https://github.com/users/zanut/projects/2/views/3?filterQuery=iteration%3AIteration2).