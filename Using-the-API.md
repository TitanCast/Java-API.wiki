## Before you Begin

Before you begin it's important to understand that:

* `TitanCastApplication` is a class which you should *instantiate* and not extend. It is basically a small wrapper for 4 fields of information (this is the case in all of the official APIs), so extending it would be possible but would require more effort than necessary.

* `TitanCastDevice` is where all the action actually happens. All events and useful methods are used here. A `TitanCastDevice` only requires a `TitanCastApplication` to give the application's information to the app in preliminary communications. 

We recommend on keeping your TitanCast integration as central as possible; don't spread out the classes everywhere. Try to keep it contained.

---

## Example Code - Instantiating `TitanCastApplication`

```java
import com.hydrabolt.titancast.javaapi.ApplicationIcon;
import com.hydrabolt.titancast.javaapi.TitanCastApplication;

public class MainActivity {
    public static void main( String[] args ) {


        TitanCastApplication myApplication = new TitanCastApplication(
                "My Application",
                "This is a description of My Application"
                "http://some.url/controller/",
                new ApplicationIcon()
        );


    }
}

```

This example shows the creation of an application with 4 fields; **Application Name, Description, Casting URL and Icon**.

Your application name and description are self-explanatory and your Casting URL is the location where you can find the controller. Your `ApplicationIcon` is your application's icon, and to generate one you can pass it either a `File` which will be base-64 encoded into a valid image or a `String` which is already a base-64 image. If a blank constructor is used, the default value of `#none#` will be used and your application will not use an icon.