---
title: The OrderPerson class
---
This document will cover the class <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderPerson.java" pos="16:4:4" line-data="public class OrderPerson {">`OrderPerson`</SwmToken>. We will cover:

1. What is <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderPerson.java" pos="16:4:4" line-data="public class OrderPerson {">`OrderPerson`</SwmToken>
2. Variables and functions

# What is <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderPerson.java" pos="16:4:4" line-data="public class OrderPerson {">`OrderPerson`</SwmToken>

<SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderPerson.java" pos="16:4:4" line-data="public class OrderPerson {">`OrderPerson`</SwmToken> is a Java class located in <SwmPath>[service-orchestration-and-choice-routing/…/orders/OrderPerson.java](service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderPerson.java)</SwmPath>. It represents a person associated with an order, encapsulating basic personal information such as first name, last name, and address. This class is used to model the individual details relevant to an order within the system.

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderPerson.java" line="27">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderPerson.java" pos="27:5:5" line-data="	public String getFirstName() {">`getFirstName`</SwmToken> returns the first name of the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderPerson.java" pos="16:4:4" line-data="public class OrderPerson {">`OrderPerson`</SwmToken> instance. It provides read access to the private variable that stores the person's first name.

```java
	public String getFirstName() {
		return firstName;
	}
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderPerson.java" line="31">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderPerson.java" pos="31:5:5" line-data="	public void setFirstName(String firstName) {">`setFirstName`</SwmToken> sets the first name of the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderPerson.java" pos="16:4:4" line-data="public class OrderPerson {">`OrderPerson`</SwmToken> instance. It allows updating the private variable that holds the person's first name.

```java
	public void setFirstName(String firstName) {
		this.firstName = firstName;
	}
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderPerson.java" line="35">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderPerson.java" pos="35:5:5" line-data="	public String getLastName() {">`getLastName`</SwmToken> returns the last name of the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderPerson.java" pos="16:4:4" line-data="public class OrderPerson {">`OrderPerson`</SwmToken> instance. It provides read access to the private variable that stores the person's last name.

```java
	public String getLastName() {
		return lastName;
	}
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderPerson.java" line="39">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderPerson.java" pos="39:5:5" line-data="	public void setLastName(String lastName) {">`setLastName`</SwmToken> sets the last name of the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderPerson.java" pos="16:4:4" line-data="public class OrderPerson {">`OrderPerson`</SwmToken> instance. It allows updating the private variable that holds the person's last name.

```java
	public void setLastName(String lastName) {
		this.lastName = lastName;
	}
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderPerson.java" line="43">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderPerson.java" pos="43:5:5" line-data="	public String getAddress() {">`getAddress`</SwmToken> returns the address of the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderPerson.java" pos="16:4:4" line-data="public class OrderPerson {">`OrderPerson`</SwmToken> instance. It provides read access to the private variable that stores the person's address.

```java
	public String getAddress() {
		return address;
	}
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderPerson.java" line="47">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderPerson.java" pos="47:5:5" line-data="	public void setAddress(String address) {">`setAddress`</SwmToken> sets the address of the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderPerson.java" pos="16:4:4" line-data="public class OrderPerson {">`OrderPerson`</SwmToken> instance. It allows updating the private variable that holds the person's address.

```java
	public void setAddress(String address) {
		this.address = address;
	}
```

---

</SwmSnippet>

# Usage

## <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderPerson.java" pos="16:4:4" line-data="public class OrderPerson {">`OrderPerson`</SwmToken> Usage in Order

The <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderPerson.java" pos="16:4:4" line-data="public class OrderPerson {">`OrderPerson`</SwmToken> class is used in the Order class to represent the customer associated with an order. This is evident from the private field named 'customer' of type <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/OrderPerson.java" pos="16:4:4" line-data="public class OrderPerson {">`OrderPerson`</SwmToken>, which is annotated for XML serialization. The Order class provides getter and setter methods to access and modify this customer information, allowing the order to encapsulate details about the person who placed it.

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBTXVsZVNvZnREZW1vJTNBJTNBdW1hbGluZ2Fzd2FtaQ==" repo-name="MuleSoftDemo"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
