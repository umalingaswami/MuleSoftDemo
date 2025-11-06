---
title: jQuery BeautyOfCode Syntax Highlighter Plugin
---
# introduction

This document explains the implementation of a <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="12:0:0" line-data="jQuery.beautyOfCode = {">`jQuery`</SwmToken> plugin that integrates the BeautyOfCode syntax highlighter. It covers:

1. How the plugin loads and configures the syntax highlighter and its brushes.
2. How the plugin processes code blocks and applies syntax highlighting.
3. The parameter parsing mechanism for customizing highlighting behavior.

# loading and configuring the syntax highlighter

The plugin is designed to dynamically load the <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="19:11:11" line-data="        // http://alexgorbatchev.com/wiki/SyntaxHighlighter:Hosting">`SyntaxHighlighter`</SwmToken> core scripts, brushes, and stylesheets from a configurable base URL. This allows the plugin to work without bundling all resources upfront, reducing initial load times.

The main settings include:

- <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="17:1:1" line-data="        autoLoad: true,">`autoLoad`</SwmToken>: whether to load scripts and styles automatically.
- <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="20:1:1" line-data="        baseUrl: &#39;http://alexgorbatchev.com.s3.amazonaws.com/pub/sh/2.1.364/&#39;,">`baseUrl`</SwmToken>: the root URL for hosted <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="19:11:11" line-data="        // http://alexgorbatchev.com/wiki/SyntaxHighlighter:Hosting">`SyntaxHighlighter`</SwmToken> resources.
- <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="15:13:13" line-data="        // should the syntax highlighter and brushes">`brushes`</SwmToken>: an array of brush names to load (e.g., Xml, <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="29:11:11" line-data="        brushes: [&#39;Xml&#39;, &#39;JScript&#39;, &#39;CSharp&#39;, &#39;Plain&#39;],">`JScript`</SwmToken>).
- <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="26:1:1" line-data="        theme: &#39;Default&#39;,">`theme`</SwmToken>: the visual theme for the highlighter.
- <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="32:1:1" line-data="        config: {},">`config`</SwmToken> and <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="30:11:11" line-data="        // overrides for configurations and defaults">`defaults`</SwmToken>: objects to override <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="19:11:11" line-data="        // http://alexgorbatchev.com/wiki/SyntaxHighlighter:Hosting">`SyntaxHighlighter`</SwmToken>'s configuration and default options.
- <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="35:1:1" line-data="        ready: function() {">`ready`</SwmToken>: a callback invoked after all scripts are loaded, which triggers the beautification of all code blocks.

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" line="9">

---

Initialization merges user settings with defaults, sets the clipboard SWF path if missing, and either calls <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="35:1:1" line-data="        ready: function() {">`ready`</SwmToken> immediately or loads CSS and JS resources sequentially. The loading of scripts is done recursively to ensure order, and after loading, the <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="19:11:11" line-data="        // http://alexgorbatchev.com/wiki/SyntaxHighlighter:Hosting">`SyntaxHighlighter`</SwmToken> config and defaults are extended with user settings before calling the ready callback.

