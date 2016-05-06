At the completion of this exercise you'll have done the following:

* Created a new project via a Maven archetype in Eclipse
* Run the project locally
* Intercept a request to the project
* Pushed the project to GitHub

## Create the Project

- In Eclipse, navigate to `File` &rarr; `New` &rarr; `Maven Project`.

* In the `New Maven project: Select project name and location` window, click `Next >`.
* In the `New Maven project: Select an Archetype` Window:
  * In the `Catalog:` dropdown, ensure `All Catalogs` is selected.
  * In the `Filter:` start typing `spring-boot`
  * Select `spring-boot-sample-web-jsp-archetype`, listed in the `Artifact ID`
  column.
  * Click `Next >`.
* In the `New Maven project:  Enter a group id for the artifact.` Window:
  * Group Id: `us.coastalhacking.tutorials` (or whatever you want)
  * Artifact Id: `spring-boot-jsp`
  * Package: `us.coastalhacking.tutorials.springbootjsp`
  * Click `Finish`

### Modify the Classpath

* In the `Project Explorer` view in Eclipse, right click on the project &rarr; `Build Path` &rarr; `Configure Build Path...`
* In the `Java Build Path` window:
  * Click on the `Source` tab
  * If not expanded, expand the `spring-boot-jsp/src/main/resources` source folder
  * Select its `Excluded:` option and click `Edit...`
* In the `Inclusion and Exclusion Pattern` window, in the `Exclusion patterns:` section there should be only one pattern. If the pattern *is* `**/*.java` cancel all the windows to get back to the project. Otherwise:
  * Select the pattern and click `Edit...`
  * In the `Edit Exclusion Pattern` pop-up:
    * Change it to `**/*.java` and click `OK`
    * Click `Finish`
    * Click `OK`

## Run the Project

* In the `Project Explorer` view in Eclipse, right click on the project &rarr; 
`Run As` &rarr; `Run on Server`.
* In the `Run On Server` window:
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

## Push to GitHub

At this point, you've created and run a [Spring][springio] web application, intercepting a request to it sent from your browser. The last step of this exercise it to push this web application to GitHub.

### Create a GitHub Repository

* Log into GitHub and click on the [`New repository`][githubnew] button.
  * In the `Create a new repository` page, give your repository a name like `appsec_tutorials`.
  * Click on `Create repository`. (Don't initialize the repository!)
  * Copy the repository URL in the `Quick setup [...]` section

[githubnew]: https://github.com/new

### Create the Local Git Repository and Push to GitHub

* In Eclipse, right click on the project in `Project Explorer` tab and navigate to `Team` &rarr; `Share Project...`. 
* In the `Configure Git Repository` window:
  * Click the `Create...` button next to the `Repository` dropdown
* In the `Create a New Git Repository` window:
  * Select an appropriate directory, such as `~/git/appsec_tutorials`. Click `Finish` when satisfied.
  * Review the selection and click `Finish` to create the local git repository.

You should have a [`.gitignore`][gitignore] file now in your project directory.

* Edit `.gitignore` so it contains the following:
```
/target/
.classpath
.settings/
m2e-wtp/
```
* Save the contents.

* Right-click on the project again and select `Team` &rarr; `Commit...`
* In the `Commit Changes to Git Repository` window
  * In the `Commit message` pane, enter whatever you want as your first message, such as `Initial commit`.
  * In the `Files`, select all of the files. (Pro-tip, click the checkbox button next to the question button.)
  * Click `Commit and Push`

* In the `Destination Git Repository` window:
  * Paste the previously created GitHub repository URL here. Eclipse should auto-populate `Host:` and `Repository path:`.
  * If your repository URL is for SSH, in the `Connection` section, select `ssh` in the `Protocol:` drop-down. If you're using `https`, it should already be selected.
  * Click `Next >`
* In the `Push to branch in remote` window click `Next >`.
* In the `Push Confirmation` window click `Finish`.
* In the final window, click `OK`.

[springio]: http://spring.io/
[gitignore]: https://git-scm.com/docs/gitignore

## Summary

Congrats! You've successfully created a project using Maven archetypes, ran that project in Eclipse, intercepted a request to it via ZAP, and used git and GitHub to save your changes.
