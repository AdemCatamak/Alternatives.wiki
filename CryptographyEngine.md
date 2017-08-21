[Back to Home](https://bitbucket.org/ademcatamak/alternatives/wiki/Home)

# CryptographyEngine #

When you create instance of this class you can perform three major operation.



```
#!c#

string Hashing (string);
string Encrypte (string);
string Dencrypte (string);

```


## Hashing ##

If you give null as parameter, program crash and throw **ArgumentNullException**.

Example: 

```
#!c#

string userPassword = "123456";
CryptographyEngine engine = new CryptographyEngine();
string cipherPassword = engine.Hashing(userPassword);

```

## Encrypte ##

If you give null as parameter, program crash and throw **ArgumentNullException**.

Example: 

```
#!c#

string name = "Adem";
CryptographyEngine engine = new CryptographyEngine();
string cipherName = engine.Encrypt(name);

```

## Dencrypte ##

If you give null as parameter, program crash and throw **ArgumentNullException**.

Example: 

```
#!c#

string cipherText= "wKxS9gMmJL5ali85zkBcsA==";
CryptographyEngine engine = new CryptographyEngine();
string plainText= engine.Dencrypte(cipherText);

```

[Back to Home](https://bitbucket.org/ademcatamak/alternatives/wiki/Home)