```javascript
Version: 0.2
*/

jQuery.beautyOfCode = {

    settings: {
        // should the syntax highlighter and brushes
        // be loaded dynamically
        autoLoad: true,
        // the base url to alex' hosted sources
        // http://alexgorbatchev.com/wiki/SyntaxHighlighter:Hosting
        baseUrl: 'http://alexgorbatchev.com.s3.amazonaws.com/pub/sh/2.1.364/',
        // the baseurl for the hosted scripts
        scripts: 'scripts/',
        // the baseurl for the hosted styles
        styles: 'styles/',
        // themes from http://alexgorbatchev.com/wiki/SyntaxHighlighter:Themes
        theme: 'Default',
        // the brushes that should be loaded - case sensitive!
        // http://alexgorbatchev.com/wiki/SyntaxHighlighter:Brushes
        brushes: ['Xml', 'JScript', 'CSharp', 'Plain'],
        // overrides for configurations and defaults
        // http://alexgorbatchev.com/wiki/SyntaxHighlighter:Configuration
        config: {},
        defaults: {},
        // function to be called, when all scripts are loaded
        ready: function() {
            jQuery.beautyOfCode.beautifyAll();
        }
    },

    init: function(settings) {
        settings = jQuery.extend({},
        jQuery.beautyOfCode.settings, settings);

        if (!settings.config.clipboardSwf)
        settings.config.clipboardSwf = settings.baseUrl + settings.scripts + 'clipboard.swf';

        jQuery(document).ready(function() {
            if (!settings.autoLoad) {
                settings.ready();
            }
            else {
                jQuery.beautyOfCode.utils.loadCss(settings.baseUrl + settings.styles + 'shCore.css');
                jQuery.beautyOfCode.utils.loadCss(settings.baseUrl + settings.styles + 'shTheme' + settings.theme + '.css', 'shTheme');

                var scripts = new Array();
                scripts.push(settings.baseUrl + settings.scripts + 'shCore.js');
                jQuery.each(settings.brushes,
                function(i, item) {
                    scripts.push(settings.baseUrl + settings.scripts + 'shBrush' + item + ".js");
                });

                jQuery.beautyOfCode.utils.loadAllScripts(
                scripts,
                function() {
                    if (settings && settings.config)
                    jQuery.extend(SyntaxHighlighter.config, settings.config);

                    if (settings && settings.defaults)
                    jQuery.extend(SyntaxHighlighter.defaults, settings.defaults);

                    settings.ready();
                });
            }
        });
    },

    beautifyAll: function() {
        jQuery("pre.code:has(code[class]),code.code").beautifyCode();
    },
    utils: {
        loadScript: function(url, complete) {
            jQuery.ajax({
                url: url,
                complete: function() {
                    complete();
                },
                type: 'GET',
                dataType: 'script',
                cache: true
            });
        },
        loadAllScripts: function(urls, complete) {
            if (!urls || urls.length == 0)
            {
                complete();
                return;
            }
            var first = urls[0];
            jQuery.beautyOfCode.utils.loadScript(
            first,
            function() {
                jQuery.beautyOfCode.utils.loadAllScripts(
                urls.slice(1, urls.length),
                complete
                );
            }
            );
        },
```

---

</SwmSnippet>

# processing code blocks and applying highlighting

The plugin exposes a <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="12:0:0" line-data="jQuery.beautyOfCode = {">`jQuery`</SwmToken> function <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="78:22:22" line-data="        jQuery(&quot;pre.code:has(code[class]),code.code&quot;).beautifyCode();">`beautifyCode`</SwmToken> that can be called on code-containing elements. It supports <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="207:12:20" line-data="        // for now, only supports &lt;pre&gt;&lt;code&gt;...&lt;/code&gt;&lt;/pre&gt;">`<pre><code>...</code></pre>`</SwmToken> structures primarily.

For each matched element, it:

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" line="199">

---

- Extracts the brush name from the element's class attribute, supporting prefixes like <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="141:6:6" line-data="        addCssForBrush: function(brush, highlighter) {">`brush`</SwmToken>`:` or <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="211:17:18" line-data="        var classItems = code.className.replace(/.+?(brush:|language-)/,&#39;$1&#39;).replace(&#39;language-&#39;,&#39;&#39;).split(&quot; &quot;);">`language-`</SwmToken>.
- Parses additional parameters from the class list to customize highlighting.
- Instantiates the appropriate <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="19:11:11" line-data="        // http://alexgorbatchev.com/wiki/SyntaxHighlighter:Hosting">`SyntaxHighlighter`</SwmToken> brush or the special <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="222:9:9" line-data="            highlighter = new SyntaxHighlighter.HtmlScript(brush);">`HtmlScript`</SwmToken> brush if requested.
- Injects the brush-specific CSS if not already added.
- Handles an IE-specific case where the `<`<SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="78:6:6" line-data="        jQuery(&quot;pre.code:has(code[class]),code.code&quot;).beautifyCode();">`code`</SwmToken>`>` content inside `<`<SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="78:4:4" line-data="        jQuery(&quot;pre.code:has(code[class]),code.code&quot;).beautifyCode();">`pre`</SwmToken>`>` is replaced with plain text to preserve line breaks.
- Calls the brush's <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="174:3:3" line-data="            var highlight = getOptionValue(&#39;boc-highlight&#39;, trimmed);">`highlight`</SwmToken> method with the element's HTML and parameters.
- Replaces the original element with the generated highlighted markup.

