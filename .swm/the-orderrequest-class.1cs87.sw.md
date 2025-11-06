---
title: The OrderRequest class
---
This document explains the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" pos="42:4:4" line-data="public class OrderRequest {">`OrderRequest`</SwmToken> class. We will cover:

1. What is <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" pos="42:4:4" line-data="public class OrderRequest {">`OrderRequest`</SwmToken>
2. Variables and functions

# What is <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" pos="42:4:4" line-data="public class OrderRequest {">`OrderRequest`</SwmToken>

<SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" pos="42:4:4" line-data="public class OrderRequest {">`OrderRequest`</SwmToken> is a Java class located in <SwmPath>[service-orchestration-and-choice-routing/…/samsung/OrderRequest.java](service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java)</SwmPath>. It represents a data structure used to encapsulate an order request with two main pieces of information: the name of the item being ordered and the quantity requested. This class is designed to be used in the context of service orchestration and choice routing, likely as part of a larger system handling order processing. It is annotated for XML binding, which suggests it is used for XML serialization and deserialization, facilitating communication between services or components.

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" line="55">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" pos="55:5:5" line-data="    public String getName() {">`getName`</SwmToken> is a public method that returns the current value of the name property. It allows other parts of the application to retrieve the name of the item in the order request.

```java
    public String getName() {
        return name;
    }
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" line="67">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" pos="67:5:5" line-data="    public void setName(String value) {">`setName`</SwmToken> is a public method that sets the value of the name property. It accepts a String parameter and assigns it to the name field, allowing the order request's item name to be updated or initialized.

```java
    public void setName(String value) {
        this.name = value;
    }
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" line="75">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" pos="75:5:5" line-data="    public int getQuantity() {">`getQuantity`</SwmToken> is a public method that returns the current value of the quantity property. It provides access to the number of items requested in the order.

```java
    public int getQuantity() {
        return quantity;
    }
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" line="83">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" pos="83:5:5" line-data="    public void setQuantity(int value) {">`setQuantity`</SwmToken> is a public method that sets the value of the quantity property. It takes an integer parameter and assigns it to the quantity field, allowing the quantity of items in the order request to be specified or changed.

```java
    public void setQuantity(int value) {
        this.quantity = value;
    }
```

---

</SwmSnippet>

# Usage

## <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" pos="42:4:4" line-data="public class OrderRequest {">`OrderRequest`</SwmToken> in SamsungServiceImpl

<SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" pos="42:4:4" line-data="public class OrderRequest {">`OrderRequest`</SwmToken> is used as an input parameter in the purchase method of SamsungServiceImpl. This method processes the order details encapsulated in <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" pos="42:4:4" line-data="public class OrderRequest {">`OrderRequest`</SwmToken> and returns an OrderResponse indicating the result of the purchase operation.

## <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" pos="42:4:4" line-data="public class OrderRequest {">`OrderRequest`</SwmToken> in SamsungService Interface

The SamsungService interface declares a purchase method that accepts an <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" pos="42:4:4" line-data="public class OrderRequest {">`OrderRequest`</SwmToken> object. This defines the contract for services that handle purchase requests using the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" pos="42:4:4" line-data="public class OrderRequest {">`OrderRequest`</SwmToken> data structure.

## <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" pos="42:4:4" line-data="public class OrderRequest {">`OrderRequest`</SwmToken> in SamsungProduct REST Endpoint

Within the SamsungProduct class, <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" pos="42:4:4" line-data="public class OrderRequest {">`OrderRequest`</SwmToken> is used as a parameter in a RESTful POST endpoint method named createServiceProvider. This method extracts order details from the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" pos="42:4:4" line-data="public class OrderRequest {">`OrderRequest`</SwmToken> instance to perform service provider creation and returns an OrderResponse.

## <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" pos="42:4:4" line-data="public class OrderRequest {">`OrderRequest`</SwmToken> in Purchase Class

The Purchase class contains a property of type <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" pos="42:4:4" line-data="public class OrderRequest {">`OrderRequest`</SwmToken> with getter and setter methods. This encapsulates the order details within the Purchase object, facilitating access and modification of the order data.

## <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" pos="42:4:4" line-data="public class OrderRequest {">`OrderRequest`</SwmToken> in OrderItemToOrderRequest Transformer

<SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" pos="42:4:4" line-data="public class OrderRequest {">`OrderRequest`</SwmToken> is instantiated and populated in the OrderItemToOrderRequest transformer class. This class converts source objects into <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" pos="42:4:4" line-data="public class OrderRequest {">`OrderRequest`</SwmToken> instances, setting properties such as the name to prepare the order data for further processing.

## <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" pos="42:4:4" line-data="public class OrderRequest {">`OrderRequest`</SwmToken> Factory Methods

The ObjectFactory class provides factory methods to create new instances of <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" pos="42:4:4" line-data="public class OrderRequest {">`OrderRequest`</SwmToken> and to wrap <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" pos="42:4:4" line-data="public class OrderRequest {">`OrderRequest`</SwmToken> instances in JAXBElement objects. These methods support JAXB operations such as marshalling and unmarshalling XML representations of <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/OrderRequest.java" pos="42:4:4" line-data="public class OrderRequest {">`OrderRequest`</SwmToken>.

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBTXVsZVNvZnREZW1vJTNBJTNBdW1hbGluZ2Fzd2FtaQ==" repo-name="MuleSoftDemo"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
