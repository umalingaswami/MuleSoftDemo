---
title: XML Syntax Highlighter Brush Script
---
# introduction

This document explains the implementation of an XML syntax highlighter brush script used in the MuleSoftDemo project. It covers:

1. How the script identifies and highlights XML syntax elements.
2. The role of the main processing function and its parameters.
3. How the script integrates with the <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/js/shBrushXml.js" pos="2:3:3" line-data=" * SyntaxHighlighter">`SyntaxHighlighter`</SwmToken> library and how to use it.

# how the script identifies and highlights xml syntax

The script defines a Brush function that specifies how XML code is parsed and styled for syntax highlighting. It uses regular expressions to detect XML tags, attributes, comments, and CDATA sections. The key part is the <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/js/shBrushXml.js" pos="55:3:3" line-data="		this.regexList = [">`regexList`</SwmToken> property, which contains patterns for:

- CDATA blocks (`<![ ... ]]>`)
- XML comments (`<!-- ... -->`)
- XML tags with attributes

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/js/shBrushXml.js" line="55">

---

Each pattern is associated with a CSS class or a processing function that assigns styles to matched parts of the code. This setup tells the <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/js/shBrushXml.js" pos="57:6:6" line-data="			{ regex: SyntaxHighlighter.regexLib.xmlComments,												css: &#39;comments&#39; },	// &lt;!-- ... --&gt;">`SyntaxHighlighter`</SwmToken> library what to look for and how to color it.

```javascript
		this.regexList = [
			{ regex: new XRegExp('(\\&lt;|<)\\!\\[[\\w\\s]*?\\[(.|\\s)*?\\]\\](\\&gt;|>)', 'gm'),			css: 'color2' },	// <![ ... [ ... ]]>
			{ regex: SyntaxHighlighter.regexLib.xmlComments,												css: 'comments' },	// <!-- ... -->
			{ regex: new XRegExp('(&lt;|<)[\\s\\/\\?]*(\\w+)(?<attributes>.*?)[\\s\\/\\?]*(&gt;|>)', 'sg'), func: process }
		];
	};
```

---

</SwmSnippet>

# the main processing function and its parameters

Inside the Brush function, there is a <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/js/shBrushXml.js" pos="24:3:3" line-data="		function process(match, regexInfo)">`process`</SwmToken> function that handles the detailed parsing of XML tags and their attributes. It receives two parameters:

- <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/js/shBrushXml.js" pos="24:5:5" line-data="		function process(match, regexInfo)">`match`</SwmToken>: the matched XML tag string and related info.
- <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/js/shBrushXml.js" pos="24:8:8" line-data="		function process(match, regexInfo)">`regexInfo`</SwmToken>: metadata about the regex match (not used directly here).

The function extracts the tag name using an extended regular expression and then iterates over all attributes within the tag. For each attribute, it creates syntax highlight matches for the attribute name and value, assigning them different CSS classes (<SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/js/shBrushXml.js" pos="42:26:26" line-data="					result.push(new constructor(attributes.name, match.index + attributes.index, &#39;color1&#39;));">`color1`</SwmToken> for names, <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/js/shBrushXml.js" pos="43:40:40" line-data="					result.push(new constructor(attributes.value, match.index + attributes.index + attributes[0].indexOf(attributes.value), &#39;string&#39;));">`string`</SwmToken> for values). It also highlights the tag name with the <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/js/shBrushXml.js" pos="49:30:30" line-data="					new constructor(tag.name, match.index + tag[0].indexOf(tag.name), &#39;keyword&#39;)">`keyword`</SwmToken> style.

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/js/shBrushXml.js" line="22">

---

This function returns an array of highlight matches, which the <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/js/shBrushXml.js" pos="26:7:7" line-data="			var constructor = SyntaxHighlighter.Match,">`SyntaxHighlighter`</SwmToken> uses to apply colors to the code.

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

			return result;
		}
```

---

</SwmSnippet>

# integration with syntaxhighlighter and usage

The Brush function inherits from <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/js/shBrushXml.js" pos="62:9:11" line-data="	Brush.prototype	= new SyntaxHighlighter.Highlighter();">`SyntaxHighlighter.Highlighter`</SwmToken>, making it compatible with the <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/js/shBrushXml.js" pos="2:3:3" line-data=" * SyntaxHighlighter">`SyntaxHighlighter`</SwmToken> framework. It registers itself under several aliases (<SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/js/shBrushXml.js" pos="63:9:9" line-data="	Brush.aliases	= [&#39;xml&#39;, &#39;xhtml&#39;, &#39;xslt&#39;, &#39;html&#39;];">`xml`</SwmToken>, <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/js/shBrushXml.js" pos="63:14:14" line-data="	Brush.aliases	= [&#39;xml&#39;, &#39;xhtml&#39;, &#39;xslt&#39;, &#39;html&#39;];">`xhtml`</SwmToken>, <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/js/shBrushXml.js" pos="63:19:19" line-data="	Brush.aliases	= [&#39;xml&#39;, &#39;xhtml&#39;, &#39;xslt&#39;, &#39;html&#39;];">`xslt`</SwmToken>, <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/js/shBrushXml.js" pos="6:13:13" line-data=" * http://alexgorbatchev.com/SyntaxHighlighter/donate.html">`html`</SwmToken>) so it can be invoked for different XML-like languages.

The script supports <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/js/shBrushXml.js" pos="19:3:3" line-data="	// CommonJS">`CommonJS`</SwmToken> module loading by exporting the Brush if the environment supports it, allowing it to be required in Node.js or similar setups.

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/js/shBrushXml.js" line="1">

---

To use this script, include it alongside the <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/js/shBrushXml.js" pos="2:3:3" line-data=" * SyntaxHighlighter">`SyntaxHighlighter`</SwmToken> core scripts in your HTML page. Then specify the brush alias (e.g., <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/js/shBrushXml.js" pos="63:9:9" line-data="	Brush.aliases	= [&#39;xml&#39;, &#39;xhtml&#39;, &#39;xslt&#39;, &#39;html&#39;];">`xml`</SwmToken>) when initializing <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/js/shBrushXml.js" pos="2:3:3" line-data=" * SyntaxHighlighter">`SyntaxHighlighter`</SwmToken> on your code blocks. This will apply the XML syntax highlighting rules defined here.

```javascript
/**
 * SyntaxHighlighter
 * http://alexgorbatchev.com/SyntaxHighlighter
 *
 * SyntaxHighlighter is donationware. If you are using it, please donate.
 * http://alexgorbatchev.com/SyntaxHighlighter/donate.html
 *
 * @version
 * 3.0.83 (July 02 2010)
 * 
 * @copyright
 * Copyright (C) 2004-2010 Alex Gorbatchev.
 *
 * @license
 * Dual licensed under the MIT and GPL licenses.
 */
;(function()
{
	// CommonJS
	typeof(require) != 'undefined' ? SyntaxHighlighter = require('shCore').SyntaxHighlighter : null;
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/js/shBrushXml.js" line="62">

---

&nbsp;

```javascript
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
