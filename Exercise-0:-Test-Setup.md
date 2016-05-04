At the completion of this exercise you'll have done the following:

* Created a new project via a Maven archetype in Eclipse
* Run the project locally
* Intercept a request to the project
* Pushed the project to GitHub

## Create the Project

- In Eclipse, navigate to `File` &rarr; `New` &rarr; `Maven Project`.

In the `New Maven project: Select project name and location` window:

* (Optional but helpful) Select `Advanced` &rarr; `Name template:` and from the drop down 
  `[groupId].[artifactId]-[version]`.
* Click `Next >`.

In the `New Maven project: Select an Archetype` Window:

* In the `Catalog:` dropdown, ensure `All Catalogs` is selected.
* In the `Filter:` start typing `spring-boot`
* Select `spring-boot-sample-web-jsp-archetype`, listed in the `Artifact ID`
  column.
* Click `Next >`.

In the `New Maven project:  Enter a group id for the artifact.` Window:

* Group Id: `us.coastalhacking.tutorials` (or whatever you want)
* Artifact Id: `spring-boot-jsp`
* Package: `us.coastalhacking.tutorials.springbootjsp`
* Click `Finish`

## Run the Project

In the `Project Explorer` view in Eclipse, right click on the project &rarr; 
`Run As` &rarr; `Run on Server`.

In the `Run On Server` window:

* Select the previously created `Tomcat v7.0 Server at localhost`.
* Check `Always use this server when running this project`.
* Click `Finish`.

## Intercept the Request

* Start ZAP and navigate to `Tools` &rarr; `Options...` &rarr; `Local Proxy`.
* Change the `Port (eg 8080)` option from `8080` to something like `8484`. (`8080` is used by the running application by default.) Remember to update your browser's proxy settings if needed.
* In the UI, select the [green button][breakgreen] to intercept (break) on all requests. ([ZAP documentation][break] on break points.)
* In your configured browser, send a request to the running application. If this is your first time using ZAP, it should pop-up a window regarding window focus. Choose whatever option you want here.
* You should see the request now in ZAP. On its toolbar, click the [continue][zapcontinue] button to stop intercepting the request, sending it to the server.

[breakgreen]: https://github.com/zaproxy/zap-core-help/wiki/HelpUiTltoolbar#--set--unset-break-on-all-requests-and-responses
[break]: https://github.com/zaproxy/zap-core-help/wiki/HelpStartConceptsBreakpoints
[zapcontinue]: https://github.com/zaproxy/zap-core-help/wiki/HelpUiTltoolbar#-continue