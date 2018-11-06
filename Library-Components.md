This page outlines each library component and all the properties that are built into each component. 

## Hamburger Menu
* Props
  * Takes in object that outlines the hamburger menu. Example below.
               `menu: {
                    button_one: {
                        link: 'navigation link',
                        className: 'class of element',
                        text: 'what goes in the button'
                    },
                    button_two: {
                        link: 'navigation link',
                        className: 'class of element',
                        text: 'what goes in the button'
                    }
                }`

## Button One
General button using the primary color (blue) and secondary color (light blue) on hover.
* Props
  * button_class: Required if you are setting width or font props. Can also be used to position the button. 
  * width: Adjusts the width and the height of the button according to the set ratio of the default button. 
  * font_size: Adjusts the font size of the text.
  * href: Used to determine destination of a click.
  * type: Sets the type of a button.
  * name: Sets the name of the button. 

## Button Two
Button using background and offset colors, but otherwise has same dimensions and formatting as Button One.
* Props
  * button_class: Required if you are setting width or font props. Can also be used to position the button. 
  * width: Adjusts the width and the height of the button according to the set ratio of the default button. 
  * font_size: Adjusts the font size of the text.
  * href: Used to determine destination of a click.
  * type: Sets the type of a button.
  * name: Sets the name of the button. 

## Drop Down
Used to consolidate content on a page.
* Props
  * Title: Used to determine the title of the dropdown.
  * Class: Sets the class of the element to allow it to be independent of other dropdown.
  * Content: Is the text content displayed on dropdown. 

## Footer
This is a static footer that goes on each page. 
