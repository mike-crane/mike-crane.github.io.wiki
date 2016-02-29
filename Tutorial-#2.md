**## ELEMENTS PER PAGE**

Although it would require quite a lot of elements to slow down the load time of a page, it might be a good housekeeping practice to keep an eye on the number, and trim the fat whenever possible. 
 

**Step 1:**

Open the console in your browser by pressing `Cmd + Shift + J` on a Mac or `Ctrl + Shift + J` on a PC. 


**Step 2, type:**

`console.log(‘There are ' + $('*').length + ' elements on this page');`
 

**Step 3:**

Press Enter

The universal selector, which is intended to match everything, is passed to jQuery and in turn tracks the amount of elements on the page. 