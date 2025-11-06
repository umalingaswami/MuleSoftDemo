---
title: Syntax Highlighting Flow
---
This document explains how code snippets in the DOM are converted into visually highlighted and interactive code blocks. The process supports both standard code elements and script tags, with configuration options available globally or per element. Highlighted blocks can include toolbars and controls for enhanced user interaction.

```mermaid
flowchart TD
  node1["Highlighting Elements for Syntax Display"]:::HeadingStyle
  click node1 goToHeading "Highlighting Elements for Syntax Display"
  node1 --> node2["Collecting Highlightable DOM Nodes"]:::HeadingStyle
  click node2 goToHeading "Collecting Highlightable DOM Nodes"
  node2 --> node3["Filtering and Preparing Highlight Targets"]:::HeadingStyle
  click node3 goToHeading "Filtering and Preparing Highlight Targets"
  node3 --> node4["Instantiating and Configuring Highlighters"]:::HeadingStyle
  click node4 goToHeading "Instantiating and Configuring Highlighters"
  node4 --> node5{"Are toolbars or quick-code enabled?"}
  node5 -->|"Yes"| node6["Generating Toolbar and Controls HTML"]:::HeadingStyle
  click node6 goToHeading "Generating Toolbar and Controls HTML"
  node5 -->|"No"| node7["Building the Highlighted Output Block"]:::HeadingStyle
  click node7 goToHeading "Building the Highlighted Output Block"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% flowchart TD
%%   node1["Highlighting Elements for Syntax Display"]:::HeadingStyle
%%   click node1 goToHeading "Highlighting Elements for Syntax Display"
%%   node1 --> node2["Collecting Highlightable DOM Nodes"]:::HeadingStyle
%%   click node2 goToHeading "Collecting Highlightable DOM Nodes"
%%   node2 --> node3["Filtering and Preparing Highlight Targets"]:::HeadingStyle
%%   click node3 goToHeading "Filtering and Preparing Highlight Targets"
%%   node3 --> node4["Instantiating and Configuring Highlighters"]:::HeadingStyle
%%   click node4 goToHeading "Instantiating and Configuring Highlighters"
%%   node4 --> node5{"Are toolbars or <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="1654:9:11" line-data="		if (this.getParam(&#39;quick-code&#39;))">`quick-code`</SwmToken> enabled?"}
%%   node5 -->|"Yes"| node6["Generating Toolbar and Controls HTML"]:::HeadingStyle
%%   click node6 goToHeading "Generating Toolbar and Controls HTML"
%%   node5 -->|"No"| node7["Building the Highlighted Output Block"]:::HeadingStyle
%%   click node7 goToHeading "Building the Highlighted Output Block"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

# Where is this flow used?

This flow is used multiple times in the codebase as represented in the following diagram:

(Note - these are only some of the entry points of this flow)

```mermaid
graph TD;
      b1f70f66722dd35998385c94e7aeba1f46dfdaa7590e3af527a54489dbf2c935(service-orchestration-and-choice-routing/…/scripts/shAutoloader.js::autoloader) --> b8ae20dc35bc7377902ed9166d362500793f810726a4662d9a3b42891b28a92d(service-orchestration-and-choice-routing/…/scripts/shAutoloader.js::checkAll)

b1f70f66722dd35998385c94e7aeba1f46dfdaa7590e3af527a54489dbf2c935(service-orchestration-and-choice-routing/…/scripts/shAutoloader.js::autoloader) --> 52d68fd0654ed8e2014074887e34f02df968b6f9424198c5508065b12d70c692(service-orchestration-and-choice-routing/…/scripts/shAutoloader.js::loadScript)

b1f70f66722dd35998385c94e7aeba1f46dfdaa7590e3af527a54489dbf2c935(service-orchestration-and-choice-routing/…/scripts/shAutoloader.js::autoloader) --> 0a780597025f51489624732795ce70a64f2f70b8e68b0c887c88a0043bd70ed6(service-orchestration-and-choice-routing/…/src/shCore.js::highlight):::mainFlowStyle

b8ae20dc35bc7377902ed9166d362500793f810726a4662d9a3b42891b28a92d(service-orchestration-and-choice-routing/…/scripts/shAutoloader.js::checkAll) --> 0a780597025f51489624732795ce70a64f2f70b8e68b0c887c88a0043bd70ed6(service-orchestration-and-choice-routing/…/src/shCore.js::highlight):::mainFlowStyle

52d68fd0654ed8e2014074887e34f02df968b6f9424198c5508065b12d70c692(service-orchestration-and-choice-routing/…/scripts/shAutoloader.js::loadScript) --> b8ae20dc35bc7377902ed9166d362500793f810726a4662d9a3b42891b28a92d(service-orchestration-and-choice-routing/…/scripts/shAutoloader.js::checkAll)

96454ba40e65f3409c6d18119f96f2ce77c6b0ed411a78f1bd1bf2c4b8d4e0d3(service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode.js::init) --> bf2220147f0be4107fff99aa8a2163456ead072e075034ad3fc717b08232cd76(service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode.js::ready)

bf2220147f0be4107fff99aa8a2163456ead072e075034ad3fc717b08232cd76(service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode.js::ready) --> 30132df684b16843d0d597c22c94511c2240d43757d970220fdf9d35152778d3(service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode.js::beautifyAll)

30132df684b16843d0d597c22c94511c2240d43757d970220fdf9d35152778d3(service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode.js::beautifyAll) --> 82165dd8a5d8d2555e3a2e885b4c6b76a4ccc13f299f5af836bb46679866c12a(service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode.js::beautifyCode)

82165dd8a5d8d2555e3a2e885b4c6b76a4ccc13f299f5af836bb46679866c12a(service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode.js::beautifyCode) --> 0a780597025f51489624732795ce70a64f2f70b8e68b0c887c88a0043bd70ed6(service-orchestration-and-choice-routing/…/src/shCore.js::highlight):::mainFlowStyle

40a6321d41af56cc722e6159f0539bb6b166cfd9d254aced3d7f0fc83ce158f8(service-orchestration-and-choice-routing/…/scripts/shLegacy.js::HighlightAll) --> 0a780597025f51489624732795ce70a64f2f70b8e68b0c887c88a0043bd70ed6(service-orchestration-and-choice-routing/…/src/shCore.js::highlight):::mainFlowStyle

05349d1e5f9882d2e585d86c1d954136ebea47578834b9298b89bc7d9f519096(service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode-min.js::init) --> d93a03b78a35742e7612a09744105de155b22c395cec0c9bb91eae70b57f8d3b(service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode-min.js::ready)

