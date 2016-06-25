This page will explain how to use the main component of this project, which is the client API, and how it works under the hood. It will also go into some explaining about the reasoning we chose to go this route, and some of the pros and cons. It is recommended to read this entire page in order and in it's entirety.

* [How to Use](#usage)
    * [Dependencies](#dependencies)
    * [Using the Client](#usingClient)
    * [Jersey Test Framework](#jerseyTestFramework)
        * [JUnit Support](#junit)
        * [TestNG Support](#testng)
    * [Test Output](#testOutput)
    * [Adding More Snippets](#moreSnippets)
* [Under the Hood](#underHood)
* [Reasoning](#reasoning)
* [Pros and Cons](#prosCons)
* [Some Important Usage Notes](#notes)

<a name="usage"></a>
### How to Use

To first get started, you will need to add the dependency. Because the project is dependent on Jersey client and a couple of other Jersey dependencies, it is recommended that you override these transitive dependencies to match the version of Jersey you are using. This will ensure that there are no version conflicts. 

<a name="dependencies"></a>
#### Dependencies

For Maven users, you can add add the following

```xml
<dependencies>
    <dependency>
        <groupId>io.github.restdocsext</groupId>
        <artifactId>restdocsext-jersey</artifactId>
        <version>${restdocsext.jersey.version}</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.glassfish.jersey.core</groupId>
        <artifactId>jersey-client</artifactId>
        <version>${your.jersey.version}</version>
    </dependency>
    <dependency>
        <groupId>org.glassfish.jersey.media</groupId>
        <artifactId>jersey-media-json-jackson</artifactId>
        <version>${your.jersey.version}</version>
    </dependency>
    <dependency>
        <groupId>org.glassfish.jersey.media</groupId>
        <artifactId>jersey-media-multipart</artifactId>
        <version>${your.jersey.version}</version>
    </dependency>
</dependencies>
```
The `${your.jersey.version}` should be the version of Jersey you are using for your project. The `${restdocsext.jersey.version}` is the RESTDocsEXT Jersey version. See [the project Homepage][1] for the latest version. It is recommended you only use this project's dependency in a `test` scope, for reasons that will be mentioned later on in [Under the Hood](#underHood).

For Gradle users, this projects artifacts are hosted on Bintray, jcenter, and Maven Central. So you can use any of the three repositories shown below

```groovy
repositories {
    maven {
        url 'https://dl.bintray.com/psamsotha/RESTDocsEXT'
    }
    jcenter()
    mavenCentral()
}

dependencies {
    testCompile "io.github.restdocsext:restdocsext-jersey:$restdocsJerseyVersion"
    compile "org.glassfish.jersey.core:jersey-client:$yourJerseyVersion"
    compile "org.glassfish.jersey.media:jersey-media-multipart:$yourJerseyVersion"
    compile "org.glassfish.jersey.media:jersey-media-json-jackson:$yourJerseyVersion"
}
```

For the latest version, please see the [project homepage][1].

<a name="usingClient"></a>
#### Using the Client

If you have used the [Jersey Client API][2] before, you probably have never _directly_ used the _Jersey_ client APIs, but accessed it using standard JAX-RS client APIs. As Jersey is an implementation of the JAX-RS specification, using the standard APIs would actually result in transparently using Jersey's implementation. For example to get a `Client` instance, using the standard JAX-RS APIs, you most likely have done this before

```java
Client client = ClientBuilder.newClient();
```

To make a request, you would use the `client` to do something like

```java
Client client = ClientBuilder.newClient();
WebTarget target = client.target(url);
Response response = target.path("/path")
        .queryParam("param", "value")
        .request()
        .header("X-Header", "value")
        .get();
```

To use the client with RESTDocsEXT Jersey, absolutely nothing changes from this. You use the client in the exact same way. The only difference is that when you actually want to perform a documentation operation, you just register the necessary components with the `WebTarget`

```java
Response response = client.target(uri)
        .register(document("get-simple"))
        .register(documentationConfiguration(this.documentation))
        .path("/path")
        .queryParam("param", "value")
        .request()
        .header("X-Header", "value")
        .get();
```

The `document` and `documentationConfiguration` methods will be explained below in the examples.

<a name="jerseyTestFramework"></a>
#### Jersey Test Framework

When using Jersey Test Framework, you generally will not need to explicitly create the client. For example your test might look something like

```java
public class ResourceTest extends JerseyTest {
    ...
    @Test
    public void testIt() {
        Response response = target("/path").request().get();
    }
}
```

Here the call the `target` actually returns a `WebTarget` instance that is created in the the background using the came `Client/WebTarget` creation syntax as shown above. Again, using RESTDocsEXT Jersey, nothing changes. You will continue to use this same exact syntax, with no change. Below are complete examples (with some explanation) using both the more commonly used JUnit support for the framework, and also the TestNG support for the framework. 

To use Jersey Test Framework with JUnit, you would add the below dependency The core test framework supports both JUnit and TestNG, so for which ever one you decide the use, the test framework dependency will be the same


To use Jersey Test Framework with JUnit, you would add the following dependency

**Maven**

```xml
<dependency>
    <groupId>org.glassfish.jersey.test-framework.providers<groupId>
    <artifactId>jersey-test-framework-provider-inmemory</artifactId>
    <version>${your.jersey.version}</version>
    <scope>test</scope>
</dependency>
```

**Gradle**

```groovy
// should be all on one line
testCompile "org.glassfish.jersey.test-framework.providers
             :jersey-test-framework-provider-inmemory
             :$jerseyVersion"
```

Please have a look at [the Jersey documentation][3] for other support containers, aside from the in-memory one used here. One thing to note about the in-memory provider, is that is does not support using Servlet APIs like `HttpServletRequest` and `ServletContext`. If you aren't using any of the Servlet APIs in your project, then the in-provider is a good fit, as it is faster than running a real server using the other providers.

<a name="junit"></a>
##### JUnit Support

Below is an example using the JUnit support.

```java
// Other imports excluded for brevity
import org.springframework.restdocs.JUnitRestDocumentation;

import static io.github.restdocsext.jersey.JerseyRestDocumentation.document;
import static io.github.restdocsext.jersey.JerseyRestDocumentation.documentationConfiguration;
import static org.hamcrest.CoreMatchers.is;
import static org.hamcrest.MatcherAssert.assertThat;
import static org.springframework.restdocs.operation.preprocess.Preprocessors.preprocessRequest;
import static org.springframework.restdocs.operation.preprocess.Preprocessors.removeHeaders;

public class JUnitSimpleDocumentation extends JerseyTest {

    @Rule
    public JUnitRestDocumentation documentation  // < 1 >
            = new JUnitRestDocumentation("build/generated-snippets");

    @Path("test")
    public static class TestResource {
        @GET
        public String getSimple() {
            return "SimpleTesting";
        }
    }

    @Override
    public ResourceConfig configure() {
        return new ResourceConfig(TestResource.class);
    }

    @Test
    public void getSimple() {
        final Response response = target("test")
                .register(documentationConfiguration(this.documentation))  // < 2 >
                .register(document("get-simple-junit",  // < 3 >
                        preprocessRequest(removeHeaders("User-Agent"))))  // < 4 >
                .request()
                .get();
        assertThat(response.getStatus(), is(200));
        assertThat(response.readEntity(String.class), is("SimpleTesting"));
    }
}
```

1. The is the JUnit rule that required for Spring REST Docs to store context information about the current documentation operation. The value passed to the `JUnitRestDocumentation` constructor is the directory where the generated snippets should be stored. In a Gradle project, you generally want this in the `build` directory, whereas in a Maven project, you will probably want it in the `target` directory.

2. This is the configuration of the documentation.

3. The component returned from the static document method is the component that handles the actual documentation. There are many thing that can be configure within the context of this method call.

4. Here we are setting a pre-processor telling Spring REST Docs to exclude the `User-Agent` header from all the documentation snippets. Jersey Test Framework seems to add this header, so we want it removed.

<a name="testng"></a>
##### TestNG Support

For TestNG support, you should also remember to add the TestNG dependency. Though the test framework supports TestNG, it doesn't include it as runtime dependency, so we should add it ourselves.

**Maven**

```xml
<dependency>
    <groupId>org.testng</groupId>
    <artifactId>testng</artifactId>
    <version>6.8</version>
    <scope>test</scope>
</dependency>
```

**Gradle**

```groovy
dependencies {
    testCompile "org.testng:testng:6.8"
}
```

For Gradle users you should also add the following to the the `TestNG` to actually run the tests.

```groovy
tests {
    useTestNG()
}
```

I forgot to add this while testing this example and spent a pit of time trying to figure out what the heck the problem was. Maybe you can guess I am not a TestNG user :-)

Below is the complete example. I have included all the imports here, as they may not be as obvious as when working with JUnit

```java
import java.lang.reflect.Method;
// some imports excluded for brevity
import org.testng.annotations.AfterMethod;
import org.testng.annotations.BeforeMethod;
import org.testng.annotations.Test;

import static io.github.restdocsext.jersey.JerseyRestDocumentation.document;
import static io.github.restdocsext.jersey.JerseyRestDocumentation.documentationConfiguration;
import static org.hamcrest.CoreMatchers.is;
import static org.hamcrest.MatcherAssert.assertThat;
import static org.springframework.restdocs.operation.preprocess.Preprocessors.preprocessRequest;
import static org.springframework.restdocs.operation.preprocess.Preprocessors.removeHeaders;

public class TestNGSimpleDocumentation extends JerseyTestNg.ContainerPerMethodTest {
    
    private final ManualRestDocumentation restDocumentation =  // < 1 >
		new ManualRestDocumentation("build/generated-snippets");
    
    @BeforeMethod
    public void setUp(Method method) {
        this.restDocumentation.beforeTest(getClass(), method.getName()); // < 2 >
    }
    
    @AfterMethod
    public void takeDown() {
        this.restDocumentation.afterTest();  // < 3 >
    }
    
    @Path("test")
    public static class TestResource {
        @GET
        public String getSimple() {
            return "SimpleTesting";
        }
    }

    @Override
    public ResourceConfig configure() {
        return new ResourceConfig(TestResource.class);
    }

    @Test
    public void getSimple() {
        final Response response = target("test")
                .register(documentationConfiguration(this.restDocumentation))  // < 4 >
                .register(document("get-simple-testng",  // < 5 >
                        preprocessRequest(removeHeaders("User-Agent"))))  // < 6 >
                .request()
                .get();
        assertThat(response.getStatus(), is(200));
        assertThat(response.readEntity(String.class), is("SimpleTesting"));
    }
}
```

<a name="testOutput"></a>
#### Test Output

Below is an example using the JUnit support.

<a name="underHood"></a>
### Under the Hood

As mentioned previously, you can obtain a `Client` instance, by doing the following.

```java
Client client = ClientBuilder.newClient();
```

If you are using the `jersey-client`, the result from this code will an instance of `JerseyClient`, which implements the `Client` interface.

It works the same way with RESTDocsEXT Jersey. If you have RESTDocsEXT Jersey on the classpath, the previous code will not result in a `JerseyClient`, but instead a `RestdocsClient`. This all happens transparently under the hood, just using the standard JAX-RS client APIs.

To make any use of the `Client`, you most likely have also worked with the `WebTarget`, which is also a standard JAX-RS client API. For instance you may have seen this

```java
Client client = ClientBuilder.newClient();
WebTarget target = client.target(url);
```

Normally using the Jersey client, the resulting `WebTarget` instance would actually be an instance of `JerseyWebTarget`. Most people don't know this, and rightly so. There usually is never a need to have to use the `JerseyWebTarget` implementation directly.

This same rule of transparency applies when using RESTDocsEXT Jersey. If you have RESTDocsEXT Jersey on the classpath, the above `WebTarget` would actually be a `RestdocsWebTarget` instance.

So how does it all work?


<a name="reasoning"></a>
### Reasong

<a name="prosCons"></a>
### Pros and Cons

<a name="notes"></a>
### Some Important Usage Notes

* Spring REST Docs allows for documenting path parameters. For example if yoru endpoint supports a template of `/api/pets/{petId}`, you can document the `petId` path parameter. To get support for this, you should construct your requests with the templates, and then replace them. Under the hood the template will be extracted.

        target("/api/pets/{petId}")
            .resolveTemplate("petId", "1")
            .request().get();
        // or
        target("/api/pets")
            .path("{petId}")
            .resolveTemplate("petId", "1")
            .request().get();

[1]: https://github.com/RESTDocsEXT/restdocsext-jersey
[2]: https://jersey.java.net/documentation/latest/client.html
[3]: https://jersey.java.net/documentation/latest/test-framework.html#d0e17362