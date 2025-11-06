---
title: The ItemPrice class
---
This document will cover the class <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemPrice.java" pos="17:4:4" line-data="public class ItemPrice {">`ItemPrice`</SwmToken>. We will explain:

1. What is <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemPrice.java" pos="17:4:4" line-data="public class ItemPrice {">`ItemPrice`</SwmToken>
2. Variables and functions

# What is <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemPrice.java" pos="17:4:4" line-data="public class ItemPrice {">`ItemPrice`</SwmToken>

<SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemPrice.java" pos="17:4:4" line-data="public class ItemPrice {">`ItemPrice`</SwmToken> is a Java class located in the package <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemPrice.java" pos="9:2:8" line-data="package com.mulesoft.se.orders;">`com.mulesoft.se.orders`</SwmToken>. It represents the price information of an item identified by a product ID. The class is designed to hold and provide access to the product identifier and its associated price. It is annotated for XML binding, which suggests it can be used in contexts where XML serialization and deserialization are required, such as in web services or data exchange scenarios.

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemPrice.java" line="21">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemPrice.java" pos="21:5:5" line-data="	public String getProductId() {">`getProductId`</SwmToken> returns the product identifier associated with the item. It allows other parts of the application to retrieve the product ID stored in the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemPrice.java" pos="17:4:4" line-data="public class ItemPrice {">`ItemPrice`</SwmToken> instance.

```java
	public String getProductId() {
		return productId;
	}
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemPrice.java" line="25">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemPrice.java" pos="25:5:5" line-data="	public void setProductId(String productId) {">`setProductId`</SwmToken> sets or updates the product identifier for the item. It takes a String argument representing the product ID and assigns it to the internal variable.

```java
	public void setProductId(String productId) {
		this.productId = productId;
	}
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemPrice.java" line="29">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemPrice.java" pos="29:5:5" line-data="	public float getPrice() {">`getPrice`</SwmToken> returns the price of the item as a float. This accessor method allows retrieval of the current price value stored in the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemPrice.java" pos="17:4:4" line-data="public class ItemPrice {">`ItemPrice`</SwmToken> object.

```java
	public float getPrice() {
		return price;
	}
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemPrice.java" line="33">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemPrice.java" pos="33:5:5" line-data="	public void setPrice(float price) {">`setPrice`</SwmToken> sets or updates the price of the item. It accepts a float value representing the price and assigns it to the internal price variable.

```java
	public void setPrice(float price) {
		this.price = price;
	}
```

---

</SwmSnippet>

# Usage

## <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemPrice.java" pos="17:4:4" line-data="public class ItemPrice {">`ItemPrice`</SwmToken> Usage

<SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemPrice.java" pos="17:4:4" line-data="public class ItemPrice {">`ItemPrice`</SwmToken> is used as a data model to represent pricing information for products, identified by a <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemPrice.java" pos="22:3:3" line-data="		return productId;">`productId`</SwmToken>. It is annotated for XML binding, which suggests it is involved in data exchange processes, likely in service orchestration scenarios where product price details need to be serialized or deserialized.

## Example Usage in Service Orchestration

Within the service orchestration and choice routing module, <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemPrice.java" pos="17:4:4" line-data="public class ItemPrice {">`ItemPrice`</SwmToken> instances are created and manipulated to route orders or calculate costs based on product pricing. This usage highlights its role in decision-making flows where different prices might influence the routing or processing logic.

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBTXVsZVNvZnREZW1vJTNBJTNBdW1hbGluZ2Fzd2FtaQ==" repo-name="MuleSoftDemo"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