d93a03b78a35742e7612a09744105de155b22c395cec0c9bb91eae70b57f8d3b(service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode-min.js::ready) --> 0ba5e356ce174ee7bf40878b71da5f664d5c37c06470d74f59843278755b73a8(service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode-min.js::beautifyAll)

0ba5e356ce174ee7bf40878b71da5f664d5c37c06470d74f59843278755b73a8(service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode-min.js::beautifyAll) --> 3d214785867a45c11ccdbc2222bc16ef42ca1b6cd5e6065777c34e4d9c64d4e2(service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode-min.js::beautifyCode)

3d214785867a45c11ccdbc2222bc16ef42ca1b6cd5e6065777c34e4d9c64d4e2(service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode-min.js::beautifyCode) --> 0a780597025f51489624732795ce70a64f2f70b8e68b0c887c88a0043bd70ed6(service-orchestration-and-choice-routing/…/src/shCore.js::highlight):::mainFlowStyle

4e5217d746a34eaa9c8c9a440910c30e009ee69676ec92b401482c33b7a44ade(service-orchestration-and-choice-routing/…/src/shCore.js::all) --> 0a780597025f51489624732795ce70a64f2f70b8e68b0c887c88a0043bd70ed6(service-orchestration-and-choice-routing/…/src/shCore.js::highlight):::mainFlowStyle


classDef mainFlowStyle color:#000000,fill:#7CB9F4
classDef rootsStyle color:#000000,fill:#00FFF4
classDef Style1 color:#000000,fill:#00FFAA
classDef Style2 color:#000000,fill:#FFFF00
classDef Style3 color:#000000,fill:#AA7CB9

%% Swimm:
%% graph TD;
%%       b1f70f66722dd35998385c94e7aeba1f46dfdaa7590e3af527a54489dbf2c935(<SwmPath>[service-orchestration-and-choice-routing/…/scripts/shAutoloader.js](service-orchestration-and-choice-routing/src/main/app/docroot/scripts/shAutoloader.js)</SwmPath>::autoloader) --> b8ae20dc35bc7377902ed9166d362500793f810726a4662d9a3b42891b28a92d(<SwmPath>[service-orchestration-and-choice-routing/…/scripts/shAutoloader.js](service-orchestration-and-choice-routing/src/main/app/docroot/scripts/shAutoloader.js)</SwmPath>::checkAll)
%% 
%% b1f70f66722dd35998385c94e7aeba1f46dfdaa7590e3af527a54489dbf2c935(<SwmPath>[service-orchestration-and-choice-routing/…/scripts/shAutoloader.js](service-orchestration-and-choice-routing/src/main/app/docroot/scripts/shAutoloader.js)</SwmPath>::autoloader) --> 52d68fd0654ed8e2014074887e34f02df968b6f9424198c5508065b12d70c692(<SwmPath>[service-orchestration-and-choice-routing/…/scripts/shAutoloader.js](service-orchestration-and-choice-routing/src/main/app/docroot/scripts/shAutoloader.js)</SwmPath>::loadScript)
%% 
%% b1f70f66722dd35998385c94e7aeba1f46dfdaa7590e3af527a54489dbf2c935(<SwmPath>[service-orchestration-and-choice-routing/…/scripts/shAutoloader.js](service-orchestration-and-choice-routing/src/main/app/docroot/scripts/shAutoloader.js)</SwmPath>::autoloader) --> 0a780597025f51489624732795ce70a64f2f70b8e68b0c887c88a0043bd70ed6(<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>::highlight):::mainFlowStyle
%% 
%% b8ae20dc35bc7377902ed9166d362500793f810726a4662d9a3b42891b28a92d(<SwmPath>[service-orchestration-and-choice-routing/…/scripts/shAutoloader.js](service-orchestration-and-choice-routing/src/main/app/docroot/scripts/shAutoloader.js)</SwmPath>::checkAll) --> 0a780597025f51489624732795ce70a64f2f70b8e68b0c887c88a0043bd70ed6(<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>::highlight):::mainFlowStyle
%% 
%% 52d68fd0654ed8e2014074887e34f02df968b6f9424198c5508065b12d70c692(<SwmPath>[service-orchestration-and-choice-routing/…/scripts/shAutoloader.js](service-orchestration-and-choice-routing/src/main/app/docroot/scripts/shAutoloader.js)</SwmPath>::loadScript) --> b8ae20dc35bc7377902ed9166d362500793f810726a4662d9a3b42891b28a92d(<SwmPath>[service-orchestration-and-choice-routing/…/scripts/shAutoloader.js](service-orchestration-and-choice-routing/src/main/app/docroot/scripts/shAutoloader.js)</SwmPath>::checkAll)
%% 
%% 96454ba40e65f3409c6d18119f96f2ce77c6b0ed411a78f1bd1bf2c4b8d4e0d3(<SwmPath>[service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode.js](service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js)</SwmPath>::init) --> bf2220147f0be4107fff99aa8a2163456ead072e075034ad3fc717b08232cd76(<SwmPath>[service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode.js](service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js)</SwmPath>::ready)
%% 
%% bf2220147f0be4107fff99aa8a2163456ead072e075034ad3fc717b08232cd76(<SwmPath>[service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode.js](service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js)</SwmPath>::ready) --> 30132df684b16843d0d597c22c94511c2240d43757d970220fdf9d35152778d3(<SwmPath>[service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode.js](service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js)</SwmPath>::beautifyAll)
%% 
%% 30132df684b16843d0d597c22c94511c2240d43757d970220fdf9d35152778d3(<SwmPath>[service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode.js](service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js)</SwmPath>::beautifyAll) --> 82165dd8a5d8d2555e3a2e885b4c6b76a4ccc13f299f5af836bb46679866c12a(<SwmPath>[service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode.js](service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js)</SwmPath>::beautifyCode)
%% 
%% 82165dd8a5d8d2555e3a2e885b4c6b76a4ccc13f299f5af836bb46679866c12a(<SwmPath>[service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode.js](service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode.js)</SwmPath>::beautifyCode) --> 0a780597025f51489624732795ce70a64f2f70b8e68b0c887c88a0043bd70ed6(<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>::highlight):::mainFlowStyle
%% 
%% 40a6321d41af56cc722e6159f0539bb6b166cfd9d254aced3d7f0fc83ce158f8(<SwmPath>[service-orchestration-and-choice-routing/…/scripts/shLegacy.js](service-orchestration-and-choice-routing/src/main/app/docroot/scripts/shLegacy.js)</SwmPath>::HighlightAll) --> 0a780597025f51489624732795ce70a64f2f70b8e68b0c887c88a0043bd70ed6(<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>::highlight):::mainFlowStyle
%% 
%% 05349d1e5f9882d2e585d86c1d954136ebea47578834b9298b89bc7d9f519096(<SwmPath>[service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode-min.js](service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode-min.js)</SwmPath>::init) --> d93a03b78a35742e7612a09744105de155b22c395cec0c9bb91eae70b57f8d3b(<SwmPath>[service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode-min.js](service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode-min.js)</SwmPath>::ready)
%% 
%% d93a03b78a35742e7612a09744105de155b22c395cec0c9bb91eae70b57f8d3b(<SwmPath>[service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode-min.js](service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode-min.js)</SwmPath>::ready) --> 0ba5e356ce174ee7bf40878b71da5f664d5c37c06470d74f59843278755b73a8(<SwmPath>[service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode-min.js](service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode-min.js)</SwmPath>::beautifyAll)
%% 
%% 0ba5e356ce174ee7bf40878b71da5f664d5c37c06470d74f59843278755b73a8(<SwmPath>[service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode-min.js](service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode-min.js)</SwmPath>::beautifyAll) --> 3d214785867a45c11ccdbc2222bc16ef42ca1b6cd5e6065777c34e4d9c64d4e2(<SwmPath>[service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode-min.js](service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode-min.js)</SwmPath>::beautifyCode)
%% 
%% 3d214785867a45c11ccdbc2222bc16ef42ca1b6cd5e6065777c34e4d9c64d4e2(<SwmPath>[service-orchestration-and-choice-routing/…/docroot/jquery.beautyOfCode-min.js](service-orchestration-and-choice-routing/src/main/app/docroot/jquery.beautyOfCode-min.js)</SwmPath>::beautifyCode) --> 0a780597025f51489624732795ce70a64f2f70b8e68b0c887c88a0043bd70ed6(<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>::highlight):::mainFlowStyle
%% 
%% 4e5217d746a34eaa9c8c9a440910c30e009ee69676ec92b401482c33b7a44ade(<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>::all) --> 0a780597025f51489624732795ce70a64f2f70b8e68b0c887c88a0043bd70ed6(<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>::highlight):::mainFlowStyle
%% 
%% 
%% classDef mainFlowStyle color:#000000,fill:#7CB9F4
%% classDef rootsStyle color:#000000,fill:#00FFF4
%% classDef Style1 color:#000000,fill:#00FFAA
%% classDef Style2 color:#000000,fill:#FFFF00
%% classDef Style3 color:#000000,fill:#AA7CB9
```

# Highlighting Elements for Syntax Display

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Find code blocks to highlight"]
    click node1 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:302:311"
    node1 --> node2{"Are there any elements to highlight?"}
    
    node2 -->|"No"| node8["No highlighting applied"]
    click node8 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:311:311"
    node2 -->|"Yes"| node3["Process each code block"]
    click node3 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:313:360"
    subgraph loop1["For each code block"]
      node3 --> node4{"Is brush specified for this block?"}
      
      node4 -->|"No"| node3
      node4 -->|"Yes"| node5{"Use HTML script highlighting?"}
      click node5 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:326:330"
      node5 -->|"Yes"| node6["Initializing Highlighter Instances"]
      
      node5 -->|"No"| node7["Resolving Brush Constructors"]
      
      node6 --> node7
      node7 --> node8["Replace code block with highlighted version"]
      click node8 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:353:359"
    end
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
click node2 goToHeading "Collecting Highlightable DOM Nodes"
node2:::HeadingStyle
click node4 goToHeading "Reading and Interpreting Config Parameters"
node4:::HeadingStyle
click node6 goToHeading "Initializing Highlighter Instances"
node6:::HeadingStyle
click node7 goToHeading "Resolving Brush Constructors"
node7:::HeadingStyle

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Find code blocks to highlight"]
%%     click node1 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:302:311"
%%     node1 --> node2{"Are there any elements to highlight?"}
%%     
%%     node2 -->|"No"| node8["No highlighting applied"]
%%     click node8 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:311:311"
%%     node2 -->|"Yes"| node3["Process each code block"]
%%     click node3 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:313:360"
%%     subgraph loop1["For each code block"]
%%       node3 --> node4{"Is brush specified for this block?"}
%%       
%%       node4 -->|"No"| node3
%%       node4 -->|"Yes"| node5{"Use HTML script highlighting?"}
%%       click node5 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:326:330"
%%       node5 -->|"Yes"| node6["Initializing Highlighter Instances"]
%%       
%%       node5 -->|"No"| node7["Resolving Brush Constructors"]
%%       
%%       node6 --> node7
%%       node7 --> node8["Replace code block with highlighted version"]
%%       click node8 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:353:359"
%%     end
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
%% click node2 goToHeading "Collecting Highlightable DOM Nodes"
%% node2:::HeadingStyle
%% click node4 goToHeading "Reading and Interpreting Config Parameters"
%% node4:::HeadingStyle
%% click node6 goToHeading "Initializing Highlighter Instances"
%% node6:::HeadingStyle
%% click node7 goToHeading "Resolving Brush Constructors"
%% node7:::HeadingStyle
```

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="302">

