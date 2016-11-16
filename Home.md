## The Basics
Every simple fact that Rensa stores is called an *assertion*.  Each assertion is an unordered set of name/value pairs (*attributes*).  A name is a string literal that represents the label for the value.  A value can be an array, a Boolean, a number, a string literal, or another assertion. These structures can be nested. 

The name-value pairs in an assertion can be arbitrary.  However, Rensa includes several helpful components, such as an automatic realization module, that will be looking for specific names and/or values.  Often, for instance, an assertion will contain a left-hand concept ("l"), a right-hand concept ("r"), and the abstract relationship between them ("relation").

For more information, check out the Suggested Relations and Suggested Attributes pages in the sidebar.