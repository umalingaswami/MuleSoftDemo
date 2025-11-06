---
title: The PurchaseReceipt class
---
This document will cover the class <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/PurchaseReceipt.java" pos="19:4:4" line-data="public class PurchaseReceipt implements Serializable {">`PurchaseReceipt`</SwmToken>. We will cover:

1. What is <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/PurchaseReceipt.java" pos="19:4:4" line-data="public class PurchaseReceipt implements Serializable {">`PurchaseReceipt`</SwmToken>
2. Variables and functions

# What is <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/PurchaseReceipt.java" pos="19:4:4" line-data="public class PurchaseReceipt implements Serializable {">`PurchaseReceipt`</SwmToken>

<SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/PurchaseReceipt.java" pos="19:4:4" line-data="public class PurchaseReceipt implements Serializable {">`PurchaseReceipt`</SwmToken> is a Java class located in <SwmPath>[service-orchestration-and-choice-routing/…/orders/PurchaseReceipt.java](service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/PurchaseReceipt.java)</SwmPath>. It represents a purchase receipt entity in the system and is used to encapsulate information about a purchase transaction, including its identifier, status, and total price. The class implements Serializable, allowing instances to be serialized for transmission or storage. It is also annotated with JAXB annotations (@<SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/PurchaseReceipt.java" pos="15:10:10" line-data="import javax.xml.bind.annotation.XmlRootElement;">`XmlRootElement`</SwmToken> and @<SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/PurchaseReceipt.java" pos="14:10:10" line-data="import javax.xml.bind.annotation.XmlAccessorType;">`XmlAccessorType`</SwmToken>) to facilitate XML binding, which is useful for integration scenarios where XML data exchange is required.

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/PurchaseReceipt.java" line="28">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/PurchaseReceipt.java" pos="28:5:5" line-data="	public String getId() {">`getId`</SwmToken> returns the identifier of the purchase receipt. It provides access to the private variable that stores the unique ID of the purchase receipt.

```java
	public String getId() {
		return id;
	}
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/PurchaseReceipt.java" line="32">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/PurchaseReceipt.java" pos="32:5:5" line-data="	public void setId(String id) {">`setId`</SwmToken> sets the identifier of the purchase receipt. It assigns a given string value to the private variable that holds the purchase receipt's unique ID.

```java
	public void setId(String id) {
		this.id = id;
	}
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/PurchaseReceipt.java" line="36">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/PurchaseReceipt.java" pos="36:5:5" line-data="	public Status getStatus() {">`getStatus`</SwmToken> returns the status of the purchase receipt. It provides access to the private variable that holds the current status, which is of type Status.

```java
	public Status getStatus() {
		return status;
	}
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/PurchaseReceipt.java" line="40">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/PurchaseReceipt.java" pos="40:5:5" line-data="	public void setStatus(Status status) {">`setStatus`</SwmToken> sets the status of the purchase receipt. It assigns a given Status value to the private variable representing the purchase receipt's current status.

```java
	public void setStatus(Status status) {
		this.status = status;
	}
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/PurchaseReceipt.java" line="44">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/PurchaseReceipt.java" pos="44:5:5" line-data="	public void setTotalPrice(float totalPrice) {">`setTotalPrice`</SwmToken> sets the total price of the purchase receipt. It assigns a float value representing the total price to the corresponding private variable.

```java
	public void setTotalPrice(float totalPrice) {
		this.totalPrice = totalPrice;
	}
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/PurchaseReceipt.java" line="48">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/PurchaseReceipt.java" pos="48:5:5" line-data="	public float getTotalPrice() {">`getTotalPrice`</SwmToken> returns the total price of the purchase receipt. It provides access to the private float variable that stores the total price of the purchase.

```java
	public float getTotalPrice() {
		return totalPrice;
	}
```

---

</SwmSnippet>

# Usage

## Usage in service orchestration XML

<SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/PurchaseReceipt.java" pos="19:4:4" line-data="public class PurchaseReceipt implements Serializable {">`PurchaseReceipt`</SwmToken> is used in the service orchestration XML file to transform order responses into purchase receipts. It is also instantiated in a Groovy script to create a rejected purchase receipt with a status set to REJECTED and a total price of zero, which is part of an exception handling strategy.

## Usage in OrderSummary class

In the OrderSummary class, <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/PurchaseReceipt.java" pos="19:4:4" line-data="public class PurchaseReceipt implements Serializable {">`PurchaseReceipt`</SwmToken> objects are stored in a list representing multiple items. This indicates that an order summary can contain multiple purchase receipts, each corresponding to an individual item.

## Usage in OrderItem class

The OrderItem class contains a <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/PurchaseReceipt.java" pos="19:4:4" line-data="public class PurchaseReceipt implements Serializable {">`PurchaseReceipt`</SwmToken> field, with getter and setter methods to access and modify it. This shows that each order item can have an associated purchase receipt, linking the item details with its purchase confirmation or status.

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBTXVsZVNvZnREZW1vJTNBJTNBdW1hbGluZ2Fzd2FtaQ==" repo-name="MuleSoftDemo"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
