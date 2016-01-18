**The Pibbble workflow is tracked on Pivotal Tracker.**

## Steps

1. Tasks can be assigned by the project manager or developers themselves.
2. When already assigned, the developers can then click on the start button as soon as they start the task.
3. Note that stories in Pivotal Tracker are assigned points based on the duration they are supposed to take to be completed. The points are awarded as follows.
  1. 0 - The task should take half a day to complete. 
  2. 1 - The task should take one day to complete.
  3. 2 - The task should take two days to complete.
  4. 3 - The task should take three days to complete.
  5. Tasks that take undefined days (like one and a half days), are given points rounded off. E.g a task that takes one and a half days will be given 2 points.
4. Once they start work on their task, it is being tracked as ongoing on Pivotal Tracker. When the task is complete, you can then submit a pull request in this format `[PibbbleStory TaskID] <A summary of what you have done>`.
 
  An example would be `git commit -m "[Feature #102837463] Initial Commit"`.
  Note that commit messages must start with a Uppercase letters

