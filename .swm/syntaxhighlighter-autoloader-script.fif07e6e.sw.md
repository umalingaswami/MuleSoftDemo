---
title: SyntaxHighlighter Autoloader Script
---
# introduction

This document explains the purpose and design of the syntax highlighter autoloader script. It answers these questions:

1. What does the autoloader script do?
2. How does it determine which syntax brushes to load?
3. How does it load the brushes dynamically?
4. How does it know when all brushes are loaded and trigger highlighting?

# what the autoloader script does

The script dynamically loads only the syntax highlighter brushes needed for the current page. Instead of loading all brush scripts upfront, it detects which brushes are required and loads their corresponding JavaScript files on demand. This reduces page load time and resource usage.

# how brushes are specified and mapped

The script accepts a list of brush definitions as arguments. Each definition associates one or more aliases (language names) with a URL to the brush script. It supports two formats: an array of aliases plus URL, or a space-separated string with aliases followed by the URL.

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shAutoloader.js" line="19">

---

The script processes these definitions to build a lookup table mapping each alias to its brush script URL. This lets it quickly find the correct script for any brush alias encountered on the page.

```javascript
var sh = SyntaxHighlighter;

/**
 * Provides functionality to dynamically load only the brushes that a needed to render the current page.
 *
 * There are two syntaxes that autoload understands. For example:
 * 
 * SyntaxHighlighter.autoloader(
 *     [ 'applescript',          'Scripts/shBrushAppleScript.js' ],
 *     [ 'actionscript3', 'as3', 'Scripts/shBrushAS3.js' ]
 * );
 *
 * or a more easily comprehendable one:
 *
 * SyntaxHighlighter.autoloader(
 *     'applescript       Scripts/shBrushAppleScript.js',
 *     'actionscript3 as3 Scripts/shBrushAS3.js'
 * );
 */
sh.autoloader = function()
{
	var list = arguments,
		elements = sh.findElements(),
		brushes = {},
		scripts = {},
		all = SyntaxHighlighter.all,
		allCalled = false,
		allParams = null,
		i
		;
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shAutoloader.js" line="62">

---

&nbsp;

```javascript
	function getAliases(item)
	{
		return item.pop
			? item
			: item.split(/\s+/)
			;
	}
	
	// create table of aliases and script urls
	for (i = 0; i < list.length; i++)
	{
		var aliases = getAliases(list[i]),
			url = aliases.pop()
			;
			
		addBrush(aliases, url);
	}
```

---

</SwmSnippet>

# how brushes are detected on the page

The script scans the page for elements that require syntax highlighting. It uses the SyntaxHighlighter.findElements() method to find all code blocks that specify a brush via their parameters. For each element, it looks up the brush alias in the alias-to-URL table to find the script URL.

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shAutoloader.js" line="50">

---

If a brush alias has no matching URL, it skips loading for that element.

```javascript
	SyntaxHighlighter.all = function(params)
	{
		allParams = params;
		allCalled = true;
	};
	
	function addBrush(aliases, url)
	{
		for (var i = 0; i < aliases.length; i++)
			brushes[aliases[i]] = url;
	};
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shAutoloader.js" line="80">

---

&nbsp;

```javascript
	// dynamically add <script /> tags to the document body
	for (i = 0; i < elements.length; i++)
	{
		var url = brushes[elements[i].params.brush];
		
		if (!url)
			continue;
```

---

</SwmSnippet>

# how brush scripts are loaded dynamically

For each brush script URL identified, the script creates a new `<`<SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shAutoloader.js" pos="70:13:13" line-data="	// create table of aliases and script urls">`script`</SwmToken>`>` element and appends it to the document body. It tracks the loading state of each script in a dictionary keyed by URL.

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shAutoloader.js" line="88">

---

The script attaches event handlers to detect when each script finishes loading. Once loaded, it marks the script as loaded and removes the `<`<SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shAutoloader.js" pos="94:3:3" line-data="		var script = document.createElement(&#39;script&#39;),">`script`</SwmToken>`>` tag from the DOM to clean up.

```javascript
		scripts[url] = false;
		loadScript(url);
	}
	
	function loadScript(url)
	{
		var script = document.createElement('script'),
			done = false
			;
		
		script.src = url;
		script.type = 'text/javascript';
		script.language = 'javascript';
		script.onload = script.onreadystatechange = function()
		{
			if (!done && (!this.readyState || this.readyState == 'loaded' || this.readyState == 'complete'))
			{
				done = true;
				scripts[url] = true;
				checkAll();
				
				// Handle memory leak in IE
				script.onload = script.onreadystatechange = null;
				script.parentNode.removeChild(script);
			}
		};
		
		// sync way of adding script tags to the page
		document.body.appendChild(script);
	};
```

---

</SwmSnippet>

# how highlighting is triggered after loading

The script overrides <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shAutoloader.js" pos="44:5:7" line-data="		all = SyntaxHighlighter.all,">`SyntaxHighlighter.all`</SwmToken> with a custom function that stores parameters and marks that highlighting should run after all brushes load.

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shAutoloader.js" line="50">

---

After each script loads, the script checks if all brush scripts have finished loading. If so, and if <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shAutoloader.js" pos="50:1:3" line-data="	SyntaxHighlighter.all = function(params)">`SyntaxHighlighter.all`</SwmToken> was called, it triggers <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shAutoloader.js" pos="126:1:3" line-data="			SyntaxHighlighter.highlight(allParams);">`SyntaxHighlighter.highlight`</SwmToken> with the stored parameters to apply syntax highlighting to all code blocks.

```javascript
	SyntaxHighlighter.all = function(params)
	{
		allParams = params;
		allCalled = true;
	};
	
	function addBrush(aliases, url)
	{
		for (var i = 0; i < aliases.length; i++)
			brushes[aliases[i]] = url;
	};
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shAutoloader.js" line="119">

---

&nbsp;

```javascript
	function checkAll()
	{
		for(var url in scripts)
			if (scripts[url] == false)
				return;
		
		if (allCalled)
			SyntaxHighlighter.highlight(allParams);
	};
};
```

---

</SwmSnippet>

# how to run the script

Include this script on any page that uses <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shAutoloader.js" pos="19:6:6" line-data="var sh = SyntaxHighlighter;">`SyntaxHighlighter`</SwmToken> and wants to load brushes on demand. Call `SyntaxHighlighter.autoloader()` with brush definitions mapping aliases to brush script URLs.

Example usage:

```
SyntaxHighlighter.autoloader(
  'js javascript Scripts/shBrushJScript.js',
  'python Scripts/shBrushPython.js'
);
```

Then call `SyntaxHighlighter.all()` to start highlighting once brushes are loaded. The autoloader handles loading the necessary brush scripts automatically.

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBTXVsZVNvZnREZW1vJTNBJTNBdW1hbGluZ2Fzd2FtaQ==" repo-name="MuleSoftDemo"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
