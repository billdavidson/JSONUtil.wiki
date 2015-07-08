#### Getting Started
You will need to have Apache Commons Logging in your final run time class path.  For building and testing, it is included as a Maven dependency.

The API page in the Javadoc for JSONUtil will tell you most of what you need to know.  You send top level objects such as Maps to a toJSON method and it returns a JSON string or writes JSON to a Writer.

There is an interface provided called JSONAble, which JSONUtil knows to use for objects that generate their own JSON.

Configuration options are in JSONConfig, which is an optional configuration object to control validation and encoding options.

Defaults for configuration options can also be modified.  Keep in mind that that will affect the defaults for the entire class loader.