# Objects
## properties to map
```groovy
intCmd.class
       .declaredFields
       .findAll { !it.synthetic }
       .collectEntries{[it.name, intCmd."$it.name"]}
```
### can also use slurper
```groovy
class BaseObject {
  Map asMap() {
    def jsonSlurper = new groovy.json.JsonSlurperClassic()
    Map map = jsonSlurper.parseText(this.asJson())
    return map
  }
  String asJson(){
    def jsonOutput = new groovy.json.JsonOutput()
    String json = jsonOutput.toJson(this)
    return json
  }
}
```

# Object Extensions
## if you don’t know the  name of method at runtime
`   peter.invokeMethod(“walk”, 10)`

# MetaProgramming
## to invoke a property dynamically
    ` obj[usrRequestedProperty], obj.”$usrRequestedProperty”`
##  iterate over an objects properties
` obj.properties.each {}`

##  check if property exists
 ` object.hasProperty(methodName)`
## iterate through objects methods
  `   object.methods.each{}`
## iterate through methods
      `test.metaClass.methods.each{ method -> if (method.name == ‘thismethod’) method.invoke(arg)}`
##  check if method exists
  ` object.respondsTo(methodName)     `