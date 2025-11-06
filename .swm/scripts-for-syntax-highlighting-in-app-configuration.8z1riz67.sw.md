---
title: Scripts for Syntax Highlighting in App Configuration
---
# Overview of Scripts in App Configuration

Scripts in the App Configuration are a set of JavaScript files located in the <SwmPath>[service-orchestration-and-choice-routing/…/docroot/scripts/](service-orchestration-and-choice-routing/src/main/app/docroot/scripts/)</SwmPath> directory. These scripts are responsible for enabling syntax highlighting for various programming languages within the application, enhancing the readability and visual presentation of code snippets.

# Purpose of the Scripts

The primary purpose of these scripts is to implement syntax highlighting by applying color coding and formatting to code snippets displayed in the user interface. This improves user experience by making code easier to read and understand.

# Structure and Components of the Scripts

The scripts consist of a core highlighting engine and multiple language-specific brushes. The core engine handles the general process of parsing and styling code, while each brush defines the syntax rules, keywords, and patterns for a particular programming language.

# How Syntax Highlighting Works

When a code snippet is rendered, the core engine uses the appropriate language brush to identify keywords, operators, and syntax elements. The brush applies styles such as colors and font weights to these elements based on predefined rules, resulting in a visually organized and color-coded code block.

# Example: PHP Syntax Highlighting

For example, the script <SwmPath>[service-orchestration-and-choice-routing/…/scripts/shBrushPhp.js](service-orchestration-and-choice-routing/src/main/app/docroot/scripts/shBrushPhp.js)</SwmPath> contains a list of PHP keywords like `throw`, `try`, and `while`. When PHP code is displayed, this brush ensures these keywords are highlighted correctly, making the code clearer and easier to follow for users.

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBTXVsZVNvZnREZW1vJTNBJTNBdW1hbGluZ2Fzd2FtaQ==" repo-name="MuleSoftDemo"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