```javascript
jQuery.fn.beautifyCode = function(brush, params) {
    var saveBrush = brush;
    var saveParams = params;

    // iterate all elements
    this.each(function(i, item) {
        var $item = jQuery(item);

        // for now, only supports <pre><code>...</code></pre>
        // support for only pre, or only code could be added
        var $code = $item.is('code') ? $item : $item.children("code");
        var code = $code[0];
        var classItems = code.className.replace(/.+?(brush:|language-)/,'$1').replace('language-','').split(" ");

        var brush = saveBrush ? saveBrush: classItems[0];
        var elementParams = jQuery.beautyOfCode.utils.parseParams(classItems);

        var params = jQuery.extend({},
        SyntaxHighlighter.defaults, saveParams, elementParams);

        // Instantiate a brush
        if (params['html-script'] == 'true')
        {
            highlighter = new SyntaxHighlighter.HtmlScript(brush);
        }
        else
        {
            var brush = SyntaxHighlighter.utils.findBrush(brush);

            if (brush)
                highlighter = new brush();
            else
                return;
        }

        // i'm not sure if this is still neccessary
        jQuery.beautyOfCode.utils.addCssForBrush(brush, highlighter);

        // IE Bug?: code in pre has to be skipped
        // in order to preserve line breaks.
        if ($item.is("pre") && ($code = $item.children("code")))
           $item.text($code.text());

        highlighter.highlight($item.html(), params);
        highlighter.source = item;

        $item.replaceWith(highlighter.div);
    });
};
```

---

</SwmSnippet>

# parameter parsing and customization

The plugin parses parameters from the class attribute of code elements. It supports:

