---
title: XML Syntax Highlighter Brush Script
---
# introduction

This document explains the implementation of an XML syntax highlighter brush script used in the project. It covers:

1. How the script identifies and highlights XML syntax elements.
2. The role of the main processing function and its parameters.
3. How the script integrates with the <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/scripts/shBrushXml.js" pos="26:7:7" line-data="			var constructor = SyntaxHighlighter.Match,">`SyntaxHighlighter`</SwmToken> library and how to use it.

# how the script highlights xml syntax

The script defines a brush for <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/scripts/shBrushXml.js" pos="26:7:7" line-data="			var constructor = SyntaxHighlighter.Match,">`SyntaxHighlighter`</SwmToken> that targets XML and related markup languages like XHTML and XSLT. It uses regular expressions to identify XML components such as tags, attributes, attribute values, comments, and CDATA sections.

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/scripts/shBrushXml.js" line="22">

---

The core of the highlighting logic is in a function that processes matched XML code segments. It extracts the tag name and attributes, then assigns CSS classes to each part for styling. This allows the highlighter to colorize keywords (tag names), attribute names, and attribute values differently.

```javascript
	function Brush()
	{
		function process(match, regexInfo)
		{
			var constructor = SyntaxHighlighter.Match,
				code = match[0],
				tag = new XRegExp('(&lt;|<)[\\s\\/\\?]*(?<name>[:\\w-\\.]+)', 'xg').exec(code),
				result = []
				;
		
			if (match.attributes != null) 
			{
				var attributes,
					regex = new XRegExp('(?<name> [\\w:\\-\\.]+)' +
										'\\s*=\\s*' +
										'(?<value> ".*?"|\'.*?\'|\\w+)',
										'xg');

				while ((attributes = regex.exec(code)) != null) 
				{
					result.push(new constructor(attributes.name, match.index + attributes.index, 'color1'));
					result.push(new constructor(attributes.value, match.index + attributes.index + attributes[0].indexOf(attributes.value), 'string'));
				}
			}

			if (tag != null)
				result.push(
					new constructor(tag.name, match.index + tag[0].indexOf(tag.name), 'keyword')
				);
```

---

</SwmSnippet>

# main processing function and parameters

The main processing function receives a match object representing a chunk of XML code found by the regex. It uses this to:

- Extract the tag name using a named capture group in a regex.
- Loop through all attributes found in the tag, capturing their names and values.
- Create <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/scripts/shBrushXml.js" pos="26:7:9" line-data="			var constructor = SyntaxHighlighter.Match,">`SyntaxHighlighter.Match`</SwmToken> objects for each part, specifying the text to highlight, its position, and the CSS class to apply.

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/scripts/shBrushXml.js" line="52">

---

The function returns an array of these Match objects, which <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/scripts/shBrushXml.js" pos="26:7:7" line-data="			var constructor = SyntaxHighlighter.Match,">`SyntaxHighlighter`</SwmToken> uses to apply the correct styles.

```javascript
			return result;
		}
```

---

</SwmSnippet>

# integration with syntaxhighlighter and usage

The brush is registered as a new highlighter by extending <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/scripts/shBrushXml.js" pos="62:9:11" line-data="	Brush.prototype	= new SyntaxHighlighter.Highlighter();">`SyntaxHighlighter.Highlighter`</SwmToken>. It defines a list of regex patterns to match XML comments, CDATA sections, and tags with attributes. Each pattern is linked to a CSS class or the processing function.

Aliases like 'xml', 'xhtml', 'xslt', and 'html' are set so the brush can be invoked using any of these names.

The script supports <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/scripts/shBrushXml.js" pos="67:3:3" line-data="	// CommonJS">`CommonJS`</SwmToken> module loading, allowing it to be required or exported in different environments.

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/scripts/shBrushXml.js" line="55">

---

To use this brush, include the script in your page along with <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/scripts/shBrushXml.js" pos="57:6:6" line-data="			{ regex: SyntaxHighlighter.regexLib.xmlComments,												css: &#39;comments&#39; },	// &lt;!-- ... --&gt;">`SyntaxHighlighter`</SwmToken> core scripts, then call SyntaxHighlighter.highlight() on code blocks with the appropriate brush alias.

```javascript
		this.regexList = [
			{ regex: new XRegExp('(\\&lt;|<)\\!\\[[\\w\\s]*?\\[(.|\\s)*?\\]\\](\\&gt;|>)', 'gm'),			css: 'color2' },	// <![ ... [ ... ]]>
			{ regex: SyntaxHighlighter.regexLib.xmlComments,												css: 'comments' },	// <!-- ... -->
			{ regex: new XRegExp('(&lt;|<)[\\s\\/\\?]*(\\w+)(?<attributes>.*?)[\\s\\/\\?]*(&gt;|>)', 'sg'), func: process }
		];
	};

	Brush.prototype	= new SyntaxHighlighter.Highlighter();
	Brush.aliases	= ['xml', 'xhtml', 'xslt', 'html'];

	SyntaxHighlighter.brushes.Xml = Brush;

	// CommonJS
	typeof(exports) != 'undefined' ? exports.Brush = Brush : null;
})();
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBTXVsZVNvZnREZW1vJTNBJTNBdW1hbGluZ2Fzd2FtaQ==" repo-name="MuleSoftDemo"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
