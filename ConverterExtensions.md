[Back to Home](https://bitbucket.org/ademcatamak/alternatives/wiki/Home)

## ConverterExtensions ##

## ToInt ##


```
#!c#

int ToInt(this object value, CultureInfo culture = null)

```

This function can throw **NullReferenceException** and **FormatException**.

## TryToInt ##


```
#!c#

int TryToInt(this object value, int defaultValue = default(int))
int TryToInt(this object value, CultureInfo culture, int defaultValue = default(int))
int TryToInt(this object value, out bool success, int defaultValue = default(int))
int TryToInt(this object value, out bool success, CultureInfo cultureInfo, int defaultValue = default(int))

```


## ToDouble ##


```
#!c#

double ToDouble(this object value, CultureInfo culture = null)

```

This function can throw **NullReferenceException** and **FormatException**.

## TryToDouble ##


```
#!c#

double TryToDouble(this object value, double defaultValue = default(double))
double TryToDouble(this object value, CultureInfo culture, double defaultValue = default(double))
double TryToDouble(this object value, out bool success, double defaultValue = default(double))
double TryToDouble(this object value, out bool success, CultureInfo cultureInfo, double defaultValue = default(double))

```




## ToLong ##


```
#!c#

long ToLong(this object value, CultureInfo culture = null)

```

This function can throw **NullReferenceException** and **FormatException**.

## TryToLong ##


```
#!c#

long TryToLong(this object value, long defaultValue = default(long))
long TryToLong(this object value, CultureInfo culture, long defaultValue = default(long))
long TryToLong(this object value, out bool success, long defaultValue = default(long))
long TryToLong(this object value, out bool success, CultureInfo cultureInfo, long defaultValue = default(long))

```

## Serialize ##

When you use this extension, object is serialized as JSON format.
```
#!c#

string Serialize<TSource>(this TSource source)

```

## Deserialize ##

When you use this extension, string value (JSON instance) deserialize as your desire. Properties which name is match only transfered to created class instance


```
#!c#

TDestination Deserialize<TDestination>(this string source)

```


## Copy ##

This extensions create new instance and copy fields.


```
#!c#

 T Copy<T>(this T source)

```

## Map ##

This extensions copy filds - which have the same name -  value one item to another.


```
#!c#

TDestination Map<TSource, TDestination>(this TSource source)

```

## EnumToDictionary ##

```
#!c#
Dictionary<int, string> EnumToDictionary(Type type, ResourceManager resourceManager = null)

```
Example : 


```
#!c#

ConverterExtensions.EnumToDictionary(typeof(TestEnum));

```

This extension take type of enum and return dictionary. Dictionary's key value is enum int value and value is enum name. (Only positive values allowed. If enum values smaller than zero, it is not in the dictionary.)

If you give ResourceManager instance and ResourceManager has value which is the same name with enum name, dictionary's value field show us ResourceManager's value.

## ToDataTable ##


```
#!c#
DataTable ToDataTable<T>(this IEnumerable<T> dataList)

```

When you give IEnumerable instance to this extension, it return DataTable instance for you.

[Back to Home](https://bitbucket.org/ademcatamak/alternatives/wiki/Home)