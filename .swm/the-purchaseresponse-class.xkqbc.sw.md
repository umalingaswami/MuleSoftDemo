---
title: The PurchaseResponse class
---
This document will cover the class <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" pos="40:4:4" line-data="public class PurchaseResponse {">`PurchaseResponse`</SwmToken>. We will cover:

1. What is <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" pos="40:4:4" line-data="public class PurchaseResponse {">`PurchaseResponse`</SwmToken>
2. Variables and functions in <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" pos="40:4:4" line-data="public class PurchaseResponse {">`PurchaseResponse`</SwmToken>

# What is <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" pos="40:4:4" line-data="public class PurchaseResponse {">`PurchaseResponse`</SwmToken>

<SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" pos="40:4:4" line-data="public class PurchaseResponse {">`PurchaseResponse`</SwmToken> is a Java class located in <SwmPath>[service-orchestration-and-choice-routing/…/samsung/PurchaseResponse.java](service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java)</SwmPath>. It represents a complex type used in the context of service orchestration and choice routing, specifically related to purchase operations. The class encapsulates a response for a purchase, primarily holding an <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" pos="42:3:3" line-data="    protected OrderResponse orderResponse;">`OrderResponse`</SwmToken> object. It is designed to be used in XML binding contexts, as indicated by JAXB annotations, facilitating the serialization and deserialization of purchase response data in XML format.

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" line="52">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" pos="52:5:5" line-data="    public OrderResponse getOrderResponse() {">`getOrderResponse`</SwmToken> is a public method that returns the current value of the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" pos="53:3:3" line-data="        return orderResponse;">`orderResponse`</SwmToken> property. It allows other components to retrieve the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" pos="52:3:3" line-data="    public OrderResponse getOrderResponse() {">`OrderResponse`</SwmToken> associated with this <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" pos="40:4:4" line-data="public class PurchaseResponse {">`PurchaseResponse`</SwmToken>.

```java
    public OrderResponse getOrderResponse() {
        return orderResponse;
    }
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" line="64">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" pos="64:5:5" line-data="    public void setOrderResponse(OrderResponse value) {">`setOrderResponse`</SwmToken> is a public method that sets the value of the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" pos="65:3:3" line-data="        this.orderResponse = value;">`orderResponse`</SwmToken> property. It accepts an <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" pos="64:7:7" line-data="    public void setOrderResponse(OrderResponse value) {">`OrderResponse`</SwmToken> object as a parameter and assigns it to the internal <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" pos="65:3:3" line-data="        this.orderResponse = value;">`orderResponse`</SwmToken> field, allowing the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" pos="40:4:4" line-data="public class PurchaseResponse {">`PurchaseResponse`</SwmToken> to update its contained order response.

```java
    public void setOrderResponse(OrderResponse value) {
        this.orderResponse = value;
    }
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" line="42">

---

The variable <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" pos="42:5:5" line-data="    protected OrderResponse orderResponse;">`orderResponse`</SwmToken> is a protected field of type <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" pos="42:3:3" line-data="    protected OrderResponse orderResponse;">`OrderResponse`</SwmToken>. It holds the order response data within the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" pos="40:4:4" line-data="public class PurchaseResponse {">`PurchaseResponse`</SwmToken> object. This variable is the core data element of the class and is accessed and modified through the getter and setter methods.

```java
    protected OrderResponse orderResponse;
```

---

</SwmSnippet>

# Usage

## <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" pos="40:4:4" line-data="public class PurchaseResponse {">`PurchaseResponse`</SwmToken>

<SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" pos="40:4:4" line-data="public class PurchaseResponse {">`PurchaseResponse`</SwmToken> is used to encapsulate an <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" pos="42:3:3" line-data="    protected OrderResponse orderResponse;">`OrderResponse`</SwmToken> object, serving as a structured response entity in service orchestration. It is defined with XML annotations to facilitate XML binding and serialization.

## Instantiation with ObjectFactory

The ObjectFactory class provides a method to create instances of <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" pos="40:4:4" line-data="public class PurchaseResponse {">`PurchaseResponse`</SwmToken>. This factory method ensures that <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" pos="40:4:4" line-data="public class PurchaseResponse {">`PurchaseResponse`</SwmToken> objects are instantiated in a consistent manner, which is useful for JAXB operations and service orchestration.

## Wrapping in JAXBElement

<SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" pos="40:4:4" line-data="public class PurchaseResponse {">`PurchaseResponse`</SwmToken> instances are wrapped in JAXBElement objects using a dedicated factory method in ObjectFactory. This wrapping associates the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/PurchaseResponse.java" pos="40:4:4" line-data="public class PurchaseResponse {">`PurchaseResponse`</SwmToken> with an XML element name and namespace, enabling proper XML marshalling and unmarshalling during service communication.

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBTXVsZVNvZnREZW1vJTNBJTNBdW1hbGluZ2Fzd2FtaQ==" repo-name="MuleSoftDemo"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