---

In <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="302:1:1" line-data="	highlight: function(globalParams, element)">`highlight`</SwmToken>, we kick off the flow by grabbing all DOM elements to highlight using <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="304:9:9" line-data="		var elements = this.findElements(globalParams, element),">`findElements`</SwmToken>. Each returned item has a target node and a params object, which includes the brush type. This setup means highlight doesn't care about the details of how elements are found or configured, and can process any set of elements. We need to call <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="304:9:9" line-data="		var elements = this.findElements(globalParams, element),">`findElements`</SwmToken> next to get both the targets and their config, since highlight itself doesn't know which elements to work on or what brush to use.

```javascript
	highlight: function(globalParams, element)
	{
		var elements = this.findElements(globalParams, element),
			propertyName = 'innerHTML', 
			highlighter = null,
			conf = sh.config
			;

		if (elements.length === 0) 
			return;
	
```

---

</SwmSnippet>

## Collecting Highlightable DOM Nodes

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="260">

---

In <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="260:1:1" line-data="	findElements: function(globalParams, element)">`findElements`</SwmToken>, we start by building the list of DOM nodes to process. If an element is passed in, we wrap it in an array; otherwise, we grab all nodes by the configured tag name and convert the NodeList to an array with <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="262:17:17" line-data="		var elements = element ? [element] : toArray(document.getElementsByTagName(sh.config.tagName)), ">`toArray`</SwmToken>. This makes it easier to work with the list. Next, we might add script tags if configured, and then we move on to parameter parsing and filtering.

```javascript
	findElements: function(globalParams, element)
	{
		var elements = element ? [element] : toArray(document.getElementsByTagName(sh.config.tagName)), 
			conf = sh.config,
			result = []
			;

```

---

</SwmSnippet>

