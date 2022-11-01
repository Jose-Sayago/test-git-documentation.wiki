This page covers the details related to the technology stack used to develop the LAIS application.

## Front end

LAIS' front end is implemented using two Java frameworks:

- `Primefaces (v6.1)`: It depends on the `JSF (v2.2)` and `Servlet (v3.0)` specifications. For more information about mapping between the specification versions, see the link: https://tomcat.apache.org/whichversion.html.

- `Omnifaces (v2.X)`: It depends on *Contexts and Dependency Injection (CDI)*, specified by `JSR-299`.

## Server

LAIS' server is hosted on a *Red Hat Enterprise Linux (RHEL) 7* operating system. The server uses:

- `JBoss` Application Server.
- `Oracle JDK (v1.8)`.

## Database

LAIS' uses the `Oracle 19c` database.

## Middleware

LAIS uses `webMethods` as its middleware to support the two main integrations:
- BTS > SAP Share > LAIS.
- LAIS > Tango.


