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