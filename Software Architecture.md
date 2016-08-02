## Modules

Converge is a Java Enterprise application containing a backend (EJB) component and web-based user interface (WAR) component. It is a Maven-based project containing multiple modules:

| 1st Level  | 2nd Level | 3rd Level       | Description     |
| ---------- | --------- | --------------- | --------------- |
| `converge` |           |                 | Overall POM containing the core modules and plugins. |
|            | `modules` |                 | Multi-POM module containing the core business logic, web user interface and web services of Converge |
|            |           | `converge-i18n` |	Internationalization (language files) |
|            |           | `converge-core` |	Core data model and structures |
|            |           | `converge-ejb`	 | Business logic and system services (EJB3) |
|            |           | `converge-war`	 | Web-user interface for using Converge (JSF 1.2 + RichFaces) |
|            |           | `converge-ws`	 | Web services for remote integration |
|            |           | `converge-ear`	| Enterprise Application assembling all the projects above for deploying on GlassFish |
|            | `plugins` |            | Multi-POM module containing core plug-ins for Converge |
|            |           | `core-decoders`   | Core newswire decoders (including webfeeds, NewsML 1, Daily Mail) |
|            |           | `core-validators` | Core news item validators |
|            |           | `core-actions`    | Core workflow, edition and catalogue actions |
