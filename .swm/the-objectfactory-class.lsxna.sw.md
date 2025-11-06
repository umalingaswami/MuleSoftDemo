---
title: The ObjectFactory class
---
This document explains the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="44:3:3" line-data="    public ObjectFactory() {">`ObjectFactory`</SwmToken> class in the service-orchestration-and-choice-routing module. We will cover:

1. What is <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="44:3:3" line-data="    public ObjectFactory() {">`ObjectFactory`</SwmToken>
2. Variables and functions

# What is <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="44:3:3" line-data="    public ObjectFactory() {">`ObjectFactory`</SwmToken>

The <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="44:3:3" line-data="    public ObjectFactory() {">`ObjectFactory`</SwmToken> class in <SwmPath>[service-orchestration-and-choice-routing/…/samsung/ObjectFactory.java](service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java)</SwmPath> is a JAXB-generated factory class. It provides factory methods to programmatically create new instances of Java classes that represent XML content defined in the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="10:2:8" line-data="package com.mulesoft.se.samsung;">`com.mulesoft.se.samsung`</SwmToken> package. This includes schema-derived interfaces and classes that correspond to XML schema type definitions, element declarations, and model groups. The <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="44:3:3" line-data="    public ObjectFactory() {">`ObjectFactory`</SwmToken> enables the creation of these Java representations of XML elements and types, facilitating XML binding and manipulation in the application.

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" line="44">

---

The constructor <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="44:3:3" line-data="    public ObjectFactory() {">`ObjectFactory`</SwmToken> initializes a new instance of the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="44:3:3" line-data="    public ObjectFactory() {">`ObjectFactory`</SwmToken> class. It does not take any parameters and is used to create new instances of schema-derived classes for the package.

