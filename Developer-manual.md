# Version naming convention:
  None: I'm not gonna add anymore features to this so this will be the only version.

# GUI developers
## User input restrictions
1.  PIN has to be numeric and has to fit in an integer so best allow lengths of upto 8.
2.  PIN cannot be negative!
3.  PIN cannot start with a 0!
4.  Generated password lengths are restricted to between 4 and 64 inclusive.
5.  Don't let user un-check all the boxes in character options! 

## Starting up
1. Create a LucyIO Object.
2. Create a CoreGenerator object. Do not initialize.
2. Call the method startUpCheck in the LucyIO Object. This method returns a boolean.
* if the boolean is true, initialize the CoreGenerator object equal to the value returned by getGenerator method in LucyIO object. Start up is complete and user can continue into main password generating window
```
LucyIO lucyIO = new LucyIO();
CoreGenerator coreGenerator;
if (lucyIO.startUpCheck()) 
    coreGenerator = lucyIO.getGenerator();
// continue to password generating window.
...
```
* else if the boolean is false continue
3. Place user in the login screen
4. After user has pressed the 'Access' button, make a Person Object out of user information
5. Initialize a new CoreGenerator object with the Person as argument.
```
...
else {
    Person user = new Person(name);
    user.setPassword(password);
    user.setPin(pin);
    // alternatively, you can use Person(name, password, pin) if you want!
    coreGenerator = new CoreGenerator(user);
...
```
6. If remember me box is checked, pass the Person object into the rememberMe method in LucyIO Object
```
...
    if (remember_me_box)
        lucyIO.rememberMe(user);

    // continue to password generating window.
}
```

## Generating a password in the main window
Invoking the getPassword method with service name, password number, password length, and key arguments from the CoreGenerator object gets you the password as String.  

Example:  
```
String password = coreGenerator.getPassword(String service, int passNum, int len, byte key);
```

## How to translate the checkboxes from boolean to byte for the key
Use the boolToKey method from LucyUtils class, like so  
```
// LucyUtils object creation isn't required as it uses static methods
byte key = LucyUtils.boolToKey(Boolean lowercase, Boolean uppercase, Boolean numeric, Boolean symbol);
```

## Copy password to clipboard
Use the copyText method from LucyUtils class and add the string you want copied as argument.  
```
// LucyUtils object creation isn't required as it uses static methods
LucyUtils.copyText(String s);
```

## Log an user out
Use the logOut method from the LucyIO Object to log the user out then direct the user to the login screen
```
// Assuming that a LucyIO object was already created
lucyIO.logOut();
```

# Back-end developers
For more information, read the documentation in the code