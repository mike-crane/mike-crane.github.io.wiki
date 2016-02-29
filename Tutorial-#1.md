**## CSS Rollover & Sprite**

The basic concept of a sprite is to set a single background image for a button / link that has three separate styles or layers if you will, but only enough room to display one at a time. As the mouse is moved over the element, or clicks it, the position of the background image is moved to show the relevant layer. Each is assigned a unique class name to correspond to the manner in which the users interacts with it.

* The first is used for just the default styling of the button element. 

* The second style is used for when the mouse is moved over the button element. 

* And the third style is used for when the button element is clicked by the mouse. 


**Step 1**
Create a pseudo-class to represent the style for when the mouse moves over it by placing ‘:hover’ to the right of it like so.

	* _.exampleClass:hover {  }_


**Step 2**
Create a pseudo-class to represent the style for when the mouse clicks on it by placing ‘:active’ to the right of it like so.

	* _.exampleClass:active {  }_


Your CSS should look something like this:

	* _.example {  }_

* 	_.exampleClass:hover {  }_

* 	_.exampleClass:active {  }_


**Step 3**
For all three, set the ‘display property’ to inline-block since the <a> is an inline element. This allows for a specific height and width to be set to match that of the corresponding button / link.


**Step 4**
Then, for the hover & active classes, set the ‘background-position property’ to the respective X and Y pixel coordinates of each, to swap in the corresponding background image.