### Converting NodeLists to Arrays

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="418">

---

In <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="418:2:2" line-data="function toArray(source)">`toArray`</SwmToken>, we take a NodeList or array-like object and copy its items into a new array. This lets us use array methods later in the flow, since NodeLists don't support those natively.

```javascript
function toArray(source)
{
	var result = [];
	
	for (var i = 0; i < source.length; i++) 
		result.push(source[i]);
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="423">

---

ToArray returns a new array with all items from the source NodeList or array-like object. This is used by <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="260:1:1" line-data="	findElements: function(globalParams, element)">`findElements`</SwmToken> to work with DOM nodes as arrays.

```javascript
		result.push(source[i]);
		
	return result;
};
```

---

</SwmSnippet>

### Filtering and Preparing Highlight Targets

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
  node1{"Include script tag elements?"}
  click node1 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:268:269"
  node1 -->|"Yes"| node2["Add script tag elements"]
  click node2 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:269:269"
  node1 -->|"No"| node3["Skip adding script tag elements"]
  click node3 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:270:270"
  node2 --> node4{"Are there any elements to process?"}
  node3 --> node4
  click node4 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:271:272"
  node4 -->|"No"| node8["Return empty result"]
  click node8 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:272:272"
  node4 -->|"Yes"| node5["Process elements"]
  click node5 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:274:286"
  subgraph loop1["For each element"]
    node5 --> node6{"Does element have brush parameter?"}
    click node6 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:282:283"
    node6 -->|"Yes"| node7["Add element to result"]
    click node7 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:285:285"
    node6 -->|"No"| node5
  end
  node5 --> node9["Return result"]
  click node9 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:288:288"

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%   node1{"Include script tag elements?"}
%%   click node1 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:268:269"
%%   node1 -->|"Yes"| node2["Add script tag elements"]
%%   click node2 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:269:269"
%%   node1 -->|"No"| node3["Skip adding script tag elements"]
%%   click node3 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:270:270"
%%   node2 --> node4{"Are there any elements to process?"}
%%   node3 --> node4
%%   click node4 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:271:272"
%%   node4 -->|"No"| node8["Return empty result"]
%%   click node8 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:272:272"
%%   node4 -->|"Yes"| node5["Process elements"]
%%   click node5 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:274:286"
%%   subgraph loop1["For each element"]
%%     node5 --> node6{"Does element have brush parameter?"}
%%     click node6 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:282:283"
%%     node6 -->|"Yes"| node7["Add element to result"]
%%     click node7 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:285:285"
%%     node6 -->|"No"| node5
%%   end
%%   node5 --> node9["Return result"]
%%   click node9 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:288:288"
%% 
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="267">

---

We just got our array from <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="262:17:17" line-data="		var elements = element ? [element] : toArray(document.getElementsByTagName(sh.config.tagName)), ">`toArray`</SwmToken>. Now, in <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="260:1:1" line-data="	findElements: function(globalParams, element)">`findElements`</SwmToken>, we loop through each node, parse its <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="279:16:16" line-data="				params: merge(globalParams, parseParams(elements[i].className))">`className`</SwmToken> for config params, merge those with <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="279:6:6" line-data="				params: merge(globalParams, parseParams(elements[i].className))">`globalParams`</SwmToken> (local wins), and only keep elements that specify a brush. Next, we call <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="279:9:9" line-data="				params: merge(globalParams, parseParams(elements[i].className))">`parseParams`</SwmToken> to extract config from <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="279:16:16" line-data="				params: merge(globalParams, parseParams(elements[i].className))">`className`</SwmToken>.

```javascript
		// support for <SCRIPT TYPE="syntaxhighlighter" /> feature
		if (conf.useScriptTags)
			elements = elements.concat(getSyntaxHighlighterScriptTags());

		if (elements.length === 0) 
			return result;
	
		for (var i = 0; i < elements.length; i++) 
		{
			var item = {
				target: elements[i], 
				// local params take precedence over globals
				params: merge(globalParams, parseParams(elements[i].className))
			};

			if (item.params['brush'] == null)
				continue;
				
			result.push(item);
		}
		
		return result;
	},
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="739">

---

ParseParams takes a <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="279:16:16" line-data="				params: merge(globalParams, parseParams(elements[i].className))">`className`</SwmToken> string and uses <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="743:7:7" line-data="		arrayRegex = new XRegExp(&quot;^\\[(?&lt;values&gt;(.*?))\\]$&quot;),">`XRegExp`</SwmToken> to extract name:value pairs, handling quoted strings and arrays. This gives us a config object for each element, which is merged with <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="260:6:6" line-data="	findElements: function(globalParams, element)">`globalParams`</SwmToken> in <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="260:1:1" line-data="	findElements: function(globalParams, element)">`findElements`</SwmToken>.

```javascript
function parseParams(str)
{
	var match, 
		result = {},
		arrayRegex = new XRegExp("^\\[(?<values>(.*?))\\]$"),
		regex = new XRegExp(
			"(?<name>[\\w-]+)" +
			"\\s*:\\s*" +
			"(?<value>" +
				"[\\w-%#]+|" +		// word
				"\\[.*?\\]|" +		// [] array
				'".*?"|' +			// "" string
				"'.*?'" +			// '' string
			")\\s*;?",
			"g"
		)
		;

	while ((match = regex.exec(str)) != null) 
	{
		var value = match.value
			.replace(/^['"]|['"]$/g, '') // strip quotes from end of strings
			;
		
		// try to parse array value
		if (value != null && arrayRegex.test(value))
		{
			var m = arrayRegex.exec(value);
			value = m.values.length > 0 ? m.values.split(/\s*,\s*/) : [];
		}
		
		result[match.name] = value;
	}
```

---

</SwmSnippet>

## Instantiating and Configuring Highlighters

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    subgraph loop1["For each code element"]
        node2{"Is a brush specified for this element?"}
        click node2 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:322:323"
        node2 -->|"No"| node7["Skip this element and continue"]
        click node7 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:323:323"
        node2 -->|"Yes"| node3{"Is HTML script highlighting enabled? (params["html-script"] = 'true' or default)"}
        click node3 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:326:330"
        node3 -->|"Yes"| node4["Instantiate HTML script highlighter"]
        click node4 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:328:329"
        node3 -->|"No"| node5{"Is the specified brush available?"}
        click node5 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:333:338"
        node5 -->|"No"| node7
        node5 -->|"Yes"| node6["Instantiate standard brush highlighter"]
        click node6 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:336:336"
    end
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     subgraph loop1["For each code element"]
%%         node2{"Is a brush specified for this element?"}
%%         click node2 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:322:323"
%%         node2 -->|"No"| node7["Skip this element and continue"]
%%         click node7 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:323:323"
%%         node2 -->|"Yes"| node3{"Is HTML script highlighting enabled? (params["<SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="326:7:9" line-data="			if (params[&#39;html-script&#39;] == &#39;true&#39; || sh.defaults[&#39;html-script&#39;] == true) ">`html-script`</SwmToken>"] = 'true' or default)"}
%%         click node3 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:326:330"
%%         node3 -->|"Yes"| node4["Instantiate HTML script highlighter"]
%%         click node4 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:328:329"
%%         node3 -->|"No"| node5{"Is the specified brush available?"}
%%         click node5 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:333:338"
%%         node5 -->|"No"| node7
%%         node5 -->|"Yes"| node6["Instantiate standard brush highlighter"]
%%         click node6 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:336:336"
%%     end
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="313">

