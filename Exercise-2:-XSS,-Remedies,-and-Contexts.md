For this exercise we will dive into XSS a bit more, covering the following:

* Running [JUnit 4][junit] test cases.
* Writing a tag library descriptor.
* Remedying XSS via input validation or output encoding.
* Introduction to multiple contexts and the difficulties that arise in remedying XSS.
* Nested contexts.

XSS in my professional judgment is one of the hardest web application security issues to identify and remedy with correct, actionable information. We will go into detail on some reasons why it's difficult. Any ignorance around these reasons further increases the likelihood of insufficiently addressing XSS issues. XSS is not forgiving.

## Exercise: Remedy via Input Validation

We know we have an XSS issue. Let's role play as the developer responsible to fix the issue. Let's also assume the security tester only communicated something like "validate the input and escape the output" instead of actionable advise. (As a security tester, I have committed the sin of vague advise more than once... I am so sorry.) Well, validating input seems reasonable, but what does that mean specifically? Let's look at Wikipedia's [article][wikiiv] on it, cherry-picking a specific approach: 

> **Allowed character checks** Checks that ascertain that only expected characters are present in a field. For example a numeric field may only allow the digits 0-9, the decimal point and perhaps a minus sign or commas. A text field such as a personal name might disallow characters such as < and >, as they could be evidence of a markup-based security attack. An e-mail address might require at least one @ sign and various other structural details. Regular expressions are effective ways of implementing such checks. (See also data type checks below)

OK, so we could create a regular expression that matches disallowed characters. Instead of just indicating if the character is allowed or disallowed, we will filter out the disallowed characters, with only the allowed characters remaining. Seems sensible. So what are the disallowed characters that we should filter out?

The previous exercise mentioned the HTML 5 ["data state"][html5datastate] context. The HTML 5 spec is pretty cool in that it provides a state machine to parse its syntax. The data state context mentions these values:

* [U+0026][u0026]: ampersand `&`
* [U+003C][u003c]: less-than sign `<`
* [U+0000][u0000]: null
* End of file
* Anything else

The `<` token switches the current state (i.e. context) from the data state to the ["tag open state"][html5tagopen] / tag open context. If we can prevent this switch from occurring, and the HTML 5 parser (our browser) doesn't play games with us, we should be able to prevent the XSS issue. And to be extra safe, we will also filter out the `>` token since we know that's also needed to end a tag, even though it doesn't cause a state transition. So let's do that!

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

Alright! We wrote a method and tested it out. We feel pretty confident in this approach, so let's now introduce this method into our code. Since we are using EL expressions we will define a [tag library descriptor][java5tld] to wrap this static method, use it in the JSP, and manually verify the results.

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

## Exercise: Other Contexts

Let's make the following adjustments:

* `WelcomeController.welcome`: change the `@RequestParam` annotation to not make it required.
```java
public String welcome(Map<String, Object> model, @RequestParam(required=false) String bar) {
...
```

* `WelcomeController.filter`: change its method body to check for null and empty values.
```java
String results = "";
if (input != null && !input.equals("")) {
    results = input.replaceAll("[<>]", "");
}
return results;
```

* `welcome.jsp`: add a JavaScript single-quote context and deference the `baz` parameter.
```jsp
...
bar: ${s:filter(bar)} <br />
<script>
  var baz = '${s:filter(param.baz)}';
  console.log('baz:', baz);
</script>
...
```

