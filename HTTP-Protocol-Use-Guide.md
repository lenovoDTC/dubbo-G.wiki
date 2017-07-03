1. Without Annotation
````````````
package com.demo;
public interface DemoService {
     public String set (String name);
     public String set (int age);
     public String set (String name, int age);
}

public class DemoServiceImpl implements DemoService {
     public String set (String name) { return "true"; }
     public String set (int age) {return "true";}
     public String set (String name, int age) {return "true";}
}

Use HTTP without annotation, the same method name, the type or number of parameters are different.

**Access URL : http://ip:port/#package.name#.#interface.name#/#method.name#?#parameter[0].name#=#value#&....**

But, there are same access url for the demo of method overloading, so, wo can use the access url the parameter types added.
Access URL : http://ip:port/#package.name#.#interface.name#/#method.name#(#parameterTypes[0]#, ....)?#parameter[0].name#=#value#&....

for example:
ip : 127.0.0.1 port:20880
The Access URL of DemoService:
* set (String name):
*        http://127.0.0.1:20880/com.demo.DemoService/set(String)?name=john
* set (int age)
*        http://127.0.0.1:20880/com.demo.DemoService/set(int)?age=100
* set (String name, int age)
*        http://127.0.0.1:20880/com.demo.DemoService/set(String, int)?name=john&age=100
````````````
2. With Annotation
````````````
package com.demo;
public interface DemoService {
     public String set (String name);
     public String set (int age);
     public String set (String name, int age);
}

public class DemoServiceImpl implements DemoService {
     @Mapping("/setName")
     public String set (String name) { return "true"; }
     @Mapping("/setAge")
     public String set (int age) {return "true";}
     @Mapping("/setNameAndAge")
     public String set (String name, int age) {return "true";}
}

**Access URL : http://ip:port/#{Mapping.URL}#?#parameter[0].name#=#value#&....**

For example :
The Access URL of DemoService:
* set (String name):
*        http://127.0.0.1:20880/setName?name=john
* set (int age)
*        http://127.0.0.1:20880/setAge?age=100
* set (String name, int age)
*        http://127.0.0.1:20880/setNameAndAge?name=john&age=100
````````````