---

We just got our elements from <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="260:1:1" line-data="	findElements: function(globalParams, element)">`findElements`</SwmToken>. Now, in highlight, we loop through each, grab the brush name, and decide which highlighter to instantiate. If <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="326:7:9" line-data="			if (params[&#39;html-script&#39;] == &#39;true&#39; || sh.defaults[&#39;html-script&#39;] == true) ">`html-script`</SwmToken> is set, we use <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="328:9:9" line-data="				highlighter = new sh.HtmlScript(brushName);">`HtmlScript`</SwmToken>; otherwise, we call <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="333:7:7" line-data="				var brush = findBrush(brushName);">`findBrush`</SwmToken> to get the right constructor.

```javascript
		for (var i = 0; i < elements.length; i++) 
		{
			var element = elements[i],
				target = element.target,
				params = element.params,
				brushName = params.brush,
				code
				;

			if (brushName == null)
				continue;

			// Instantiate a brush
			if (params['html-script'] == 'true' || sh.defaults['html-script'] == true) 
			{
				highlighter = new sh.HtmlScript(brushName);
				brushName = 'htmlscript';
			}
			else
			{
				var brush = findBrush(brushName);
				
				if (brush)
					highlighter = new brush();
				else
					continue;
			}
			
```

---

</SwmSnippet>

## Resolving Brush Constructors

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Are discovered brushes available?"]
    click node1 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:665:667"
    node1 -->|"No"| loop1
    node1 -->|"Yes"| node2["Find brush by alias"]
    
    subgraph loop1["For each brush and its aliases"]
        node3["Map each alias to brush name"]
        click node3 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:670:684"
    end
    loop1 --> node2
    node2["Find brush by alias"]
    click node2 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:689:689"
    node2 --> node4{"Is brush found for alias?"}
    click node4 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:691:691"
    node4 -->|"Yes"| node5["Return brush"]
    click node5 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:694:694"
    node4 -->|"No"| node6{"Show alert? (showAlert ≠ false)"}
    click node6 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:691:692"
    node6 -->|"Yes"| node7["Alert user: No brush for alias"]
    click node7 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:692:692"
    node7 --> node8["Return null"]
    click node8 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:694:694"
    node6 -->|"No"| node8
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Are discovered brushes available?"]
%%     click node1 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:665:667"
%%     node1 -->|"No"| loop1
%%     node1 -->|"Yes"| node2["Find brush by alias"]
%%     
%%     subgraph loop1["For each brush and its aliases"]
%%         node3["Map each alias to brush name"]
%%         click node3 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:670:684"
%%     end
%%     loop1 --> node2
%%     node2["Find brush by alias"]
%%     click node2 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:689:689"
%%     node2 --> node4{"Is brush found for alias?"}
%%     click node4 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:691:691"
%%     node4 -->|"Yes"| node5["Return brush"]
%%     click node5 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:694:694"
%%     node4 -->|"No"| node6{"Show alert? (<SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="659:7:7" line-data="function findBrush(alias, showAlert)">`showAlert`</SwmToken> ≠ false)"}
%%     click node6 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:691:692"
%%     node6 -->|"Yes"| node7["Alert user: No brush for alias"]
%%     click node7 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:692:692"
%%     node7 --> node8["Return null"]
%%     click node8 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:694:694"
%%     node6 -->|"No"| node8
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="659">

---

In <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="659:2:2" line-data="function findBrush(alias, showAlert)">`findBrush`</SwmToken>, we build a lookup table of all brush aliases to brush names, then use it to find the right brush constructor for the requested alias. If the cache isn't built yet, we build it now.

```javascript
function findBrush(alias, showAlert)
{
	var brushes = sh.vars.discoveredBrushes,
		result = null
		;
	
	if (brushes == null) 
	{
		brushes = {};
		
		// Find all brushes
		for (var brush in sh.brushes) 
		{
			var info = sh.brushes[brush],
				aliases = info.aliases
				;
			
			if (aliases == null) 
				continue;
			
			// keep the brush name
			info.brushName = brush.toLowerCase();
			
			for (var i = 0; i < aliases.length; i++) 
				brushes[aliases[i]] = brush;
		}
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="686">

---

We finish <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="333:7:7" line-data="				var brush = findBrush(brushName);">`findBrush`</SwmToken> by checking if the brush was found. If not, and <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="691:12:12" line-data="	if (result == null &amp;&amp; showAlert != false)">`showAlert`</SwmToken> isn't false, we show an alert to notify the user that the requested brush doesn't exist. This helps catch config errors early.

```javascript
		sh.vars.discoveredBrushes = brushes;
	}
	
	result = sh.brushes[brushes[alias]];

	if (result == null && showAlert != false)
		alert(sh.config.strings.noBrush + alias);
	
	return result;
};
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="647">

---

Alert pops up a dialog with a message prefixed by a repo-specific string. This makes error messages consistent and customizable.

```javascript
function alert(str)
{
	window.alert(sh.config.strings.alert + str);
};
```

---

</SwmSnippet>

## Preparing Highlighted Output

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
  node1["Extract code from target"]
  click node1 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:341:341"
  node1 --> node2{"Should remove CDATA from script tags? (useScriptTags)"}
  click node2 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:344:345"
  node2 -->|"Yes"| node3["Remove CDATA from code"]
  click node3 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:345:345"
  node2 -->|"No"| node4["Proceed without CDATA removal"]
  click node4 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:341:343"
  node3 --> node5{"Is title present?"}
  node4 --> node5
  click node5 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:348:349"
  node5 -->|"Yes"| node6["Inject title into parameters"]
  click node6 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:349:349"
  node5 -->|"No"| node7["Proceed without title"]
  click node7 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:350:350"
  node6 --> node8["Set brush style and initialize highlighter"]
  node7 --> node8
  click node8 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:351:352"

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%   node1["Extract code from target"]
%%   click node1 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:341:341"
%%   node1 --> node2{"Should remove CDATA from script tags? (<SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="268:6:6" line-data="		if (conf.useScriptTags)">`useScriptTags`</SwmToken>)"}
%%   click node2 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:344:345"
%%   node2 -->|"Yes"| node3["Remove CDATA from code"]
%%   click node3 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:345:345"
%%   node2 -->|"No"| node4["Proceed without CDATA removal"]
%%   click node4 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:341:343"
%%   node3 --> node5{"Is title present?"}
%%   node4 --> node5
%%   click node5 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:348:349"
%%   node5 -->|"Yes"| node6["Inject title into parameters"]
%%   click node6 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:349:349"
%%   node5 -->|"No"| node7["Proceed without title"]
%%   click node7 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:350:350"
%%   node6 --> node8["Set brush style and initialize highlighter"]
%%   node7 --> node8
%%   click node8 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:351:352"
%% 
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="341">

