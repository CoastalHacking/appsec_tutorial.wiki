At the end of this exercise, you will be introduced to the following topics:

* Cross-site scripting
* JSPs and Expression Language
* Spring models and view resolution
* Commit our results to git

## XSS

From the [Common Weakness Enumeration (CWE)][cwe] description of [XSS][cwe79]:

> Cross-site scripting (XSS) vulnerabilities occur when:

> 1. Untrusted data enters a web application, typically from a web request.
> 2. The web application dynamically generates a web page that contains this untrusted data.
> 3. During page generation, the application does not prevent the data from containing content that is executable by a web browser, such as JavaScript, HTML tags, HTML attributes, mouse events, Flash, ActiveX, etc.
> 4. A victim visits the generated web page through a web browser, which contains malicious script that was injected using the untrusted data.
> 5. Since the script comes from a web page that was sent by the web server, the victim's web browser executes the malicious script in the context of the web server's domain.
> 6. This effectively violates the intention of the web browser's same-origin policy, which states that scripts in one domain should not be able to access resources or run code in a different domain.

XSS is generally described as reflected, persisted, and DOM-based. (Refer the CWE XSS page for a breakdown of these terms; the [OWASP XSS][owaspxss] also describes these labels.) Through experience, these labels are often inadequate and not intuitive for developers. For example, what do you call a payload that is persisted and then executed because of DOM interaction? A DOM-based persisted XSS? How is that different than a DOM-based XSS or a persisted XSS? Does it require different remediation? What about a payload that is broadcasted to all users of an application via a [pub/sub][pubsub] service, executed via some DOM method? It's not persisted but it can affect all users of an application like a persisted XSS issue...

The point above is to not get lost in the label. Rather, focus on understanding what the issue is and how to remedy it. For the rest of the tutorials, we will not differentiate between reflected, persisted, DOM, or whatever. Rather, we'll take the view of a developer who has to understand the issue and how to fix it.

## Setup

* Stop the running TomEE / Tomcat server by navigating to the `Servers` tab. If the server has `[Started, Synchronized]` appended to it, select the server and clicking the red square button to stop it. It should be in the `[Stopped, Synchronized]` state.
* Right-click on the `spring-boot-jsp` project in Eclipse, navigate to `Team` &rarr; `Switch To` &rarr;
* In the `Create a new branch` window, in the `Branch name:` text box, enter a name of `execise_1_xss` and click `Finish`.

## Exercise: First XSS

* In Eclipse's Project Explorer view, expand `Deployed Resources` &rarr; `webapp` &rarr; `WEB-INF` &rarr; `jsp` &rarr; `welcome.jsp`, double-clicking on `welcome.jsp` to bring it up in its editor.
* Edit the content between `<body>` and `</body>` tags as so:

```jsp
<body>
    ${param.foo}
</body>
```

