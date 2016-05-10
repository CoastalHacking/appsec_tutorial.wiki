For this exercise we'll diving into XSS a bit more. We'll cover the following:

* Running [JUnit 4][junit] test cases.
* Remedying XSS via input validation or output encoding.
* Introduction to the various language contexts of HTML, CSS, and JS.
* Difficulties that arise in remedying XSS.

XSS in my professional judgment is one of the hardest web application security issues to identify and remedy with correct, actionable information. In my opinion this is because it's intrinsically a difficult issue, which we'll explore. Add any amount of ignorance to an intrinsically difficult issue and the results will often be incorrect or incomplete. That is XSS.

## Exercise: Remedy via Input Validation

We know we have an XSS issue. Let's role play as the developer responsible to fix the issue. Let's also assume the security tester only communicated something like "validate the input and escape the output" instead of actionable advise. (As a security tester, I have committed the sin of vague advise more than once... I am so sorry.) Well, validating input seems reasonable, but what does that mean specifically? Let's look at the Wikipedia's [article][wikiiv] on it, cherry-picking a specific approach: 

> "Allowed character checks" Checks that ascertain that only expected characters are present in a field. For example a numeric field may only allow the digits 0-9, the decimal point and perhaps a minus sign or commas. A text field such as a personal name might disallow characters such as < and >, as they could be evidence of a markup-based security attack. An e-mail address might require at least one @ sign and various other structural details. Regular expressions are effective ways of implementing such checks. (See also data type checks below)

OK, so we could create a regular expression that matches disallowed characters. Instead of just indicating if the character is allowed or disallowed, we'll then filter out the disallowed characters, with only the allowed characters remaining. Seems sensible. So what are the disallowed characters that we should filter out?

The previous exercise mentioned the HTML 5 ["data state"][html5datastate] context. The HTML 5 spec is pretty cool in that it provides a state machine to parse its syntax. The data state context mentions these values:

* [U+0026][u0026]: ampersand `&`
* [U+003C][u003c]: less-than sign `<`
* [U+0000][u0000]: null
* End of file
* Anything else

The `<` token switches the current state (i.e. context) from the data state to the ["tag open state"][html5tagopen] / tag open context. If we can prevent this switch from occurring, and the HTML 5 parser (our browser) doesn't play games with us, we should be able to prevent the XSS issue. And to be extra safe, we'll also filter out the `>` token since we know that's also needed to end a tag, even though it doesn't cause a state transition. So let's do that!

### Data State Filter

* On your `spring-boot-jsp` project, [check out a new branch][checkout] and call it `exercise_2_xss`. (You [should be][shouldbe] at the `master` branch.)
* In the `WelcomeController` class, create the following new method:

```java
public static String filter(String input) {
  String results = input.replaceAll("[<>]", "");
  return results;
}
```

### Test Case

And our test case, since test cases rule!

* Select the `WelcomeController` class in Project Explorer, right-click on it, and navigate to `New` &rarr; `Other`.
* In the `Select a wizard` window, expand (if needed) to `Java` &rarr; `JUnit` &rarr; `JUnit Test Case` and click `Next >`
* In the `JUnit Test Case` window:
  * For the `Source folder:` entry, click `Browse...`, select `src/test/java`, and click `OK`.
  * Click `Next >`.
* In the `Test Methods` window select `filter(String)` under `WelcomeController` and click `Finish`.

Let's modify the `WelcomeControllerTest.testFilter` method to this:

```java
public void testFilter() {
  String tainted = "<img src=x onerror=\"console.log('xss')\" />";
  String actual = WelcomeController.filter(tainted);
  String expected = "img src=x onerror=\"console.log('xss')\" /";
  assertEquals(expected, actual);
}
```

* In the Project Explore view, right-click on the `testFilter` method, navigate to `Run As` &rarr; `1 JUnit Test`. The JUnit view should appear in Eclipse with the pleasant green bar showing our test performs as expected!

Alright! We wrote a method and tested it out. We feel pretty confident in this approach, so let's now introduce this method into our code. Since we're using EL expressions we'll define a [tag library descriptor][java5tld] to wrap this static method, use it in the JSP, and manually verify the results.

### Tag Library Descriptor

* On the `WEB-INF` directory in the Project Explorer view, right-click and navigate to `New` &rarr; `File`.
* In the `File` window, in the `File name:` entry enter `security.tld` and click `Finish`.
* In the `security.tld` file, paste in the following:

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<taglib 
    xmlns="http://java.sun.com/xml/ns/javaee"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-jsptaglibrary_2_1.xsd"
    version="2.1">

    <display-name>Security Functions</display-name>
    <tlib-version>1.0</tlib-version>
    <short-name>s</short-name>
    <uri>http://coastalhacking.us/security</uri>

    <function>
        <name>filter</name>
        <function-class>us.coastalhacking.tutorials.springbootjsp.jsp.WelcomeController</function-class>
        <function-signature>java.lang.String filter(java.lang.String)</function-signature>
    </function>
</taglib>
```

* Save `WEB-INF/security.tld` and now open up `welcome.jsp`.
* Add a new line to import the tag library (line 5) to `welcome.jsp`:
```jsp
...
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<%@ taglib prefix="s" uri="http://coastalhacking.us/security" %>
...
```

* Use it:

```jsp
...
<body>
    foo: ${s:filter(param.foo)} <br />
    bar: ${s:filter(bar)} <br />
</body>
...
```

Now, start the TomEE server, start up ZAP, and send the following request to the web app: [[http://localhost:8080/?foo=%3Cimg%20src=x%20onerror=%22console.log%28%27foo%27%29%22%20/%3E&bar=%3Cimg%20src=x%20onerror=%22console.log%28%27bar%27%29%22%20/%3E]].

Awesome! The new method filters out the disallowed characters, preventing the XSS. Let's go shopping!

## Exercise: HTML, CSS, and JavaScript Contexts

XXX


[junit]: http://junit.org/junit4/
[checkout]: ../wiki/Exercise-1%3A-Introduction-to-XSS-and-Spring#setup
[shouldbe]: ../wiki/Exercise-1%3A-Introduction-to-XSS-and-Spring#commit-changes
[exercise1]: ../wiki/Exercise-1%3A-Introduction-to-XSS-and-Spring
[wikiiv]: https://en.wikipedia.org/wiki/Data_validation#Validation_methods
[html5datastate]: https://www.w3.org/TR/html5/syntax.html#data-state
[u0026]: http://www.fileformat.info/info/unicode/char/0026/index.htm
[u003c]: http://www.fileformat.info/info/unicode/char/003c/index.htm
[u0000]: http://www.fileformat.info/info/unicode/char/0000/index.htm
[html5tagopen]: https://www.w3.org/TR/html5/syntax.html#tag-open-state
[java5tld]: http://docs.oracle.com/javaee/5/tutorial/doc/bnamu.html