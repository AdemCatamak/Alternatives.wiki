[Back to Home](https://github.com/AdemCatamak/Alternatives/wiki)

# Guard #

This class has 3 major extension methods.


```
#!c#

IsNull
IsTrue
IsFalse

```


## IsNull ##

If you give null as parameter, class execute given action.

Example: 

```
#!c#
object item = null; // something you have
Guard.IsNull(item, () => Console.WriteLine("Item is null"));
Guard.IsNull(item, new ArgumentNullException("Item is null"));

```