```java
    public ObjectFactory() {
    }
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" line="51">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="51:5:5" line-data="    public Purchase createPurchase() {">`createPurchase`</SwmToken> creates and returns a new instance of the Purchase class. This method allows the programmatic construction of Purchase objects representing XML content.

```java
    public Purchase createPurchase() {
        return new Purchase();
    }
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" line="59">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="59:5:5" line-data="    public OrderRequest createOrderRequest() {">`createOrderRequest`</SwmToken> creates and returns a new instance of the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="59:3:3" line-data="    public OrderRequest createOrderRequest() {">`OrderRequest`</SwmToken> class. It is used to programmatically create <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="59:3:3" line-data="    public OrderRequest createOrderRequest() {">`OrderRequest`</SwmToken> objects corresponding to XML elements.

```java
    public OrderRequest createOrderRequest() {
        return new OrderRequest();
    }
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" line="67">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="67:5:5" line-data="    public PurchaseResponse createPurchaseResponse() {">`createPurchaseResponse`</SwmToken> creates and returns a new instance of the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="67:3:3" line-data="    public PurchaseResponse createPurchaseResponse() {">`PurchaseResponse`</SwmToken> class. This method facilitates the creation of <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="67:3:3" line-data="    public PurchaseResponse createPurchaseResponse() {">`PurchaseResponse`</SwmToken> objects for XML binding.

```java
    public PurchaseResponse createPurchaseResponse() {
        return new PurchaseResponse();
    }
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" line="75">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="75:5:5" line-data="    public OrderResponse createOrderResponse() {">`createOrderResponse`</SwmToken> creates and returns a new instance of the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="75:3:3" line-data="    public OrderResponse createOrderResponse() {">`OrderResponse`</SwmToken> class. It is used to instantiate <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="75:3:3" line-data="    public OrderResponse createOrderResponse() {">`OrderResponse`</SwmToken> objects representing XML content.

```java
    public OrderResponse createOrderResponse() {
        return new OrderResponse();
    }
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" line="84">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="84:8:13" line-data="    public JAXBElement&lt;OrderResponse&gt; createOrderResponse(OrderResponse value) {">`createOrderResponse(OrderResponse value)`</SwmToken> creates a <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="84:3:3" line-data="    public JAXBElement&lt;OrderResponse&gt; createOrderResponse(OrderResponse value) {">`JAXBElement`</SwmToken> instance wrapping an <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="84:5:5" line-data="    public JAXBElement&lt;OrderResponse&gt; createOrderResponse(OrderResponse value) {">`OrderResponse`</SwmToken> object. This method associates the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="84:5:5" line-data="    public JAXBElement&lt;OrderResponse&gt; createOrderResponse(OrderResponse value) {">`OrderResponse`</SwmToken> instance with its XML <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="15:8:8" line-data="import javax.xml.namespace.QName;">`QName`</SwmToken> and namespace, enabling JAXB to marshal and unmarshal the element correctly.

```java
    public JAXBElement<OrderResponse> createOrderResponse(OrderResponse value) {
        return new JAXBElement<OrderResponse>(_OrderResponse_QNAME, OrderResponse.class, null, value);
    }
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" line="93">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="93:8:13" line-data="    public JAXBElement&lt;Purchase&gt; createPurchase(Purchase value) {">`createPurchase(Purchase value)`</SwmToken> creates a <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="93:3:3" line-data="    public JAXBElement&lt;Purchase&gt; createPurchase(Purchase value) {">`JAXBElement`</SwmToken> instance wrapping a Purchase object. It links the Purchase instance with its XML <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="15:8:8" line-data="import javax.xml.namespace.QName;">`QName`</SwmToken> and namespace for JAXB processing.

```java
    public JAXBElement<Purchase> createPurchase(Purchase value) {
        return new JAXBElement<Purchase>(_Purchase_QNAME, Purchase.class, null, value);
    }
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" line="102">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="102:8:13" line-data="    public JAXBElement&lt;OrderRequest&gt; createOrderRequest(OrderRequest value) {">`createOrderRequest(OrderRequest value)`</SwmToken> creates a <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="102:3:3" line-data="    public JAXBElement&lt;OrderRequest&gt; createOrderRequest(OrderRequest value) {">`JAXBElement`</SwmToken> instance wrapping an <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="102:5:5" line-data="    public JAXBElement&lt;OrderRequest&gt; createOrderRequest(OrderRequest value) {">`OrderRequest`</SwmToken> object. This method ensures the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="102:5:5" line-data="    public JAXBElement&lt;OrderRequest&gt; createOrderRequest(OrderRequest value) {">`OrderRequest`</SwmToken> is correctly associated with its XML <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="15:8:8" line-data="import javax.xml.namespace.QName;">`QName`</SwmToken> and namespace for JAXB operations.

```java
    public JAXBElement<OrderRequest> createOrderRequest(OrderRequest value) {
        return new JAXBElement<OrderRequest>(_OrderRequest_QNAME, OrderRequest.class, null, value);
    }
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" line="111">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="111:8:13" line-data="    public JAXBElement&lt;PurchaseResponse&gt; createPurchaseResponse(PurchaseResponse value) {">`createPurchaseResponse(PurchaseResponse value)`</SwmToken> creates a <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="111:3:3" line-data="    public JAXBElement&lt;PurchaseResponse&gt; createPurchaseResponse(PurchaseResponse value) {">`JAXBElement`</SwmToken> instance wrapping a <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="111:5:5" line-data="    public JAXBElement&lt;PurchaseResponse&gt; createPurchaseResponse(PurchaseResponse value) {">`PurchaseResponse`</SwmToken> object. It binds the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="111:5:5" line-data="    public JAXBElement&lt;PurchaseResponse&gt; createPurchaseResponse(PurchaseResponse value) {">`PurchaseResponse`</SwmToken> instance to its XML <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="15:8:8" line-data="import javax.xml.namespace.QName;">`QName`</SwmToken> and namespace, facilitating JAXB marshalling and unmarshalling.

```java
    public JAXBElement<PurchaseResponse> createPurchaseResponse(PurchaseResponse value) {
        return new JAXBElement<PurchaseResponse>(_PurchaseResponse_QNAME, PurchaseResponse.class, null, value);
    }
```

---

</SwmSnippet>

# Usage

## <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="44:3:3" line-data="    public ObjectFactory() {">`ObjectFactory`</SwmToken>

The <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="44:3:3" line-data="    public ObjectFactory() {">`ObjectFactory`</SwmToken> class is used to create new instances of schema-derived classes for the package it belongs to. It acts as a factory for JAXB-generated classes, facilitating the creation of Java objects that correspond to XML content.

In the SamsungService interface, <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="44:3:3" line-data="    public ObjectFactory() {">`ObjectFactory`</SwmToken> is referenced with the @XmlSeeAlso annotation, which indicates that the JAXB context should also consider the classes created by <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="44:3:3" line-data="    public ObjectFactory() {">`ObjectFactory`</SwmToken> when processing XML data.

The <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="44:3:3" line-data="    public ObjectFactory() {">`ObjectFactory`</SwmToken> class contains <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="15:8:8" line-data="import javax.xml.namespace.QName;">`QName`</SwmToken> constants that represent XML element names, such as <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="35:32:32" line-data="    private final static QName _OrderResponse_QNAME = new QName(&quot;http://samsung.se.mulesoft.com/&quot;, &quot;orderResponse&quot;);">`orderResponse`</SwmToken>, purchase, and <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="38:32:32" line-data="    private final static QName _PurchaseResponse_QNAME = new QName(&quot;http://samsung.se.mulesoft.com/&quot;, &quot;purchaseResponse&quot;);">`purchaseResponse`</SwmToken>, which are used to bind XML elements to Java objects.

The constructor of <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/ObjectFactory.java" pos="44:3:3" line-data="    public ObjectFactory() {">`ObjectFactory`</SwmToken> initializes the factory, allowing clients to create instances of the schema-derived classes programmatically, which is essential for marshalling and unmarshalling XML data in web service operations.

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBTXVsZVNvZnREZW1vJTNBJTNBdW1hbGluZ2Fzd2FtaQ==" repo-name="MuleSoftDemo"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
