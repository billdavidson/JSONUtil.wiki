#### Getting Started
You will need to have [Apache Commons Logging](http://commons.apache.org/proper/commons-logging/).  For building and testing, it is included as a Maven dependency in the pom.xml as well as some other dependencies for JUnit testing.  If you are using Maven, see the pom.xml for how this is done.  See the [Maven Central Repository](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22org.kopitubruk.util%22%20AND%20a%3A%22JSONUtil%22) page for the release that you want for XML to add to your pom.xml to include JSONUtil as a dependency.  If you are not using Maven, then you will have to download the jar file for the library and place it in your runtime classpath.

If you are not using Maven or a similar tool that uses dependencies for libraries, then download the library jar file for the release you are using and place the file in your application's classpath.

The API page in the Javadoc for the JSONUtil class will tell you most of what you need to know.  You send top level objects such as Maps to a static toJSON method and it returns a JSON string or writes JSON to an object that extends the java.io.Writer abstract class.

There is an interface provided called JSONAble, which JSONUtil knows to use for objects that generate their own JSON.

Configuration options are in JSONConfig, which is an optional configuration object to control validation and encoding options.

Defaults for configuration options can also be modified.  Keep in mind that doing so will affect the defaults for all JSONConfig objects created the same class loader, including those created by the JSONUtil.toJSON(...) methods that don't take a JSONConfig as an argument.

The JSONParser class will parse JSON data.  It converts Javascript objects to LinkedHashMap's with the property names being the keys.  It converts Javascript arrays to ArrayList's.  It is more permissive in the data that it accepts than the JSON standard. It allows Javascript strings with either type of quote.  It allows unquoted identifiers. It allows full Javascript numbers. It also allows ECMAScript 6 style code point escapes.

Error messages in exceptions and log messages are internationalized, though the only localizations available are currently English (default) and Spanish.  If you would like to submit other localizations or correct my Spanish, please submit an [issue](https://github.com/billdavidson/JSONUtil/issues) for this project.

###### Basic Usage:

    Integer x = 5;
    int[] a = {1,1,2,3,5,8,13};
    Map<String,Object> myData = new LinkedHashMap<>();
    myData.put("x", x);
    myData.put("a", a);
    myData.put("bundle", ResourceBundle.getBundle("some.bundle.name", locale));
    myData.put("status", "success");
    String jsonStr = JSONUtil.toJSON(myData);