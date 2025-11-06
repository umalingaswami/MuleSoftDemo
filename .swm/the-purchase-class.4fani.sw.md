---
title: The Purchase class
---
This document will cover the class Purchase. We will cover:

1. What is Purchase
2. Variables and functions

# What is Purchase

The class Purchase in <SwmPath>[service-orchestration-and-choice-routing/…/samsung/Purchase.java](service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/Purchase.java)</SwmPath> represents a purchase entity in the system. It is designed to encapsulate an order request, serving as a container for the order details. This class is used primarily to hold and transfer order request data within the application, facilitating the orchestration and routing of service calls related to purchases.

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/Purchase.java" line="52">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/Purchase.java" pos="52:5:5" line-data="    public OrderRequest getOrderRequest() {">`getOrderRequest`</SwmToken> is used to retrieve the current value of the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/Purchase.java" pos="53:3:3" line-data="        return orderRequest;">`orderRequest`</SwmToken> property. It returns an instance of <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/Purchase.java" pos="52:3:3" line-data="    public OrderRequest getOrderRequest() {">`OrderRequest`</SwmToken>, which represents the details of the order associated with this purchase.

```java
    public OrderRequest getOrderRequest() {
        return orderRequest;
    }
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/Purchase.java" line="64">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/Purchase.java" pos="64:5:5" line-data="    public void setOrderRequest(OrderRequest value) {">`setOrderRequest`</SwmToken> is used to set or update the value of the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/Purchase.java" pos="65:3:3" line-data="        this.orderRequest = value;">`orderRequest`</SwmToken> property. It accepts an <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/Purchase.java" pos="64:7:7" line-data="    public void setOrderRequest(OrderRequest value) {">`OrderRequest`</SwmToken> object as a parameter and assigns it to the internal <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/Purchase.java" pos="65:3:3" line-data="        this.orderRequest = value;">`orderRequest`</SwmToken> variable, allowing the purchase to hold the specified order details.

```java
    public void setOrderRequest(OrderRequest value) {
        this.orderRequest = value;
    }
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/Purchase.java" line="42">

---

The variable <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/Purchase.java" pos="42:5:5" line-data="    protected OrderRequest orderRequest;">`orderRequest`</SwmToken> is a protected member of the Purchase class that stores the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/Purchase.java" pos="42:3:3" line-data="    protected OrderRequest orderRequest;">`OrderRequest`</SwmToken> object. This variable holds the order information associated with the purchase and is accessed or modified through the getter and setter methods.

```java
    protected OrderRequest orderRequest;
```

---

</SwmSnippet>

# Usage

## ObjectFactory

The Purchase class is instantiated in the ObjectFactory class through the method createPurchase(), which returns a new Purchase object. This method facilitates the creation of Purchase instances in a standardized way.

## ObjectFactory

Additionally, the ObjectFactory class provides a method to create a JAXBElement of type Purchase. This method, createPurchase(Purchase value), wraps a Purchase instance into a JAXBElement, which is useful for XML binding and marshalling processes.

## Purchase Class

The Purchase class itself contains a property named <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/Purchase.java" pos="42:5:5" line-data="    protected OrderRequest orderRequest;">`orderRequest`</SwmToken> of type <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/samsung/Purchase.java" pos="42:3:3" line-data="    protected OrderRequest orderRequest;">`OrderRequest`</SwmToken>. This property represents the details of an order associated with the purchase, encapsulating the request information within the Purchase object.

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBTXVsZVNvZnREZW1vJTNBJTNBdW1hbGluZ2Fzd2FtaQ==" repo-name="MuleSoftDemo"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
