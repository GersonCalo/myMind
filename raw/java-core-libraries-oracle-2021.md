---
title: "Core Libraries"
source: "https://docs.oracle.com/en/java/javase/21/core/java-core-libraries1.html"
author:
published: 2025-10-20
created: 2026-05-07
description: "The core libraries consist of classes which are used by many portions of the JDK. They include functionality which is close to the VM and is not explicitly included in other areas, such as security. Here you will find current information that will help you use some of the core libraries."
tags:
  - "clippings"
---

## 1 Java Core Libraries

The core libraries consist of classes which are used by many portions of the JDK. They include functionality which is close to the VM and is not explicitly included in other areas, such as security. Here you will find current information that will help you use some of the core libraries.

- [Serialization Filtering](https://docs.oracle.com/en/java/javase/21/core/serialization-filtering1.html "You can use the Java serialization filtering mechanism to help prevent deserialization vulnerabilities. You can define pattern-based filters or you can create custom filters.")
- [Enhanced Deprecation](https://docs.oracle.com/en/java/javase/21/core/enhanced-deprecation1.html "The semantics of what deprecation means includes whether an API may be removed in the near future.")
- [XML Catalog API](https://docs.oracle.com/en/java/javase/21/core/xml-catalog-api1.html "Use the XML Catalog API to implement a local XML catalog.")
- [Java Collections Framework](https://docs.oracle.com/en/java/javase/21/core/java-collections-framework.html#GUID-242A255F-D49C-4352-B09B-C09421B724D4 "The Java platform includes a collections framework that provides developers with a unified architecture for representing and manipulating collections, enabling them to be manipulated independently of the details of their representation. A collection is an object that represents a group of objects (such as the classic ArrayList class).")
- [Process API](https://docs.oracle.com/en/java/javase/21/core/process-api1.html "The Process API lets you start, retrieve information about, and manage native operating system processes.")
- [Preferences API](https://docs.oracle.com/en/java/javase/21/core/preferences-api1.html "The Preferences API enables applications to manage preference and configuration data.")
- [Java Logging Overview](https://docs.oracle.com/en/java/javase/21/core/java-logging-overview.html#GUID-B83B652C-17EA-48D9-93D2-563AE1FF8EDA)
- [Java NIO](https://docs.oracle.com/en/java/javase/21/core/java-nio.html#GUID-3ADACEEA-010F-45CC-AA88-71550C179608)
- [Java Networking](https://docs.oracle.com/en/java/javase/21/core/java-networking.html#GUID-82A738CB-2A1C-4AC8-B9DA-C4543D398B51 "The Java networking API provides classes for networking functionality, including addressing, classes for using URLs and URIs, socket classes for connecting to servers, networking security functionality, and more. It consists of these packages and modules:=")
- [Pseudorandom Number Generators](https://docs.oracle.com/en/java/javase/21/core/pseudorandom-number-generators.html#GUID-08E418B9-036F-4D11-8E1C-5EB19B23D8A1 "Random number generators included in Java SE are more accurately called pseudorandom number generators (PRNGs). They create a series of numbers based on a deterministic algorithm.")
- [Foreign Function and Memory API](https://docs.oracle.com/en/java/javase/21/core/foreign-function-and-memory-api.html#GUID-FBE990DA-C356-46E8-9109-C75567849BA8 "The Foreign Function and Memory (FFM) API enables Java programs to interoperate with code and data outside the Java runtime. This API enables Java programs to call native libraries and process native data without the brittleness and danger of JNI. The API invokes foreign functions, code outside the JVM, and safely accesses foreign memory, memory not managed by the JVM.")
- [Scoped Values](https://docs.oracle.com/en/java/javase/21/core/scoped-values.html#GUID-9A4565C5-82AE-4F03-A476-3EAA9CDEB0F6 "A scoped value is a value that may be safely and efficiently shared to methods without using method parameters.")
- [Concurrency](https://docs.oracle.com/en/java/javase/21/core/concurrency.html#GUID-59C16A2D-57CE-4C83-9D6F-91A48E01E3C6 "Java SE's concurrency APIs provide a powerful, extensible framework of high-performance threading utilities such as thread pools and blocking queues. This package frees the programmer from the need to craft these utilities by hand, in much the same manner the collections framework did for data structures. Additionally, these packages provide low-level primitives for advanced concurrent programming.")

- [Internationalization Overview](https://docs.oracle.com/pls/topic/lookup?ctx=en/java/javase/21/core&id=JSINT-GUID-1CB4B574-44E2-49E3-ACB4-AE6EF83A7F86) in Java Platform, Standard Edition Internationalization Guide

- [Serialization Filtering](https://docs.oracle.com/en/java/javase/21/core/serialization-filtering1.html "You can use the Java serialization filtering mechanism to help prevent deserialization vulnerabilities. You can define pattern-based filters or you can create custom filters.")
- RMI:
	- [RMI Security Recommendations](https://docs.oracle.com/pls/topic/lookup?ctx=en/java/javase/21/core&id=RMIUG-GUID-70825E99-57CF-470F-871A-5CCB6C2771BE) in Java Platform, Standard Edition Java Remote Method Invocation User's Guide
		- [Using Custom Socket Factories with Java RMI](https://docs.oracle.com/javase/8/docs/technotes/guides/rmi/socketfactory/index.html) in the Java Tutorials
- JAXP: