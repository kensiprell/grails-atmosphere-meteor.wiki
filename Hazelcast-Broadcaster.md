Step by step instruction on how to use HazelcastBroadcaster instead of Default one:

Add an extra param In AtmoshepreMeteorConfig initParams: 

"org.atmosphere.cpr.broadcasterClass": "com.pf.atmosphere.HazelcastBroadcaster"

Add HazelcastBroadcaster class to your classpath (link to the sources is available in the documentation)

Add two dependencies to the dependencies section in BuildConfig:

```
compile 'com.hazelcast:hazelcast:3.1.6' // hazelcast core
compile 'com.hazelcast:hazelcast-cloud:3.1.6' // in case you use AWS
```

By default hazelcast doesn't create a config file and it uses the default one which is located in the lib itself. There are two options on how to configure it: 

a) XML Configuration; 

b) Programmatic Configuration. See http://www.hazelcast.org/docs/2.1/manual/html/ch12.html for more details.

Replace DefaultBroadcaster usage in your code.

Contributed by [oleg-gumeniuk](https://github.com/oleg-gumeniuk).