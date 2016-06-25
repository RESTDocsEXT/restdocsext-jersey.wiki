### Welcome to the RESTDocsEXT Jersey wiki!

Spring RESTDocsEXT Jersey is an extension of the [Spring REST Docs][1], that allows for creating REST API documentation snippets, in a [Test Driven][2] way, using the [Jersey/JAX-RS Client][3]. Currently, the officially support client/testing frameworks to use Spring REST Docs are [Spring MockMvc][4] and [RestAssured][5]. Though the RestAssured support may also be used a client to test Jersey applications, this project is aimed at users who would use Jersey client and would like to stick to what they are used to. Aside from directly using the client, this project also ties in seamlessly when using [Jersey Test Framework][6].

This wiki will into details about this implementation in particular, but _will not_ go in depth on how to use the core Spring REST Docs APIs. There is not really anything special about how the core APIs are used in connection to this project. Therefore, for more information on how to use the core APIs, have a look at the [reference documentation for Spring REST Docs][7].

If you have any issues or feature requests, please feel free to submit one. 

[1]: https://projects.spring.io/spring-restdocs/
[2]: https://en.wikipedia.org/wiki/Test-driven_development
[3]: https://jersey.java.net/documentation/latest/client.html
[4]: http://docs.spring.io/spring-security/site/docs/current/reference/html/test-mockmvc.html
[5]: https://github.com/rest-assured/rest-assured
[6]: https://jersey.java.net/documentation/latest/test-framework.html
[7]: http://docs.spring.io/spring-restdocs/docs/1.1.0.RELEASE/reference/html5/