- Key-value pairs in the form `boc-flag[value]` for options like <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="170:4:6" line-data="            handleValue(&#39;class-name&#39;);">`class-name`</SwmToken>, <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="171:4:6" line-data="            handleValue(&#39;first-line&#39;);">`first-line`</SwmToken>, and <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="172:4:6" line-data="            handleValue(&#39;tab-size&#39;);">`tab-size`</SwmToken>.
- Comma-separated lists for the <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="174:10:12" line-data="            var highlight = getOptionValue(&#39;boc-highlight&#39;, trimmed);">`boc-highlight`</SwmToken> option, which specifies lines to highlight.
- Boolean flags that can be enabled with `boc-flag` or disabled with `boc-no-flag`. Supported flags include <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="184:4:6" line-data="            handleFlag(&#39;smart-tabs&#39;);">`smart-tabs`</SwmToken>, <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="185:4:4" line-data="            handleFlag(&#39;ruler&#39;);">`ruler`</SwmToken>, <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="186:4:4" line-data="            handleFlag(&#39;gutter&#39;);">`gutter`</SwmToken>, <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="187:4:4" line-data="            handleFlag(&#39;toolbar&#39;);">`toolbar`</SwmToken>, <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="188:4:4" line-data="            handleFlag(&#39;collapse&#39;);">`collapse`</SwmToken>, <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="189:4:6" line-data="            handleFlag(&#39;auto-links&#39;);">`auto-links`</SwmToken>, <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="190:4:4" line-data="            handleFlag(&#39;light&#39;);">`light`</SwmToken>, <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="191:4:6" line-data="            handleFlag(&#39;wrap-lines&#39;);">`wrap-lines`</SwmToken>, and <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" pos="192:4:6" line-data="            handleFlag(&#39;html-script&#39;);">`html-script`</SwmToken>.

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" line="149">

---

This parsing allows fine-grained control over the syntax highlighting behavior directly from HTML classes.

```javascript
        parseParams: function(params) {
            var trimmed = jQuery.map(params, jQuery.trim);

            var paramObject = {};

            var getOptionValue = function(name, list) {
                var regex = new RegExp('^' + name + '\\[([^\\]]+)\\]$', 'gi');
                var matches = null;

                for (var i = 0; i < list.length; i++)
                    if ((matches = regex.exec(list[i])) != null)
                        return matches[1];

                return null;
            }

            var handleValue = function(flag) {
                var flagValue = getOptionValue('boc-' + flag, trimmed);
                if (flagValue) paramObject[flag] = flagValue;
            };

            handleValue('class-name');
            handleValue('first-line');
            handleValue('tab-size');

            var highlight = getOptionValue('boc-highlight', trimmed);
            if (highlight) paramObject['highlight'] = jQuery.map(highlight.split(','), jQuery.trim);

            var handleFlag = function(flag) {
                if (jQuery.inArray('boc-' + flag, trimmed) != -1)
                    paramObject[flag] = true;
                else if (jQuery.inArray('boc-no-' + flag, trimmed) != -1)
                    paramObject[flag] = false;
            };

            handleFlag('smart-tabs');
            handleFlag('ruler');
            handleFlag('gutter');
            handleFlag('toolbar');
            handleFlag('collapse');
            handleFlag('auto-links');
            handleFlag('light');
            handleFlag('wrap-lines');
            handleFlag('html-script');

            return paramObject;
        }
    }
};
```

---

</SwmSnippet>

# utility functions for resource loading and CSS injection

The plugin includes utility methods to:

- Load JavaScript files asynchronously with caching.
- Load multiple scripts sequentially to maintain dependency order.
- Inject CSS files or inline CSS styles into the document head.
- Add CSS styles specific to a brush only once to avoid duplication.

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js" line="77">

---

These utilities support the dynamic loading and styling approach of the plugin.

```javascript
    beautifyAll: function() {
        jQuery("pre.code:has(code[class]),code.code").beautifyCode();
    },
    utils: {
        loadScript: function(url, complete) {
            jQuery.ajax({
                url: url,
                complete: function() {
                    complete();
                },
                type: 'GET',
                dataType: 'script',
                cache: true
            });
        },
        loadAllScripts: function(urls, complete) {
            if (!urls || urls.length == 0)
            {
                complete();
                return;
            }
            var first = urls[0];
            jQuery.beautyOfCode.utils.loadScript(
            first,
            function() {
                jQuery.beautyOfCode.utils.loadAllScripts(
                urls.slice(1, urls.length),
                complete
                );
            }
            );
        },
        loadCss: function(url, id) {
            var headNode = jQuery("head")[0];
            if (url && headNode)
            {
                var styleNode = document.createElement('link');
                styleNode.setAttribute('rel', 'stylesheet');
                styleNode.setAttribute('href', url);
                if (id) styleNode.id = id;
                headNode.appendChild(styleNode);
            }
        },
        addCss: function(css, id) {
            var headNode = jQuery("head")[0];
            if (css && headNode)
            {
                var styleNode = document.createElement('style');

                styleNode.setAttribute('type', 'text/css');

                if (id) styleNode.id = id;

                if (styleNode.styleSheet) {
                    // for IE	
                    styleNode.styleSheet.cssText = css;
                }
                else {
                    jQuery(styleNode).text(css);
                }

                headNode.appendChild(styleNode);
            }
        },
        addCssForBrush: function(brush, highlighter) {
            if (brush.isCssInitialized)
                return;

            jQuery.beautyOfCode.utils.addCss(highlighter.Style);

            brush.isCssInitialized = true;
        },
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBTXVsZVNvZnREZW1vJTNBJTNBdW1hbGluZ2Fzd2FtaQ==" repo-name="MuleSoftDemo"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
