---
title: The ItemAsXml class
---
This document will cover the class <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemAsXml.java" pos="27:4:4" line-data="public class ItemAsXml extends AbstractTransformer {">`ItemAsXml`</SwmToken>. We will cover:

1. What is <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemAsXml.java" pos="27:4:4" line-data="public class ItemAsXml extends AbstractTransformer {">`ItemAsXml`</SwmToken>
2. Variables and functions in <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemAsXml.java" pos="27:4:4" line-data="public class ItemAsXml extends AbstractTransformer {">`ItemAsXml`</SwmToken>

# What is <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemAsXml.java" pos="27:4:4" line-data="public class ItemAsXml extends AbstractTransformer {">`ItemAsXml`</SwmToken>

<SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemAsXml.java" pos="27:4:4" line-data="public class ItemAsXml extends AbstractTransformer {">`ItemAsXml`</SwmToken> is a class located in <SwmPath>[service-orchestration-and-choice-routing/…/orders/ItemAsXml.java](service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemAsXml.java)</SwmPath>. It extends <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemAsXml.java" pos="20:8:8" line-data="import org.mule.transformer.AbstractTransformer;">`AbstractTransformer`</SwmToken> and is designed to convert an <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemAsXml.java" pos="39:1:1" line-data="			OrderItem item = (OrderItem) payload;">`OrderItem`</SwmToken> object into its XML representation. This transformation is useful in scenarios where the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemAsXml.java" pos="39:1:1" line-data="			OrderItem item = (OrderItem) payload;">`OrderItem`</SwmToken> needs to be serialized into XML format for further processing, communication, or storage within the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemAsXml.java" pos="2:3:3" line-data=" * MuleSoft Examples">`MuleSoft`</SwmToken> integration flows.

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemAsXml.java" line="36">

---

The function <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemAsXml.java" pos="36:5:5" line-data="	protected Object doTransform(Object payload, String encoding)">`doTransform`</SwmToken> is the core method of the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemAsXml.java" pos="27:4:4" line-data="public class ItemAsXml extends AbstractTransformer {">`ItemAsXml`</SwmToken> class. It overrides the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemAsXml.java" pos="20:8:8" line-data="import org.mule.transformer.AbstractTransformer;">`AbstractTransformer`</SwmToken>'s <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemAsXml.java" pos="36:5:5" line-data="	protected Object doTransform(Object payload, String encoding)">`doTransform`</SwmToken> method to perform the conversion of an <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemAsXml.java" pos="39:1:1" line-data="			OrderItem item = (OrderItem) payload;">`OrderItem`</SwmToken> object into an XML string. It uses JAXB (Java Architecture for XML Binding) to marshal the <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemAsXml.java" pos="39:1:1" line-data="			OrderItem item = (OrderItem) payload;">`OrderItem`</SwmToken> into XML. If marshalling fails, it throws a <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemAsXml.java" pos="37:3:3" line-data="			throws TransformerException {">`TransformerException`</SwmToken> with an appropriate error message.

```java
	protected Object doTransform(Object payload, String encoding)
			throws TransformerException {
		try {
			OrderItem item = (OrderItem) payload;
			JAXBContext context = JAXBContext.newInstance(OrderItem.class);
			Marshaller marshaller = context.createMarshaller();
			marshaller.setProperty(Marshaller.JAXB_FORMATTED_OUTPUT,
					Boolean.TRUE);
			ByteArrayOutputStream output = new ByteArrayOutputStream();
			marshaller.marshal(item, output);
			return new String(output.toByteArray());
		} catch (JAXBException e) {
			Message message = MessageFactory
					.createStaticMessage("Unable to marshal OrderItem.");
			throw new TransformerException(message, this, e);
		}
	}
```

---

</SwmSnippet>

# Usage

## <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemAsXml.java" pos="27:4:4" line-data="public class ItemAsXml extends AbstractTransformer {">`ItemAsXml`</SwmToken> Usage

<SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemAsXml.java" pos="27:4:4" line-data="public class ItemAsXml extends AbstractTransformer {">`ItemAsXml`</SwmToken> is used as a custom transformer class that extends <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemAsXml.java" pos="20:8:8" line-data="import org.mule.transformer.AbstractTransformer;">`AbstractTransformer`</SwmToken>. It is designed to transform data into XML format, typically for processing or routing within the service orchestration logic.

## Example Usage in Service Orchestration

Within the service-orchestration-and-choice-routing module, <SwmToken path="service-orchestration-and-choice-routing/src/main/java/com/mulesoft/se/orders/ItemAsXml.java" pos="27:4:4" line-data="public class ItemAsXml extends AbstractTransformer {">`ItemAsXml`</SwmToken> is instantiated and applied to convert order item data into XML. This transformation facilitates integration with downstream components that expect XML input, enabling flexible routing and processing decisions based on the XML content.

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBTXVsZVNvZnREZW1vJTNBJTNBdW1hbGluZ2Fzd2FtaQ==" repo-name="MuleSoftDemo"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
