#### Getting Started
You will need to have Apache Commons Logging in your final runtime classpath.  For building and testing, it is included as a Maven dependency as well as some other dependencies for JUnit testing.

The API page in the Javadoc for JSONUtil will tell you most of what you need to know.  You send top level objects such as Maps to a static toJSON method and it returns a JSON string or writes JSON to a Writer.

There is an interface provided called JSONAble, which JSONUtil knows to use for objects that generate their own JSON.

Configuration options are in JSONConfig, which is an optional configuration object to control validation and encoding options.

Defaults for configuration options can also be modified.  Keep in mind that doing so will affect the defaults for the entire class loader.

The JSONParser class will parse JSON data.  It converts Javascript objects to LinkedHashMap's with the property names being the keys.  It converts Javascript arrays to ArrayList's.  It is more permissive in the data that it accepts than the JSON standard. It allows Javascript strings with either type of quote.  It allows unquoted identifiers. It allows full Javascript numbers. It also allows ECMAScript 6 style code point escapes.

Error messages in exceptions and log messages are internationalized, though the only localizations available are currently English (default) and Spanish.  If you would like to submit other localizations or correct my Spanish, please submit an [issue](https://github.com/billdavidson/JSONUtil/issues) for this project.

###### Basic Usage:

    Integer x = 5;
    Map<String,Object> myData = new LinkedHashMap<>();
    myData.put("x", x);
    myData.put("bundle", ResourceBundle.getBundle("some.bundle.name", locale));
    myData.put("status", "success");
    String jsonStr = JSONUtil.toJSON(myData);