[Back to Home](https://github.com/AdemCatamak/Alternatives/wiki)

# ReflectionExtensions #

## GetInheritedTypes ##

```
#!c#

IEnumerable<Type> GetInheritedTypes(Type baseType)

```

This function take Type class instance and return all class which implement or inherit this type. BaseType item can be class, abstract class, interface or generic interface. 

Example: 


```
#!c#

List<Type> typeList = ReflectionExtensions.GetInheritedTypes(typeof(IInterface)).ToList();

List<Type> typeList = ReflectionExtensions.GetInheritedTypes(typeof(IGenericInterface<>)).ToList(); /*Consume to many time */

List<Type> typeList = ReflectionExtensions.GetInheritedTypes(typeof(IGenericInterface<int>)).ToList();

List<Type> typeList = ReflectionExtensions.GetInheritedTypes(typeof(AbstractClass)).ToList();

List<Type> typeList = ReflectionExtensions.GetInheritedTypes(typeof(MyClass)).ToList();

```

**WARNING:** when you give generic interface for base type parameter, function consume to many times considerably other kind of parameter.

## CreateInstance ##


```
#!c#

object CreateInstance(Type type)
object CreateInstance(string strFullyQualifiedName)

```

This function take type or type name (with namespace) and return you default instance.

**WARNING:** Instance has only one constructor which has not parameter.

## TrySetFieldValue ##

```
#!c#

bool TrySetFieldValue<T>(this object obj, string fieldName, T value)

```

Value which is given by you, set into field which name match with given name.

Example:


```
#!c#

bool actualIsValid = dummyClass.TrySetFieldValue(nameof(DummyClass.IntField), 5);
/*OR*/
bool actualIsValid = dummyClass.TrySetFieldValue("IntField", 5);

```

## GetFieldValue ##


```
#!c#

T GetFieldValue<T>(this object obj, string fieldName)

```

Example:


```
#!c#

int actualResult = dummyClass.GetFieldValue<int>(nameof(DummyClass.IntField));
/*OR*/
int actualResult = dummyClass.GetFieldValue<int>("IntField");


InnerDummyClass actualResult = dummyClass.GetFieldValue<InnerDummyClass>(nameof(DummyClass.InnerClassField));
/*OR*/
InnerDummyClass actualResult = dummyClass.GetFieldValue<InnerDummyClass>("InnerClassField");

```

**NOTE:** This fnction can throws different kind of exception.

1. If object is null, function throws **NullReferenceException**.
2. If field is not exist or cannot accessable, function throws **FieldAccessException**.
3. If field value cannot be convertable to given type, function throws **InvalidCastException**.

## TryGetFieldValue ##


```
#!c#

bool TryGetFieldValue<T>(this object obj, string fieldName, out T result) where T : class
bool TryGetFieldValue<T>(this object obj, string fieldName, out T? result) where T : struct

```

Example:


```
#!c#

bool isSuccess = dummyClass.TryGetFieldValue("PrimativeFieldName", out int? primativeFieldValue);
bool isSuccess = dummyClass.TryGetFieldValue("ClassFieldName", out InnerDummyClass classFieldValue);


```

[Back to Home](https://github.com/AdemCatamak/Alternatives/wiki)