* Re-run the JUnit `testFilter` test to make sure we didn't break anything :)
* Inspect the console on your browser and submit the following request: [[http://localhost:8080/?baz=hello]]. You should see "baz: hello" in your browser's console log, cool!
* Try payloads with a `<` or `>` character and ensure they're not present in the output. Looks good right?
* Now try this payload: [[http://localhost:8080/?baz=hello%27]]

What did you see?

I saw `SyntaxError: unterminated string literal localhost:8080:13:23` in Firefox and the following in ZAP:

```html
...
  var baz = 'hello'';
  console.log('baz:', baz);
</script>
...
```

JavaScript, an implementation of the standards-based [ECMAScript][ecma] language, can be embedded in HTML. (As can [CSS][css].)  A developer is free to inject user-controlled data into any context available. And this leads us to a dilemma: data sanitized sufficiently for one context may be insufficiently sanitized when used for another context. We designed our filter for the HTML data state context. (Alas, it's not really sufficient even for that context because we didn't address `&` or null.) We didn't design the filter for the "JavaScript single-quoted" context, as can be seen by the introduction of a [single-quote][u0027] `'` into the XSS payload.

## Exercise: Output Encoding

Thinking ahead, we can imagine this scenario: every time we want to use user-controllable data in some new context we need to update our filter to remove any special state transitioning characters for that context. We need to be diligent on using this filter on all user-controlled output. And we need to diligent on using it only for its supported contexts. Notwithstanding, this is an adequate approach.

Now let's say consumers of our application require using some special character removed via this filter. Yay for business requirements... We know that for _some_ contexts, by allowing this special character (whatever it is) we will allow a state transition, which could be exploited to execute an XSS attack. Hope is not lost! Depending upon the language and the context, we might be able to escape the special character in such a way it's not special anymore. That is, the escaping disallows the special character to perform the sensitive state transition. We call this approach output encoding or output escaping. The onus for us as developers is to know what escaper to use in which context...

### Coverity Security Library

From the [Coverity Security Library GitHub repository][csl]:

> The Coverity Security Library (CSL) is a lightweight set of escaping routines for fixing cross-site scripting (XSS), SQL injection, and other security defects in Java web applications.

Reviewing our current `welcome.jsp`, we have three uses of user-controllable data:

| Line  | Context | Code |
| --- | --- | --- |
| 10 | HTML data state | `    foo: ${s:filter(param.foo)} <br />` |
| 11 | HTML data state | `    bar: ${s:filter(bar)} <br />` |
| 13 | JavaScript single-quote | `      var baz = '${s:filter(param.baz)}';` |

We are also using EL expressions, so let's keep on using EL. Reviewing the CSL [`Escape` class documentation][cslescape] we see the following EL escaping:

* HTML data state: [`${cov:htmlEscape(...)}`][cslescapehtml]
* JavaScript single (and double) quote: [`${cov:jsStringEscape(...)}`][cslescapejssq]

So let's use those two EL functions to escape our injected user-controllable data safely.

* Add the CSL dependency via Maven by opening `pom.xml`:
  * In the `pom.xml` editor window select the `Dependencies` tab
  * Click `Add...`
* In the `Select Dependency` window:
  * In the `Enter groupId, artifactId or sha1 prefix or pattern (*):` field, start typing `com.coverity`
  * Select the `coverity-escapers` artifact (currently 1.1.1).
  * Click `OK`.
  * Save the file.

Now in `welcome.jsp`, update it to import and use the CSL escapers instead of our custom filter:

```jsp
...
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<%@ taglib prefix="cov" uri="http://coverity.com/security" %>
...
    foo: ${cov:htmlEscape(param.foo)} <br />
    bar: ${cov:htmlEscape(bar)} <br />
    <script>
      var baz = '${cov:jsStringEscape(param.baz)}';
...
```

* Save the file, restart the web application, and send the following request: [[http://localhost:8080/?foo=%3Cevil%3E&bar=%3Calsoevil%3E&baz=%27veryevil]]

What do you see in ZAP?

I see this:

```html
    foo: &lt;evil&gt; <br />
    bar: &lt;alsoevil&gt; <br />
    <script>
      var baz = '\u0027veryevil';
      console.log('baz:', baz);
    </script>
```

The `<` and `>` characters in the HTML data state have been replaced by their [character references][htmlchar]. For JavaScript, it escapes the single-quote using Unicode escape sequences ([ECMA-262][ecma262], &sect;11.8.4). Nice!

## Exercise: Nested Contexts

Another gotcha of XSS (or generally any language that supports using multiple languages) is something called _nested contexts_.

* Modify `welcome.jsp` to include the following:

```jsp
...
      console.log('baz:', baz);
    </script>
Go to this <a href="javascript:console.log(&apos;${param.link}&apos;)">link</a> for more information!
</body>
...
```

* Navigate to [[http://localhost:8080/?foo=foo&bar=bar&baz=baz&link='whoops]] and when the link appears, click on it with the console window open.

I see this error in Firefox: `SyntaxError: missing ) after argument list javascript:console.log(''whoops'):1:14`.

And this in ZAP:

```html
      console.log('baz:', baz);
    </script>
Go to this <a href="javascript:console.log(&apos;'whoops&apos;)">link</a> for more information!
```

Starting from HTML, the first context is the [HTML double-quoted state][htmldq]. As a mini-exercise, follow the state from the [tag-open state][html5tagopen] until you can get to the HTML double-quoted state. It's well worth doing this if you're uncertain why we're at the HTML double-quoted state. So we know we need to use the correct escaper for the HTML double-quoted state. But what other contexts are we in?

The [`href` attribute] also allows for URLs, whose grammar is defined in RFC 3987 [&sect; 2.2][rfc398722]. That means we have a grammar (HTML) containing another grammar (URL). The scheme of a URL can also define yet another grammar. For our example, we are using the `javascript` scheme, which is interpreted, as you guessed it, JavaScript. That's three grammars! Starting from the innermost context, we have a JavaScript single-quoted context, _nested_ within a URL context, _nested_ within an HTML double-quoted string context. (For a deeper discussion on nested contexts with more examples, check out ["Fixing Cross-Site Scripting: A Developer’s Guide (Java Edition)"][coverityxss], brought to you by the same people as CSL.

Oi vey!

Now, an _incorrect_ way at remedying this issue is to only apply an escaper for the HTML double-quoted string context. The incorrect thinking goes that the `'` character will be escaped into either the `&amp;apos;` or `&amp;#39;` character reference. However, the browser doesn't present the `&amp;apos;`, `&amp;#39;`, or `&amp;#x27;` character reference to its JavaScript engine. Nah, it will decode it first. That's why I see the decoded values in the browser console `...console.log(''whoops')...` instead of what I see from ZAP `...console.log(&amp;apos;'whoops&amp;apos;)...`.

A correct way is to apply the JavaScript single-quote escaper first on `${param.link}`. Then, escape the results of the JavaScript single-quote escaper with the HTML escaper. Let's try it out!

* `welcome.jsp`:

```jsp
...
      console.log('baz:', baz);
    </script>
Go to this <a href="javascript:console.log(&apos;${cov:htmlEscape(cov:jsStringEscape(param.link))}&apos;)">link</a> for more information!
</body>
...
```

* Save the file, restart the web server, and re-issue the same request.

This is what I see in the console after clicking the link:
```
'whoops javascript:console.log('\u0027whoops'):1:1
```

And this is what I see in ZAP:
```html
    </script>
Go to this <a href="javascript:console.log(&apos;&#x5C;u0027whoops&apos;)">link</a> for more information!
```

We can see the same Unicode escaping as before, except this time the `\` character has been replaced by its numeric character reference of `&#x5C`. This is defensively escaping assuming the [HTML unquoted attribute][htmlunquoted] state: a most unholy context - avoid using it!

## Commit and Save

Follow the same steps to commit and save your work [as outlined in Exercise 1][shouldbe]. This time, ensure the new `security.tld` and `WelcomeControllerTest.java` files are also selected. Remember to merge the changes back into the `master` branch. Eclipse might get all silly and show red squigglies in the `welcome.jsp`. These can be ignored right now.

# Summary

We went through a lot! We wrote (and tested) an escaper. We wrapped the escaper into a tag library descriptor that was then used by our vulnerable JSP. When we learned about multiple contexts, we saw deficiencies with our approach and switched to using output encoding versus input validation (filtering) by using the Coverity Security Library. We then examined and remedied an issue that had nested contexts.

We're leveling up on our XSS knowledge quite a bit!

If you're a security tester, I hope you feel a bit more confident in providing more actionable advise than "escape output". CSL doesn't need to be used in all cases. What are some other libraries? What contexts do they support?

If you're a developer, I hope some of the mystique around XSS is being dispelled by newfound knowledge. To be sure there are definitely contexts that should be avoided. Some of them cannot be escaped and should be avoided. However, for those contexts where escaping is possible, I hope you feel more confident on injecting user-controllable data safely into them.

[junit]: http://junit.org/junit4/
[checkout]: ../wiki/Exercise-1%3A-Introduction-to-XSS-and-Spring#setup
[shouldbe]: ../wiki/Exercise-1%3A-Introduction-to-XSS-and-Spring#commit-changes
[exercise1]: ../wiki/Exercise-1%3A-Introduction-to-XSS-and-Spring
[wikiiv]: https://en.wikipedia.org/wiki/Data_validation#Validation_methods
[html5datastate]: https://www.w3.org/TR/html5/syntax.html#data-state
[u0026]: http://www.fileformat.info/info/unicode/char/0026/index.htm
[u0027]: http://www.fileformat.info/info/unicode/char/27/index.htm
[u003c]: http://www.fileformat.info/info/unicode/char/003c/index.htm
[u0000]: http://www.fileformat.info/info/unicode/char/0000/index.htm
[html5tagopen]: https://www.w3.org/TR/html5/syntax.html#tag-open-state
[java5tld]: http://docs.oracle.com/javaee/5/tutorial/doc/bnamu.html
[ecma]: https://en.wikipedia.org/wiki/ECMAScript
[css]: https://en.wikipedia.org/wiki/Cascading_Style_Sheets
[csl]: https://github.com/coverity/coverity-security-library
[cslescape]: https://github.com/coverity/coverity-security-library/tree/develop/coverity-escapers
[cslescapehtml]: https://github.com/coverity/coverity-security-library/tree/develop/coverity-escapers#html
[cslescapejssq]: https://github.com/coverity/coverity-security-library/tree/develop/coverity-escapers#javascript-strings-single-and-double-quoted
[htmlchar]: https://www.w3.org/TR/html5/syntax.html#character-references
[ecma262]: http://www.ecma-international.org/publications/files/ECMA-ST/Ecma-262.pdf
[htmldq]: https://www.w3.org/TR/html5/syntax.html#attribute-value-(double-quoted)-state
[htmlhref]: https://www.w3.org/TR/html-markup/a.html#a.attrs.href
[rfc398722]: http://tools.ietf.org/html/rfc3987#section-2.2
[coverityxss]: http://security.coverity.com/document/2013/Mar/fixing-xss-a-practical-guide-for-developers.html
[htmlunquoted]: https://www.w3.org/TR/html5/syntax.html#attribute-value-(unquoted)-state
