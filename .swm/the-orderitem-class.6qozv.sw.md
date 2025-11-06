---
title: The OrderItem class
---
# What is <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" pos="21:4:4" line-data="public class OrderItem implements Serializable {">`OrderItem`</SwmToken>

This document will cover:

1. What <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" pos="21:4:4" line-data="public class OrderItem implements Serializable {">`OrderItem`</SwmToken> is and its purpose
2. Variables and functions in <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" pos="21:4:4" line-data="public class OrderItem implements Serializable {">`OrderItem`</SwmToken>
3. Detailed explanation of each getter and setter function

# What is <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" pos="21:4:4" line-data="public class OrderItem implements Serializable {">`OrderItem`</SwmToken>

<SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" pos="21:4:4" line-data="public class OrderItem implements Serializable {">`OrderItem`</SwmToken> is a Java class representing an item within an order in the system. It is designed to encapsulate details about a product ordered, including its identification, name, manufacturer, quantity, and associated purchase receipt. This class is serializable and annotated for XML binding, facilitating its use in data exchange and persistence contexts.

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" line="38">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" pos="38:5:5" line-data="	public String getProductId() {">`getProductId`</SwmToken> returns the product identifier of the order item, allowing retrieval of the unique item number.

```java
	public String getProductId() {
		return productId;
	}
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" line="41">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" pos="42:5:5" line-data="	public void setProductId(String productId) {">`setProductId`</SwmToken> sets the product identifier for the order item, enabling assignment or update of the item number.

```java

	public void setProductId(String productId) {
		this.productId = productId;
	}
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" line="46">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" pos="46:5:5" line-data="	public String getName() {">`getName`</SwmToken> retrieves the name of the order item, providing access to the product's descriptive name.

```java
	public String getName() {
		return name;
	}
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" line="49">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" pos="50:5:5" line-data="	public void setName(String name) {">`setName`</SwmToken> assigns or updates the name of the order item, allowing modification of the product's descriptive name.

```java

	public void setName(String name) {
		this.name = name;
	}
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" line="54">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" pos="54:5:5" line-data="	public String getManufacturer() {">`getManufacturer`</SwmToken> returns the manufacturer of the order item, enabling retrieval of the product's maker information.

```java
	public String getManufacturer() {
		return manufacturer;
	}
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" line="57">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" pos="58:5:5" line-data="	public void setManufacturer(String manufacturer) {">`setManufacturer`</SwmToken> sets or updates the manufacturer of the order item, allowing changes to the product's maker information.

```java

	public void setManufacturer(String manufacturer) {
		this.manufacturer = manufacturer;
	}
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" line="62">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" pos="62:5:5" line-data="	public int getQuantity() {">`getQuantity`</SwmToken> retrieves the quantity of the order item, indicating how many units of the product are ordered.

```java
	public int getQuantity() {
		return quantity;
	}
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" line="65">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" pos="66:5:5" line-data="	public void setQuantity(int quantity) {">`setQuantity`</SwmToken> sets or updates the quantity of the order item, allowing specification of the number of units ordered.

```java

	public void setQuantity(int quantity) {
		this.quantity = quantity;
	}
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" line="70">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" pos="70:5:5" line-data="	public PurchaseReceipt getPurchaseReceipt() {">`getPurchaseReceipt`</SwmToken> returns the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" pos="70:3:3" line-data="	public PurchaseReceipt getPurchaseReceipt() {">`PurchaseReceipt`</SwmToken> object associated with the order item, providing access to purchase transaction details.

```java
	public PurchaseReceipt getPurchaseReceipt() {
		return purchaseReceipt;
	}
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" line="73">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" pos="74:5:5" line-data="	public void setPurchaseReceipt(PurchaseReceipt purchaseReceipt) {">`setPurchaseReceipt`</SwmToken> sets or updates the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderItem.java" pos="74:7:7" line-data="	public void setPurchaseReceipt(PurchaseReceipt purchaseReceipt) {">`PurchaseReceipt`</SwmToken> object for the order item, linking purchase transaction details to the item.

```java

	public void setPurchaseReceipt(PurchaseReceipt purchaseReceipt) {
		this.purchaseReceipt = purchaseReceipt;
	}
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBTXVsZVNvZnREZW1vJTNBJTNBdW1hbGluZ2Fzd2FtaQ==" repo-name="MuleSoftDemo"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
