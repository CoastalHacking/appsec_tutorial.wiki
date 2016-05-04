
## Stuff Used

We'll be utilizing a bunch of technologies and services in the tutorials:

* Git and GitHub
* Java, Maven, and TomEE
* Eclipse
* ZAP

## Installation and Configuration

### Git

[Download][git] and install git.

[git]: https://git-scm.com/downloads

### GitHub

If you haven't already register an account at [GitHub][github]. We'll be using
GitHub heavily through the tutorial.

[github]: https://github.com/

### Java

Install the [JDK 8][jdk] for your platform. If given two choices, install the
Critical Patch Update (CPU) version versus the Patch Set Update (PSU) version.
As of 2016-05-03, the CPU version is 8u91 and the PSU version is 8u92.

[jdk]: http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

### Apache Maven

From the Apache Maven [homepage](https://maven.apache.org/):

> Apache Maven is a software project management and comprehension tool. Based
> on the concept of a project object model (POM), Maven can manage a project's
> build, reporting and documentation from a central piece of information.

[Download][mavendl] and [install][maveninstall] Maven.

[mavendl]: https://maven.apache.org/download.cgi
[maveninstall]: https://maven.apache.org/install.html#

### Apache TomEE

From the Apache TomEE [homepage][tomee]:

> Apache TomEE, pronounced "Tommy", is an all-Apache Java EE 6 Web Profile
> certified application server extends Apache Tomcat. Apache TomEE is
> assembled from a vanilla Apache Tomcat zip file. We start with Apache
> Tomcat, add our jars and zip up the rest. The result is Tomcat plus EE
> features - TomEE.

Download and install the Apache TomEE 1.7.4 [JAX-RS][tomeedl], noting the
installation directory.

#### TomEE Install via HomeBrew

    brew install tomee-jax-rs

Default directory: `/usr/local/opt/tomee-jax-rs/libexec`

### Eclipse

From Eclipse's [homepage](http://www.eclipse.org/#sec_ide):

> Eclipse provides IDEs and platforms nearly every language and architecture.
> We are famous for our Java IDE, C/C++, JavaScript and PHP IDEs built on
> extensible platforms for creating desktop, Web and cloud IDEs. These
> platforms deliver the most extensive collection of add-on tools available
> for software developers.

We use the Eclipse Installer to install Eclipse. Regardless if you have an
already-running version of Eclipse, please follow the directions here to
install a known version and configuration.

#### Eclipse Installer

* Download and run the [Eclipse Installer][ei].
* Select `Eclipse IDE for Java EE Developers`.
* Select the `Latest Release` (as of 2016-05-03 this is Mars), not just `Latest`.
* Follow the installation steps and launch the IDE.
* Level up: [learn more about the Eclipse Installer][ei_learn].

Don't worry if the Eclipse Installer quits unexpectedly after launching Eclipse :)

#### Eclipse Workspace and Plug-ins

Point to an Eclipse [workspace][e_ws] and start (defaults are fine). You should
see a "Welcome" tab in the upper right with a splash screen for
"Eclipse Java EE IDE for Web Developers". You can close the Welcome tab.

Next up we'll configure Eclipse minimally:

* Configure the Eclipse Maven plug-in
* Setup TomEE


##### Eclipse WTP and TomEE 

We'll configure the [Web Tools Platform][wtp] (WTP) to use our installed 
version of TomEE.

* Open the Servers View: `Window` &rarr; `Show View` &rarr; `Servers`
  * Click on the
    `No servers are available. Click this link to create a new server...` link.
* In the `Define a New Server` window:
  * Select `Apache`, `Tomcat v7.0 Server`
  * Click `Next >`
* In the `Tomcat Server` window:
  * Name: Apache TomEE 1.7.4
  * Tomcat installation directory: _directory where you installed TomEE_
  * Click `Finish`


##### Eclipse Maven (m2e)

Eclipse integrates with Maven via [m2e / M2Eclipse][m2e]. It was automatically
installed via our Eclipse installation. We'll need to configure it to download
indexes, which is very helpful when searching the Maven repositories.

* Navigate to Preferences &rarr; Maven and ensure the following are checked:
  * `Download Artifact Source`
  * `Download Artifact JavaDoc`
  * `Download repository index updates on startup`
  * Click `OK` if changes were made.
* Open the Maven Repositories View: `Window` &rarr; `Show View` &rarr;
  `Other` &rarr; `Maven` &rarr; `Maven Repositories`
  * Expand `Global Repositories` and select `central`
  * Right click and select `Update Index`
  * Note the bottom right status indicator of `Updating indexes`
  * Go grab a desired beverage of choice. The first time will take a while :)

Why do we want to enable source and JavaDocs for artifacts we download? This is
helpful during coding and debugging.

Why do we want to enable index updates via Maven? This allows us to browse the
public repositories via Eclipse at the cost of downloading index files. We'll
use this functionality throughout the tutorials.

[wtp]: http://www.eclipse.org/webtools/
[ei]: https://eclipse.org/downloads/index.php?show_instructions=TRUE
[ei_learn]: https://wiki.eclipse.org/Eclipse_Installer
[e_ws]: http://help.eclipse.org/mars/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Freference%2Fref-workspaceswitch.htm
[tomee]: http://tomee.apache.org/index.html
[tomeedl]: http://tomee.apache.org/downloads.html
[m2e]: http://www.eclipse.org/m2e/
[mylyn]: http://www.eclipse.org/mylyn/

### OWASP ZAP and Browser

[Download][zapdl] and install the OWASP [ZAP][zap] (Zed Attack Proxy). You'll
also want to pick a browser that can be used during testing. I prefer
[Firefox][firefox] with the [FoxyProxy][foxyproxy] add-on.
[Configure your browser][zapproxy] to work with ZAP.

[zapdl]: https://github.com/zaproxy/zaproxy/wiki/Downloads
[zap]: https://www.owasp.org/index.php/OWASP_Zed_Attack_Proxy_Project
[zapproxy]: https://github.com/zaproxy/zap-core-help/wiki/HelpStartProxies
[firefox]: https://www.mozilla.org/en-US/firefox/new/
[foxyproxy]: https://getfoxyproxy.org/
