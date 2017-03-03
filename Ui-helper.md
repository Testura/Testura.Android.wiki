Here I will document UI helper methods and examples 

## Waiting for any ui object

### Scenario 

You're clicking on a login button and multiple things can happen:

* You're already logged in and are transfered to a main page
* You're not logged in an have to provide login information 

We first create two gui object: 

```c#
var main = device.Ui.CreateUiObject(With.ResourceId("mainPage"));
var login = device.Ui.CreateUiObject(With.ResourceId("login"));
```

We then wait for _any_ of them: 

```c#
var foundObject = UiWait.ForAny(10, main.IsVisible, login.IsVisible);
```

And finally check which one of them that we found: 

```c#
if(foundObject == main)
{
  //Do x
}
else
{
  //Do y 
}
```