---

We just set up the highlighter and code in highlight. Now we call init to assign a unique ID and merge config params, prepping the highlighter for rendering. Next, we move on to rendering the highlighted output.

```javascript
			code = target[propertyName];
			
			// remove CDATA from <SCRIPT/> tags if it's present
			if (conf.useScriptTags)
				code = stripCData(code);
				
			// Inject title if the attribute is present
			if ((target.title || '') != '')
				params.title = target.title;
				
			params['brush'] = brushName;
			highlighter.init(params);
```

---

</SwmSnippet>

## Initializing Highlighter Instances

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
  node1["Create new highlighter instance"]
  click node1 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:1668:1670"
  node1 --> node2["Register instance"]
  click node2 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:1672:1673"
  node2 --> node3["Merge user settings with defaults"]
  click node3 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:1675:1676"
  node3 --> node4{"Is light mode enabled?"}
  click node4 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:1678:1679"
  node4 -->|"Yes"| node5["Hide toolbar and gutter"]
  click node5 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:1680:1680"
  node4 -->|"No"| node3

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%   node1["Create new highlighter instance"]
%%   click node1 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:1668:1670"
%%   node1 --> node2["Register instance"]
%%   click node2 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:1672:1673"
%%   node2 --> node3["Merge user settings with defaults"]
%%   click node3 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:1675:1676"
%%   node3 --> node4{"Is light mode enabled?"}
%%   click node4 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:1678:1679"
%%   node4 -->|"Yes"| node5["Hide toolbar and gutter"]
%%   click node5 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:1680:1680"
%%   node4 -->|"No"| node3
%% 
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="1668">

---

In init, we call guid to generate a unique ID for this highlighter instance. This helps us track and manage each highlighted block separately. Next, we register the instance.

```javascript
	init: function(params)
	{
		this.id = guid();
		
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="546">

---

Guid returns a string made from an optional prefix and a random number up to 1,000,000. This is used for unique IDs in highlighter instances.

```javascript
function guid(prefix)
{
	return (prefix || '') + Math.round(Math.random() * 1000000).toString();
};
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="1672">

---

We just got our unique ID from guid. Now, in init, we register the highlighter, merge config params, and check for light mode. If light mode is set, we turn off toolbar and gutter for this instance. Next, we use <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="1679:6:6" line-data="		if (this.getParam(&#39;light&#39;) == true)">`getParam`</SwmToken> to check config values.

```javascript
		// register this instance in the highlighters list
		storeHighlighter(this);
		
		// local params take precedence over defaults
		this.params = merge(sh.defaults, params || {})
		
		// process light mode
		if (this.getParam('light') == true)
			this.params.toolbar = this.params.gutter = false;
	},
```

---

</SwmSnippet>

## Reading and Interpreting Config Parameters

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="1289">

---

GetParam fetches a config value from params, falls back to <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="1289:9:9" line-data="	getParam: function(name, defaultValue)">`defaultValue`</SwmToken> if missing, and runs it through <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="1292:3:3" line-data="		return toBoolean(result == null ? defaultValue : result);">`toBoolean`</SwmToken> so we get a real boolean for logic checks. Next, we use <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="1292:3:3" line-data="		return toBoolean(result == null ? defaultValue : result);">`toBoolean`</SwmToken> to handle string values.

```javascript
	getParam: function(name, defaultValue)
	{
		var result = this.params[name];
		return toBoolean(result == null ? defaultValue : result);
	},
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="576">

---

ToBoolean checks if the input is 'true' or 'false' (as strings) and returns the matching boolean. Anything else just gets passed through untouched.

```javascript
function toBoolean(value)
{
	var result = { "true" : true, "false" : false }[value];
	return result == null ? value : result;
};
```

---

</SwmSnippet>

## Rendering and Replacing Highlighted Elements

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
  node1["Get highlighted version of code element"]
  click node1 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:353:354"
  node1 --> node2{"Does original element have an ID?"}
  click node2 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:356:356"
  node2 -->|"Yes"| node3["Assign original ID to highlighted element"]
  click node3 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:357:357"
  node2 -->|"No"| node4["Skip ID assignment"]
  click node4 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:356:357"
  node3 --> node5["Replace original element with highlighted version in document"]
  node4 --> node5
  click node5 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:359:359"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%   node1["Get highlighted version of code element"]
%%   click node1 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:353:354"
%%   node1 --> node2{"Does original element have an ID?"}
%%   click node2 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:356:356"
%%   node2 -->|"Yes"| node3["Assign original ID to highlighted element"]
%%   click node3 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:357:357"
%%   node2 -->|"No"| node4["Skip ID assignment"]
%%   click node4 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:356:357"
%%   node3 --> node5["Replace original element with highlighted version in document"]
%%   node4 --> node5
%%   click node5 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:359:359"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="353">

---

We just finished init. Now, in highlight, we call <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="353:7:7" line-data="			element = highlighter.getDiv(code);">`getDiv`</SwmToken> to generate the highlighted output, copy the original element's ID if present, and swap the old node for the new one in the DOM.

```javascript
			element = highlighter.getDiv(code);
			
			// carry over ID
			if ((target.id || '') != '')
				element.id = target.id;
			
			target.parentNode.replaceChild(element, target);
		}
	},
