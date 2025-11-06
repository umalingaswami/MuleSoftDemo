---
title: Legacy Syntax Highlighter Utility Script
---
# introduction

This document explains the legacy syntax highlighter utility script found at <SwmPath>[service-orchestration-and-choice-routing/…/src/shLegacy.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shLegacy.js)</SwmPath>. It covers:

1. What the script does and why it exists.
2. How the main parsing function processes input parameters.
3. How the highlighting function finds and processes elements on the page.
4. The parameters accepted by the main function and their effects.

# what the script does and why

This script wraps an older version of <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shLegacy.js" pos="2:3:3" line-data=" * SyntaxHighlighter">`SyntaxHighlighter`</SwmToken> (version <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shLegacy.js" pos="9:3:7" line-data=" * 3.0.83 (July 02 2010)">`3.0.83`</SwmToken>) by Alex Gorbatchev. It provides utilities to parse parameters from class or attribute strings and apply syntax highlighting to code blocks on a webpage. The script supports legacy syntax and usage patterns, enabling backward compatibility with older markup or integration styles.

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shLegacy.js" line="1">

---

The global object <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shLegacy.js" pos="21:0:2" line-data="dp.SyntaxHighlighter = {">`dp.SyntaxHighlighter`</SwmToken> contains the main methods and helpers for this purpose. This legacy wrapper adapts input parameters and element selection to the expectations of the underlying <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shLegacy.js" pos="2:3:3" line-data=" * SyntaxHighlighter">`SyntaxHighlighter`</SwmToken> library.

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
var dp = {
	SyntaxHighlighter : {}
};
```

---

</SwmSnippet>

# parsing input parameters

The core parsing function is <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shLegacy.js" pos="22:1:1" line-data="	parseParams: function(">`parseParams`</SwmToken>. It takes a colon-separated input string describing the language brush and options, plus optional overrides for display features like gutter, controls, collapsing, first line number, and column rulers.

It splits the input string by colon, extracts the brush name (language), and builds an options map from the parts. It uses helper functions to:

- Extract specific option values from the parts list.
- Provide default values if options are missing.
- Convert values to strings for consistency.

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shLegacy.js" line="21">

---

The function returns a normalized object with keys like brush, gutter, toolbar, collapse, and <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shLegacy.js" pos="70:15:17" line-data="		firstLine = asString(defaultValue(firstLine, defaults[&#39;first-line&#39;])); ">`first-line`</SwmToken>, which the <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shLegacy.js" pos="21:2:2" line-data="dp.SyntaxHighlighter = {">`SyntaxHighlighter`</SwmToken> library expects.

```javascript
dp.SyntaxHighlighter = {
	parseParams: function(
						input,
						showGutter, 
						showControls, 
						collapseAll, 
						firstLine, 
						showColumns
						)
	{
		function getValue(list, name)
		{
			var regex = new XRegExp('^' + name + '\\[(?<value>\\w+)\\]$', 'gi'),
				match = null
				;
			
			for (var i = 0; i < list.length; i++) 
				if ((match = regex.exec(list[i])) != null)
					return match.value;
			
			return null;
		};
		
		function defaultValue(value, def)
		{
			return value != null ? value : def;
		};
		
		function asString(value)
		{
			return value != null ? value.toString() : null;
		};

		var parts = input.split(':'),
			brushName = parts[0],
			options = {},
			straight = { 'true' : true }
			reverse = { 'true' : false },
			result = null,
			defaults = SyntaxHighlighter.defaults
			;
		
		for (var i in parts)
			options[parts[i]] = 'true';

		showGutter = asString(defaultValue(showGutter, defaults.gutter));
		showControls = asString(defaultValue(showControls, defaults.toolbar));
		collapseAll = asString(defaultValue(collapseAll, defaults.collapse)); 
		showColumns = asString(defaultValue(showColumns, defaults.ruler));
		firstLine = asString(defaultValue(firstLine, defaults['first-line'])); 

		return {
			brush			: brushName,
			gutter			: defaultValue(reverse[options.nogutter], showGutter),
			toolbar			: defaultValue(reverse[options.nocontrols], showControls),
			collapse		: defaultValue(straight[options.collapse], collapseAll),
			// ruler			: defaultValue(straight[options.showcolumns], showColumns),
			'first-line'	: defaultValue(getValue(parts, 'firstline'), firstLine)
		};
	},
```

---

</SwmSnippet>

# finding and processing elements for highlighting

The <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shLegacy.js" pos="82:1:1" line-data="	HighlightAll: function(">`HighlightAll`</SwmToken> function is the main entry point to apply highlighting. It accepts a name (used to find elements by name attribute) and optional parameters controlling gutter, controls, collapsing, first line, and columns.

It defines helper functions to:

- Find the first non-null, non-empty string or object value from multiple arguments.
- Find all elements with a given name attribute and tag (pre or textarea).

It collects all matching elements, then for each element:

- Determines the parameter string from class, language attribute, or other attributes.
- Parses the parameters using <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shLegacy.js" pos="22:1:1" line-data="	parseParams: function(">`parseParams`</SwmToken>.
- Calls <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shLegacy.js" pos="154:1:3" line-data="			SyntaxHighlighter.highlight(params, element);">`SyntaxHighlighter.highlight`</SwmToken> with the parsed params and the element.

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shLegacy.js" line="82">

---

This process applies syntax highlighting to all matching code blocks on the page.

```javascript
	HighlightAll: function(
						name, 
						showGutter /* optional */, 
						showControls /* optional */, 
						collapseAll /* optional */, 
						firstLine /* optional */, 
						showColumns /* optional */
						)
	{
		function findValue()
		{
			var a = arguments;
			
			for (var i = 0; i < a.length; i++) 
			{
				if (a[i] === null) 
					continue;
				
				if (typeof(a[i]) == 'string' && a[i] != '') 
					return a[i] + '';
				
				if (typeof(a[i]) == 'object' && a[i].value != '') 
					return a[i].value + '';
			}
			
			return null;
		};

		function findTagsByName(list, name, tagName)
		{
			var tags = document.getElementsByTagName(tagName);
			
			for (var i = 0; i < tags.length; i++) 
				if (tags[i].getAttribute('name') == name) 
					list.push(tags[i]);
		}
		
		var elements = [],
			highlighter = null,
			registered = {},
			propertyName = 'innerHTML'
			;
		
		// for some reason IE doesn't find <pre/> by name, however it does see them just fine by tag name... 
		findTagsByName(elements, name, 'pre');
		findTagsByName(elements, name, 'textarea');

		if (elements.length === 0)
			return;
		
		for (var i = 0; i < elements.length; i++)
		{
			var element = elements[i],
				params = findValue(
					element.attributes['class'], element.className, 
					element.attributes['language'], element.language
					),
				language = ''
				;
			
			if (params === null) 
				continue;

			params = dp.SyntaxHighlighter.parseParams(
				params,
				showGutter, 
				showControls, 
				collapseAll, 
				firstLine, 
				showColumns
				);

			SyntaxHighlighter.highlight(params, element);
		}
	}
};
```

---

</SwmSnippet>

# parameters and how to run

To run the highlighter, call dp.SyntaxHighlighter.HighlightAll with:

- name: the value of the name attribute to match on <pre> or <textarea> elements.
- <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shLegacy.js" pos="24:1:1" line-data="						showGutter, ">`showGutter`</SwmToken> (optional): boolean or string controlling line number gutter visibility.
- <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shLegacy.js" pos="25:1:1" line-data="						showControls, ">`showControls`</SwmToken> (optional): boolean or string controlling toolbar visibility.
- <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shLegacy.js" pos="26:1:1" line-data="						collapseAll, ">`collapseAll`</SwmToken> (optional): boolean or string controlling whether code blocks start collapsed.
- <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shLegacy.js" pos="27:1:1" line-data="						firstLine, ">`firstLine`</SwmToken> (optional): number or string specifying the first line number.
- <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shLegacy.js" pos="28:1:1" line-data="						showColumns">`showColumns`</SwmToken> (optional): boolean or string controlling column ruler visibility (currently commented out).

Example usage:

dp.SyntaxHighlighter.HighlightAll('codeBlocks', true, false, false, 1);

This will find all <pre> or <textarea> elements named "codeBlocks" and highlight them with line numbers shown, toolbar hidden, not collapsed, starting line 1.

The parameters cascade with defaults from <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shLegacy.js" pos="60:5:7" line-data="			defaults = SyntaxHighlighter.defaults">`SyntaxHighlighter.defaults`</SwmToken> if not provided explicitly. The script normalizes and converts these parameters before passing them to the underlying <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shLegacy.js" pos="154:1:3" line-data="			SyntaxHighlighter.highlight(params, element);">`SyntaxHighlighter.highlight`</SwmToken> method.

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBTXVsZVNvZnREZW1vJTNBJTNBdW1hbGluZ2Fzd2FtaQ==" repo-name="MuleSoftDemo"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