* Save the file.
* Start up the TomEE server again by navigating to the `Servers` tab, selecting the server, and clicking on the green arrow. It should now have `[Started, Synchronized]` appended to it. (For whatever reason hot deploy isn't working, making the stopping and restarting of Tomcat needed...)
* In your browser:
  * Right-click and select `Inspect Element` in Firefox or `Inspect` in Chrome.
  * Select the `Console` tab.
  * Enter `http://localhost:8080/?foo=%3Cimg%20src=x%20onerror=%22console.log%28%27foo%27%29%22%20/%3E`.
  * Note that you see `foo` in your console log.
* In ZAP:
  * In the bottom panel, click on the `History` tab and select the just sent request.
  * In the upper right panel, click on the `Response` button. You should see something like this (trimmed):

```html
[...]
<body>
    <img src=x onerror=console.log('foo')/>
</body>
```

Let's deconstruct what's going on, starting with the [JSP][jsp] `welcome.jsp`. The line `${param.foo}` uses the syntax of [Unified Expression Language][uel] (or EL for short). In JSPs (and [JSFs][jsf]) there exist a set of "implicit objects", of which `param` in one. (See [JSR 245][jsr245] Section "JSP.1.8.3" for a listing of all implicit objects.) The EL expression `param.foo` in general references the list of request parameters, specifically the `foo` parameter. (There are cases, skipped for now, where `param` does not reference request parameters.) The value (if any - try sending a request without the `foo` parameter) is then interpolated directly into the JSP, within an HTML 5 ["data state"][datastate] context. No filtering, no escaping. What you see is what you get.

The payload itself is an [`img` element][img], whose `src` attribute references a non-existent "x" resource. (Check your ZAP history again; you'll see that your browser sent a request to `http://localhost:8080/x`.) Since this resource didn't exist, the JavaScript [`onerror`] event handler is called, which we provided. The value logs to the browser console the word "foo". This is, in essence, cross-site scripting. Think of it as executing JavaScript via a payload not provided by the developer of the application. It doesn't matter if the payload is malicious or not, just that the payload came from an untrusted (user-controlled) source versus trusted (developer-controlled).

## Exercise: Second XSS

Go back to `welcome.jsp`, edit and save it as so:

```jsp
[...]
<body>
    ${param.foo}
    ${bar}
</body>
```

In the project, navigate to `Java Resources` &rarr; `src/main/java` &rarr; `us.coastalhacking.tutorials.springbootjsp.jsp` &rarr; `WelcomeController.java` and double-click it to edit.

* In the `WelcomeController.welcome` method signature:
  * After `model`, enter `, @` and then press Ctrl+Space for auto-completion
  * Select `RequestParam` from the dropdown list. This will also automatically add an `import` line above.
  * Then finish it with ` String bar`. The method signature should look like so:
```java
public String welcome(Map<String, Object> model, @RequestParam String bar) {
```

* In the method body, before the `return` statement, add the following line:
```java
    model.put("bar", bar);
```

The fully modified method should look like so:
```java
@RequestMapping("/")
public String welcome(Map<String, Object> model, @RequestParam String bar) {
  model.put("time", new Date());
  model.put("message", this.message);
  model.put("bar", bar);
  return "welcome";
}
```

* Save the file. You may have to republish Tomcat. In the `Servers` tab, select the Tomcat server and click the green arrow to restart.
* Send the following request: `http://localhost:8080/?foo=foo&bar=%3Cimg%20src=x%20onerror=%22console.log%28%27bar%27%29%22%20/%3E`

In ZAP, select the correct request and view its response. You should see something like so:

```html
[...]
<body>
    foo
    <img src=x onerror="console.log('bar')" />
</body>
```

So we can tell from the payload that it also executed JavaScript (as noted by the "bar" value being displayed in the browser console). However, the _data flow_ is much different.

## Spring Primer

[Spring][springio] is a popular Java web application framework. Refer to their [tutorial section][springtutorial] for more information on the various Spring components, especially the Spring MVC [one][springmvctut]. This exercise only skims the functionality offered by Spring.

[Spring MVC][springmvc] introduces the Model-View-Controller (MVC) pattern. From [Wikipedia][mvcwiki]:

> The model directly manages the data, logic and rules of the application.

> A view can be any output representation of information, such as a chart or a diagram. Multiple views of the same information are possible, such as a bar chart for management and a tabular view for accountants

> The third part, the controller, accepts input and converts it to commands for the model or view.

In the `WelcomeController.welcome` method, a [Map][javamap] is passed in as a parameter. Values placed in this Map are implicitly exposed to the `welcome.jsp`, scoped to the request scope by default (See [JSR 245], Section JSP.1.8.2, for a discussion on the different scopes available to a JSP.) That is, the keys in this map can be directly accessed by the JSP, as demonstrated by the `${bar}` EL expression.

Spring uses the [`@RequestParam`][requestparam] annotation to bind a method parameter to an HTTP request parameter. In the `welcome` method, Spring looks for a `bar` HTTP parameter. If present, its value is used as the value of the `bar` String variable.

This method, or using MVC parlance - controller, also introduces the concept of _view resolution_. The return value of the method is the string value `welcome`. Spring has numerous ways to configure view resolution: declarative XML, explicitly via Java code, etc. In this [Spring Boot][springboot] application, the file `src/main/resources/application.properties` contains the following:

```ini
spring.view.prefix: /WEB-INF/jsp/
spring.view.suffix: .jsp
application.message: Hello Phil
```

From the Spring Boot documentation on [how to configure view resolution][springbootvr]:

> An InternalResourceViewResolver with bean id ‘`defaultViewResolver`’. This one locates physical resources that can be rendered using the `DefaultServlet` (e.g. static resources and JSP pages if you are using those). It applies a prefix and a suffix to the view name and then looks for a physical resource with that path in the servlet context (defaults are both empty, but accessible for external configuration via `spring.mvc.view.prefix` and `spring.mvc.view.suffix`). It can be overridden by providing a bean of the same type.

(Note: the `spring.view.prefix` and `spring.view.suffix` keys [have been deprecated][springviewdep], but still work.)

Paraphrasing the Spring documentation, when the value `welcome` is interpreted by Spring, it will construct a path of `/WEB-INF/jsp/` + `welcome` + `.jsp` and look for a resource at that location. The web app we have happens to have a JSP just at that location :) Spring then [forwards][rdforward] the request to the JSP, populating the scope with values placed in the `model` map. `welcome.jsp` processes the `${bar}` EL expression by examining its request scope. Spring populated the request scope key `bar` with a value originating from the HTTP request, which is under our control. Whew! That's a lot going on in just a couple lines of code.

## Commit Changes

At the end of each exercise, we'll commit our changes to the feature branch we checked out, and then merge those changes into our main `master` branch.

* Stop the running Tomcat server.
* Right-click on the project, navigate to `Team` &rarr; `Commit...`
* In the `Commit Changes to Git Repository` window:
  * Enter whatever message you want, such as "First XSS!"
  * Ensure the files `WelcomeController.java` and `welcome.jsp` are selected.
  * Click on the `Commit` button.
* Right-click on the project, navigate to `Team` &rarr; `Switch To...` &rarr; `master`.
* Once the `master` branch is checked out, right-click on the project, navigate to `Team` &rarr; `Merge...`
* In the `Merge 'master'` window:
  * Select `exercise_1_xss`
  * Click `Merge`
* In the `Merge Result` window, click `OK`.

# Summary

A bunch of concepts were introduced. We talked about XSS and introduced one in our code. We also introduced JSPs, EL expressions, and the request scope. We touched on the model-view-controller pattern and one of Spring's approaches to models, controllers, and views. Lastly, we committed our results in git and then merged those results onto our `master` branch.

When you're ready, head on over to [Exercise 2][exercise2]!

[cwe]: https://cwe.mitre.org/index.html
[cwe79]: https://cwe.mitre.org/data/definitions/79.html
[pubsub]: https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern
[owaspxss]: https://www.owasp.org/index.php/Cross-site_Scripting_(XSS)
[jsp]: https://en.wikipedia.org/wiki/JavaServer_Pages
[uel]: https://en.wikipedia.org/wiki/Unified_Expression_Language
[jsr245]: http://download.oracle.com/otndocs/jcp/jsp-2_3-mrel2-eval-spec/
[jsf]: https://en.wikipedia.org/wiki/JavaServer_Faces
[datastate]: https://www.w3.org/TR/html5/syntax.html#data-state
[img]: https://www.w3.org/TR/html5/embedded-content-0.html#the-img-element
[onerror]: https://www.w3.org/TR/html5/webappapis.html#handler-onerror
[springio]: http://spring.io/
[springtutorial]: http://spring.io/guides#tutorials
[springmvctut]: http://spring.io/guides/gs/serving-web-content/
[springmvc]: http://docs.spring.io/autorepo/docs/spring/4.2.x/spring-framework-reference/html/mvc.html
[mvcwiki]: https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller
[javamap]: https://docs.oracle.com/javase/8/docs/api/java/util/Map.html
[springboot]: http://projects.spring.io/spring-boot/
[springbootvr]: https://docs.spring.io/spring-boot/docs/current/reference/html/howto-spring-mvc.html#howto-customize-view-resolvers
[springviewdep]: https://github.com/spring-projects/spring-boot/issues/3458
[rdforward]: http://docs.oracle.com/javaee/7/api/javax/servlet/RequestDispatcher.html#forward-javax.servlet.ServletRequest-javax.servlet.ServletResponse-
[requestparam]: https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/web/bind/annotation/RequestParam.html
[exercise2]: ../wiki/Exercise-2%3A-XSS%2C-Remedies%2C-and-Contexts