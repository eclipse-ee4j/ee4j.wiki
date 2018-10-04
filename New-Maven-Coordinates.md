This document contains mappings between old and new Maven artifacts created based on original [Jakarta Namespace and GroupId](https://docs.google.com/document/d/1pm8fjNusxxecoI-9M-eYvnoTkmZTMraQETN7OeVyMnA/edit#heading=h.ma7xbsxflh33) document.

| Eclipse Project for | Old Maven Coordinates | New Maven Coordinates |
| ------- | --------------------- | --------------------- |
| JSON Processing | `<groupId>javax.json</groupId>`<br>`<artifactId>javax.json-api</artifactId>`|`<groupId>jakarta.json</groupId>`<br>`<artifactId>jakarta.json-api</artifactId>`|
| JACC | `<groupId>javax.security.jacc</groupId>`<br>`<artifactId>javax.security.jacc-api</artifactId>`| `<groupId>jakarta.security.jacc</groupId>`<br>`<artifactId>jakarta.security.jacc-api</artifactId>`|
| JAF | `<groupId>javax.activation</groupId>`<br>`<artifactId>javax.activation-api</artifactId>`|`<groupId>jakarta.activation</groupId>`<br>`<artifactId>jakarta.activation-api</artifactId>`|
| JASPIC | `<groupId>javax.security.auth.message</groupId>`<br>`<artifactId>javax.security.auth.message-api</artifactId>`|`<groupId>jakarta.security.auth.message</groupId>`<br>`<artifactId>jakarta.security.auth.message-api</artifactId>`|
| JavaMail | `<groupId>javax.mail</groupId>`<br>`<artifactId>javax.mail-api</artifactId>`|`<groupId>jakarta.mail</groupId>`<br>`<artifactId>jakarta.mail-api</artifactId>`|
| JAX-RS | `<groupId>javax.ws.rs</groupId>`<br>`<artifactId>javax.ws.rs-api</artifactId>`|`<groupId>jakarta.ws.rs</groupId>`<br>`<artifactId>jakarta.ws.rs-api</artifactId>`|
| JAX-WS | `<groupId>javax.xml.ws</groupId>`<br>`<artifactId>jaxws-api</artifactId>`|`<groupId>jakarta.xml.ws</groupId>`<br>`<artifactId>jaxws-api</artifactId>`|
| JAX-WS (Web Services Metadata (JWS)) | `<groupId>javax.jws</groupId>`<br>`<artifactId>javax.jws-api</artifactId>`|`<groupId>jakarta.jws</groupId>`<br>`<artifactId>jakarta.jws-api</artifactId>`|
| JAX-WS (SAAJ) | `<groupId>javax.xml.soap</groupId>`<br>`<artifactId>javax.xml.soap-api</artifactId>`|`<groupId>jakarta.xml.soap</groupId>`<br>`<artifactId>jakarta.xml.soap-api</artifactId>`|
| JAXB | `<groupId>javax.xml.bind</groupId>`<br>`<artifactId>jaxb-api</artifactId>`|`<groupId>jakarta.xml.bind</groupId>`<br>`<artifactId>jaxb-api</artifactId>`|
| JCA | `<groupId>javax.resource</groupId>`<br>`<artifactId>javax.resource-api</artifactId>`|`<groupId>jakarta.resource</groupId>`<br>`<artifactId>jakarta.resource-api</artifactId>`|
| JMS | `<groupId>javax.jms</groupId>`<br>`<artifactId>javax.jms-api</artifactId>`|`<groupId>jakarta.jms</groupId>`<br>`<artifactId>jakarta.jms-api</artifactId>`|
| JPA | `<groupId>javax.persistence</groupId>`<br>`<artifactId>javax.persistence-api</artifactId>`|`<groupId>jakarta.persistence</groupId>`<br>`<artifactId>jakarta.persistence-api</artifactId>`|
| JSON-B | `<groupId>javax.json.bind</groupId>`<br>`<artifactId>javax.json.bind-api</artifactId>` | `<groupId>jakarta.json.bind</groupId>`<br>`<artifactId>jakarta.json.bind-api</artifactId>` |
| JSP | `<groupId>javax.servlet.jsp</groupId>`<br>`<artifactId>javax.servlet.jsp-api</artifactId>`|`<groupId>jakarta.servlet.jsp</groupId>`<br>`<artifactId>jakarta.servlet.jsp-api</artifactId>`|
| JSTL | `<groupId>javax.servlet.jsp.jstl</groupId>`<br>`<artifactId>javax.servlet.jsp.jstl-api</artifactId>`|`<groupId>jakarta.servlet.jsp.jstl</groupId>`<br>`<artifactId>jakarta.servlet.jsp.jstl-api</artifactId>`|
| JTA | `<groupId>javax.transaction</groupId>`<br>`<artifactId>javax.transaction-api</artifactId>`|`<groupId>jakarta.transaction</groupId>`<br>`<artifactId>jakarta.transaction-api</artifactId>`|
| Servlet | `<groupId>javax.servlet</groupId>`<br>`<artifactId>javax.servlet-api</artifactId>`|`<groupId>jakarta.servlet</groupId>`<br>`<artifactId>jakarta.servlet-api</artifactId>`|
| Stable EE4J APIs (Management) | `<groupId>javax.management.j2ee</groupId>`<br>`<artifactId>javax.management.j2ee-api</artifactId>`|`<groupId>jakarta.management.j2ee</groupId>`<br>`<artifactId>jakarta.management.j2ee-api</artifactId>`|
| Stable EE4J APIs (Application Deployment) | `<groupId>javax.enterprise.deploy</groupId>`<br>`<artifactId>javax.enterprise.deploy-api</artifactId>`|`<groupId>jakarta.enterprise.deploy</groupId>`<br>`<artifactId>jakarta.enterprise.deploy-api</artifactId>`|
| Stable EE4J APIs (JAX-RPC) | `<groupId>javax.xml.rpc</groupId>`<br>`<artifactId>javax.xml.rpc-api</artifactId>`|`<groupId>jakarta.xml.rpc</groupId>`<br>`<artifactId>jakarta.xml.rpc-api</artifactId>`|
| Stable EE4J APIs (JAXR) | `<groupId>javax.xml.registry</groupId>`<br>`<artifactId>javax.xml.registry-api</artifactId>`|`<groupId>jakarta.xml.registry</groupId>`<br>`<artifactId>jakarta.xml.registry-api</artifactId>`|
| WebSocket | `<groupId>javax.websocket</groupId>`<br>`<artifactId>javax.websocket-all</artifactId>`<br>`<artifactId>javax.websocket-api</artifactId>`<br>`<artifactId>javax.websocket-client-api</artifactId>`|`<groupId>jakarta.websocket</groupId>`<br>`<artifactId>jakarta.websocket-all</artifactId>`<br>`<artifactId>jakarta.websocket-api</artifactId>`<br>`<artifactId>jakarta.websocket-client-api</artifactId>`|
| Common Annotations | `<groupId>javax.annotation</groupId>`<br>`<artifactId>javax.annotation-api</artifactId>`|`<groupId>jakarta.annotation</groupId>`<br>`<artifactId>jakarta.annotation-api</artifactId>`|
| Concurrency Utilities  | `<groupId>javax.enterprise.concurrent</groupId>`<br>`<artifactId>javax.enterprise.concurrent-api</artifactId>`|`<groupId>jakarta.enterprise.concurrent</groupId>`<br>`<artifactId>jakarta.enterprise.concurrent-api</artifactId>`|
| EJB | `<groupId>javax.ejb</groupId>`<br>`<artifactId>javax.ejb-api</artifactId>`|`<groupId>jakarta.ejb</groupId>`<br>`<artifactId>jakarta.ejb-api</artifactId>`|
| Enterprise Security | `<groupId>javax.security.enterprise</groupId>`<br>`<artifactId>javax.security.enterprise-api</artifactId>`|`<groupId>jakarta.security.enterprise</groupId>`<br>`<artifactId>jakarta.security.enterprise-api</artifactId>`|
| Expression Language | `<groupId>javax.el</groupId>`<br>`<artifactId>javax.el-api</artifactId>`|`<groupId>jakarta.el</groupId>`<br>`<artifactId>jakarta.el-api</artifactId>`|
| Interceptors | `<groupId>javax.interceptor</groupId>`<br>`<artifactId>javax.interceptor-api</artifactId>`|`<groupId>jakarta.interceptor</groupId>`<br>`<artifactId>jakarta.interceptor-api</artifactId>`|
| Mojarra (JSF) | `<groupId>javax.faces</groupId>`<br>`<artifactId>javax.faces-api</artifactId>`|`<groupId>jakarta.faces</groupId>`<br>`<artifactId>jakarta.faces-api</artifactId>`|
