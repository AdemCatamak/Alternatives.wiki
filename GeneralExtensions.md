[Back to Home](https://bitbucket.org/ademcatamak/alternatives/wiki/Home)

# GeneralExtensions #

## IsValid ##

```
#!c#

bool IsValid<T>(this T obj)
bool IsValid<T>(this T obj, out string message)

```

This extensions return bool value if object properties are match with own DataAnnotations.


Example:


```
#!c#

internal class IsValidTestClass
{
    [TurkeyPhone]
    public string Phone { get; set; }

    [EmailAddress]
    public string Email { get; set; }

    Required]
    public string Username { get; set; }

    [Phone, Required]
    public string RequiredPhone { get; set; }

    [Require]
    public string Danger;
}

..................

IsValidTestClass item = new IsValidTestClass()
                            {
                                Phone = "555 555 55 55",
                                RequiredPhone = "123",
                                Username = "ademcatamak",
                                Email = emailAddress
                            };
bool isValid = item.IsValid();

/*OR*/


string message = string.Empty;
bool isValid = item.IsValid(out message);

if(!isValid)
    Console.WriteLine(message);

```
 


**NOTE:** DataAnnotations works for Properties, not fields; hence, even Danger field isnull, IsValid extension returns **True**.

## CheckIpInRange ##


```
#!c#

bool CheckIpInRange(this IPAddress ipAddress, IPAddress minIpAddress, IPAddress maxIpAddress)

```

**NOTE:** Min and Max values are included range. [minIpAddress, maxIpAddress]


## IsNullOrEmpty ##


```
#!c#

bool IsNullOrEmpty<T>(this IEnumerable<T> iEnumerable, Expression<Func<T, bool>> predicate = null)
bool IsNullOrEmpty<T>(this IQueryable<T> iQueryable, Expression<Func<T, bool>> predicate = null)

```

This extensions like string.NullOrEmpty function. Return True value, if your object (container) is null or anything cannot found optional given criteria.

## FirstLetterToUpper - FirstLetterToUpperAll ##


```
#!c#

string FirstLetterToUpper(this string text)

```

FirstLetterToUpper extensions search and find first letter in the text. When letter is found, replace it upper version and return new string.


```
#!c#

string FirstLetterToUpperAll(this string text, , params char[] markers)

```

FirstLetterToUpperAll extensions search first letter and all first letter shown given marker characters. When letters are found, replace it upper version and return new string.


[Back to Home](https://bitbucket.org/ademcatamak/alternatives/wiki/Home)