```

---

</SwmSnippet>

# Building the Highlighted Output Block

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
  node1["Generating Toolbar and Controls HTML"]
  
  node1 --> node2{"Toolbar enabled?"}
  
  node2 -->|"Yes"| node3["Locating Toolbar Nodes in the Output"]
  
  node2 -->|"No"| node4{"Quick-code enabled?"}
  
  node3 --> node4
  node4 -->|"Yes"| node5["Attaching Toolbar Event Handlers"]
  
  node4 -->|"No"| node6["Return interactive code display"]
  click node6 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:1657:1658"
  node5 --> node6
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
click node1 goToHeading "Generating Toolbar and Controls HTML"
node1:::HeadingStyle
click node2 goToHeading "Setting Up Toolbar Interactions"
node2:::HeadingStyle
click node3 goToHeading "Locating Toolbar Nodes in the Output"
node3:::HeadingStyle
click node4 goToHeading "Attaching Toolbar Event Handlers"
node4:::HeadingStyle
click node5 goToHeading "Attaching Toolbar Event Handlers"
node5:::HeadingStyle

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%   node1["Generating Toolbar and Controls HTML"]
%%   
%%   node1 --> node2{"Toolbar enabled?"}
%%   
%%   node2 -->|"Yes"| node3["Locating Toolbar Nodes in the Output"]
%%   
%%   node2 -->|"No"| node4{"Quick-code enabled?"}
%%   
%%   node3 --> node4
%%   node4 -->|"Yes"| node5["Attaching Toolbar Event Handlers"]
%%   
%%   node4 -->|"No"| node6["Return interactive code display"]
%%   click node6 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:1657:1658"
%%   node5 --> node6
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
%% click node1 goToHeading "Generating Toolbar and Controls HTML"
%% node1:::HeadingStyle
%% click node2 goToHeading "Setting Up Toolbar Interactions"
%% node2:::HeadingStyle
%% click node3 goToHeading "Locating Toolbar Nodes in the Output"
%% node3:::HeadingStyle
%% click node4 goToHeading "Attaching Toolbar Event Handlers"
%% node4:::HeadingStyle
%% click node5 goToHeading "Attaching Toolbar Event Handlers"
%% node5:::HeadingStyle
```

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="1638">

---

In <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="1638:1:1" line-data="	getDiv: function(code)">`getDiv`</SwmToken>, we prep the code and create a div element, then call <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="1648:9:9" line-data="		div.innerHTML = this.getHtml(code);">`getHtml`</SwmToken> to generate the main HTML for the highlighted block. Next, we set up click handlers if needed.

```javascript
	getDiv: function(code)
	{
		if (code === null) 
			code = '';
		
		this.code = code;

		var div = this.create('div');

		// create main HTML
		div.innerHTML = this.getHtml(code);
		
```

---

</SwmSnippet>

## Generating Toolbar and Controls HTML

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Initialize toolbar HTML"]
    click node1 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:146:147"
    node1 --> node2["Get toolbar items list"]
    click node2 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:147:149"
    
    subgraph loop1["For each toolbar item"]
        node3{"Custom HTML generator?"}
        click node3 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:157:157"
        node3 -->|"Yes"| node4["Generate item HTML with custom generator"]
        click node4 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:157:157"
        node3 -->|"No"| node5["Generate item HTML with default button"]
        click node5 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:151:154"
    end
    node2 -->|"All items processed"| node6["Finalize toolbar HTML"]
    click node6 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:159:159"
    node6 --> node7["Return toolbar HTML"]
    click node7 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:161:161"

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Initialize toolbar HTML"]
%%     click node1 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:146:147"
%%     node1 --> node2["Get toolbar items list"]
%%     click node2 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:147:149"
%%     
%%     subgraph loop1["For each toolbar item"]
%%         node3{"Custom HTML generator?"}
%%         click node3 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:157:157"
%%         node3 -->|"Yes"| node4["Generate item HTML with custom generator"]
%%         click node4 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:157:157"
%%         node3 -->|"No"| node5["Generate item HTML with default button"]
%%         click node5 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:151:154"
%%     end
%%     node2 -->|"All items processed"| node6["Finalize toolbar HTML"]
%%     click node6 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:159:159"
%%     node6 --> node7["Return toolbar HTML"]
%%     click node7 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:161:161"
%% 
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="144">

---

GetHtml loops through the toolbar item list, building up the toolbar HTML by calling each item's <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="144:1:1" line-data="		getHtml: function(highlighter)">`getHtml`</SwmToken> method or a default. This makes the toolbar flexible and easy to extend.

```javascript
		getHtml: function(highlighter)
		{
			var html = '<div class="toolbar">',
				items = sh.toolbar.items,
				list = items.list
				;
			
			function defaultGetHtml(highlighter, name)
			{
				return sh.toolbar.getButtonHtml(highlighter, name, sh.config.strings[name]);
			};
			
			for (var i = 0; i < list.length; i++)
				html += (items[list[i]].getHtml || defaultGetHtml)(highlighter, list[i]);
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="157">

---

GetHtml returns the full HTML string for the toolbar, ready to be inserted into the highlighted block's output div.

```javascript
				html += (items[list[i]].getHtml || defaultGetHtml)(highlighter, list[i]);
			
			html += '</div>';
			
			return html;
		},
```

---

</SwmSnippet>

## Setting Up Toolbar Interactions

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="1650">

---

We just got the toolbar HTML from <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="144:1:1" line-data="		getHtml: function(highlighter)">`getHtml`</SwmToken>. In <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="353:7:7" line-data="			element = highlighter.getDiv(code);">`getDiv`</SwmToken>, we check if the toolbar is enabled via <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="1651:6:6" line-data="		if (this.getParam(&#39;toolbar&#39;))">`getParam`</SwmToken>, and only then set up click handlers for toolbar actions.

```javascript
		// set up click handlers
		if (this.getParam('toolbar'))
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="1652">

---

After confirming the toolbar is enabled, <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="353:7:7" line-data="			element = highlighter.getDiv(code);">`getDiv`</SwmToken> uses <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="1652:3:3" line-data="			attachEvent(findElement(div, &#39;.toolbar&#39;), &#39;click&#39;, sh.toolbar.handler);">`findElement`</SwmToken> to locate the toolbar node in the output div and attaches the click handler for toolbar actions.

```javascript
			attachEvent(findElement(div, '.toolbar'), 'click', sh.toolbar.handler);
```

---

</SwmSnippet>

## Locating Toolbar Nodes in the Output

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
  node1{"Is target present?"}
  click node1 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:489:490"
  node1 -->|"No"| node2["Return null"]
  click node2 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:490:490"
  node1 -->|"Yes"| node3{"Does target match search criteria (id, class, or node name)?"}
  click node3 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:504:505"
  node3 -->|"Yes"| node4["Return target"]
  click node4 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:505:505"
  node3 -->|"No"| node5{"Search direction: reverse?"}
  click node5 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:492:492"
  node5 -->|"Yes (Parent)"| node6["Search parent node"]
  node5 -->|"No (Child)"| node7["Search child nodes"]
  subgraph loop1["For each node in chosen direction"]
    node6 --> node8["Recursively search node"]
    node7 --> node8
  end
  node8 --> node9{"Was a matching element found?"}
  click node8 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:508:508"
  node9 -->|"Yes"| node10["Return found element"]
  click node10 openCode "service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js:510:510"
  node9 -->|"No"| node2

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%   node1{"Is target present?"}
%%   click node1 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:489:490"
%%   node1 -->|"No"| node2["Return null"]
%%   click node2 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:490:490"
%%   node1 -->|"Yes"| node3{"Does target match search criteria (id, class, or node name)?"}
%%   click node3 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:504:505"
%%   node3 -->|"Yes"| node4["Return target"]
%%   click node4 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:505:505"
%%   node3 -->|"No"| node5{"Search direction: reverse?"}
%%   click node5 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:492:492"
%%   node5 -->|"Yes (Parent)"| node6["Search parent node"]
%%   node5 -->|"No (Child)"| node7["Search child nodes"]
%%   subgraph loop1["For each node in chosen direction"]
%%     node6 --> node8["Recursively search node"]
%%     node7 --> node8
%%   end
%%   node8 --> node9{"Was a matching element found?"}
%%   click node8 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:508:508"
%%   node9 -->|"Yes"| node10["Return found element"]
%%   click node10 openCode "<SwmPath>[service-orchestration-and-choice-routing/…/src/shCore.js](service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js)</SwmPath>:510:510"
%%   node9 -->|"No"| node2
%% 
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="487">

---

In <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="487:2:2" line-data="function findElement(target, search, reverse /* optional */)">`findElement`</SwmToken>, we recursively search the DOM starting from a target node, matching by id, <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="493:25:25" line-data="		propertyToFind	= { &#39;#&#39; : &#39;id&#39;, &#39;.&#39; : &#39;className&#39; }[search.substr(0, 1)] || &#39;nodeName&#39;,">`className`</SwmToken>, or <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="493:44:44" line-data="		propertyToFind	= { &#39;#&#39; : &#39;id&#39;, &#39;.&#39; : &#39;className&#39; }[search.substr(0, 1)] || &#39;nodeName&#39;,">`nodeName`</SwmToken> depending on the search string. This lets us flexibly locate toolbar or other nodes for event handling.

```javascript
function findElement(target, search, reverse /* optional */)
{
	if (target == null)
		return null;
		
	var nodes			= reverse != true ? target.childNodes : [ target.parentNode ],
		propertyToFind	= { '#' : 'id', '.' : 'className' }[search.substr(0, 1)] || 'nodeName',
		expectedValue,
		found
		;

	expectedValue = propertyToFind != 'nodeName'
		? search.substr(1)
		: search.toUpperCase()
		;
		
	// main return of the found node
	if ((target[propertyToFind] || '').indexOf(expectedValue) != -1)
		return target;
	
	for (var i = 0; nodes && i < nodes.length && found == null; i++)
		found = findElement(nodes[i], search, reverse);
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="508">

---

FindElement returns the first DOM node matching the search criteria, or null if nothing matches. This is used to attach event handlers or manipulate the DOM.

```javascript
		found = findElement(nodes[i], search, reverse);
	
	return found;
};
```

---

</SwmSnippet>

## Attaching Toolbar Event Handlers

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="1652">

---

We just found the toolbar node in <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="353:7:7" line-data="			element = highlighter.getDiv(code);">`getDiv`</SwmToken>. Now we attach the click handler so toolbar actions are wired up and ready for user interaction.

```javascript
			attachEvent(findElement(div, '.toolbar'), 'click', sh.toolbar.handler);
		
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="615">

---

<SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="615:2:2" line-data="function attachEvent(obj, type, func, scope)">`attachEvent`</SwmToken> wires up event handlers to DOM nodes, handling both old IE (<SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="615:2:2" line-data="function attachEvent(obj, type, func, scope)">`attachEvent`</SwmToken>) and modern browsers (<SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="639:3:3" line-data="		obj.addEventListener(type, handler, false);">`addEventListener`</SwmToken>). It normalizes the event object so the handler always gets a target and <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="624:3:3" line-data="			e.preventDefault = function()">`preventDefault`</SwmToken>, and calls the handler in the right scope. This keeps toolbar and code block interactions working everywhere.

```javascript
function attachEvent(obj, type, func, scope)
{
	function handler(e)
	{
		e = e || window.event;
		
		if (!e.target)
		{
			e.target = e.srcElement;
			e.preventDefault = function()
			{
				this.returnValue = false;
			};
		}
			
		func.call(scope || window, e);
	};
	
	if (obj.attachEvent) 
	{
		obj.attachEvent('on' + type, handler);
	}
	else 
	{
		obj.addEventListener(type, handler, false);
	}
};
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="1654">

---

We just finished setting up the event handler with <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="615:2:2" line-data="function attachEvent(obj, type, func, scope)">`attachEvent`</SwmToken>. Next, in <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="353:7:7" line-data="			element = highlighter.getDiv(code);">`getDiv`</SwmToken>, we use <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="1654:6:6" line-data="		if (this.getParam(&#39;quick-code&#39;))">`getParam`</SwmToken> to check if <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="1654:9:11" line-data="		if (this.getParam(&#39;quick-code&#39;))">`quick-code`</SwmToken> is enabled for this block. This decides whether we need to wire up the double-click handler for quick code actions.

```javascript
		if (this.getParam('quick-code'))
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="1655">

---

We just checked for <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="1654:9:11" line-data="		if (this.getParam(&#39;quick-code&#39;))">`quick-code`</SwmToken> with <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="1289:1:1" line-data="	getParam: function(name, defaultValue)">`getParam`</SwmToken>. Now, in <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="353:7:7" line-data="			element = highlighter.getDiv(code);">`getDiv`</SwmToken>, we use <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="1655:3:3" line-data="			attachEvent(findElement(div, &#39;.code&#39;), &#39;dblclick&#39;, quickCodeHandler);">`findElement`</SwmToken> to grab the actual code node inside the output div, so we can attach the double-click handler to the right spot.

```javascript
			attachEvent(findElement(div, '.code'), 'dblclick', quickCodeHandler);
```

---

</SwmSnippet>

<SwmSnippet path="/service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" line="1655">

---

We just found the code node with <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="1655:3:3" line-data="			attachEvent(findElement(div, &#39;.code&#39;), &#39;dblclick&#39;, quickCodeHandler);">`findElement`</SwmToken>. Finally, in <SwmToken path="service-orchestration-and-choice-routing/src/main/app/docroot/src/shCore.js" pos="353:7:7" line-data="			element = highlighter.getDiv(code);">`getDiv`</SwmToken>, we attach the double-click event so users can use the quick code feature, then return the output div for rendering.

```javascript
			attachEvent(findElement(div, '.code'), 'dblclick', quickCodeHandler);
		
		return div;
	},
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBTXVsZVNvZnREZW1vJTNBJTNBdW1hbGluZ2Fzd2FtaQ==" repo-name="MuleSoftDemo"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
