### copilot
[github.com/copilot](https://github.com/copilot)

[https://www.interviewcoder.co/](https://www.interviewcoder.co/)

[https://interviewsolver.com/signup](https://interviewsolver.com/signup)
***
### I. .NET / C# Questions

#### A. Multiple Choice Questions (MCQs)

<html>
<body>
<!--StartFragment--><p _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; line-height: 20px; margin-bottom: 18px; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; margin-top: 0px; color: rgb(226, 226, 229); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(30, 30, 30); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">Okay, let's break down the difference between fields and properties in C#. While they might seem similar at first glance because they both hold data for an object, they serve different purposes and have different characteristics, especially concerning encapsulation and control.</span></p><p _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; line-height: 20px; margin-bottom: 18px; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; color: rgb(226, 226, 229); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(30, 30, 30); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><strong _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">Fields</span></ms-cmark-node></strong></ms-cmark-node></p><ol _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; padding-left: 24px; color: rgb(226, 226, 229); font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(30, 30, 30); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><li _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><p _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; line-height: 20px; margin-bottom: 3px; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; margin-top: 0px;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><strong _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">Definition:</span></ms-cmark-node></strong><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>A field is a variable declared directly inside a class or struct. It's a direct representation of a piece of data associated with an object (instance field) or the type itself (static field).</span></ms-cmark-node></p></ms-cmark-node></li><li _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><p _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; line-height: 20px; margin-bottom: 3px; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; margin-top: 0px;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><strong _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">Purpose:</span></ms-cmark-node></strong><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>To store the internal state or data of an object.</span></ms-cmark-node></p></ms-cmark-node></li><li _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><p _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; line-height: 20px; margin-bottom: 3px; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; margin-top: 0px;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><strong _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">Access:</span></ms-cmark-node></strong><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>Accessed directly using the member access operator (</span><span _ngcontent-ng-c2459883256="" class="inline-code ng-star-inserted" style="box-sizing: border-box; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(26, 28, 30); border-color: rgb(26, 28, 30); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; border-radius: 3px; font-size: 13px; padding: 0px 3px; display: inline-block; font-family: &quot;DM Mono&quot;, monospace;">.</span><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">).</span></ms-cmark-node></p></ms-cmark-node></li><li _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><p _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; line-height: 20px; margin-bottom: 3px; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; margin-top: 0px;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><strong _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">Encapsulation:</span></ms-cmark-node></strong><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>By convention and best practice, fields are usually declared<span> </span></span><span _ngcontent-ng-c2459883256="" class="inline-code ng-star-inserted" style="box-sizing: border-box; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(26, 28, 30); border-color: rgb(26, 28, 30); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; border-radius: 3px; font-size: 13px; padding: 0px 3px; display: inline-block; font-family: &quot;DM Mono&quot;, monospace;">private</span><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>or<span> </span></span><span _ngcontent-ng-c2459883256="" class="inline-code ng-star-inserted" style="box-sizing: border-box; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(26, 28, 30); border-color: rgb(26, 28, 30); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; border-radius: 3px; font-size: 13px; padding: 0px 3px; display: inline-block; font-family: &quot;DM Mono&quot;, monospace;">protected</span><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>to encapsulate the internal state of the class. Making fields<span> </span></span><span _ngcontent-ng-c2459883256="" class="inline-code ng-star-inserted" style="box-sizing: border-box; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(26, 28, 30); border-color: rgb(26, 28, 30); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; border-radius: 3px; font-size: 13px; padding: 0px 3px; display: inline-block; font-family: &quot;DM Mono&quot;, monospace;">public</span><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>is generally discouraged because it breaks encapsulation, allowing external code to directly modify the object's internal state without any validation or control.</span></ms-cmark-node></p></ms-cmark-node></li><li _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><p _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; line-height: 20px; margin-bottom: 3px; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; margin-top: 0px;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><strong _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">Logic:</span></ms-cmark-node></strong><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>Fields themselves don't contain logic. Reading or writing to a field is a direct memory access operation.</span></ms-cmark-node></p></ms-cmark-node></li><li _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><p _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; line-height: 20px; margin-bottom: 3px; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; margin-top: 0px;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><strong _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">Syntax:</span></ms-cmark-node></strong></ms-cmark-node></p><ms-code-block _ngcontent-ng-c2459883256="" _nghost-ng-c1521783250="" class="ng-star-inserted" style="box-sizing: border-box;"><div _ngcontent-ng-c1521783250="" class="syntax-highlighted-code-wrapper" style="box-sizing: border-box; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(36, 38, 41); color: rgb(226, 226, 229); border-radius: 8px; display: block; font-size: 14px; line-height: 20px; margin-bottom: 12px; overflow: hidden; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal;"><div _ngcontent-ng-c1521783250="" class="syntax-highlighted-code" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 22px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; overflow-x: auto; padding: 4px;"><pre _ngcontent-ng-c1521783250="" style="box-sizing: border-box; display: inline-flex; padding: 0px 12px 8px; margin-bottom: 0px;"><code _ngcontent-ng-c1521783250="" style="box-sizing: border-box; font-size: 13px; text-wrap: wrap;"><span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">public</span> <span class="hljs-class" style="box-sizing: border-box;"><span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">class</span> <span class="hljs-title" style="box-sizing: border-box; color: rgb(220, 189, 251);">Example</span>
</span>{
    <span class="hljs-comment" style="box-sizing: border-box; color: rgb(118, 131, 144);">// This is a private field (recommended)</span>
    <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">private</span> <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">int</span> _myField;

    <span class="hljs-comment" style="box-sizing: border-box; color: rgb(118, 131, 144);">// This is a public field (generally discouraged)</span>
    <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">public</span> string AnotherField;

    <span class="hljs-comment" style="box-sizing: border-box; color: rgb(118, 131, 144);">// Constructor to initialize the field</span>
    <span class="hljs-function" style="box-sizing: border-box;"><span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">public</span> <span class="hljs-title" style="box-sizing: border-box; color: rgb(220, 189, 251);">Example</span><span class="hljs-params" style="box-sizing: border-box;">(<span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">int</span> initialValue)</span>
    </span>{
        _myField = initialValue;
        AnotherField = <span class="hljs-string" style="box-sizing: border-box; color: rgb(150, 208, 255);">"Initialized"</span>;
    }

    <span class="hljs-comment" style="box-sizing: border-box; color: rgb(118, 131, 144);">// Method using the private field</span>
    <span class="hljs-function" style="box-sizing: border-box;"><span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">public</span> <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">int</span> <span class="hljs-title" style="box-sizing: border-box; color: rgb(220, 189, 251);">GetFieldValue</span><span class="hljs-params" style="box-sizing: border-box;">()</span>
    </span>{
         <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">return</span> _myField;
    }
}</code></pre></div><div _ngcontent-ng-c1521783250="" aria-hidden="true" class="ignore-when-copying ng-star-inserted" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; width: 0px; height: 0px; overflow: hidden;"></div><footer _ngcontent-ng-c1521783250="" class="gmat-body-medium ng-star-inserted" style="box-sizing: border-box; align-items: center; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(55, 57, 60); display: flex; justify-content: space-between; padding: 0px 16px 0px 2px; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; gap: 1em;"><div _ngcontent-ng-c1521783250="" class="actions" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; display: flex;"><button _ngcontent-ng-c1521783250="" mat-icon-button="" mattooltip="Copy to clipboard" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-mdc-tooltip-trigger mat-unthemed gmat-mdc-button" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" aria-describedby="cdk-describedby-message-ng-1-43" cdk-describedby-host="ng-1" style="box-sizing: border-box; user-select: none; display: inline-block; position: relative; border: none; outline: none; background-color: rgba(0, 0, 0, 0); fill: currentcolor; text-decoration: none; cursor: pointer; z-index: 0; overflow: visible; border-radius: 50%; flex-shrink: 0; text-align: center; width: 40px; height: 40px; padding: 8px; font-size: 0.875rem; color: rgb(168, 171, 180); -webkit-tap-highlight-color: rgba(0, 0, 0, 0); font-weight: 500; line-height: 20px; font-family: &quot;Google Sans&quot;, Roboto, Arial, sans-serif; letter-spacing: 0.0107143em; --mdc-icon-button-state-layer-size: 40px; --mat-icon-button-state-layer-size: 40px; text-transform: none; --mat-icon-button-icon-color: #e8eaed; --mat-icon-button-state-layer-color: #e8eaed; --mat-icon-button-ripple-color: rgba(232,234,237,0.1);"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple" style="box-sizing: border-box; display: flex; inset: 0px; position: absolute; pointer-events: none; border-radius: 50%;"></span><span _ngcontent-ng-c1521783250="" aria-hidden="true" class="material-symbols-outlined notranslate" style="box-sizing: border-box; font-family: &quot;Google Symbols&quot;; font-weight: normal; font-style: normal; font-size: 20px; line-height: 1; letter-spacing: normal; text-transform: none; display: inline-block; white-space: nowrap; overflow-wrap: normal; direction: ltr; font-feature-settings: &quot;liga&quot;; -webkit-font-smoothing: antialiased; font-variation-settings: &quot;FILL&quot; 0, &quot;wght&quot; 300, &quot;GRAD&quot; 0, &quot;opsz&quot; 30; margin-top: 2px;">content_copy</span><span class="mat-focus-indicator" style="box-sizing: border-box; position: absolute; display: flex; inset: 0px;"></span></button><button _ngcontent-ng-c1521783250="" mat-icon-button="" mattooltip="Download" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-mdc-tooltip-trigger mat-unthemed gmat-mdc-button" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" aria-describedby="cdk-describedby-message-ng-1-44" cdk-describedby-host="ng-1" style="box-sizing: border-box; user-select: none; display: inline-block; position: relative; border: none; outline: none; background-color: rgba(0, 0, 0, 0); fill: currentcolor; text-decoration: none; cursor: pointer; z-index: 0; overflow: visible; border-radius: 50%; flex-shrink: 0; text-align: center; width: 40px; height: 40px; padding: 8px; font-size: 0.875rem; color: rgb(168, 171, 180); -webkit-tap-highlight-color: rgba(0, 0, 0, 0); font-weight: 500; line-height: 20px; font-family: &quot;Google Sans&quot;, Roboto, Arial, sans-serif; letter-spacing: 0.0107143em; --mdc-icon-button-state-layer-size: 40px; --mat-icon-button-state-layer-size: 40px; text-transform: none; --mat-icon-button-icon-color: #e8eaed; --mat-icon-button-state-layer-color: #e8eaed; --mat-icon-button-ripple-color: rgba(232,234,237,0.1);"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple" style="box-sizing: border-box; display: flex; inset: 0px; position: absolute; pointer-events: none; border-radius: 50%;"></span><span _ngcontent-ng-c1521783250="" aria-hidden="true" class="material-symbols-outlined notranslate" style="box-sizing: border-box; font-family: &quot;Google Symbols&quot;; font-weight: normal; font-style: normal; font-size: 20px; line-height: 1; letter-spacing: normal; text-transform: none; display: inline-block; white-space: nowrap; overflow-wrap: normal; direction: ltr; font-feature-settings: &quot;liga&quot;; -webkit-font-smoothing: antialiased; font-variation-settings: &quot;FILL&quot; 0, &quot;wght&quot; 300, &quot;GRAD&quot; 0, &quot;opsz&quot; 30; margin-top: 2px;">download</span><span class="mat-focus-indicator" style="box-sizing: border-box; position: absolute; display: flex; inset: 0px;"></span></button></div><span _ngcontent-ng-c1521783250="" class="disclaimer" style="box-sizing: border-box; font-size: 0.7em; white-space: nowrap;">Use code<span> </span><a _ngcontent-ng-c1521783250="" href="https://support.google.com/legal/answer/13505487" target="_blank" style="box-sizing: border-box; color: rgb(135, 169, 255); font-weight: 500; text-decoration: none;">with caution</a>.</span><span _ngcontent-ng-c1521783250="" class="spacer" style="box-sizing: border-box; flex: 1 1 0%; width: 10px;"></span><span _ngcontent-ng-c1521783250="" class="language" style="box-sizing: border-box; font-size: 0.7em; max-width: 100%; overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">C#</span></footer><div _ngcontent-ng-c1521783250="" aria-hidden="true" class="ignore-when-copying ng-star-inserted" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; width: 0px; height: 0px; overflow: hidden;"></div></div></ms-code-block></ms-cmark-node></li></ms-cmark-node></ol><p _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; line-height: 20px; margin-bottom: 18px; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; color: rgb(226, 226, 229); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(30, 30, 30); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><strong _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">Properties</span></ms-cmark-node></strong></ms-cmark-node></p><ol _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; padding-left: 24px; color: rgb(226, 226, 229); font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(30, 30, 30); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><li _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><p _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; line-height: 20px; margin-bottom: 3px; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; margin-top: 0px;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><strong _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">Definition:</span></ms-cmark-node></strong><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>A property is a member that provides controlled access to an object's state. It<span> </span></span><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-style: italic;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">looks</span></ms-cmark-node></span><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>like a field from the outside (accessed with<span> </span></span><span _ngcontent-ng-c2459883256="" class="inline-code ng-star-inserted" style="box-sizing: border-box; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(26, 28, 30); border-color: rgb(26, 28, 30); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; border-radius: 3px; font-size: 13px; padding: 0px 3px; display: inline-block; font-family: &quot;DM Mono&quot;, monospace;">.</span><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">), but it's actually implemented using special methods called<span> </span></span><strong _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">accessors</span></ms-cmark-node></strong><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>(</span><span _ngcontent-ng-c2459883256="" class="inline-code ng-star-inserted" style="box-sizing: border-box; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(26, 28, 30); border-color: rgb(26, 28, 30); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; border-radius: 3px; font-size: 13px; padding: 0px 3px; display: inline-block; font-family: &quot;DM Mono&quot;, monospace;">get</span><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>and<span> </span></span><span _ngcontent-ng-c2459883256="" class="inline-code ng-star-inserted" style="box-sizing: border-box; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(26, 28, 30); border-color: rgb(26, 28, 30); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; border-radius: 3px; font-size: 13px; padding: 0px 3px; display: inline-block; font-family: &quot;DM Mono&quot;, monospace;">set</span><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">).</span></ms-cmark-node></p></ms-cmark-node></li><li _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><p _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; line-height: 20px; margin-bottom: 3px; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; margin-top: 0px;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><strong _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">Purpose:</span></ms-cmark-node></strong><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>To expose data publicly or protectedly while maintaining encapsulation and control over how the data is read or modified.</span></ms-cmark-node></p></ms-cmark-node></li><li _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><p _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; line-height: 20px; margin-bottom: 3px; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; margin-top: 0px;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><strong _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">Access:</span></ms-cmark-node></strong><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>Accessed using the member access operator (</span><span _ngcontent-ng-c2459883256="" class="inline-code ng-star-inserted" style="box-sizing: border-box; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(26, 28, 30); border-color: rgb(26, 28, 30); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; border-radius: 3px; font-size: 13px; padding: 0px 3px; display: inline-block; font-family: &quot;DM Mono&quot;, monospace;">.</span><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">), just like fields, but this access actually invokes the<span> </span></span><span _ngcontent-ng-c2459883256="" class="inline-code ng-star-inserted" style="box-sizing: border-box; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(26, 28, 30); border-color: rgb(26, 28, 30); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; border-radius: 3px; font-size: 13px; padding: 0px 3px; display: inline-block; font-family: &quot;DM Mono&quot;, monospace;">get</span><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>or<span> </span></span><span _ngcontent-ng-c2459883256="" class="inline-code ng-star-inserted" style="box-sizing: border-box; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(26, 28, 30); border-color: rgb(26, 28, 30); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; border-radius: 3px; font-size: 13px; padding: 0px 3px; display: inline-block; font-family: &quot;DM Mono&quot;, monospace;">set</span><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>accessor methods behind the scenes.</span></ms-cmark-node></p></ms-cmark-node></li><li _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><p _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; line-height: 20px; margin-bottom: 3px; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; margin-top: 0px;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><strong _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">Encapsulation:</span></ms-cmark-node></strong><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>Properties are the<span> </span></span><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-style: italic;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">preferred</span></ms-cmark-node></span><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>way to expose data because they encapsulate the underlying storage mechanism (often a private field, known as a "backing field") and allow you to add logic.</span></ms-cmark-node></p></ms-cmark-node></li><li _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><p _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; line-height: 20px; margin-bottom: 3px; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; margin-top: 0px;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><strong _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">Logic:</span></ms-cmark-node></strong><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>Properties can contain logic within their<span> </span></span><span _ngcontent-ng-c2459883256="" class="inline-code ng-star-inserted" style="box-sizing: border-box; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(26, 28, 30); border-color: rgb(26, 28, 30); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; border-radius: 3px; font-size: 13px; padding: 0px 3px; display: inline-block; font-family: &quot;DM Mono&quot;, monospace;">get</span><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>and<span> </span></span><span _ngcontent-ng-c2459883256="" class="inline-code ng-star-inserted" style="box-sizing: border-box; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(26, 28, 30); border-color: rgb(26, 28, 30); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; border-radius: 3px; font-size: 13px; padding: 0px 3px; display: inline-block; font-family: &quot;DM Mono&quot;, monospace;">set</span><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>accessors.</span></ms-cmark-node></p><ul _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; padding-left: 24px;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><li _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><p _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; line-height: 20px; margin-bottom: 3px; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; margin-top: 0px;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="inline-code ng-star-inserted" style="box-sizing: border-box; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(26, 28, 30); border-color: rgb(26, 28, 30); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; border-radius: 3px; font-size: 13px; padding: 0px 3px; display: inline-block; font-family: &quot;DM Mono&quot;, monospace;">get</span><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>accessor: Executed when the property's value is read. Can be used for calculation, lazy loading, or simply returning a backing field.</span></ms-cmark-node></p></ms-cmark-node></li><li _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><p _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; line-height: 20px; margin-bottom: 3px; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; margin-top: 0px;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="inline-code ng-star-inserted" style="box-sizing: border-box; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(26, 28, 30); border-color: rgb(26, 28, 30); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; border-radius: 3px; font-size: 13px; padding: 0px 3px; display: inline-block; font-family: &quot;DM Mono&quot;, monospace;">set</span><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>accessor: Executed when a value is assigned to the property. The assigned value is available via the implicit<span> </span></span><span _ngcontent-ng-c2459883256="" class="inline-code ng-star-inserted" style="box-sizing: border-box; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(26, 28, 30); border-color: rgb(26, 28, 30); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; border-radius: 3px; font-size: 13px; padding: 0px 3px; display: inline-block; font-family: &quot;DM Mono&quot;, monospace;">value</span><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>keyword. Can be used for validation, raising events (like<span> </span></span><span _ngcontent-ng-c2459883256="" class="inline-code ng-star-inserted" style="box-sizing: border-box; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(26, 28, 30); border-color: rgb(26, 28, 30); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; border-radius: 3px; font-size: 13px; padding: 0px 3px; display: inline-block; font-family: &quot;DM Mono&quot;, monospace;">PropertyChanged</span><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>for data binding), or updating related state.</span></ms-cmark-node></p></ms-cmark-node></li></ms-cmark-node></ul></ms-cmark-node></li><li _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><p _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; line-height: 20px; margin-bottom: 3px; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; margin-top: 0px;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><strong _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">Syntax:</span></ms-cmark-node></strong></ms-cmark-node></p><ul _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; padding-left: 24px;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><li _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><p _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; line-height: 20px; margin-bottom: 3px; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; margin-top: 0px;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><strong _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">Full Property (with explicit backing field):</span></ms-cmark-node></strong></ms-cmark-node></p><ms-code-block _ngcontent-ng-c2459883256="" _nghost-ng-c1521783250="" class="ng-star-inserted" style="box-sizing: border-box;"><div _ngcontent-ng-c1521783250="" class="syntax-highlighted-code-wrapper" style="box-sizing: border-box; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(36, 38, 41); color: rgb(226, 226, 229); border-radius: 8px; display: block; font-size: 14px; line-height: 20px; margin-bottom: 12px; overflow: hidden; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal;"><div _ngcontent-ng-c1521783250="" class="syntax-highlighted-code" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 22px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; overflow-x: auto; padding: 4px;"><pre _ngcontent-ng-c1521783250="" style="box-sizing: border-box; display: inline-flex; padding: 0px 12px 8px; margin-bottom: 0px;"><code _ngcontent-ng-c1521783250="" style="box-sizing: border-box; font-size: 13px; text-wrap: wrap;"><span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">public</span> <span class="hljs-class" style="box-sizing: border-box;"><span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">class</span> <span class="hljs-title" style="box-sizing: border-box; color: rgb(220, 189, 251);">Example</span>
</span>{
    <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">private</span> <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">int</span> _myNumber; <span class="hljs-comment" style="box-sizing: border-box; color: rgb(118, 131, 144);">// Private backing field</span>

    <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">public</span> <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">int</span> MyNumber <span class="hljs-comment" style="box-sizing: border-box; color: rgb(118, 131, 144);">// Public property</span>
    {
        get
        {
            <span class="hljs-comment" style="box-sizing: border-box; color: rgb(118, 131, 144);">// Logic on read (e.g., logging, calculation)</span>
            Console.WriteLine(<span class="hljs-string" style="box-sizing: border-box; color: rgb(150, 208, 255);">"Getting MyNumber"</span>);
            <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">return</span> _myNumber;
        }
        set
        {
            <span class="hljs-comment" style="box-sizing: border-box; color: rgb(118, 131, 144);">// Logic on write (e.g., validation)</span>
            <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">if</span> (value &gt;= <span class="hljs-number" style="box-sizing: border-box; color: rgb(108, 182, 255);">0</span>)
            {
                 Console.WriteLine($<span class="hljs-string" style="box-sizing: border-box; color: rgb(150, 208, 255);">"Setting MyNumber to {value}"</span>);
                _myNumber = value;
                <span class="hljs-comment" style="box-sizing: border-box; color: rgb(118, 131, 144);">// Could raise an event here</span>
            }
            <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">else</span>
            {
                Console.WriteLine(<span class="hljs-string" style="box-sizing: border-box; color: rgb(150, 208, 255);">"Invalid value rejected."</span>);
                <span class="hljs-comment" style="box-sizing: border-box; color: rgb(118, 131, 144);">// Optionally throw an exception</span>
                <span class="hljs-comment" style="box-sizing: border-box; color: rgb(118, 131, 144);">// throw new ArgumentOutOfRangeException(nameof(value), "MyNumber cannot be negative.");</span>
            }
        }
    }
     <span class="hljs-function" style="box-sizing: border-box;"><span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">public</span> <span class="hljs-title" style="box-sizing: border-box; color: rgb(220, 189, 251);">Example</span><span class="hljs-params" style="box-sizing: border-box;">(<span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">int</span> initialValue)</span>
     </span>{
         <span class="hljs-comment" style="box-sizing: border-box; color: rgb(118, 131, 144);">// Usually initialize via the property to enforce validation logic</span>
         MyNumber = initialValue;
     }
}</code></pre></div><div _ngcontent-ng-c1521783250="" aria-hidden="true" class="ignore-when-copying ng-star-inserted" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; width: 0px; height: 0px; overflow: hidden;"></div><footer _ngcontent-ng-c1521783250="" class="gmat-body-medium ng-star-inserted" style="box-sizing: border-box; align-items: center; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(55, 57, 60); display: flex; justify-content: space-between; padding: 0px 16px 0px 2px; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; gap: 1em;"><div _ngcontent-ng-c1521783250="" class="actions" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; display: flex;"><button _ngcontent-ng-c1521783250="" mat-icon-button="" mattooltip="Copy to clipboard" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-mdc-tooltip-trigger mat-unthemed gmat-mdc-button" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" aria-describedby="cdk-describedby-message-ng-1-43" cdk-describedby-host="ng-1" style="box-sizing: border-box; user-select: none; display: inline-block; position: relative; border: none; outline: none; background-color: rgba(0, 0, 0, 0); fill: currentcolor; text-decoration: none; cursor: pointer; z-index: 0; overflow: visible; border-radius: 50%; flex-shrink: 0; text-align: center; width: 40px; height: 40px; padding: 8px; font-size: 0.875rem; color: rgb(168, 171, 180); -webkit-tap-highlight-color: rgba(0, 0, 0, 0); font-weight: 500; line-height: 20px; font-family: &quot;Google Sans&quot;, Roboto, Arial, sans-serif; letter-spacing: 0.0107143em; --mdc-icon-button-state-layer-size: 40px; --mat-icon-button-state-layer-size: 40px; text-transform: none; --mat-icon-button-icon-color: #e8eaed; --mat-icon-button-state-layer-color: #e8eaed; --mat-icon-button-ripple-color: rgba(232,234,237,0.1);"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple" style="box-sizing: border-box; display: flex; inset: 0px; position: absolute; pointer-events: none; border-radius: 50%;"></span><span _ngcontent-ng-c1521783250="" aria-hidden="true" class="material-symbols-outlined notranslate" style="box-sizing: border-box; font-family: &quot;Google Symbols&quot;; font-weight: normal; font-style: normal; font-size: 20px; line-height: 1; letter-spacing: normal; text-transform: none; display: inline-block; white-space: nowrap; overflow-wrap: normal; direction: ltr; font-feature-settings: &quot;liga&quot;; -webkit-font-smoothing: antialiased; font-variation-settings: &quot;FILL&quot; 0, &quot;wght&quot; 300, &quot;GRAD&quot; 0, &quot;opsz&quot; 30; margin-top: 2px;">content_copy</span><span class="mat-focus-indicator" style="box-sizing: border-box; position: absolute; display: flex; inset: 0px;"></span><span class="mat-ripple mat-mdc-button-ripple" style="box-sizing: border-box; overflow: hidden; position: absolute; display: flex; inset: 0px; pointer-events: none; border-radius: inherit;"></span></button><button _ngcontent-ng-c1521783250="" mat-icon-button="" mattooltip="Download" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-mdc-tooltip-trigger mat-unthemed gmat-mdc-button" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" aria-describedby="cdk-describedby-message-ng-1-44" cdk-describedby-host="ng-1" style="box-sizing: border-box; user-select: none; display: inline-block; position: relative; border: none; outline: none; background-color: rgba(0, 0, 0, 0); fill: currentcolor; text-decoration: none; cursor: pointer; z-index: 0; overflow: visible; border-radius: 50%; flex-shrink: 0; text-align: center; width: 40px; height: 40px; padding: 8px; font-size: 0.875rem; color: rgb(168, 171, 180); -webkit-tap-highlight-color: rgba(0, 0, 0, 0); font-weight: 500; line-height: 20px; font-family: &quot;Google Sans&quot;, Roboto, Arial, sans-serif; letter-spacing: 0.0107143em; --mdc-icon-button-state-layer-size: 40px; --mat-icon-button-state-layer-size: 40px; text-transform: none; --mat-icon-button-icon-color: #e8eaed; --mat-icon-button-state-layer-color: #e8eaed; --mat-icon-button-ripple-color: rgba(232,234,237,0.1);"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple" style="box-sizing: border-box; display: flex; inset: 0px; position: absolute; pointer-events: none; border-radius: 50%;"></span><span _ngcontent-ng-c1521783250="" aria-hidden="true" class="material-symbols-outlined notranslate" style="box-sizing: border-box; font-family: &quot;Google Symbols&quot;; font-weight: normal; font-style: normal; font-size: 20px; line-height: 1; letter-spacing: normal; text-transform: none; display: inline-block; white-space: nowrap; overflow-wrap: normal; direction: ltr; font-feature-settings: &quot;liga&quot;; -webkit-font-smoothing: antialiased; font-variation-settings: &quot;FILL&quot; 0, &quot;wght&quot; 300, &quot;GRAD&quot; 0, &quot;opsz&quot; 30; margin-top: 2px;">download</span><span class="mat-focus-indicator" style="box-sizing: border-box; position: absolute; display: flex; inset: 0px;"></span></button></div><span _ngcontent-ng-c1521783250="" class="disclaimer" style="box-sizing: border-box; font-size: 0.7em; white-space: nowrap;">Use code<span> </span><a _ngcontent-ng-c1521783250="" href="https://support.google.com/legal/answer/13505487" target="_blank" style="box-sizing: border-box; color: rgb(135, 169, 255); font-weight: 500; text-decoration: none;">with caution</a>.</span><span _ngcontent-ng-c1521783250="" class="spacer" style="box-sizing: border-box; flex: 1 1 0%; width: 10px;"></span><span _ngcontent-ng-c1521783250="" class="language" style="box-sizing: border-box; font-size: 0.7em; max-width: 100%; overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">C#</span></footer><div _ngcontent-ng-c1521783250="" aria-hidden="true" class="ignore-when-copying ng-star-inserted" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; width: 0px; height: 0px; overflow: hidden;"></div></div></ms-code-block></ms-cmark-node></li><li _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><p _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; line-height: 20px; margin-bottom: 3px; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; margin-top: 0px;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><strong _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">Auto-Implemented Property (compiler generates hidden backing field):</span></ms-cmark-node></strong><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>Used when no extra logic is needed in the accessors (yet). It's concise and allows you to easily add logic later without changing the public interface.</span></ms-cmark-node></p><ms-code-block _ngcontent-ng-c2459883256="" _nghost-ng-c1521783250="" class="ng-star-inserted" style="box-sizing: border-box;"><div _ngcontent-ng-c1521783250="" class="syntax-highlighted-code-wrapper" style="box-sizing: border-box; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(36, 38, 41); color: rgb(226, 226, 229); border-radius: 8px; display: block; font-size: 14px; line-height: 20px; margin-bottom: 12px; overflow: hidden; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal;"><div _ngcontent-ng-c1521783250="" class="syntax-highlighted-code" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 22px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; overflow-x: auto; padding: 4px;"><pre _ngcontent-ng-c1521783250="" style="box-sizing: border-box; display: inline-flex; padding: 0px 12px 8px; margin-bottom: 0px;"><code _ngcontent-ng-c1521783250="" style="box-sizing: border-box; font-size: 13px; text-wrap: wrap;"><span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">public</span> <span class="hljs-class" style="box-sizing: border-box;"><span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">class</span> <span class="hljs-title" style="box-sizing: border-box; color: rgb(220, 189, 251);">SimpleExample</span>
{</span>
    <span class="hljs-comment" style="box-sizing: border-box; color: rgb(118, 131, 144);">// Compiler creates a private anonymous backing field for this property</span>
    <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">public</span> <span class="hljs-built_in" style="box-sizing: border-box; color: rgb(246, 157, 80);">string</span> Name { get; <span class="hljs-built_in" style="box-sizing: border-box; color: rgb(246, 157, 80);">set</span>; }
    <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">public</span> <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">int</span> Age { get; <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">private</span> <span class="hljs-built_in" style="box-sizing: border-box; color: rgb(246, 157, 80);">set</span>; } <span class="hljs-comment" style="box-sizing: border-box; color: rgb(118, 131, 144);">// Read-publicly, set-privately</span>

    <span class="hljs-function" style="box-sizing: border-box;"><span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">public</span> <span class="hljs-title" style="box-sizing: border-box; color: rgb(220, 189, 251);">SimpleExample</span><span class="hljs-params" style="box-sizing: border-box;">(<span class="hljs-built_in" style="box-sizing: border-box; color: rgb(246, 157, 80);">string</span> name, <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(244, 112, 103);">int</span> age)</span>
    </span>{
        Name = name;
        Age = age; <span class="hljs-comment" style="box-sizing: border-box; color: rgb(118, 131, 144);">// Can set Age only from within this class</span>
    }
}</code></pre></div><div _ngcontent-ng-c1521783250="" aria-hidden="true" class="ignore-when-copying ng-star-inserted" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; width: 0px; height: 0px; overflow: hidden;"></div><footer _ngcontent-ng-c1521783250="" class="gmat-body-medium ng-star-inserted" style="box-sizing: border-box; align-items: center; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(55, 57, 60); display: flex; justify-content: space-between; padding: 0px 16px 0px 2px; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; gap: 1em;"><div _ngcontent-ng-c1521783250="" class="actions" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; display: flex;"><button _ngcontent-ng-c1521783250="" mat-icon-button="" mattooltip="Copy to clipboard" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-mdc-tooltip-trigger mat-unthemed gmat-mdc-button" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" aria-describedby="cdk-describedby-message-ng-1-43" cdk-describedby-host="ng-1" style="box-sizing: border-box; user-select: none; display: inline-block; position: relative; border: none; outline: none; background-color: rgba(0, 0, 0, 0); fill: currentcolor; text-decoration: none; cursor: pointer; z-index: 0; overflow: visible; border-radius: 50%; flex-shrink: 0; text-align: center; width: 40px; height: 40px; padding: 8px; font-size: 0.875rem; color: rgb(168, 171, 180); -webkit-tap-highlight-color: rgba(0, 0, 0, 0); font-weight: 500; line-height: 20px; font-family: &quot;Google Sans&quot;, Roboto, Arial, sans-serif; letter-spacing: 0.0107143em; --mdc-icon-button-state-layer-size: 40px; --mat-icon-button-state-layer-size: 40px; text-transform: none; --mat-icon-button-icon-color: #e8eaed; --mat-icon-button-state-layer-color: #e8eaed; --mat-icon-button-ripple-color: rgba(232,234,237,0.1);"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple" style="box-sizing: border-box; display: flex; inset: 0px; position: absolute; pointer-events: none; border-radius: 50%;"></span><span _ngcontent-ng-c1521783250="" aria-hidden="true" class="material-symbols-outlined notranslate" style="box-sizing: border-box; font-family: &quot;Google Symbols&quot;; font-weight: normal; font-style: normal; font-size: 20px; line-height: 1; letter-spacing: normal; text-transform: none; display: inline-block; white-space: nowrap; overflow-wrap: normal; direction: ltr; font-feature-settings: &quot;liga&quot;; -webkit-font-smoothing: antialiased; font-variation-settings: &quot;FILL&quot; 0, &quot;wght&quot; 300, &quot;GRAD&quot; 0, &quot;opsz&quot; 30; margin-top: 2px;">content_copy</span><span class="mat-focus-indicator" style="box-sizing: border-box; position: absolute; display: flex; inset: 0px;"></span></button><button _ngcontent-ng-c1521783250="" mat-icon-button="" mattooltip="Download" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-mdc-tooltip-trigger mat-unthemed gmat-mdc-button" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" aria-describedby="cdk-describedby-message-ng-1-44" cdk-describedby-host="ng-1" style="box-sizing: border-box; user-select: none; display: inline-block; position: relative; border: none; outline: none; background-color: rgba(0, 0, 0, 0); fill: currentcolor; text-decoration: none; cursor: pointer; z-index: 0; overflow: visible; border-radius: 50%; flex-shrink: 0; text-align: center; width: 40px; height: 40px; padding: 8px; font-size: 0.875rem; color: rgb(168, 171, 180); -webkit-tap-highlight-color: rgba(0, 0, 0, 0); font-weight: 500; line-height: 20px; font-family: &quot;Google Sans&quot;, Roboto, Arial, sans-serif; letter-spacing: 0.0107143em; --mdc-icon-button-state-layer-size: 40px; --mat-icon-button-state-layer-size: 40px; text-transform: none; --mat-icon-button-icon-color: #e8eaed; --mat-icon-button-state-layer-color: #e8eaed; --mat-icon-button-ripple-color: rgba(232,234,237,0.1);"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple" style="box-sizing: border-box; display: flex; inset: 0px; position: absolute; pointer-events: none; border-radius: 50%;"></span><span _ngcontent-ng-c1521783250="" aria-hidden="true" class="material-symbols-outlined notranslate" style="box-sizing: border-box; font-family: &quot;Google Symbols&quot;; font-weight: normal; font-style: normal; font-size: 20px; line-height: 1; letter-spacing: normal; text-transform: none; display: inline-block; white-space: nowrap; overflow-wrap: normal; direction: ltr; font-feature-settings: &quot;liga&quot;; -webkit-font-smoothing: antialiased; font-variation-settings: &quot;FILL&quot; 0, &quot;wght&quot; 300, &quot;GRAD&quot; 0, &quot;opsz&quot; 30; margin-top: 2px;">download</span><span class="mat-focus-indicator" style="box-sizing: border-box; position: absolute; display: flex; inset: 0px;"></span></button></div><span _ngcontent-ng-c1521783250="" class="disclaimer" style="box-sizing: border-box; font-size: 0.7em; white-space: nowrap;">Use code<span> </span><a _ngcontent-ng-c1521783250="" href="https://support.google.com/legal/answer/13505487" target="_blank" style="box-sizing: border-box; color: rgb(135, 169, 255); font-weight: 500; text-decoration: none;">with caution</a>.</span><span _ngcontent-ng-c1521783250="" class="spacer" style="box-sizing: border-box; flex: 1 1 0%; width: 10px;"></span><span _ngcontent-ng-c1521783250="" class="language" style="box-sizing: border-box; font-size: 0.7em; max-width: 100%; overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">C#</span></footer><div _ngcontent-ng-c1521783250="" aria-hidden="true" class="ignore-when-copying ng-star-inserted" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; width: 0px; height: 0px; overflow: hidden;"></div></div></ms-code-block></ms-cmark-node></li></ms-cmark-node></ul></ms-cmark-node></li></ms-cmark-node></ol><p _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; line-height: 20px; margin-bottom: 18px; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; color: rgb(226, 226, 229); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(30, 30, 30); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><strong _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">Key Differences Summarized</span></ms-cmark-node></strong></ms-cmark-node></p><div _ngcontent-ng-c2459883256="" class="table-container ng-star-inserted" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; margin-bottom: 16px; max-width: 100%; overflow: auto hidden; color: rgb(226, 226, 229); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(30, 30, 30); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
Feature | Field | Property
-- | -- | --
Nature | Direct variable/memory location | Member providing controlled access (via methods)
Purpose | Internal state storage | Encapsulated access to state
Encapsulation | Usually private to achieve it | Is the mechanism for encapsulation
Logic | No logic on access | Can execute logic in get/set accessors
Access | Direct | Indirect (invokes get/set methods)
Syntax | type name; | type Name { get; set; } (or with logic blocks)
Use Case | Internal implementation detail | Public/protected interface of a class
Data Binding | Generally not supported (for public ones) | Widely supported by UI frameworks
Interfaces | Cannot be defined in interfaces | Can be defined in interfaces

</div><p _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; line-height: 20px; margin-bottom: 18px; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; color: rgb(226, 226, 229); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(30, 30, 30); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><strong _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">When to Use Which</span></ms-cmark-node></strong></ms-cmark-node></p><ul _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; padding-left: 24px; color: rgb(226, 226, 229); font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(30, 30, 30); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><li _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><p _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; line-height: 20px; margin-bottom: 3px; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; margin-top: 0px;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><strong _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">Use private fields:</span></ms-cmark-node></strong><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>To store the internal data of your class that should not be directly accessed from outside.</span></ms-cmark-node></p></ms-cmark-node></li><li _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><p _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; line-height: 20px; margin-bottom: 3px; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; margin-top: 0px;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><strong _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">Use public/protected properties:</span></ms-cmark-node></strong><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>To expose data to the outside world. Start with auto-implemented properties if no logic is needed initially. This provides flexibility to add validation, calculation, or notification logic later without breaking code that uses your class.</span></ms-cmark-node></p></ms-cmark-node></li><li _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; font-weight: 400; line-height: 20px; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><p _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; line-height: 20px; margin-bottom: 3px; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; margin-top: 0px;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><strong _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">Avoid public fields:</span></ms-cmark-node></strong><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>They violate the principle of encapsulation.</span></ms-cmark-node></p></ms-cmark-node></li></ms-cmark-node></ul><p _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box; font-size: 14px; line-height: 20px; margin-bottom: 0px; font-weight: 400; font-family: &quot;Google Sans Text&quot;, &quot;Helvetica Neue&quot;, sans-serif; letter-spacing: normal; color: rgb(226, 226, 229); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(30, 30, 30); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">In short:<span> </span></span><strong _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><ms-cmark-node _ngcontent-ng-c2459883256="" _nghost-ng-c2459883256="" style="box-sizing: border-box; display: contents;"><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;">Fields are for implementation, properties are for the public interface.</span></ms-cmark-node></strong><span _ngcontent-ng-c2459883256="" class="ng-star-inserted" style="box-sizing: border-box;"><span> </span>Use properties whenever you need to expose data from a class, even if it's just simple getting and setting for now.</span></ms-cmark-node></p><!--EndFragment-->
</body>
</html>

1.  **Concept:** OOP Principles
    *   **Question:** Which OOP principle allows a class to have multiple methods with the same name but different parameters?
    *   A) Encapsulation
    *   B) Inheritance
    *   C) Polymorphism (Method Overloading)
    *   D) Abstraction
    *   **Answer:** C) Polymorphism (Method Overloading)
    *   **Explanation:** Method overloading is a form of compile-time polymorphism where multiple methods can share the same name as long as their parameter lists differ (in type or number of arguments).

2.  **Concept:** Value vs. Reference Types
    *   **Question:** In C#, `struct` is a \_\_\_\_\_\_ type, and `class` is a \_\_\_\_\_\_ type.
    *   A) Reference, Value
    *   B) Value, Reference
    *   C) Primitive, Complex
    *   D) Static, Dynamic
    *   **Answer:** B) Value, Reference
    *   **Explanation:** `struct`s are value types stored directly on the stack (or inline in containing objects), while `class`es are reference types stored on the heap, with a reference pointer on the stack.

3.  **Concept:** LINQ
    *   **Question:** Which LINQ method is used to filter a sequence based on a predicate?
    *   A) `Select()`
    *   B) `Where()`
    *   C) `OrderBy()`
    *   D) `GroupBy()`
    *   **Answer:** B) `Where()`
    *   **Explanation:** `Where()` filters elements based on a given condition (predicate) returning `true` or `false`.

4.  **Concept:** Async/Await
    *   **Question:** What is the primary benefit of using `async` and `await` in C#?
    *   A) To make code run faster.
    *   B) To improve application responsiveness by preventing UI thread blocking.
    *   C) To simplify error handling.
    *   D) To reduce memory usage.
    *   **Answer:** B) To improve application responsiveness by preventing UI thread blocking.
    *   **Explanation:** `async/await` allows long-running operations (like I/O) to be performed without blocking the calling thread, crucial for responsive UIs and scalable server applications.

5.  **Concept:** Garbage Collection
    *   **Question:** Which of the following is true about the .NET Garbage Collector (GC)?
    *   A) It requires developers to explicitly deallocate memory.
    *   B) It automatically reclaims memory occupied by unreachable objects.
    *   C) It only runs when the application starts.
    *   D) It prevents all memory leaks.
    *   **Answer:** B) It automatically reclaims memory occupied by unreachable objects.
    *   **Explanation:** The GC is an automatic memory management system in .NET. While it helps prevent many common memory leaks, leaks can still occur (e.g., through static references or unmanaged resources).

6.  **Concept:** Dependency Injection (ASP.NET Core)
    *   **Question:** In ASP.NET Core, where are services typically registered for Dependency Injection?
    *   A) `appsettings.json`
    *   B) In the Controller constructor.
    *   C) In the `Program.cs` (or `Startup.cs` in older versions) `ConfigureServices` method.
    *   D) In the `.csproj` file.
    *   **Answer:** C) In the `Program.cs` (or `Startup.cs` in older versions) `ConfigureServices` method.
    *   **Explanation:** The `ConfigureServices` method is the designated place to register services (like repositories, custom services, etc.) with the built-in DI container.

#### B. Short Coding / Debugging Challenges

1.  **Task:** Write a LINQ query.
    *   **Scenario:** Given a `List<Product>` where `Product` has properties `Name` (string), `Category` (string), and `Price` (decimal).
    *   **Question:** Write a C# LINQ query to find the names of all products in the "Electronics" category, ordered by price descending.
    *   **Answer:**
        ```csharp
        var electronicProductNames = products
                                    .Where(p => p.Category == "Electronics")
                                    .OrderByDescending(p => p.Price)
                                    .Select(p => p.Name)
                                    .ToList(); // Or leave as IEnumerable<string>
        ```

2.  **Task:** Fix a common error.
    *   **Scenario:** You have the following code intended to modify a list while iterating:
        ```csharp
        List<string> items = new List<string> { "apple", "banana", "cherry", "date" };
        foreach (var item in items)
        {
            if (item.StartsWith("c"))
            {
                items.Remove(item); // Problematic line
            }
        }
        ```
    *   **Question:** What is the potential issue with this code, and how would you fix it?
    *   **Answer:**
        *   **Issue:** Modifying a collection (removing items) while iterating over it using `foreach` will throw an `InvalidOperationException` ("Collection was modified; enumeration operation may not execute.").
        *   **Fix:** Iterate backward using a `for` loop, or create a new list of items to remove and remove them after the loop, or use LINQ's `RemoveAll`.
        ```csharp
        // Fix using RemoveAll (often cleanest)
        items.RemoveAll(item => item.StartsWith("c"));

        // Fix using a for loop (iterating backward)
        for (int i = items.Count - 1; i >= 0; i--)
        {
            if (items[i].StartsWith("c"))
            {
                items.RemoveAt(i);
            }
        }
        ```

3.  **Task:** Implement an interface.
    *   **Scenario:** Given the interface:
        ```csharp
        public interface ICalculator
        {
            int Add(int a, int b);
        }
        ```
    *   **Question:** Implement a class `SimpleCalculator` that implements the `ICalculator` interface.
    *   **Answer:**
        ```csharp
        public class SimpleCalculator : ICalculator
        {
            public int Add(int a, int b)
            {
                return a + b;
            }
        }
        ```

---

### II. SQL Questions

#### A. Multiple Choice Questions (MCQs)

1.  **Concept:** Basic Querying
    *   **Question:** Which SQL clause is used to filter rows based on a specified condition?
    *   A) `SELECT`
    *   B) `FROM`
    *   C) `WHERE`
    *   D) `GROUP BY`
    *   **Answer:** C) `WHERE`
    *   **Explanation:** The `WHERE` clause filters records *before* any grouping occurs.

2.  **Concept:** Joins
    *   **Question:** Which type of JOIN returns all rows from the `Left` table, and the matched rows from the `Right` table? If there is no match, the result is `NULL` on the right side.
    *   A) `INNER JOIN`
    *   B) `LEFT JOIN` (or `LEFT OUTER JOIN`)
    *   C) `RIGHT JOIN` (or `RIGHT OUTER JOIN`)
    *   D) `FULL OUTER JOIN`
    *   **Answer:** B) `LEFT JOIN` (or `LEFT OUTER JOIN`)
    *   **Explanation:** This is the definition of a `LEFT JOIN`.

3.  **Concept:** Aggregation
    *   **Question:** Which SQL clause is used to filter groups based on a specified condition after a `GROUP BY` clause has been applied?
    *   A) `WHERE`
    *   B) `ORDER BY`
    *   C) `HAVING`
    *   D) `SELECT`
    *   **Answer:** C) `HAVING`
    *   **Explanation:** `WHERE` filters individual rows; `HAVING` filters groups created by `GROUP BY`.

4.  **Concept:** Indexing
    *   **Question:** What is the primary purpose of creating an index on a database table column?
    *   A) To enforce data uniqueness.
    *   B) To improve the speed of data retrieval operations (queries).
    *   C) To reduce the storage space required by the table.
    *   D) To ensure data integrity through constraints.
    *   **Answer:** B) To improve the speed of data retrieval operations (queries).
    *   **Explanation:** Indexes allow the database engine to find rows matching `WHERE` clauses and `JOIN` conditions more quickly, avoiding full table scans.

5.  **Concept:** Transactions
    *   **Question:** Which command is used to make all changes performed since the beginning of a transaction permanent in the database?
    *   A) `ROLLBACK`
    *   B) `BEGIN TRANSACTION`
    *   C) `SAVEPOINT`
    *   D) `COMMIT`
    *   **Answer:** D) `COMMIT`
    *   **Explanation:** `COMMIT` saves the changes, while `ROLLBACK` discards them.

6.  **Concept:** Normalization
    *   **Question:** Eliminating repeating groups by putting each set of related attributes into its own table with a primary key is a goal of which Normal Form?
    *   A) First Normal Form (1NF)
    *   B) Second Normal Form (2NF)
    *   C) Third Normal Form (3NF)
    *   D) Boyce-Codd Normal Form (BCNF)
    *   **Answer:** A) First Normal Form (1NF)
    *   **Explanation:** 1NF deals with ensuring atomicity of values and eliminating repeating groups.

#### B. SQL Coding Challenges

*   **Scenario:** Assume you have two tables:
    *   `Employees` (`EmployeeID` INT PRIMARY KEY, `Name` VARCHAR(100), `DepartmentID` INT, `Salary` DECIMAL)
    *   `Departments` (`DepartmentID` INT PRIMARY KEY, `DepartmentName` VARCHAR(100))

1.  **Task:** Write a query to retrieve employee names and their department names.
    *   **Answer:**
        ```sql
        SELECT
            e.Name,
            d.DepartmentName
        FROM
            Employees e
        INNER JOIN
            Departments d ON e.DepartmentID = d.DepartmentID;
        ```

2.  **Task:** Write a query to find the average salary for each department. Display the Department Name and the average salary.
    *   **Answer:**
        ```sql
        SELECT
            d.DepartmentName,
            AVG(e.Salary) AS AverageSalary
        FROM
            Employees e
        INNER JOIN
            Departments d ON e.DepartmentID = d.DepartmentID
        GROUP BY
            d.DepartmentName;
        ```

3.  **Task:** Write a query to find the names of employees who earn more than the average salary of all employees.
    *   **Answer (using a subquery):**
        ```sql
        SELECT
            Name
        FROM
            Employees
        WHERE
            Salary > (SELECT AVG(Salary) FROM Employees);
        ```

4.  **Task:** Write a query to find departments that have more than 10 employees. Display the Department Name and the count of employees.
    *   **Answer:**
        ```sql
        SELECT
            d.DepartmentName,
            COUNT(e.EmployeeID) AS EmployeeCount
        FROM
            Employees e
        INNER JOIN
            Departments d ON e.DepartmentID = d.DepartmentID
        GROUP BY
            d.DepartmentName
        HAVING
            COUNT(e.EmployeeID) > 10;
        ```

---

### III. Combined .NET (EF Core) + SQL Concepts

*   **Task:** Conceptual Question (EF Core)
    *   **Question:** When using Entity Framework Core, you write a LINQ query against a `DbSet<Customer>`. When is the actual SQL query typically generated and executed against the database?
    *   A) As soon as the `DbSet<Customer>` is accessed.
    *   B) When the LINQ query method (like `Where` or `Select`) is called.
    *   C) When a method that causes enumeration or materialization is called (e.g., `ToList()`, `FirstOrDefault()`, `foreach` loop).
    *   D) When `SaveChanges()` is called.
    *   **Answer:** C) When a method that causes enumeration or materialization is called (e.g., `ToList()`, `FirstOrDefault()`, `foreach` loop).
    *   **Explanation:** EF Core uses deferred execution. The LINQ query is built up, but the SQL is only generated and sent to the database when the results are actually needed (materialized). `SaveChanges()` executes `INSERT`, `UPDATE`, `DELETE` statements, not `SELECT` queries defined by LINQ.

---

### How to Prepare

1.  **Review Fundamentals:** Go over C# basics, OOP, .NET Core concepts (DI, middleware, configuration), `async`/`await`, and LINQ.
2.  **Master SQL:** Ensure you know `SELECT`, `INSERT`, `UPDATE`, `DELETE`, various `JOIN` types, `GROUP BY`, `HAVING`, subqueries, basic indexing, and transactions.
3.  **Practice Coding:** Solve coding problems on platforms like LeetCode, HackerRank, or Codewars, focusing on C#. Write SQL queries frequently.
4.  **Understand EF Core:** If the role involves it, know `DbContext`, `DbSet`, migrations, and how LINQ translates to SQL.
5.  **Time Management:** Glider tests are often timed, so practice answering quickly and accurately.
***
What is C-Sharp (C#)?

C# is a type-safe, managed and object oriented language, which is compiled by .Net framework for generating intermediate language (IL), its MicroSoft Technology.

Image 2:
Explain the features of C#?
Below are few of the features supported in C#

Constructors and Destructors
Properties
Passing Parameters
Arrays
Main
XML Documentation and
Indexes

Image 3:
What are the differences between static, public and void in C#?

Static classes/methods/variables are accessible throughout the application without creating instance. Compiler will store the method address as an entry point.
Public methods or variables are accessible throughout the application.
Void is used for the methods to indicate it will not return any value.

Image 4:
List the advantages of C#?
C# advantages -

Easy to learn
Object oriented
Component oriented
Part of .NET framework

Image 5:
What are IDE's provided by Microsoft for C# development?
These are the IDE's use for C# Code Development—

Visual Studio Express (VCE)
Visual Studio (VS)
Visual Web Developer

Image 6 & 7:
Which validator control you use if you need to make sure the values in two different controls matched?

Compare Validator control.

Image 8:
Can we have only "try" block without "catch" block in C#?

Yes, we can have only try block without catch block but we have to have finally block.

Image 9:
List out any 2 different types of errors in C#?
Here are the 2 errors in C# -

Compile Time Error
Run Time Error

Image 10:
Tell me the difference between "out" and "ref" parameters in C#?

"out" parameter can be passed to a method and it need not be initialized where as "ref" parameter has to be initialized before it is used.

Image 11:
Explain Jagged Arrays in C#?

If the elements of an array is an array then it's called as jagged array. The elements can be of different sizes and dimensions.

Image 12:
Is Possible use "this" inside a static method in C#?

No. We can't use "this" in static method.

Image 13:
What are reference types in C#?
Here are the list of reference types in C# -

class
string
interface
object

Image 14:
Can we override private virtual method in C#?

No. We can't override private virtual methods as it is not accessible outside the class.
Image 1:
What is ViewState?

ViewState is used to retain the state of server-side objects between page post backs.

Image 2:
Where the viewstate is stored after the page postback done?

ViewState is stored in a hidden field on the page at client side. ViewState is transported to the client and back to the server, and is not stored on the server or any other external source.

Image 3:
How long the items in ViewState exists?

They exist for the current page life time.

Image 4:
Explain the types of comments in C#?
Here are the types of comments in C#

Single Line Comment Eg : //
Multiline Comments Eg: /* */
XML Comments Eg : ///

Image 5:
Explain sealed class in C#?

Sealed class is used to prevent the class from being inherited from other classes. So "sealed" modifier also can be used with methods to avoid the methods to override in the child classes.

Image 6:
Explain the differences between Array and ArrayList in C#?

Array stores the values or elements of same data type but arraylist stores values of different datatypes.
Arrays will use the fixed length but arraylist does not uses fixed length like array.

Image 7:
Why to use "using" in C#?

"Using" statement calls – "dispose" method internally, whenever any exception occurred in any method call and in "Using" statement objects are read only and cannot be re-assignable or modifiable.

Image 8:
Explain namespaces in C#?

Namespaces are containers for the classes. We will use namespaces for grouping the related classes in C#. "Using" keyword can be used for using the namespace in other namespace.

Image 9:
What is .Net Framework ?

The .NET framework is a programming framework from Microsoft. Developers can use .Net Framework to develop applications, install and run the application on Windows operating systems.

Image 10:
What is Common Language Runtime (CLR) ?

Common Language Runtime or CLR is the run-time execution environment of .Net Framework. Converting MS-IL into platform or OS specific code is done by the CLR.

Image 11:
What is Common Type System (CTS) ?

.Net uses Common Type System (CTS) for Language Interoperability. CTS defines the predefined data types that are available in IL, so that all languages that target the .NET framework will produce the compiled code that is ultimately based on these types. CTS ensures that a data type defined in a VB.net will be understood by C#. For example, VB.Net uses "Integer" to define the data type Integer. C# uses "int" to define the data type Integer. When VB.Net code is compiled, it will convert the Integer to Int32. Since C# refers Int to Int32, VB.Net code will be understood by C#.

Image 12:
What is Garbage Collector ?

Garbage Collector is used in dot net Framework for memory management. While running an application, applications make a request for memory for its internal use. Framework allocates memory from the heap. Once the process is completed, allocated memory needs to be reclaimed for future use. The process of reclaiming unused memory is taken care by the Garbage Collector.

Image 13:
What's the use of Response.Output.Write()?

We can write formatted output using Response.Output.Write().

Image 14:
In which event of page cycle is the ViewState available?

After the Init() and before the Page_Load().

Image 15:
What is the difference between Server.Transfer and Response.Redirect?

In Server.Transfer page processing transfers from one page to the other page without making a round-trip back to the client's browser. This provides a faster response with a little less overhead on the server. The clients url history list current url Server does not update in case of Server.Transfer.
Response.Redirect is used to redirect the user's browser to another page or site. It performs trip back to the client where the client's browser is redirected to the new page. The user's browser history is updated to reflect the new address.

Image 16:
which base class all Web Forms are inherited?

Page class.

Image 17:
Explain ADO.NET?

ADO.net Stands for Microsoft ActiveX Data Object. Ado.net is a database technology which we can think like a set of classes that can be used to interact with the data sources like databases and XML files.
Asp.net application, windows application, console application are the few types of .net applications that use ADO.NET to connect with the databases to execute commands and retrieve data vice-versa.

Image 18:
What are the key features of ADO.NET?

Disconnected Data Architecture.
Data cached in DataSet.
Scalability
Data transfer in XML Format.
Strongly typed language.

Image 19:
Why it is important to Connection close an ADO.NET in application?

Connections need to be closed properly because it affects the scalability and reliability of the applications.
For open connections it is always vulnerable to attack, so to be short, 'Open connections as late as possible and close it as early as possible'. We can 'Close' the connections by 'final' block or 'using' the USING statement.

Image 20:
What are the different validators in ASP.NET?

Required field Validator
Range Validator
Custom Validator
Compare Validator
Regular expression Validator
Summary Validator

How Many Session state management options available in ASP.NET?

State Management in ASP.NET
- A new instance of the Web page class is created each time the page is posted to the server.

- In traditional Web programming, all information that is associated with the page, along with the controls on the page, would be lost with each roundtrip.

- The Microsoft ASP.NET framework includes several options to help you preserve data on both a per-page basis and an application-wide basis. ...
Image 2:
These options can be broadly divided into the following two categories:

- Client-Side State Management Options
- Server-Side State Management Options

Client-Side State Management
- Client-based options involve storing information either in the page or on the client computer.

Some client-based state management options are:
- Hidden fields
- View state
- Cookies
- Query strings
Image 3:
Server-Side State Management
- There are situations where you need to store the state information on the server side.

- Server-side state management enables you to manage application-related and session-related information on the server.

- ASP.NET provides the following options to manage state at the server side:
- Application state
- Session state
Image 4:
What is View State?
- View State is the method to preserve the Value of the Page and Controls between round trips. It is a Page-Level State Management technique. View State is turned on by default and normally serializes the data in every control on the page regardless of whether it is actually used during a post-back.

- A web application is stateless. That means that a new instance of a page is created every time when we make a request to the server to get the page and after the round trip our page has been lost immediately
Image 5:
What are the main features of view state?

- Features of View State
- Stores the value of Pages and Control Properties defined in the page.
- Retains the value of the Control after post-back without using a session.
- Creates a custom View State Provider that lets you store View State Information in a SQL Server Database or in another data store.
Image 6:
Explain the advantages of view state?

Advantages of View State
Easy to Implement.
No server resources are required: The View State is contained in a structure within the page load.
Enhanced security features: It can be encoded and compressed or Unicode implementation.
Image 7:
What is caching in ASP.NET?

- Caching is one of the most interesting concept and operation in ASP.NET. If you can handle it, you can run any web application by applying the caching concept depending on the requirements.

Caching is for providing solutions or the results to the users depending on their request, admin needs to recreate the pages often depending on user requests...STOP!!! "A cache simply stores the output generated by a page in the memory and this saved output (cache) will serve us (users) in the future.".
- Page caching
- Fragment caching
- Data Caching
Image 8:
What is MVC?

- Model-View-Controller (MVC) is a pattern to separate an application into the following three main components:
- Model
- View
- Controller
Image 9:
- The ASP.NET MVC framework provides an alternative to the ASP.NET Web Forms pattern for creating web applications.
- The ASP.NET MVC Framework is a lightweight, highly testable presentation framework that (as with Web Forms-based applications) is integrated with existing ASP.NET features, such as master pages and membership-based authentications.
- The MVC framework is defined in the System.Web.Mvc assembly. It provides full control over HTML, JavaScript and CSS. It's the better as well as a recommended approach for large-scale applications where various teams are working together.
Image 10:
What are the approaches where we can populate a Dataset?

We can populate the Dataset using different the approaches mentioned below:
- Using DataAdapter objects and 'fill' method.
- Programmatically creating Datatable, Datarow, and Data column objects.
- Data from Xml Documents.
- Merging with another Dataset.
Image 11:
What is DataAdapter?

- DataAdapter helps in linking the database and connection object. DataAdapter provides the communication between Dataset and data sources.
- Data moves 'in and out' of the Dataset through DataAdapter.
- Properties of DataAdapter that allow the user to control the database are:
- Select Command
- Update Command
- Insert Command
- Delete Command
Image 12:
What are DataReaders?

- DataReader object is 'stream-based', 'read-only' and 'forward-only', which provides a connection based data access from a database. This contains a 'Read ()' method that retrieves the data stored in a data source.
- A Connection Object has only one DataReader at a time. 'Read ()' method retrieves only one row at a time. That is data need not be completely read into the application before it is processed.
Image 13:
Explain "static" keyword in C#?

- "Static" keyword can be used for declaring a static member. If the class is made static then all the members of the class are also made static. If the variable is made static then it will have a single instance and the value change is updated in this instance.
Image 14:
What are Cookies in ASP.NET?

- Cookies are a State Management Technique that can store the values of control after a post-back. Cookies can store user-specific Information on the client's machine like when the user last visited your site. Cookies are also known by many names, such as HTTP Cookies, Browser Cookies, Web Cookies, Session Cookies and so on. Basically cookies are a small text file sent by the web server and saved by the Web Browser on the client's machine.
Image 15:
- List of properties containing the HttpCookies Class:
- Domain: Using these properties we can set the domain of the cookie.
- Expires: This property sets the Expiration time of the cookies.
- HasKeys: If the cookies have a subkey then it returns True.
- Name: Contains the name of the Key.
- Path: Contains the Virtual Path to be submitted with the Cookies.
- Secured: If the cookies are to be passed in a secure connection then it only returns True.
- Value: Contains the value of the cookies.
Image 16:
- Limitation of the Cookies
- The size of cookies is limited to 4096 bytes.
- A total of 20 cookies can be used in a single website.
Image 17:
Tell the difference between "dispose" and "finalize" variables in C#?

- Dispose - This method uses interface — "IDisposable" interface and it will free up both managed and unmanaged codes like — database connection, files etc.
- Finalize - This method is called internally unlike Dispose method which is called explicitly. It is called by garbage collector sand can't be called from the code.
Image 18:
How the exception handling is done in C#?

- In C# there is a "try – catch - finally" block to handle the error.
Image 19:
List the events in page life cycle.

- 1) Page_PreInit
2) Page_Init
3) Page_InitComplete
4) Page_PreLoad
5) Page_Load
6) Page_LoadComplete
7) Page_PreRender
8) Render
Image 20:
Can we have a web application running without web.Config file?

Image 1: What is tracing in .NET?
What is tracing in .NET?
Tracing will help to see the information of issues at the runtime of the application. By default Tracing is disabled.
Tracing has the following important features:
We can see the execution path of the page and application using the debug statement.
We can access and manipulate trace messages programmatically.
We can see the most recent tracing of the data.
Tracing can be done with the following 2 types.
Image 2: What are the major events in global.aspx?
What are the major events in global.aspx?
The Global.asax file, which is derived from the HttpApplication class, maintains a pool of HttpApplication objects, and assigns them to applications as needed. The Global.asax file contains the following events:
Application_Init
Application_Disposed
Application_Error
Application_Start
Application_End
Application_BeginReques
Image 3: What is Databinding?
What is Databinding?
Databinding is the process of binding the data with graphical elements (controls in a window form). After binding the data in a window form, you can navigate through the records with the help of the Binding Navigator Control.
One of the advantages of data binding is, the user does not need to write the codes explicitly, for establishing the connections and creating a data set, this feature will write the necessary ADO.NET code for the user.
Image 4: (Continuation of Tracing types)
Page Level: When the trace output is displayed on the page and for the page-level tracing we need to set the property of tracing at the page level.
<%@ Page Trace="true" Language="C#" %>
Use code [with caution](https://support.google.com/legal/answer/13505487).
Application: Level: In Application-Level tracing the information is stored for each request of the application. The default number of requests to store is 10. But if you want to increase the number of requests and discard the older request and display a recent request then you need to set the property in the web.config file.
<trace enabled="true"/>
Use code with caution.
Xml
Image 5: What is the authentication and authorization in ASP.NET?
What is the authentication and authorization in ASP.NET?
Authentication: Prove genuineness
Authorization: process of granting approval or permission on resources.
In ASP.NET authentication means to identify the user or in other words its nothing but to validate that he exists in your database and he is the proper user.
Authorization means does he have access to a particular resource on the IIS website. A resource can be an ASP.NET web page, media files (MP4, GIF, JPEG etc), compressed file (ZIP, RAR) etc.
Image 6: What are the types of Databinding?
What are the types of Databinding?
This classification is based on the number of bound values that can be displayed through a control of the window form.
Two types of Databinding
Simple Data Binding
Complex Data Binding
Simple Data Binding: It is the process of binding a control to a single data element.
For Example: Binding a textbox or label with a single value.
Complex Data Binding: It is the process of binding a component to display one data element or multiple data elements.
For Example: GridView or Listbox control binding one data element or more than one records in a table.

Image 1: What is tracing in .NET?
What is tracing in .NET?
Tracing will help to see the information of issues at the runtime of the application. By default Tracing is disabled.
Tracing has the following important features:
We can see the execution path of the page and application using the debug statement.
We can access and manipulate trace messages programmatically.
We can see the most recent tracing of the data.
Tracing can be done with the following 2 types.
Image 2: What are the major events in global.aspx?
What are the major events in global.aspx?
The Global.asax file, which is derived from the HttpApplication class, maintains a pool of HttpApplication objects, and assigns them to applications as needed. The Global.asax file contains the following events:
Application_Init
Application_Disposed
Application_Error
Application_Start
Application_End
Application_BeginReques
Image 3: What is Databinding?
What is Databinding?
Databinding is the process of binding the data with graphical elements (controls in a window form). After binding the data in a window form, you can navigate through the records with the help of the Binding Navigator Control.
One of the advantages of data binding is, the user does not need to write the codes explicitly, for establishing the connections and creating a data set, this feature will write the necessary ADO.NET code for the user.
Image 4: (Continuation of Tracing types)
Page Level: When the trace output is displayed on the page and for the page-level tracing we need to set the property of tracing at the page level.
<%@ Page Trace="true" Language="C#" %>
Use code [with caution](https://support.google.com/legal/answer/13505487).
Application: Level: In Application-Level tracing the information is stored for each request of the application. The default number of requests to store is 10. But if you want to increase the number of requests and discard the older request and display a recent request then you need to set the property in the web.config file.
<trace enabled="true"/>
Use code with caution.
Xml
Image 5: What is the authentication and authorization in ASP.NET?
What is the authentication and authorization in ASP.NET?
Authentication: Prove genuineness
Authorization: process of granting approval or permission on resources.
In ASP.NET authentication means to identify the user or in other words its nothing but to validate that he exists in your database and he is the proper user.
Authorization means does he have access to a particular resource on the IIS website. A resource can be an ASP.NET web page, media files (MP4, GIF, JPEG etc), compressed file (ZIP, RAR) etc.
Image 6: What are the types of Databinding?
What are the types of Databinding?
This classification is based on the number of bound values that can be displayed through a control of the window form.
Two types of Databinding
Simple Data Binding
Complex Data Binding
Simple Data Binding: It is the process of binding a control to a single data element.
For Example: Binding a textbox or label with a single value.
Complex Data Binding: It is the process of binding a component to display one data element or multiple data elements.
For Example: GridView or Listbox control binding one data element or more than one records in a table.
***
## Understanding IKM Assessments

IKM assessments are typically used for skills evaluation and are known for:

*   **Adaptive Testing:** Question difficulty adjusts based on your answers.
*   **Multiple Choice Format:** Questions usually offer several choices.
*   **"I Don't Know" Option:** Often included and scored differently than incorrect answers (generally better than guessing).
*   **Timed:** Assessments have a set time limit.
*   **Comprehensive Coverage:** Aim to cover a breadth of topics within the specified domain.

## Key Topic Areas (ASP.NET 4.0 & C# Focus)

Given the version **ASP.NET 4.0**, the assessment will likely heavily emphasize **ASP.NET Web Forms**.

### 1. ASP.NET Fundamentals (Core Concepts)

*   **Page Life Cycle:** Understand events like `Init`, `Load`, `PreRender`, `Render`, `Unload`, etc., and their order.
*   **Application Life Cycle:** Know `Application_Start`, `Application_End`, `Session_Start`, `Session_End` in `Global.asax`.
*   **HTTP Request/Response:** Basic understanding of the request/response pipeline, `Request` and `Response` objects.
*   **`web.config` File:** Configuration for application settings, connection strings, authentication, authorization, compilation options, custom errors, etc.
*   **IIS Interaction:** Basic knowledge of how ASP.NET runs within IIS (Application Pools, Handlers, Modules).

### 2. ASP.NET Web Forms

*   **Server Controls:**
    *   **Standard Controls:** `TextBox`, `Button`, `Label`, `DropDownList`, `CheckBox`, `RadioButton` - Properties & Events.
    *   **Validation Controls:** `RequiredFieldValidator`, `CompareValidator`, `RangeValidator`, `RegularExpressionValidator`, `CustomValidator`, `ValidationSummary` - Client-side vs. Server-side validation.
    *   **Data Controls:** `GridView`, `DetailsView`, `FormView`, `ListView`, `Repeater` - Data binding, templates, common events (`RowDataBound`, Sorting, Paging), customization.
    *   **Navigation Controls:** `Menu`, `SiteMapPath`, `TreeView` - Usage with Site Maps.
    *   **Login Controls:** `Login`, `LoginView`, `LoginStatus`, `LoginName`, `PasswordRecovery`, `CreateUserWizard`.
*   **ViewState:** How it works, storage mechanism, performance impact, disabling ViewState.
*   **Control State:** Differences compared to ViewState.
*   **Master Pages:** Creating layouts (`.master`), `ContentPlaceHolder`, accessing master page from content pages.
*   **User Controls (`.ascx`):** Building reusable UI components, properties, events.
*   **Themes and Skins:** Applying consistent styling.
*   **Event Handling:** Server-side events, PostBacks, checking `IsPostBack`.

### 3. State Management

*   **Client-Side:** ViewState, Hidden Fields, Cookies, Query Strings.
*   **Server-Side:**
    *   **Session State:** `InProc`, `StateServer`, `SQLServer` modes (pros/cons).
    *   **Application State:** Global state.
    *   **Caching:** Using the `Cache` object.
*   *Understand scope, lifetime, performance implications of each method.*

### 4. Data Access

*   **ADO.NET Core:** `SqlConnection`, `SqlCommand`, `SqlDataReader`, `DataSet`, `DataTable`, `DataAdapter`. Connection Pooling.
*   **DataSource Controls:** `SqlDataSource`, `ObjectDataSource`, `LinqDataSource` - Declarative data binding.
*   **LINQ:** Language Integrated Query (especially LINQ to SQL or early Entity Framework if used with .NET 4.0). Query/Method syntax, deferred execution.
*   **Data Binding Concepts:** Simple and complex data binding to controls.

### 5. C# Language Features (Relevant to .NET 4.0)

*   **Fundamentals:** Data types, operators, control flow (`if`, `switch`, `for`, `while`, `foreach`).
*   **Object-Oriented Programming (OOP):** Classes, Structs, Inheritance, Polymorphism, Encapsulation, Interfaces, Abstract Classes.
*   **Core Elements:** Properties, Methods, Events, Delegates.
*   **Exception Handling:** `try-catch-finally`, custom exceptions.
*   **Generics:** Collections (`List<T>`, `Dictionary<TKey, TValue>`), generic methods/classes.
*   **Collections:** Various collection types and their use cases.
*   **LINQ to Objects.**
*   **Nullable Types.**
*   **Extension Methods.**
*   **(Maybe) Task Parallel Library (TPL):** Basic concepts (introduced in .NET 4.0).

### 6. Security

*   **Forms Authentication:** Configuration (`web.config`), `FormsAuthentication` class, cookies.
*   **Membership Provider:** Using built-in providers.
*   **Role Management:** Assigning and checking user roles.
*   **Authorization:** Using `<authorization>` rules in `web.config` (`allow`/`deny`).
*   **Basic Awareness:** Concepts like Cross-Site Scripting (XSS), SQL Injection prevention (e.g., parameterized queries).

### 7. ASP.NET AJAX

*   **`ScriptManager` / `ScriptManagerProxy`:** Role and usage.
*   **`UpdatePanel`:** Partial page rendering, triggers, limitations.
*   **(Maybe) Calling Web Services / Page Methods from client script.**

### 8. Web Services (Less Likely Deep Dive)

*   **ASMX Web Services:** Creating/consuming basic SOAP services.
*   **(Maybe) Basic WCF Concepts.**

### 9. ASP.NET MVC (Possible, but Secondary for "4.0")

*   If included, expect basics of MVC 2/3: Controllers, Actions, Views (ASPX/Razor), Model Binding, Routing, HTML Helpers. *Verify if MVC is explicitly mentioned for the assessment.*

## How to Prepare

1.  **Review Core Concepts:** Focus on Page Life Cycle, State Management, and `web.config`.
2.  **Master Web Forms:** Deep dive into Server Controls (especially Data Controls), Master Pages, User Controls, and Validation.
3.  **Solidify C#:** Practice OOP, LINQ, Generics, and Exception Handling.
4.  **Understand Data Access:** Know ADO.NET basics and how data controls connect to data.
5.  **Consult 4.0 Resources:** Look for tutorials/documentation specific to ASP.NET 4.0.
6.  **Practice Coding:** Build small Web Forms examples focusing on different features.
7.  **Know the IKM Format:** Remember it's adaptive and timed. Use the "Don't Know" option judiciously (better than guessing wrongly).
***
Key Topics to Review
ASP.NET Web Forms:

Page lifecycle
ViewState
Postback and event handling
Master pages and user controls
C# Fundamentals:

Object-oriented programming concepts (inheritance, polymorphism, encapsulation)
Exception handling
Delegates and events
LINQ (Language Integrated Query)
Data Access:

ADO.NET
Entity Framework
Connection strings
CRUD operations
State Management:

Session state
Application state
Cookies
Query strings
Security:

Authentication and authorization
Forms authentication
Role-based security
Web Services:

ASMX web services
WCF (Windows Communication Foundation)
RESTful services
Configuration and Deployment:

Web.config file
IIS (Internet Information Services) settings
Deployment strategies
Tips for the Assessment
Practice Coding: Write small programs to reinforce your understanding of key concepts.
Mock Tests: Take practice tests to familiarize yourself with the format and types of questions.
Review Documentation: Go through the official Microsoft documentation for ASP.NET 4.0 and C#.
Understand the Basics: Make sure you have a solid grasp of fundamental concepts before diving into more complex topics.
Sample Questions
What is the difference between Server.Transfer and Response.Redirect in ASP.NET?

Server.Transfer transfers the request to another page on the server without making a round-trip back to the client's browser. Response.Redirect sends a command to the browser to request a different page.
How do you handle exceptions in C#?

Use try-catch blocks to handle exceptions. Optionally, a finally block can be used to execute code regardless of whether an exception is thrown.
Explain the purpose of the ViewState in ASP.NET.

ViewState is used to preserve the state of controls between postbacks. It is stored in a hidden field on the page.
Good luck with your assessment! If you need more specific help or have any questions, feel free to ask.
***
# Interview Questions and Answers: Senior .NET Developer (React, Azure)

**Target Experience:** 6+ years .NET/C#, React, Azure, SQL Server, Security, SDLC, Agile.

---
***
    using System;
    using System.Threading.Tasks;

    class Program
    {
        static async Task Main(string[] args)
        {
            var task1 = DoWorkAsync("A", 2000);
            var task2 = DoWorkAsync("B", 1000);
            var task3 = DoWorkAsync("C", 3000);

            // Run all tasks concurrently
            var results = await Task.WhenAll(task1, task2, task3);

            Console.WriteLine("All tasks completed:");
            foreach (var result in results)
           {
                Console.WriteLine(result);
            }
        }

        static async Task<string> DoWorkAsync(string name, int delayMs)
        {
            await Task.Delay(delayMs);
            Console.WriteLine($"Task {name} done after {delayMs}ms");
            return $"Result from task {name}";
        }
    }
***

## 1. Introduction & General Experience

**Q1: Can you walk me through your resume, highlighting your experience with Microsoft web technologies (C#, ASP.NET), React, Azure services, and SQL Server over the last 6+ years?**

*   **A (Ideal Candidate):** "Certainly. For the past [Number] years at [Company/Companies], I've primarily worked on enterprise-level web applications using the .NET stack. My core language is C#. I started with ASP.NET MVC and Web Forms, moving more recently to ASP.NET Core Web API for backend services. On the frontend, I initially used jQuery and vanilla JavaScript, but for the last [Number] years, I've been heavily involved in developing user interfaces with React, managing state with [Context API/Redux/Zustand] and interacting with backend APIs. In terms of Azure, I have hands-on experience building and deploying solutions using Azure Functions for serverless compute, Logic Apps for workflow automation, Service Bus for messaging, and storing data in both Azure SQL and Cosmos DB. I've also utilized Azure Storage (Blobs, Queues) and managed deployments and CI/CD pipelines through Azure DevOps. My SQL Server experience includes designing schemas, writing complex stored procedures, performance tuning, and debugging. I'm comfortable working within Agile teams and contributing throughout the software development lifecycle."
    *   *(Interviewer Follow-up: Probe specific projects mentioned, technologies used, and the candidate's role).*

---

## 2. .NET & C# Core Concepts

**Q2: Can you explain the difference between `async`/`await` in C# and how it improves application performance, especially in web applications?**

*   **A:** `async` and `await` are keywords used for asynchronous programming. `async` marks a method as capable of containing `await` expressions. `await` pauses the execution of the `async` method until the awaited task completes, but crucially, *it yields the thread back to the thread pool* instead of blocking it. In web applications (like ASP.NET Core), this is vital because it frees up request-handling threads to serve other incoming requests while waiting for I/O operations (like database calls or external API requests) to complete. This improves scalability and responsiveness by making better use of server resources and preventing thread pool starvation.

**Q3: Describe Dependency Injection (DI) in ASP.NET Core. What are the different service lifetimes (Singleton, Scoped, Transient) and when would you use each?**

*   **A:** DI is a design pattern where objects receive their dependencies from an external source (the DI container) rather than creating them internally. ASP.NET Core has built-in support for DI.
    *   **Singleton:** A single instance is created for the lifetime of the application. Used for services that are stateless or manage shared state carefully (e.g., logging configuration, caching services).
    *   **Scoped:** One instance is created per client request (scope). Useful for services that need to maintain state within a single request, like a database context (`DbContext`) or a unit of work.
    *   **Transient:** A new instance is created every time the service is requested. Used for lightweight, stateless services where no shared state is needed across different parts of a request or between requests.

---

## 3. Web Technologies (ASP.NET, React, JS, HTML)

**Q4: How do you typically handle state management in your React applications? Can you compare different approaches like Context API, Redux, or Zustand?**

*   **A:** State management is crucial in React. For simple component-level state, `useState` and `useReducer` hooks are often sufficient. For sharing state across multiple components:
    *   **Context API:** Built into React, good for passing data down the component tree without prop drilling, suitable for low-frequency updates or global state like themes or user authentication status. Can become complex to manage for large amounts of frequently changing state.
    *   **Redux:** A predictable state container, excellent for complex applications with large amounts of shared, frequently updated state. It enforces a strict unidirectional data flow (actions, reducers, store). Has more boilerplate but offers powerful developer tools and middleware capabilities.
    *   **Zustand/Jotai/Recoil:** Lighter-weight state management libraries, often leveraging hooks. They aim to provide global state management with less boilerplate than Redux, sometimes offering simpler APIs or different approaches to state atomization. The choice depends on the complexity of the application state and team preference. I've primarily used [mention specific library] on recent projects for [reason].

**Q5: Describe the purpose of middleware in ASP.NET Core. Can you give an example of custom middleware you might write?**

*   **A:** Middleware components form a pipeline that handles requests and responses in ASP.NET Core. Each component can perform actions before or after invoking the next component in the pipeline. Examples of built-in middleware include authentication, routing, static file serving, and CORS. An example of custom middleware could be:
    *   **Custom Logging:** Log details about every incoming request (path, method, headers, timing) and the corresponding response.
    *   **Exception Handling:** A global exception handler that catches unhandled exceptions, logs them, and returns a standardized error response to the client.
    *   **Tenant Identification:** Middleware that inspects the request (e.g., hostname, header) to identify the tenant in a multi-tenant application and sets the tenant context for the rest of the request pipeline.

**Q6: What are some key differences between WCF/ASMX web services and modern ASP.NET Core Web APIs (RESTful services)? When might you encounter WCF/ASMX today?**

*   **A:**
    *   **Protocol/Format:** WCF/ASMX often relied heavily on SOAP and XML over HTTP/TCP/NamedPipes, while ASP.NET Core Web API primarily uses HTTP(S) with JSON (though XML is supported) following REST principles.
    *   **Hosting:** WCF/ASMX were traditionally hosted in IIS. ASP.NET Core is cross-platform and self-hostable (Kestrel) or can be hosted in IIS, Docker, etc.
    *   **Design Philosophy:** Web API is generally lighter weight, more aligned with web standards (HTTP verbs, status codes), and better suited for modern web/mobile clients. WCF was more feature-rich for enterprise scenarios (various bindings, security models, transaction support).
    *   **Encountering Today:** You might encounter WCF/ASMX in legacy enterprise systems that haven't been modernized or when integrating with older third-party services that only expose SOAP endpoints.

---

## 4. Azure Platform

**Q7: Describe a scenario where you would choose Azure Functions over Logic Apps, and vice-versa.**

*   **A:**
    *   **Choose Azure Functions:** When you need more control over the execution environment, complex custom code logic, specific library dependencies, computationally intensive tasks, or want to write code in languages not fully supported by Logic Apps connectors. Ideal for event-driven compute, microservices backends, or scheduled tasks requiring custom code execution. (Code-first approach).
    *   **Choose Logic Apps:** When you need to orchestrate workflows involving multiple services (Azure or third-party) with minimal code, leveraging pre-built connectors. Ideal for integration scenarios, business process automation, and tasks where the visual designer and connector ecosystem speed up development significantly. (Configuration-first/Low-code approach). They can call Azure Functions for custom code execution steps within the workflow.

**Q8: How have you used Azure Service Bus? What are the differences between Queues and Topics?**

*   **A:** I've used Azure Service Bus for reliable asynchronous communication between different microservices or application components. It helps decouple systems, improve resilience (if a receiver is down, messages wait), and handle load leveling.
    *   **Queues:** Offer point-to-point communication. A message is sent to the queue, and *one* competing receiver processes it. Used for decoupling tasks, like sending an email notification request where only one service needs to handle it.
    *   **Topics (with Subscriptions):** Implement a publish/subscribe pattern. A message is sent to a topic, and *multiple* subscribers (each with its own subscription/filter rules) can receive a copy of the message independently. Used when multiple downstream systems need to react to the same event (e.g., an "Order Created" event might trigger inventory updates, notifications, and reporting).

**Q9: Describe your experience with Azure DevOps. What features have you used most frequently?**

*   **A:** I've used Azure DevOps extensively. My primary usage involves:
    *   **Azure Repos:** Managing Git repositories for source control, including branching strategies (like GitFlow or GitHub Flow) and pull requests for code reviews.
    *   **Azure Pipelines:** Setting up CI/CD (Continuous Integration/Continuous Deployment) pipelines using YAML or the classic editor. This includes building the .NET Core/React code, running unit/integration tests, and deploying applications to Azure App Service, Azure Functions, or Azure Kubernetes Service.
    *   **Azure Boards:** Tracking work items (User Stories, Bugs, Tasks) as part of an Agile process (Scrum/Kanban), managing sprints, and visualizing progress.
    *   *(Optional: Azure Artifacts for package management, Azure Test Plans for manual test case management).*

**Q10: When would you choose Azure SQL Database versus Cosmos DB for storing application data?**

*   **A:**
    *   **Choose Azure SQL Database:** For relational data with well-defined schemas, requirements for ACID transactions, complex queries involving joins, and when leveraging existing SQL expertise is beneficial. Ideal for traditional OLTP applications, financial systems, inventory management where data consistency and relationships are paramount.
    *   **Choose Cosmos DB:** For NoSQL data (document, key-value, graph, column-family), applications requiring massive scale (global distribution, high throughput, low latency), flexible or evolving schemas, and high availability. Ideal for user profiles, product catalogs, IoT data, gaming leaderboards, scenarios where schema flexibility and horizontal scalability are key drivers. Consider the query patterns and partitioning strategy carefully.

---

## 5. Database (SQL Server, Stored Procedures, Cosmos DB)

**Q11: You encounter a slow-running stored procedure in SQL Server. What steps would you take to diagnose and optimize it?**

*   **A:**
    1.  **Gather Information:** Understand how the SP is used, what parameters cause slowness, and the expected vs. actual performance.
    2.  **Execution Plan Analysis:** Run the SP with `SET STATISTICS IO ON`, `SET STATISTICS TIME ON`, and examine the Actual Execution Plan in SSMS. Look for costly operators (table scans, key lookups, large sorts, hash joins), missing indexes, implicit conversions, and high I/O or CPU usage.
    3.  **Index Optimization:** Check if appropriate indexes exist for the queried columns (especially in WHERE clauses and JOIN conditions). Consider adding missing indexes, updating existing ones, or removing unused ones. Check for index fragmentation.
    4.  **Query Refactoring:** Rewrite parts of the query if needed. Break down complex logic, avoid `SELECT *`, use `NOLOCK` cautiously if appropriate, ensure SARGable predicates (search argument-able, allowing index usage).
    5.  **Parameter Sniffing:** Check if parameter sniffing is causing issues (plan optimized for one parameter value performs poorly for others). Solutions include `OPTION (RECOMPILE)`, `OPTIMIZE FOR`, using local variables, or Query Store hints.
    6.  **Update Statistics:** Ensure statistics are up-to-date so the query optimizer has accurate information.
    7.  **Server Resources:** Check if the server itself is under pressure (CPU, Memory, I/O).
    8.  **Isolate & Test:** Test changes incrementally in a non-production environment.

**Q12: How do you debug stored procedures in SQL Server?**

*   **A:**
    *   **Print Statements:** Insert `PRINT` statements to output variable values or indicate progress at different points. Simple but effective for basic debugging.
    *   **Select Statements:** Use `SELECT` statements to output intermediate results or variable values into the Messages tab.
    *   **SQL Server Management Studio (SSMS) Debugger:** Use the built-in T-SQL debugger (though sometimes configuration can be tricky). Set breakpoints, step through code (F10, F11), inspect variable values in the Locals window, and examine the call stack.
    *   **Temporary Tables:** Store intermediate results in temporary tables (`#temp` or `##global`) or table variables (`@table`) to inspect them after execution or at specific points.
    *   **Logging Table:** Create a dedicated logging table and insert diagnostic information into it from the stored procedure.

---

## 6. Security

**Q13: What are common web security vulnerabilities you need to protect against in a .NET Core/React application, and how do you mitigate them?**

*   **A:** Common vulnerabilities include:
    *   **Cross-Site Scripting (XSS):** Injecting malicious scripts into web pages viewed by other users. Mitigation: Use framework features for output encoding (e.g., Razor automatically encodes), sanitize user input, set Content Security Policy (CSP) headers, use libraries like `DOMPurify` on the frontend.
    *   **SQL Injection:** Injecting malicious SQL code via user input. Mitigation: Use parameterized queries (e.g., with Dapper or EF Core) exclusively. Avoid dynamic SQL concatenation with user input. Use least-privilege database accounts.
    *   **Cross-Site Request Forgery (CSRF):** Tricking a user into submitting malicious requests using their credentials. Mitigation: Use anti-forgery tokens (built into ASP.NET Core forms and APIs), check the `Origin` or `Referer` header (less reliable), use SameSite cookies.
    *   **Insecure Direct Object References (IDOR):** Accessing unauthorized data by manipulating object IDs in requests. Mitigation: Implement proper authorization checks on the server-side for *every* request accessing resources, ensuring the logged-in user has permission for the specific resource ID they are requesting.
    *   **Authentication/Authorization Flaws:** Weak password policies, insecure session management, improper access control. Mitigation: Use robust identity providers (like Azure AD B2C, IdentityServer, ASP.NET Core Identity), enforce strong password policies, use HTTPS everywhere, implement role-based or policy-based authorization correctly.

**Q14: How would you typically handle authentication and authorization in a modern web application stack (e.g., React frontend, .NET Core backend API)?**

*   **A:** A common approach is token-based authentication using OpenID Connect (OIDC) and OAuth 2.0:
    1.  **Authentication:** The React frontend redirects the user to an Identity Provider (IdP) like Azure AD B2C, Okta, or IdentityServer. The user authenticates with the IdP. The IdP redirects back to the React app with an authorization code or directly with tokens (ID token, access token).
    2.  **Token Storage:** The React app securely stores the tokens (e.g., access token in memory, refresh token potentially in `HttpOnly`, `Secure` cookie or browser storage depending on security strategy).
    3.  **API Calls:** For calls to the .NET Core backend API, the React app includes the access token (usually a JWT - JSON Web Token) in the `Authorization: Bearer <token>` header.
    4.  **API Validation:** The ASP.NET Core API is configured with authentication middleware (e.g., `AddJwtBearer`) to validate the incoming JWT (checking signature, issuer, audience, expiry).
    5.  **Authorization:** Once authenticated, the API uses authorization middleware and attributes (like `[Authorize]`, `[Authorize(Roles="Admin")]`, or policy-based authorization `[Authorize(Policy="CanEditResource")]`) to check if the authenticated user (based on claims in the token) has permission to access the requested resource or perform the action.

---

## 7. SDLC, Agile & DevOps

**Q15: Describe your experience working within an Agile methodology like Scrum. What is your role in the various ceremonies (Sprint Planning, Daily Stand-up, Sprint Review, Sprint Retrospective)?**

*   **A:** I've worked in Scrum teams for several years.
    *   **Sprint Planning:** I participate by helping break down Product Backlog Items (User Stories) into smaller, manageable tasks, estimating the effort required (e.g., using story points or hours), and committing to the work the team can achieve in the upcoming sprint.
    *   **Daily Stand-up:** I briefly share what I completed yesterday, what I plan to work on today, and any impediments blocking my progress. It's a synchronization point for the team.
    *   **Sprint Review:** I often demo the features I've completed during the sprint to stakeholders, gather feedback, and discuss the overall progress towards the product goal.
    *   **Sprint Retrospective:** I actively participate in discussions about what went well during the sprint, what could be improved, and identifying actionable steps to enhance our process, collaboration, or tooling for future sprints.

**Q16: How do you ensure the quality of the software you develop throughout the SDLC?**

*   **A:** Quality is a continuous effort:
    *   **Requirements:** Ensure requirements are clear, testable, and understood before starting development. Ask clarifying questions.
    *   **Design:** Follow solid design principles (SOLID, DRY). Consider testability during design.
    *   **Coding:** Write clean, maintainable code. Follow team coding standards. Perform code reviews (both giving and receiving).
    *   **Testing:** Write unit tests for critical logic. Implement integration tests for interactions between components/services. Support QA efforts with automated UI tests (if applicable) and manual testing.
    *   **CI/CD:** Integrate automated testing into the CI/CD pipeline to catch regressions early.
    *   **Monitoring/Logging:** Implement robust logging and monitoring in production to quickly identify and diagnose issues.
    *   **Refactoring:** Continuously refactor code to improve its quality and adapt to changing requirements.

---

## 8. Problem Solving & Design (Whiteboarding Style)

**Q17: (Whiteboard/Conceptual) Let's design a simple system for submitting and tracking user feedback on our website. The feedback should include a rating (1-5), a comment, and the page it refers to. We need a React frontend, a .NET Core API backend, and data storage. How would you approach this? What Azure services might you use?**

*   **A:** (Candidate should sketch/discuss components and flow)
    1.  **Frontend (React):**
        *   A feedback component (modal/section) with inputs for rating, comment, and capture current page URL.
        *   Use `useState` for form input management.
        *   On submit, make an async POST request (`fetch`/`axios`) to the backend API with feedback JSON.
        *   Handle API success/error responses (show confirmation/error message).
    2.  **Backend API (.NET Core Web API):**
        *   `FeedbackController` with `POST /api/feedback` endpoint.
        *   `FeedbackDto` for incoming data (rating, comment, pageUrl).
        *   Input validation (rating range, comment not empty).
        *   `FeedbackService` for business logic and data interaction.
        *   Map DTO to data entity.
        *   Save feedback to data store.
        *   Return appropriate HTTP status (`201 Created`, `400 Bad Request`, `500 Internal Server Error`).
    3.  **Data Storage (Azure):**
        *   **Option 1 (Simpler): Azure SQL Database.** `Feedback` table (ID, Rating, Comment, PageUrl, SubmittedTimestamp, UserID [optional]). Good for structure, reporting.
        *   **Option 2 (Scalable/Flexible): Cosmos DB.** Store as JSON documents. Good for evolving schema, high volume. Choose partition key carefully (e.g., `UserID`, `PageUrl`, synthetic key).
        *   **Option 3 (Serverless Processing):** API drops message to **Azure Service Bus Queue** or **Azure Storage Queue**. An **Azure Function** trigger processes and saves to DB (Azure SQL/Cosmos DB). Decouples API, improves responsiveness/resilience.
    4.  **Hosting (Azure):**
        *   React frontend: Static Web App or Blob Storage + CDN.
        *   .NET Core API: App Service or Azure Functions (if using serverless queue).
    5.  **Security:** Secure API endpoint if user identification needed (JWT Bearer auth). Sanitize comment input (prevent XSS).

---

## 9. Soft Skills & Culture Fit

**Q18: Tell me about a time you had a significant technical disagreement with a colleague or lead. How did you handle it, and what was the outcome?**

*   **A:** (Focus on respectful discussion, data/evidence, listening, compromise, project focus). "In a previous project, a colleague and I disagreed on the best approach for caching data – I favored using Redis, while they suggested an in-memory cache within the application. We discussed the pros and cons: I highlighted Redis's scalability and distributed nature for multiple instances, while they pointed out the simplicity and reduced infrastructure cost of in-memory. We looked at the specific requirements – data volatility, expected load, and deployment architecture. We agreed to do a small proof-of-concept for both and measure performance and complexity. Ultimately, based on the expected scale, we opted for Redis, but we documented the trade-offs clearly. The key was keeping the discussion focused on technical merits and project goals."

**Q19: How do you stay up-to-date with emerging trends and technologies in software development, particularly in the .NET and Azure ecosystems?**

*   **A:** I actively follow official Microsoft blogs (.NET Blog, Azure Blog), prominent developers/speakers on Twitter/LinkedIn (e.g., Scott Hanselman, David Fowler), subscribe to newsletters (e.g., C# Digest, Azure Weekly), read tech websites (Stack Overflow, Hacker News, InfoQ), occasionally attend virtual conferences or user groups, and experiment with new features or services in personal projects or through Azure free tier/credits. I also learn a lot from discussions and code reviews with my colleagues.

**Q20: Our team values a "Customer First" attitude. Can you give an example of how you've applied this principle in your work?**

*   **A:** "On one project, we received user feedback that a particular data entry form was cumbersome and slow. While the original requirement was just to capture the data, I took the initiative to analyze the user workflow. I proposed simplifying the form layout, adding type-ahead suggestions fetched asynchronously, and implementing client-side validation for a quicker feedback loop. I worked with the Product Owner to prioritize these usability improvements, even though they weren't explicitly asked for initially. The result was a significantly better user experience, which received positive feedback and improved efficiency for the end-users. It's about understanding the user's goal and pain points, not just implementing the letter of the requirement."

**Q21: What makes you passionate about software development?**

*   **A:** (Look for genuine enthusiasm). "I love the process of problem-solving and creation. Taking a complex requirement or idea and turning it into a working, useful piece of software is incredibly rewarding. I enjoy the continuous learning aspect – technology is always evolving, so there's always something new to explore and master. Collaborating with a team to build something bigger than any one person could do alone is also a major driver for me."

---

## 10. Candidate Questions

**Q: Do you have any questions for me/us?**

*   **(Candidate should ask thoughtful questions about the team, projects, technology stack in use, development process, company culture, challenges, opportunities for growth, etc.)**
***
# .NET Interview Questions & Answers

**Important Note:** These answers are templates. You should *always* personalize them with your *specific* experiences, projects, and technical choices. Use the STAR method (Situation, Task, Action, Result) for behavioral questions.

---

## 1. Technical Skills Preparation: .NET Framework & C#

**Q1: Can you describe the key differences between .NET Framework, .NET Core, and .NET 5/6+? When would you choose one over the others (historically and currently)?**

**Answer:**
*   **.NET Framework:** The original, mature framework, Windows-only. Rich feature set, large ecosystem, good for legacy Windows applications (WPF, WinForms, older ASP.NET). It's now in maintenance mode, receiving only security updates.
*   **.NET Core:** A cross-platform (Windows, macOS, Linux), open-source, modular, and high-performance rewrite. Designed for modern web apps, microservices, and cloud-native applications. Introduced side-by-side installation and a CLI-first approach.
*   **.NET 5/6+:** The unification of .NET. These versions build on `.NET Core`, bringing features back from `.NET Framework` (where appropriate) and aiming to be the single platform for *all* .NET development moving forward (web, desktop, mobile, cloud, IoT, AI). They offer significant performance improvements, language enhancements (like C# 9/10/11 features), and a unified Base Class Library (BCL). `.NET 6` is a Long-Term Support (LTS) release.
*   **Choice:** Historically, you'd choose `.NET Framework` for existing Windows apps or if relying heavily on Windows-specific APIs. `.NET Core` was the choice for new cross-platform web/API development. **Currently**, for *any* new development, `.NET 6+` (or the latest LTS) is the recommended choice due to performance, cross-platform support, ongoing development, and the unified platform vision. We only use `.NET Framework` now for maintaining legacy systems.

**Q2: Explain `async` and `await` in C#. What problem do they solve, and how do they work under the hood (briefly)?**

**Answer:**
*   **Problem Solved:** They simplify asynchronous programming, preventing UI freezes in client apps and improving scalability in server apps by avoiding thread blocking during I/O-bound operations (like database calls, network requests).
*   **How they work:**
    *   The `async` keyword marks a method as potentially containing `await` expressions and enables the compiler transformation.
    *   The `await` keyword pauses the execution of the `async` method *without blocking the thread*. It tells the compiler to wait for the awaited `Task` (or awaitable object) to complete.
    *   While waiting, the thread is released back to the thread pool (in server apps) or the UI message loop (in client apps) to do other work.
    *   Once the awaited operation completes, the runtime schedules the *continuation* of the `async` method (the code after `await`) to run, typically on a thread pool thread or the original synchronization context.
*   **Under the Hood:** The compiler transforms the `async` method into a state machine. `await` points mark potential suspension points. When an awaitable operation isn't complete, the state machine saves the current state and returns an incomplete `Task`. When the operation finishes, the state machine is invoked again to resume from where it left off.

**Q3: What is LINQ, and what are its benefits? Can you give an example of using both query syntax and method syntax?**

**Answer:**
*   **LINQ (Language-Integrated Query):** A feature of C# (and VB.NET) that provides a unified, SQL-like syntax for querying various data sources (objects in memory, databases via EF, XML, etc.) directly within the language.
*   **Benefits:**
    *   **Readability & Conciseness:** Query logic is often clearer and shorter than manual loops and conditional statements.
    *   **Type Safety:** Queries are checked at compile time.
    *   **IntelliSense Support:** Code completion helps write queries faster.
    *   **Unified Querying:** Learn one syntax for different data sources.
    *   **Deferred Execution:** Queries often aren't executed until the results are actually enumerated, allowing for optimization and composition.
*   **Example (Querying a `List<Product>` called `products` where `Price > 100`):**
    *   **Query Syntax:**
        ```csharp
        var expensiveProductsQuery = from p in products
                                      where p.Price > 100
                                      orderby p.Name
                                      select p.Name;
        ```
    *   **Method Syntax (using Lambda expressions):**
        ```csharp
        var expensiveProductsMethod = products
                                        .Where(p => p.Price > 100)
                                        .OrderBy(p => p.Name)
                                        .Select(p => p.Name);
        ```
    *   *(Remember to mention deferred execution - the query runs when you iterate over `expensiveProductsQuery` or `expensiveProductsMethod`, e.g., with `ToList()` or a `foreach` loop).*

**Q4: Explain the difference between delegates and events in C#.**

**Answer:**
*   **Delegates:** Type-safe function pointers. They define a signature (return type and parameter types) for methods. A delegate variable can hold a reference to any method matching its signature. They allow methods to be passed as parameters or assigned to variables.
*   **Events:** A mechanism built *on top* of delegates to facilitate the Publisher-Subscriber pattern. An event is essentially a controlled delegate exposed by a class (the publisher).
*   **Key Differences:**
    *   **Encapsulation:** Events provide encapsulation. Only the containing class (publisher) can directly *invoke* (raise) the event. External classes (subscribers) can only add (`+=`) or remove (`-=`) handlers. With a public delegate field, anyone could invoke it or overwrite its handler list.
    *   **Interface Implementation:** Events can be declared in interfaces, while public delegate fields cannot.
    *   **Purpose:** Delegates are general-purpose callbacks. Events are specifically for broadcasting notifications (state changes, actions completed) to interested parties without the publisher needing to know who the subscribers are.

**Q5: What are generics in C#, and why are they useful?**

**Answer:**
*   **Generics:** Allow you to define classes, interfaces, and methods that operate on types specified later (at compile time). They use type parameters (e.g., `T` in `List<T>`).
*   **Usefulness:**
    *   **Type Safety:** Eliminate the need for casting from `object`, catching type errors at compile time instead of runtime.
    *   **Performance:** Avoid boxing/unboxing overhead associated with using non-generic collections (like `ArrayList`) with value types.
    *   **Code Reusability:** Write code once that can work with many different data types without duplication. The classic example is collections like `List<T>`, `Dictionary<TKey, TValue>`.

---

## 2. Technical Skills Preparation: Web Development (ASP.NET, Web API, EF, SQL)

**Q6: Describe the request lifecycle in an ASP.NET Core MVC application.**

**Answer:** *(Simplified view)*
1.  **Request Arrives:** The web server (Kestrel, IIS) receives an HTTP request.
2.  **Middleware Pipeline:** The request enters the ASP.NET Core middleware pipeline. Each middleware component can inspect/modify the request or response and choose whether to pass it to the next component or short-circuit the pipeline (e.g., static files, authentication).
3.  **Routing:** The routing middleware matches the request URL to a configured route template (convention-based or attribute-based).
4.  **Controller Activation:** The framework identifies and instantiates the appropriate Controller based on the route data. Dependencies are injected via DI.
5.  **Model Binding:** Request data (from route, query string, request body) is mapped to the parameters of the selected Action method. Validation middleware often runs here.
6.  **Action Execution:** The Action method runs its logic, potentially interacting with services and models.
7.  **Action Result Processing:** The Action method returns an `IActionResult` (e.g., `View()`, `Ok()`, `NotFound()`, `Json()`). The framework executes this result.
8.  **View Rendering (if ViewResult):** If a `ViewResult` is returned, the View Engine finds and renders the appropriate Razor view (.cshtml), combining it with model data to generate HTML.
9.  **Response Back Through Middleware:** The generated response travels back through the middleware pipeline (in reverse order) for any final modifications (e.g., adding headers, logging).
10. **Response Sent:** The web server sends the HTTP response back to the client.

**Q7: How do you create a RESTful Web API endpoint in ASP.NET Core? What are key considerations?**

**Answer:**
*   **Creation:**
    1.  Create an ASP.NET Core Web API project template.
    2.  Define a Controller class inheriting from `ControllerBase` and decorated with `[ApiController]` (enables conventions like automatic model validation responses) and `[Route("api/[controller]")]`.
    3.  Create Action methods within the controller corresponding to HTTP verbs (e.g., `[HttpGet]`, `[HttpPost]`, `[HttpPut]`, `[HttpDelete]`).
    4.  Use appropriate return types like `ActionResult<T>` or `IActionResult` (e.g., `Ok(data)`, `NotFound()`, `CreatedAtAction(...)`, `BadRequest()`).
    5.  Use model binding attributes (`[FromBody]`, `[FromRoute]`, `[FromQuery]`) to specify where parameters come from.
*   **Key Considerations:**
    *   **HTTP Verbs:** Use verbs correctly (GET for retrieval, POST for creation, PUT for update/replace, DELETE for removal, PATCH for partial update).
    *   **Status Codes:** Return appropriate HTTP status codes (200 OK, 201 Created, 204 No Content, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 500 Internal Server Error).
    *   **Resource Naming:** Use nouns for resource URIs (e.g., `/api/products`, `/api/products/{id}`).
    *   **Data Format:** Typically use JSON for request/response bodies (content negotiation).
    *   **Authentication/Authorization:** Secure endpoints using mechanisms like JWT Bearer tokens, API keys, or OAuth, applying `[Authorize]` attributes.
    *   **Versioning:** Plan for API evolution (URL path, query string, header).
    *   **Idempotency:** Understand which operations should be idempotent (PUT, DELETE, GET).
    *   **Testing:** Use tools like Postman or Swagger/OpenAPI UI for testing.

**Q8: Explain the difference between Code-First and Database-First approaches in Entity Framework.**

**Answer:**
*   **Code-First:** You define your domain model classes (POCOs - Plain Old CLR Objects) and `DbContext` in C# code first. EF then generates the database schema based on your code conventions and configurations (using Fluent API or Data Annotations). You manage database schema changes using EF Migrations.
    *   *Pros:* Developer-centric, focus on domain model, good control over code, easier version control of schema (via migrations code).
    *   *Cons:* Can be complex to map intricate existing databases, requires understanding of Migrations.
    *   *Use When:* Starting a new project, domain model drives development, want schema in source control.
*   **Database-First:** You have an existing database. You use EF tools (like scaffolding commands `dotnet ef dbcontext scaffold`) to generate the `DbContext` and entity classes based on the existing database schema.
    *   *Pros:* Good for working with existing/legacy databases, quick setup if database already exists.
    *   *Cons:* Code is generated and can be overwritten if the database changes and you re-scaffold, less focus on clean domain modeling initially.
    *   *Use When:* Integrating with an existing database, database design is primary.
*   *(Mention Model-First as a less common third option where you design in a visual designer).*

**Q9: How can you optimize the performance of Entity Framework Core queries?**

**Answer:**
*   **Selective Loading (Projection):** Use `Select()` to query only the specific columns you need, rather than loading entire entities. This significantly reduces data transfer.
*   **Filtering:** Apply filtering (`Where()`) as early as possible, preferably on the database server, to reduce the amount of data brought into memory.
*   **No-Tracking Queries:** Use `AsNoTracking()` for read-only scenarios where you don't need EF to track changes to the entities. This bypasses the change tracking mechanism, improving speed and reducing memory usage.
*   **Eager Loading:** Use `Include()` or `ThenInclude()` to load related entities in a single query when you know you'll need them, avoiding the N+1 problem caused by lazy loading.
*   **Explicit Loading:** Load related data manually using `context.Entry(entity).Collection(e => e.RelatedCollection).Load()` or `Reference()`. Useful when you only sometimes need related data.
*   **Beware Lazy Loading:** While convenient, lazy loading can lead to the N+1 problem (one query for the main entity, then N queries for related entities). Use it cautiously or disable it.
*   **Batch Operations:** For bulk inserts/updates/deletes, consider libraries like EF Core Extensions or EF Plus, or use raw SQL, as EF's default `SaveChanges()` processes entities one by one.
*   **Compiled Queries:** For frequently executed, complex queries, compile them once for potential performance gains (though the benefit is less pronounced in EF Core than older EF).
*   **Database Indexing:** Ensure appropriate indexes exist on the database tables for columns used in `WHERE`, `JOIN`, and `ORDER BY` clauses. Analyze query execution plans.
*   **Async Operations:** Use asynchronous methods (`ToListAsync()`, `SaveChangesAsync()`, etc.) to avoid blocking threads during database calls.

**Q10: Write a SQL query to find the Top 5 customers (by ID) who placed an order in the last 30 days, along with the total value of their orders in that period. Assume `Customers` (CustomerID, Name) and `Orders` (OrderID, CustomerID, OrderDate, TotalAmount) tables.**

**Answer:**

SELECT TOP 5
    c.CustomerID,
    c.Name,
    SUM(o.TotalAmount) AS TotalOrderValueLast30Days
FROM
    Customers c
INNER JOIN
    Orders o ON c.CustomerID = o.CustomerID
WHERE
    o.OrderDate >= DATEADD(day, -30, GETDATE()) -- Or appropriate function for your SQL dialect
GROUP BY
    c.CustomerID,
    c.Name
ORDER BY
    TotalOrderValueLast30Days DESC, -- Or order by CustomerID if "Top 5 customers" means lowest IDs
    c.CustomerID ASC -- Added secondary sort for tie-breaking / specific customer definition
Use code [with caution](https://support.google.com/legal/answer/13505487).

(Explain the components: JOIN, WHERE clause for date range, GROUP BY for aggregation, SUM function, ORDER BY for ranking, TOP 5 for limiting results. Mention potential date function variations based on SQL dialect e.g., CURRENT_DATE - INTERVAL '30 day' in PostgreSQL).

3. System Design and Architecture
Q11: Explain the Repository pattern and the Dependency Injection (DI) pattern. How do they often work together?

Answer:

Repository Pattern: An abstraction layer that mediates between the domain/business logic and the data mapping layers (like EF Core). It provides collection-like interfaces for accessing domain objects (e.g., IRepository<Product>), hiding the underlying data storage details (SQL, NoSQL, etc.).

Benefits: Decouples business logic from data access concerns, improves testability (can mock repositories), centralizes data access logic.

Dependency Injection (DI) Pattern: A specific implementation of Inversion of Control (IoC). Instead of a class creating its own dependencies (objects it needs to function), these dependencies are "injected" from an external source (usually a DI container/framework). Typically done via constructor injection.

Benefits: Promotes loose coupling, enhances testability (can inject mock dependencies), improves maintainability and flexibility.

How they work together: The Repository pattern defines interfaces (e.g., IProductRepository). Business logic classes (e.g., ProductService) depend on these interfaces, not concrete implementations. Using DI, you configure a DI container (like the built-in one in ASP.NET Core) to provide a concrete implementation (e.g., SqlProductRepository) whenever an IProductRepository is requested. The ProductService constructor would take an IProductRepository parameter, and the DI container injects the appropriate instance at runtime. This decouples the service from the specific data access technology.

Q12: What are the core principles of microservices architecture? What are some challenges?

Answer:

Core Principles:

Single Responsibility / Bounded Context: Each service focuses on a specific business capability.

Independent Deployment: Services can be deployed independently without affecting others.

Decentralized Governance: Teams can choose the best technology stack for their specific service.

Decentralized Data Management: Each service typically owns its own data.

Design for Failure: Services must be resilient to failures in other services (using patterns like Circuit Breaker, Retries).

Smart Endpoints, Dumb Pipes: Services contain domain logic; communication relies on simple protocols like REST/HTTP or lightweight messaging.

Automation: High degree of automation for build, test, and deployment is crucial.

Challenges:

Distributed System Complexity: Managing transactions across services (sagas), ensuring eventual consistency, debugging across service boundaries.

Operational Overhead: More moving parts to deploy, monitor, manage, and scale. Requires robust infrastructure and DevOps practices.

Network Latency & Reliability: Inter-service communication adds latency and potential failure points.

Testing Complexity: End-to-end testing requires coordinating multiple services.

Data Consistency: Maintaining data consistency across decentralized databases.

Finding Correct Service Boundaries: Defining appropriate bounded contexts can be difficult.

Q13: How might you handle communication between microservices? Discuss synchronous vs. asynchronous approaches.

Answer:

Synchronous Communication: The caller waits for a response from the called service.

Example: REST/HTTP APIs, gRPC.

Pros: Simpler request/response flow, immediate feedback.

Cons: Tightly couples services (caller depends on callee's availability), can lead to cascading failures, potential for high latency if call chains are long.

Asynchronous Communication: The caller sends a message or event and doesn't wait for an immediate response. Often uses a message broker.

Example: Message Queues (RabbitMQ, Azure Service Bus, Kafka), Event Streams.

Pros: Decouples services (caller doesn't need callee to be available), improves resilience and availability, better scalability (brokers can handle load spikes).

Cons: More complex implementation (handling message delivery guarantees, idempotency, eventual consistency), harder to trace requests end-to-end, eventual consistency might not be suitable for all use cases.

Choice: Often a mix is used. Synchronous might be suitable for queries or commands requiring an immediate outcome. Asynchronous is preferred for commands that trigger workflows, events, or when decoupling and resilience are paramount. API Gateways often act as a facade, potentially aggregating calls or translating protocols.

Q14: Describe your experience with Azure (or another cloud platform). Specifically, when might you use Azure Functions, Azure App Service, or Azure Kubernetes Service (AKS)?

Answer: (Tailor to your actual experience)

"I have experience using Azure for deploying and managing .NET applications."

Azure App Service: A Platform-as-a-Service (PaaS) offering ideal for hosting web applications, REST APIs, and mobile backends built with frameworks like ASP.NET Core. It manages the underlying infrastructure (OS patching, load balancing, scaling).

Use when: You want a managed environment for standard web workloads without managing VMs or containers directly. Good for monolithic apps or individual microservices that fit the PaaS model.

Azure Functions: A serverless compute service (Functions-as-a-Service - FaaS). You write small pieces of code (functions) that trigger based on events (HTTP requests, queue messages, timers, blob storage changes). Azure manages scaling and infrastructure automatically, and you typically pay only for execution time.

Use when: You need event-driven processing, scheduled tasks, simple APIs, background jobs, or microservices where individual functions can handle specific, short-lived tasks. Great for cost efficiency for variable workloads.

Azure Kubernetes Service (AKS): A managed container orchestration service based on Kubernetes. Allows you to deploy, scale, and manage containerized applications (like Docker containers).

Use when: You are building complex microservice architectures, need fine-grained control over deployment and scaling, require portability across clouds/on-prem, or have existing Kubernetes expertise. Offers more control than App Service but also requires more operational knowledge.

(Mention other relevant services like Azure SQL Database, Cosmos DB, Service Bus, API Management, Application Insights based on the role and your experience).

4. Behavioral Questions (Use STAR Method)
Q15: Tell me about a time you had a disagreement with a team member on a technical approach. How did you resolve it?

Answer:

Situation: "On a recent project, a colleague and I disagreed on how to implement caching for frequently accessed configuration data. I favoured using IMemoryCache for simplicity within our single-instance API, while they proposed using Redis for potential future scalability, even though we didn't have an immediate distributed need."

Task: "My goal was to ensure we chose the most appropriate solution for our current requirements and constraints, considering performance, complexity, and maintainability, while maintaining a positive team dynamic."

Action: "First, I made sure I fully understood their reasoning by asking clarifying questions about the specific scalability concerns. Then, I presented my perspective, highlighting the simplicity and sufficient performance of IMemoryCache for our current architecture and deployment model. I prepared a small proof-of-concept demonstrating its ease of use. We then discussed the trade-offs: IMemoryCache was simpler now but would require refactoring if we scaled out horizontally; Redis added immediate infrastructure dependency and complexity but offered a smoother path to scaling. We weighed this against the project timeline and roadmap. We agreed that given the current scope and deadlines, the in-memory approach was pragmatic, but we documented the Redis alternative as a consideration for future architectural reviews if scaling became necessary."

Result: "We implemented the IMemoryCache solution quickly and efficiently, meeting our immediate needs. The discussion was constructive, and documenting the alternative ensured we captured the long-term thinking. Our working relationship remained strong because we focused on the technical merits and project goals."

Q16: Describe a challenging technical problem you faced on a project. How did you approach solving it?

Answer:

Situation: "We were experiencing intermittent performance degradation in our order processing service under peak load. Users reported timeouts when submitting large orders. Initial investigation showed high CPU usage on the database server during these periods, but pinpointing the exact cause was difficult."

Task: "I needed to identify the root cause of the performance bottleneck and implement a solution to ensure the service remained responsive even under heavy load."

Action:

Instrumentation & Monitoring: I first ensured we had adequate monitoring in place using Application Insights. I added custom telemetry to track the duration of specific steps within the order processing logic and logged key parameters.

Analysis: I analyzed the Application Insights data and SQL Server performance metrics (like query execution plans and wait stats) collected during peak times. This revealed a specific complex EF Core query involving multiple joins and subqueries that was performing poorly and causing excessive locking.

Reproduction: I worked on reproducing the issue reliably in a test environment using simulated load and problematic order data.

Optimization: I refactored the problematic query. Instead of relying solely on EF Core's translation for the complex logic, I broke it down. Part of it was optimized using a more targeted EF Core query with AsNoTracking() and Select(). For the most complex aggregation part, I implemented a carefully written stored procedure, which allowed for better indexing utilization and reduced locking. I also ensured the relevant database columns were properly indexed.

Testing: I thoroughly tested the changes under simulated load in the test environment to confirm the performance improvement and verify data correctness.

Deployment & Monitoring: After successful testing, we deployed the changes and closely monitored the service performance during the next peak period.

Result: "The implemented changes significantly reduced the database CPU load and eliminated the timeouts. Order processing time under peak load decreased by over 60%. The service became stable and reliable, improving user satisfaction."

Q17: Can you give an example of a time you took a leadership role or mentored a junior developer?

Answer: (Choose one - Leadership or Mentoring)

Mentoring Example:

Situation: "A junior developer joined our team and was assigned to work on implementing new API endpoints. They were new to ASP.NET Core and REST principles and were struggling with structuring the code cleanly and handling error conditions appropriately."

Task: "My task, assigned by our team lead, was to mentor them, help them get up to speed with our tech stack and best practices, and ensure they could contribute effectively and confidently."

Action: "I scheduled regular check-ins (daily initially, then less frequently). We started with pair programming sessions where I walked them through our existing codebase, explaining concepts like middleware, DI, repository pattern, and API design conventions. I assigned them smaller, well-defined tasks first, reviewed their pull requests constructively, focusing not just on what was wrong but why a different approach was better. I encouraged them to ask questions and pointed them towards relevant documentation and learning resources. We specifically worked on proper error handling, logging, and writing unit tests for their endpoints."

Result: "Within a few weeks, the junior developer's confidence and code quality improved significantly. They became much more independent, started contributing effectively to the project, and began participating more actively in team discussions. They successfully delivered several API endpoints that met our standards."

Leadership Example:

Situation: "Our team needed to integrate a new third-party payment provider into our e-commerce platform. It was a critical feature with a fixed deadline, and our team lead was occupied with another high-priority project."

Task: "I volunteered to take the technical lead on this integration effort, responsible for designing the integration approach, coordinating tasks within the sub-team assigned to it (myself and two other developers), and ensuring successful delivery."

Action: "I started by thoroughly reading the provider's API documentation and designing the interaction flow, including error handling and reconciliation logic. I broke down the work into smaller tasks (API client implementation, database schema changes, UI integration, background job for reconciliation). I held a kickoff meeting with the sub-team to explain the design and assign tasks based on individual strengths. I facilitated regular sync-ups, helped remove technical blockers, performed code reviews, and ensured communication between frontend and backend developers working on the feature. I also communicated progress and potential risks to the team lead and project manager."

Result: "We successfully delivered the payment provider integration on time. The design proved robust, and the coordination ensured everyone worked efficiently. The feature launched smoothly, and taking the lead on this piece allowed our team lead to focus on their other critical tasks."
***
// Models
namespace UserRegistration.Models
{
    public class User
    {
        public int Id { get; set; }
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public string Username { get; set; }
        public string PasswordHash { get; set; }
    }

    public class RegisterRequest
    {
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public string Username { get; set; }
        public string Password { get; set; }
    }

    public class UpdateRequest
    {
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public string Username { get; set; }
        public string Password { get; set; }
    }

    public class LoginRequest
    {
        public string Username { get; set; }
        public string Password { get; set; }
    }

    public class AuthenticateResponse
    {
        public int Id { get; set; }
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public string Username { get; set; }
        public string Token { get; set; }
    }
}

// Exceptions
namespace UserRegistration.Exceptions
{
    public class AppException : Exception
    {
        public AppException() : base() {}
        public AppException(string message) : base(message) {}
        public AppException(string message, Exception innerException) : base(message, innerException) {}
    }

    public class NotFoundException : Exception
    {
        public NotFoundException() : base() {}
        public NotFoundException(string message) : base(message) {}
        public NotFoundException(string message, Exception innerException) : base(message, innerException) {}
    }
}

// Helpers
namespace UserRegistration.Helpers
{
    public static class HashHelper
    {
        public static string HashPassword(string password)
        {
            // Using BCrypt for secure password hashing
            return BCrypt.Net.BCrypt.HashPassword(password);
        }

        public static bool VerifyPassword(string password, string hash)
        {
            return BCrypt.Net.BCrypt.Verify(password, hash);
        }
    }

    // Exception Middleware
    public class ErrorHandlerMiddleware
    {
        private readonly RequestDelegate _next;
        private readonly ILogger<ErrorHandlerMiddleware> _logger;

        public ErrorHandlerMiddleware(RequestDelegate next, ILogger<ErrorHandlerMiddleware> logger)
        {
            _next = next;
            _logger = logger;
        }

        public async Task Invoke(HttpContext context)
        {
            try
            {
                await _next(context);
            }
            catch (Exception error)
            {
                var response = context.Response;
                response.ContentType = "application/json";

                switch (error)
                {
                    case AppException e:
                        // Custom application error
                        response.StatusCode = StatusCodes.Status400BadRequest;
                        break;
                    case NotFoundException e:
                        // Not found error
                        response.StatusCode = StatusCodes.Status404NotFound;
                        break;
                    default:
                        // Unhandled error
                        _logger.LogError(error, error.Message);
                        response.StatusCode = StatusCodes.Status500InternalServerError;
                        break;
                }

                var result = JsonSerializer.Serialize(new { message = error?.Message });
                await response.WriteAsync(result);
            }
        }
    }

    // JWT Token Service
    public interface IJwtService
    {
        string GenerateToken(User user);
    }

    public class JwtService : IJwtService
    {
        private readonly IConfiguration _configuration;

        public JwtService(IConfiguration configuration)
        {
            _configuration = configuration;
        }

        public string GenerateToken(User user)
        {
            var tokenHandler = new JwtSecurityTokenHandler();
            var key = Encoding.ASCII.GetBytes(_configuration["Jwt:Secret"]);
            var tokenDescriptor = new SecurityTokenDescriptor
            {
                Subject = new ClaimsIdentity(new[] 
                {
                    new Claim("id", user.Id.ToString()),
                    new Claim(ClaimTypes.Name, user.Username)
                }),
                Expires = DateTime.UtcNow.AddDays(7),
                SigningCredentials = new SigningCredentials(
                    new SymmetricSecurityKey(key), 
                    SecurityAlgorithms.HmacSha256Signature)
            };
            var token = tokenHandler.CreateToken(tokenDescriptor);
            return tokenHandler.WriteToken(token);
        }
    }
}

// Services
namespace UserRegistration.Services
{
    public interface IUserService
    {
        AuthenticateResponse Authenticate(LoginRequest model);
        IEnumerable<User> GetAll();
        User GetById(int id);
        void Register(RegisterRequest model);
        void Update(int id, UpdateRequest model);
        void Delete(int id);
    }

    public class UserService : IUserService
    {
        private readonly ApplicationDbContext _context;
        private readonly IJwtService _jwtService;

        public UserService(ApplicationDbContext context, IJwtService jwtService)
        {
            _context = context;
            _jwtService = jwtService;
        }

        public AuthenticateResponse Authenticate(LoginRequest model)
        {
            var user = _context.Users.SingleOrDefault(x => x.Username == model.Username);

            // Validate
            if (user == null || !HashHelper.VerifyPassword(model.Password, user.PasswordHash))
                throw new AppException("Username or password is incorrect");

            // Authentication successful, generate JWT token
            var token = _jwtService.GenerateToken(user);

            return new AuthenticateResponse
            {
                Id = user.Id,
                FirstName = user.FirstName,
                LastName = user.LastName,
                Username = user.Username,
                Token = token
            };
        }

        public IEnumerable<User> GetAll()
        {
            return _context.Users;
        }

        public User GetById(int id)
        {
            var user = _context.Users.Find(id);
            if (user == null)
                throw new NotFoundException("User not found");
            return user;
        }

        public void Register(RegisterRequest model)
        {
            // Validate
            if (_context.Users.Any(x => x.Username == model.Username))
                throw new AppException($"Username '{model.Username}' is already taken");

            // Create new user
            var user = new User
            {
                FirstName = model.FirstName,
                LastName = model.LastName,
                Username = model.Username,
                PasswordHash = HashHelper.HashPassword(model.Password)
            };

            // Save user
            _context.Users.Add(user);
            _context.SaveChanges();
        }

        public void Update(int id, UpdateRequest model)
        {
            var user = GetById(id);

            // Validate username (if changed)
            if (model.Username != user.Username && _context.Users.Any(x => x.Username == model.Username))
                throw new AppException($"Username '{model.Username}' is already taken");

            // Update user properties
            if (!string.IsNullOrWhiteSpace(model.FirstName))
                user.FirstName = model.FirstName;
            
            if (!string.IsNullOrWhiteSpace(model.LastName))
                user.LastName = model.LastName;
            
            if (!string.IsNullOrWhiteSpace(model.Username))
                user.Username = model.Username;
            
            if (!string.IsNullOrWhiteSpace(model.Password))
                user.PasswordHash = HashHelper.HashPassword(model.Password);

            _context.Users.Update(user);
            _context.SaveChanges();
        }

        public void Delete(int id)
        {
            var user = GetById(id);
            _context.Users.Remove(user);
            _context.SaveChanges();
        }
    }
}

// Controllers
namespace UserRegistration.Controllers
{
    [Authorize]
    [ApiController]
    [Route("api/[controller]")]
    public class UsersController : ControllerBase
    {
        private readonly IUserService _userService;

        public UsersController(IUserService userService)
        {
            _userService = userService;
        }

        [AllowAnonymous]
        [HttpPost("authenticate")]
        public IActionResult Authenticate(LoginRequest model)
        {
            var response = _userService.Authenticate(model);
            return Ok(response);
        }

        [AllowAnonymous]
        [HttpPost("register")]
        public IActionResult Register(RegisterRequest model)
        {
            _userService.Register(model);
            return Ok(new { message = "Registration successful" });
        }

        [HttpGet]
        public IActionResult GetAll()
        {
            var users = _userService.GetAll();
            return Ok(users);
        }

        [HttpGet("{id}")]
        public IActionResult GetById(int id)
        {
            var user = _userService.GetById(id);
            return Ok(user);
        }

        [HttpPut("{id}")]
        public IActionResult Update(int id, UpdateRequest model)
        {
            _userService.Update(id, model);
            return Ok(new { message = "User updated successfully" });
        }

        [HttpDelete("{id}")]
        public IActionResult Delete(int id)
        {
            _userService.Delete(id);
            return Ok(new { message = "User deleted successfully" });
        }
    }
}

// DbContext
namespace UserRegistration.Data
{
    public class ApplicationDbContext : DbContext
    {
        public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options) : base(options) { }

        public DbSet<User> Users { get; set; }

        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            base.OnModelCreating(modelBuilder);

            // Configure User model
            modelBuilder.Entity<User>()
                .HasIndex(u => u.Username)
                .IsUnique();
        }
    }
}

// Program.cs - Application Setup
var builder = WebApplication.CreateBuilder(args);

// Add services to the container
builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));

// Add JWT authentication
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuerSigningKey = true,
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.ASCII.GetBytes(builder.Configuration["Jwt:Secret"])),
            ValidateIssuer = false,
            ValidateAudience = false,
            ClockSkew = TimeSpan.Zero
        };
    });

// Register services
builder.Services.AddScoped<IUserService, UserService>();
builder.Services.AddScoped<IJwtService, JwtService>();

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

// Configure the HTTP request pipeline
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();

// Add global error handler
app.UseMiddleware<ErrorHandlerMiddleware>();

app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();

app.Run();

// appsettings.json additions
/*
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=UserRegistrationDb;Trusted_Connection=True;MultipleActiveResultSets=true"
  },
  "Jwt": {
    "Secret": "YourSecretKeyHereMakeItLongEnoughForSecurity"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
*/
***
SELECT 
    'PaaS' AS service_type,
    name AS service_name,
    CONCAT('$', CAST(price_per_second AS DECIMAL(10, 4))) AS price_per_second,
    RIGHT('0' + CAST(usage_seconds / 3600 AS VARCHAR), 2) + ':' + 
    RIGHT('0' + CAST((usage_seconds % 3600) / 60 AS VARCHAR), 2) + ':' + 
    RIGHT('0' + CAST(usage_seconds % 60 AS VARCHAR), 2) AS total_usage,
    CONCAT('$', FORMAT(price_per_second * usage_seconds, 'N2')) AS total_cost
FROM paas
JOIN paas_u
ON paas.id = paas_u.key_id

UNION ALL

SELECT 
    'SaaS' AS service_type,
    name AS service_name,
    CONCAT('$', CAST(price_per_second AS DECIMAL(10, 4))) AS price_per_second,
    RIGHT('0' + CAST(usage_seconds / 3600 AS VARCHAR), 2) + ':' + 
    RIGHT('0' + CAST((usage_seconds % 3600) / 60 AS VARCHAR), 2) + ':' + 
    RIGHT('0' + CAST(usage_seconds % 60 AS VARCHAR), 2) AS total_usage,
    CONCAT('$', FORMAT(price_per_second * usage_seconds, 'N2')) AS total_cost
FROM saas
JOIN saas_u
ON saas.id = saas_u.key_id

ORDER BY 
    CAST(REPLACE(total_cost, '$', '') AS DECIMAL(10, 2)) DESC;

***
    using Microsoft.AspNetCore.Mvc;
    using System;

    [ApiController]
    [Route("api/articles")]
    public class ArticlesController : ControllerBase
    {
        private readonly IRepository _repository;
    
        public ArticlesController(IRepository repository)
        {
            _repository = repository;
        }
    
        // GET api/articles/{id}
        [HttpGet("{id}")]
        public ActionResult<Article> Get(Guid id)
        {
            var article = _repository.Get(id);
        
            if (article == null)
            {
                return NotFound();
            }
        
            return Ok(article);
        }
    
        // POST api/articles
        [HttpPost]
        public ActionResult<Guid> Create([FromBody] Article article)
        {
            try
            {
                var id = _repository.Create(article);
                return CreatedAtAction(nameof(Get), new { id = id }, id);
            }
            catch (Exception ex)
            {
                return BadRequest(ex.Message);
            }
        }
    
        // DELETE api/articles/{id}
        [HttpDelete("{id}")]
        public ActionResult Delete(Guid id)
        {
            var result = _repository.Delete(id);
        
            if (!result)
            {
                return NotFound();
            }
        
            return NoContent();
        }
    
        // PUT api/articles
        [HttpPut]
        public ActionResult Update([FromBody] Article article)
        {
            try
            {
                var result = _repository.Update(article);
            
                if (!result)
                {
                    return NotFound();
                }
            
                return NoContent();
            }
            catch (Exception ex)
            {
                return BadRequest(ex.Message);
            }
        }
    }

    // For completeness, assuming the Article class might look like this
    // (not shown in your requirements, but needed for the solution)
    public class Article
    {
        public Guid Id { get; set; }
        public string Title { get; set; }
        public string Content { get; set; }
        // Additional properties as needed
    }

    // The IRepository interface is already defined in your requirements
***
# Senior .NET Developer Interview Prep

## 🧠 Technical Questions and Answers

### 1. What’s your experience with .NET Core and how is it different from .NET Framework?
**Answer:**  
.NET Core is a cross-platform, open-source version of .NET, optimized for modern app development. I've used .NET Core extensively for building scalable APIs and microservices. It's more modular, supports CLI tools, and works across Windows, Linux, and macOS—unlike the .NET Framework which is Windows-only.

---

### 2. Explain how Entity Framework works and when to use Code-First vs. Database-First.
**Answer:**  
Entity Framework is an ORM that allows developers to interact with databases using C# objects. I prefer Code-First when starting fresh projects to have control via code migrations. I use Database-First when working with existing databases to avoid disrupting the schema.

---

### 3. How do you optimize SQL Server performance in your applications?
**Answer:**  
I focus on indexing strategies, query optimization, avoiding unnecessary joins, using stored procedures for heavy operations, and monitoring execution plans. I also regularly refactor queries that hit performance bottlenecks using SQL Profiler and Query Store.

---

### 4. Describe your experience with Microservices architecture.
**Answer:**  
I've built microservices using .NET Core, Docker, and Kubernetes. Each service was independently deployable, with its own DB (ensuring loose coupling). We used Redis for caching, RabbitMQ for messaging, and service discovery tools like Consul. We monitored everything via ElasticSearch, Kibana, and Prometheus.

---

### 5. What’s your approach to writing unit and integration tests?
**Answer:**  
I follow TDD where feasible, especially for core logic. I use **XUnit** for unit tests, mocking dependencies with Moq. For integration testing, I use **Selenium** for end-to-end UI testing and **Postman/Newman** for API automation. Coverage tools help ensure we're not missing key paths.

---

### 6. How do you implement authentication and authorization in Web APIs?
**Answer:**  
I use JWT for stateless authentication and implement role-based or claims-based authorization in ASP.NET Core using `[Authorize]` attributes. For external auth, I’ve integrated OAuth 2.0 and OpenID Connect providers.

---

## 🏗️ System Design & Architecture Questions

### 7. How would you approach modernizing a legacy ASP.NET application?
**Answer:**  
First, I'd assess current dependencies and performance pain points. Then, create a roadmap to decouple components into microservices or modular .NET Core apps. Gradual migration—starting with APIs and shared libraries—is key. Dockerization can help simulate production environments early on.

---

### 8. Describe a time you implemented loosely coupled architecture.
**Answer:**  
In a logistics platform, I used dependency injection, event-driven communication, and interfaces to decouple services. For instance, shipping logic and pricing modules operated independently via message queues. This made updates safer and deployments faster.

---

### 9. What is your experience with Docker and Kubernetes in production environments?
**Answer:**  
I've containerized APIs and background services with Docker and deployed them using Helm charts on AKS (Azure Kubernetes Service). We set up auto-scaling, health checks, and rolling deployments, with persistent storage via Azure Disks.

---

### 10. What design patterns do you use regularly?
**Answer:**
- **Repository** and **Unit of Work** for data access  
- **Factory** for object creation  
- **Singleton** for shared resources like config managers  
- **Mediator** to reduce coupling between modules  
- **Decorator** for adding runtime behaviors to services

---

## 🤝 Behavioral & Teamwork Questions

### 11. How do you ensure quality while working with offshore teams?
**Answer:**  
I set up clear documentation, conduct code reviews, and sync daily through standups. We use tools like Azure DevOps and Bitbucket Pipelines to standardize the CI/CD process, ensuring everyone delivers consistent, tested code.

---

### 12. Describe a challenge you faced in a fast-paced environment and how you handled it.
**Answer:**  
We once had to launch a critical feature in under 10 days. I split the team across key modules, used feature flags to isolate development, and implemented parallel testing. Clear task ownership and short feedback loops made it a success.

---

### 13. Have you mentored junior developers?
**Answer:**  
Yes, I regularly mentor juniors by pairing on complex tasks, reviewing their PRs, and hosting mini-sessions on patterns, architecture, and debugging. I find that teaching is one

***
Okay, here are detailed answers to your questions, framed from the perspective of an experienced software architect/developer.

---

**1. Can you walk me through your experience with application modernization, particularly in a hybrid on-prem/cloud environment?**

My experience with application modernization, especially in hybrid setups, typically follows these phases:

1.  **Assessment & Strategy:**
    *   **Discovery:** Deep dive into the existing application(s) – architecture, technology stack (often a mix like .NET Framework, Java EE, COM+, mainframes, PowerBuilder, specific COTS), dependencies (databases, message queues, other internal/external systems), data flows, and operational characteristics (SLAs, performance bottlenecks, security posture).
    *   **Business Alignment:** Understand the *why* – what are the business drivers? Reducing costs, improving agility, enabling new features, addressing security risks, retiring legacy hardware/OS?
    *   **Target State Vision:** Define what "modernized" means in this context. Is it moving to microservices? Adopting containers? Leveraging specific cloud PaaS services? What stays on-prem and why (data sovereignty, latency, specific hardware needs)?
    *   **Strategy Selection (The 6 R's):** Based on the assessment, determine the best approach per application component: Rehost (lift-and-shift), Replatform (lift-and-optimize), Repurchase (move to SaaS), Refactor (restructure existing code), Rearchitect (materially alter the architecture, e.g., monolith to microservices), or Retire (decommission). In hybrid, this often involves a mix – e.g., rehosting some VMs, refactoring web frontends to cloud PaaS, keeping a core database on-prem initially.

2.  **Planning & Design:**
    *   **Roadmap:** Create a phased migration plan, often starting with less critical or more easily detachable components (Strangler Fig pattern is common).
    *   **Hybrid Architecture:** Design the connectivity (VPN, ExpressRoute/Direct Connect), identity federation (Azure AD Connect/ADFS, AWS IAM Identity Center), data synchronization strategies (if needed), and security boundaries between on-prem and cloud.
    *   **Technology Selection:** Choose appropriate cloud services (e.g., Azure App Service vs. AKS vs. VMs; AWS Beanstalk vs. EKS vs. EC2; serverless options) and modern frameworks (.NET Core/6+, Spring Boot, Node.js, React/Angular/Vue).
    *   **Tooling:** Select tools for CI/CD (Azure DevOps, Jenkins, GitHub Actions), infrastructure-as-code (Terraform, ARM/Bicep, CloudFormation), monitoring (Azure Monitor, CloudWatch, Datadog, Dynatrace), and security scanning.

3.  **Execution & Migration:**
    *   **Pilot Phase:** Implement a small slice or pilot application to validate the approach, tooling, and hybrid connectivity.
    *   **Iterative Migration:** Execute the roadmap, migrating components or applications incrementally. This involves code changes (refactoring/rewriting), infrastructure provisioning (IaC), data migration (often complex in hybrid), and setting up CI/CD pipelines.
    *   **Testing:** Rigorous testing at each stage – unit, integration, performance, security, and user acceptance testing (UAT). Testing hybrid data flows and latency is crucial.

4.  **Optimization & Operation:**
    *   **Monitoring:** Implement comprehensive monitoring across both on-prem and cloud environments.
    *   **Optimization:** Continuously optimize for cost, performance, and security based on operational data. This might involve right-sizing instances, leveraging reserved instances/savings plans, or further refactoring.
    *   **Governance:** Maintain consistent governance and security policies across the hybrid landscape.

**Key Challenge in Hybrid:** Ensuring seamless, secure, and performant interaction between cloud-based components and on-prem systems (especially databases or legacy services) requires careful network design, robust security measures, and often, creative data synchronization or API gateway strategies.

---

**2. What are some key considerations when migrating legacy PowerBuilder applications to a modern tech stack?**

Migrating PowerBuilder applications presents unique challenges:

1.  **DataWindows:** This is the biggest hurdle. DataWindows tightly couple UI presentation, data access logic, and sometimes business rules. Migrating requires painstakingly separating these concerns. Strategies include:
    *   Replicating functionality using modern UI grids (like AG-Grid, Kendo UI Grid) paired with backend APIs.
    *   Using specialized tools (some claim to convert DataWindows, but results vary greatly and often need significant rework).
    *   Carefully analyzing and rewriting the data access and business logic embedded within them.
2.  **Business Logic Location:** Logic can be scattered – in window events, user objects (NVOs), PFC (PowerBuilder Foundation Classes) layers, embedded SQL, and stored procedures. Identifying, extracting, centralizing, and rewriting this logic into a modern backend service layer (.NET, Java, etc.) is critical.
3.  **Proprietary Features & Tight Coupling:** PowerBuilder has specific features and often encourages tight coupling between UI and data/logic. Modern architectures emphasize separation of concerns (frontend, backend API, database).
4.  **UI Paradigm Shift:** Migrating from a stateful, desktop-centric UI to a stateless web-based (React, Angular, Vue) or potentially a modern desktop framework (MAUI, WPF if staying desktop) requires a significant UI/UX redesign, not just a direct port.
5.  **Database Interaction:** PowerBuilder often uses embedded SQL or relies heavily on stored procedures. Modern approaches favor ORMs (like Entity Framework Core, Hibernate) or micro-ORMs (Dapper) and aim to keep business logic primarily in the application layer, not the database.
6.  **Skills Gap:** Finding developers proficient in *both* PowerBuilder (to understand the source) and modern target stacks can be difficult.
7.  **Testing:** Lack of automated tests in legacy PowerBuilder apps makes verifying the correctness of the migrated application challenging. Significant effort is needed to build a comprehensive test suite for the new application.
8.  **Migration Strategy:** A "big bang" rewrite is often risky and lengthy. The Strangler Fig pattern (gradually replacing parts of the PowerBuilder app with new services/UI) is often preferred but requires careful planning of interfaces.

---

**3. What challenges have you faced when transitioning an on-prem application to the cloud (Azure/AWS)?**

Common challenges include:

1.  **Security Transformation:** Moving from a perimeter-based security model (firewalls) to a cloud-native, identity-centric model (IAM, Zero Trust). Configuring security groups/NSGs, managing secrets securely (Key Vault/Secrets Manager), setting up proper IAM roles/policies, and ensuring compliance (HIPAA, GDPR, etc.) in the cloud requires new expertise.
2.  **Network Complexity & Latency:** Establishing secure and reliable connectivity (VPN/Direct Connect/ExpressRoute), understanding egress costs, dealing with potential latency issues between cloud services or between cloud and remaining on-prem systems.
3.  **Data Migration:** Moving large volumes of data securely and efficiently, minimizing downtime, ensuring data consistency, choosing the right tools (Azure Data Factory, AWS DMS), and handling database schema/version compatibility.
4.  **"Lift-and-Shift" Illusions:** Simply rehosting an application designed for on-prem often fails to yield significant cloud benefits (cost, scalability) and can sometimes perform *worse* or cost *more* if not optimized for the cloud environment (e.g., chatty I/O patterns).
5.  **Cost Management & Optimization:** Cloud billing is complex. Unexpected costs can arise from data transfer, storage transactions, over-provisioned resources, or forgotten test environments. Implementing tagging, budgets, alerts, and regular cost reviews is essential.
6.  **Skills Gap & Mindset Shift:** Teams need training on cloud platforms, services, and best practices (DevOps, Infrastructure-as-Code, serverless, containers). Shifting from managing servers to managing services requires a different operational mindset.
7.  **Dependency Management:** Unforeseen dependencies on specific on-prem hardware, software versions (OS, libraries), or hardcoded IP addresses that break when moved to the cloud.
8.  **Monitoring & Troubleshooting:** Traditional monitoring tools may not be sufficient. Learning and implementing cloud-native monitoring (CloudWatch, Azure Monitor) and distributed tracing is necessary for visibility.

---

**4. What factors would you consider when deciding whether to refactor, rewrite, or rehost a legacy application?**

The decision depends heavily on balancing business goals, technical feasibility, cost, and risk. Key factors:

1.  **Business Value & Strategic Importance:**
    *   **High Value/Strategic:** More likely to warrant investment in **Rewrite** or significant **Refactor** to maximize future agility and capability.
    *   **Low Value/Non-Strategic:** May be best **Retired** or **Rehosted** with minimal changes if it must be kept.
2.  **Technical Debt & Code Quality:**
    *   **High Debt/Poor Quality:** Makes **Refactoring** difficult and costly. A **Rewrite** might be cleaner and faster in the long run.
    *   **Manageable Debt/Decent Structure:** **Refactoring** is a viable option to incrementally improve.
3.  **Rate of Change & Agility Needs:**
    *   **High Change Frequency:** **Rewrite** or **Refactor** towards modern architectures (microservices, CI/CD) to enable faster releases. **Rehosting** provides minimal agility gains.
4.  **Cloud Native Goals:**
    *   **Leverage PaaS/Serverless/Scalability:** Requires **Refactor** or **Rewrite**. **Rehosting** limits the ability to use many cloud-native benefits.
5.  **Team Skills & Availability:**
    *   **Skills in Modern Tech:** Favors **Rewrite** or **Refactor**.
    *   **Limited Skills/Time:** **Rehost** might be the only feasible short-term option, potentially followed by later modernization.
6.  **Cost & Time Constraints:**
    *   **Limited Budget/Time:** **Rehost** is typically fastest and cheapest initially. **Rewrite** is usually the most expensive and time-consuming. **Refactor** falls in between. *However, TCO (Total Cost of Ownership) might be lower for Rewrite/Refactor long-term.*
7.  **Risk Tolerance:**
    *   **Low Risk Tolerance:** **Rehost** is often perceived as lowest risk (though hidden risks exist). **Rewrite** carries significant risk (project failure, budget overruns). **Refactor** offers incremental change, potentially managing risk better.
8.  **Application Architecture & Dependencies:**
    *   **Monolith with Tangled Dependencies:** Hard to **Refactor** incrementally. May necessitate a **Rewrite** or a careful **Rehost** followed by strangulation.
    *   **Modular Application:** Easier to **Refactor** or replace parts.

**General Guideline:**
*   **Rehost:** Quick migration needed, app is stable, little change expected, or as a first step before further modernization.
*   **Refactor:** Core logic is sound, but architecture needs improvement for cloud or maintainability. Incremental improvement is desired.
*   **Rewrite:** Application is strategically important but burdened by technical debt, requires significant functional changes, or needs a fundamental architectural shift (e.g., to microservices) to meet business goals.

---

**5. How would you approach designing a microservices architecture for a healthcare billing system?**

Designing microservices for healthcare billing requires careful consideration of domain complexity, data consistency, and stringent security/compliance needs (HIPAA).

1.  **Domain Decomposition (Bounded Contexts):** Identify core business capabilities that can operate semi-independently. Examples:
    *   **Patient Management:** Patient demographics, insurance details.
    *   **Payer Management:** Insurance company details, rules, fee schedules.
    *   **Service/Charge Capture:** Recording services rendered, CPT/HCPCS codes.
    *   **Claim Generation & Submission:** Creating electronic (EDI 837) or paper claims.
    *   **Claim Status Tracking:** Handling responses (EDI 277/999).
    *   **Adjudication & Remittance:** Processing payments/denials (EDI 835).
    *   **Payment Posting:** Applying payments/adjustments to patient accounts.
    *   **Patient Statements & Collections:** Generating bills for patient responsibility.
    *   **Reporting & Analytics:** Aggregating data for financial analysis.
2.  **Technology Choices (Per Service):** Select the best tech stack for each service's specific needs (e.g., a rules engine for adjudication, high-throughput processing for claim generation). Standardize on common concerns like logging, monitoring, and potentially communication protocols where sensible. Often .NET or Java are strong contenders for backend services.
3.  **Communication Patterns:**
    *   **API Gateway:** Single entry point for external clients (web UI, mobile app, external partners). Handles routing, authentication, rate limiting, potentially some request/response transformation.
    *   **Asynchronous Communication (Events/Messaging):** Use message queues (Kafka, RabbitMQ, Azure Service Bus, AWS SQS/SNS) for inter-service communication where eventual consistency is acceptable. E.g., `ChargeCaptured` event triggers `ClaimGeneration` service. This promotes decoupling and resilience.
    *   **Synchronous Communication (REST/gRPC):** Use for requests requiring an immediate response, but minimize direct synchronous calls between services to avoid tight coupling and cascading failures. Use resilient patterns like Retry and Circuit Breaker.
4.  **Data Management:**
    *   **Database Per Service:** Each microservice owns its data schema and storage. This prevents data coupling but introduces challenges in querying across services and maintaining consistency.
    *   **Eventual Consistency:** Accept that data across the system will be eventually consistent due to async communication. Design compensating transactions or sagas for complex workflows spanning multiple services (e.g., claim submission and payment posting).
    *   **Data Synchronization/Replication:** For reporting or specific cross-service queries, data might be aggregated into a dedicated reporting database or data warehouse via event streams or ETL processes.
5.  **Cross-Cutting Concerns:**
    *   **Security:** Centralized Identity Provider (e.g., using OAuth2/OIDC). Fine-grained authorization within each service. *Crucially: Encrypt PHI at rest and in transit. Implement robust auditing.* Apply RBAC/ABAC appropriate for healthcare roles.
    *   **Observability:** Implement distributed tracing (OpenTelemetry), centralized logging (ELK stack, Splunk, Datadog), and metrics/monitoring (Prometheus/Grafana, CloudWatch/Azure Monitor) across all services.
    *   **Configuration Management:** Externalize configuration (e.g., Spring Cloud Config, Azure App Configuration, AWS Systems Manager Parameter Store).
6.  **Deployment & Operations:**
    *   **Containerization (Docker):** Package each service independently.
    *   **Orchestration (Kubernetes):** Manage deployment, scaling, and resilience.
    *   **CI/CD Pipelines:** Independent pipelines per service for automated testing and deployment.

**Healthcare Specifics:** Pay extreme attention to HIPAA compliance – data encryption, access controls, audit trails for any PHI access/modification, secure handling of EDI transactions.

---

**6. How do you handle backward compatibility when modernizing legacy applications?**

Maintaining backward compatibility is crucial for phased rollouts and minimizing disruption to users or dependent systems. Strategies include:

1.  **API Versioning:** When changing API contracts (requests, responses):
    *   **URL Versioning:** `/api/v1/resource`, `/api/v2/resource` (simple, explicit).
    *   **Header Versioning:** `Accept: application/vnd.myapi.v1+json` or custom header `X-API-Version: 2` (cleaner URLs).
    *   **Query String Versioning:** `/api/resource?version=2` (less common for major changes).
    Maintain older versions alongside new ones until clients migrate.
2.  **Adapter/Facade Pattern:** Introduce an intermediary layer (the adapter/facade) that exposes the old interface but translates calls to the new, modernized backend system. This hides the modernization complexity from existing clients.
3.  **Strangler Fig Pattern:** Gradually route traffic for specific features or data segments from the legacy system to the new system. The old system remains operational for non-migrated parts. An API gateway or load balancer can manage this routing.
4.  **Database Compatibility:**
    *   **Expand/Contract Pattern:** For schema changes: Add new columns/tables first (expand), deploy code using them, then (later) remove old columns/tables (contract). Avoid breaking changes like renaming or deleting columns used by the old application version.
    *   **Views/Stored Procedures:** Create database views or procedures that mimic the old schema structure, querying the new structure underneath, for components still expecting the old format.
    *   **Dual Writes:** Temporarily write data to both the old and new databases/schemas during migration to keep them in sync, though this adds complexity and potential consistency issues.
5.  **Feature Flags/Toggles:** Deploy new code/features but keep them disabled via configuration (feature flags). Enable them gradually for specific users or globally once validated. This allows decoupling deployment from release and provides a quick rollback mechanism.
6.  **Contract Testing:** Use tools like Pact to define and verify the contracts (interactions) between service consumers and providers, ensuring that changes in one don't break the other unexpectedly.

The key is clear communication with consumers of the application/API and providing a reasonable timeframe and support for them to migrate to newer versions.

---

**7. Walk me through your experience with .NET.**

My experience with .NET spans its evolution:

*   **Early Days (.NET Framework 1.x - 4.x):** Started with building Windows Forms and ASP.NET Web Forms applications. Used ADO.NET for data access, later adopting early versions of Entity Framework. Worked on WCF services for SOA architectures. Primarily C# development within Visual Studio on Windows.
*   **Rise of Modern Web & API (.NET Framework 4.5+, ASP.NET MVC, Web API):** Transitioned to building more modern web applications using ASP.NET MVC and RESTful services with ASP.NET Web API. Embraced ORMs like Entity Framework more fully, utilized LINQ extensively. Focused on dependency injection and better architectural patterns (Layered, Onion).
*   **Cross-Platform Era (.NET Core 1.x - 3.1, .NET 5/6/7/8):** Actively adopted .NET Core for its cross-platform capabilities, performance improvements, and modern design. Built numerous ASP.NET Core APIs and web applications, leveraging built-in DI, configuration, logging. Migrated several .NET Framework applications to .NET Core/5+. Gained experience deploying .NET Core apps to Linux, Docker containers, and cloud platforms (Azure, AWS). Used EF Core for data access.
*   **Cloud Native & Microservices:** Designed and implemented .NET-based microservices using ASP.NET Core, deployed them in containers orchestrated by Kubernetes (AKS/EKS), and utilized cloud services like Azure Functions/AWS Lambda for serverless compute, Azure Service Bus/AWS SQS for messaging, and managed databases (Azure SQL, Cosmos DB, RDS, DynamoDB).
*   **Tooling & Ecosystem:** Proficient with Visual Studio, VS Code, .NET CLI. Experience with package management (NuGet), unit testing frameworks (xUnit, NUnit, MSTest), mocking libraries (Moq), and CI/CD tools (Azure DevOps, GitHub Actions).
*   **Key Concepts:** Deep understanding of the CLR, Garbage Collection, async/await programming model, LINQ, delegates, events, generics, and core BCL (Base Class Library) components.

In summary, I've used .NET to build a wide range of applications – from legacy desktop and web forms to modern, cross-platform, cloud-native APIs and microservices, adapting to the framework's evolution over the years.

---

**8. What are the differences between .NET Framework and .NET Core, and when would you choose one over the other?**

| Feature          | .NET Framework                                | .NET Core (and .NET 5+)                     |
| :--------------- | :-------------------------------------------- | :------------------------------------------ |
| **Platform**     | Primarily Windows                             | Cross-platform (Windows, macOS, Linux)      |
| **Architecture** | Monolithic installation                       | Modular, side-by-side installation          |
| **Performance**  | Generally good                                | Optimized for higher performance & lower memory |
| **Open Source**  | Partially open source                         | Fully open source                           |
| **Deployment**   | Requires framework installed on target machine | Self-contained or framework-dependent deploy |
| **API Surface**  | Large, mature, includes Windows-specific APIs | Modernized, cross-platform focused, smaller initially but growing. Missing some Windows-only APIs (e.g., WCF Server, WinForms/WPF cross-platform). |
| **Web Stack**    | ASP.NET (Web Forms, MVC, Web API)             | ASP.NET Core (unified MVC & API, Razor Pages) |
| **Compatibility**| Good backward compatibility within Framework | Breaking changes between major versions initially, more stable now. Good path forward from Core 3.1 to .NET 5/6/7/8. |
| **Development**  | Primarily Visual Studio on Windows            | Visual Studio, VS Code, CLI on any platform |

**When to Choose Which (.NET 5+ is the successor to both, so "Core" below implies Core 3.1 or the modern .NET 5+ line):**

*   **Choose .NET Framework (Maintenance Mode):**
    *   You need to **maintain an existing .NET Framework application** with no immediate plans/budget to migrate.
    *   Your application heavily relies on **Windows-specific APIs** or technologies not available/ported to .NET Core/.NET 5+ (e.g., WCF server hosting, some COM interop scenarios, WF, ASP.NET Web Forms without Blazor migration).
    *   You have dependencies on third-party libraries that only target .NET Framework.

*   **Choose .NET Core / .NET 5+ (Recommended for New Development):**
    *   You are starting **any new application**.
    *   You need **cross-platform capabilities** (run on Linux, macOS, Docker containers).
    *   **Performance and scalability** are critical requirements.
    *   You want to build **microservices** or **cloud-native applications**.
    *   You prefer **open-source technologies**.
    *   You want to take advantage of the **latest language features** and framework improvements (as innovation is focused here).
    *   You are **modernizing** an existing .NET Framework application.

**In essence, .NET 5/6/7/8+ is the future of .NET. Use it for all new development unless specific legacy constraints force you onto .NET Framework.**

---

**9. Can you explain the Garbage Collection (GC) mechanism in .NET and how it affects performance?**

The .NET Garbage Collector (GC) is an automatic memory manager. Its primary job is to reclaim memory occupied by objects that are no longer reachable by the application, preventing memory leaks and relieving developers from manual memory management (like `malloc`/`free` in C/C++).

**Mechanism:**

1.  **Managed Heap:** .NET allocates memory for reference types (objects) on the managed heap.
2.  **Generations:** The heap is divided into generations to optimize collection frequency:
    *   **Generation 0 (Gen 0):** Where all new, small objects are initially allocated. Collections happen most frequently here, as many objects have short lifetimes (e.g., local variables in a method).
    *   **Generation 1 (Gen 1):** Objects that survive a Gen 0 collection are promoted to Gen 1. It acts as a buffer between short-lived and long-lived objects. Collections are less frequent than Gen 0.
    *   **Generation 2 (Gen 2):** Objects that survive a Gen 1 collection are promoted to Gen 2. This holds long-lived objects (e.g., static objects, singleton service instances). Gen 2 collections are the least frequent but most expensive, as they often involve collecting the entire heap (Gen 0, 1, and 2).
    *   **Large Object Heap (LOH):** Objects larger than a certain threshold (currently ~85KB) are allocated directly on the LOH. The LOH is collected less frequently (typically during Gen 2 collections) and is *not compacted* by default (until recent .NET versions introduced improvements), which can lead to fragmentation.
3.  **Mark-Sweep-Compact:** The GC typically works as follows:
    *   **Mark:** Starting from application roots (static fields, local variables on thread stacks, CPU registers), the GC traverses the object graph and marks all reachable objects.
    *   **Sweep:** The GC scans the heap and identifies unmarked objects (garbage). Their memory is considered free.
    *   **Compact (Optional but common for Gen 0/1/2):** The GC compacts the heap by moving surviving objects together, reducing fragmentation and increasing allocation speed for new objects. Pointers to moved objects are updated.

**Performance Effects:**

*   **GC Pauses ("Stop the World"):** During a collection (especially Gen 2 or LOH), the GC often needs to pause application threads to safely inspect the heap and move objects. These pauses can range from microseconds to seconds, impacting application responsiveness and throughput, particularly for latency-sensitive applications (web servers, real-time systems).
*   **CPU Usage:** GC operations consume CPU cycles. Frequent or lengthy collections can significantly increase overall CPU load.
*   **Memory Usage Patterns:** Applications that allocate excessively (especially large objects or short-lived objects in tight loops) trigger more frequent GCs, increasing pauses and CPU usage.
*   **Heap Fragmentation:** Particularly on the LOH (historically), fragmentation could lead to `OutOfMemoryException` even if total free memory exists, because no single free block is large enough for a requested allocation.

**Optimization:** Minimize GC pressure by reducing allocations (object pooling, using `structs` appropriately, reusing objects), avoiding large object allocations where possible, properly implementing `IDisposable` for unmanaged resources, and choosing the right GC mode (Workstation vs. Server GC – Server GC is optimized for throughput on multi-core machines).

---

**10. What are some best practices for handling asynchronous programming in .NET (e.g., async/await, Task Parallel Library)?**

Asynchronous programming is crucial for I/O-bound operations (network calls, database access, file system access) to keep applications responsive and scalable.

1.  **Use `async`/`await` for I/O-Bound Operations:** This is the primary pattern. It frees up the calling thread while waiting for the I/O operation to complete, improving scalability (especially in server applications like ASP.NET Core).
2.  **"Async All the Way Up":** If you call an async method, your method should generally also be `async` and `await` the call. Avoid mixing blocking and async code (`.Result`, `.Wait()`) as it can lead to deadlocks, especially in contexts with a SynchronizationContext (like UI apps or older ASP.NET).
3.  **Avoid `async void`:** Except for top-level event handlers (like button clicks in UI frameworks). `async void` methods have different error handling semantics (uncaught exceptions usually crash the process) and are difficult to test or compose. Prefer `async Task` or `async Task<T>`.
4.  **Use `ConfigureAwait(false)` in Library Code:** In general-purpose library code (not application-level code like controllers or UI logic), use `await someTask.ConfigureAwait(false);`. This prevents the continuation from trying to resume on the original context (e.g., UI thread, ASP.NET request context), reducing the risk of deadlocks and potentially improving performance slightly. In modern ASP.NET Core, the SynchronizationContext is gone, making this less critical but still good practice for libraries.
5.  **Use `CancellationToken` for Cancellation:** Pass `CancellationToken` through your async methods to allow long-running operations to be cancelled gracefully. Check `cancellationToken.IsCancellationRequested` periodically or pass it to async methods that support it (like `HttpClient` calls or `EF Core` async queries).
6.  **Use `Task.WhenAll` for Concurrent Independent Operations:** When you need to perform multiple independent async operations and wait for all of them to complete, use `Task.WhenAll` instead of awaiting them sequentially.
7.  **Use `Task.WhenAny` for Redundancy or Timeouts:** Use `Task.WhenAny` when you only need the result of the first operation to complete (e.g., querying multiple redundant services) or to implement timeouts (e.g., `await Task.WhenAny(operationTask, Task.Delay(timeout))`).
8.  **Understand `Task` vs. `ValueTask<T>`:** For performance-critical code where an async method might complete synchronously very often, consider returning `ValueTask<T>`. It's a struct that can wrap either a `T` (for sync completion) or a `Task<T>` (for async completion), avoiding heap allocation in the synchronous case. Use judiciously as it has complexities.
9.  **Task Parallel Library (TPL) for CPU-Bound Work:** Use `Task.Run()` to offload *CPU-bound* work to a background thread pool thread, preventing it from blocking a sensitive thread (like the UI thread). Do *not* use `Task.Run()` simply to call an I/O-bound async method – just `await` the I/O-bound method directly. TPL Dataflow is useful for more complex producer-consumer or pipeline scenarios.

---

**11. Describe how you would architect a secure and scalable API in .NET for patient registration.**

Architecting a patient registration API requires a strong focus on security (HIPAA, PII/PHI protection) and scalability.

**Architecture:** ASP.NET Core is the natural choice.

1.  **Layered/Clean Architecture:**
    *   **API Layer (ASP.NET Core):** Controllers handle HTTP requests/responses. Responsible for input validation (Data Annotations, FluentValidation), authentication/authorization checks, mapping DTOs (Data Transfer Objects). Thin controllers.
    *   **Application/Business Logic Layer:** Contains use cases/commands/queries (e.g., `RegisterPatientCommand`). Orchestrates validation, interacts with domain models, calls data access. No HTTP or database concerns here.
    *   **Domain Layer:** Contains core domain entities (e.g., `Patient`, `Address`, `Insurance`), value objects, and domain logic/rules. Framework-agnostic.
    *   **Infrastructure Layer:** Implements interfaces defined in the Application layer. Handles external concerns:
        *   **Data Access:** Using EF Core to interact with the database. Repository pattern often used.
        *   **External Services:** Clients for interacting with other APIs (e.g., address verification, insurance eligibility).
        *   **Cross-Cutting Concerns:** Logging, Caching implementations.

**Security:** Multi-layered approach:

1.  **Transport Security:** Enforce HTTPS only (HSTS).
2.  **Authentication:** Use a standard, robust mechanism like OAuth 2.0 / OpenID Connect with JWT bearer tokens issued by a trusted Identity Provider (e.g., Azure AD B2C, Okta, IdentityServer). The API validates the token signature, issuer, audience, and expiry.
3.  **Authorization:** Implement authorization checks within the API:
    *   **Role-Based Access Control (RBAC):** Use `[Authorize(Roles = "Registrar, Admin")]` attributes on controllers/actions.
    *   **Policy-Based Authorization:** Define more granular policies (e.g., "CanRegisterPatientInAssignedClinic") for complex rules.
4.  **Input Validation:** Rigorously validate all incoming data (DTOs) to prevent injection attacks (SQLi, XSS indirectly), ensure data integrity, and check for required fields, formats, lengths.
5.  **PHI/PII Protection:**
    *   **Encryption:** Encrypt sensitive data (like SSN, potentially address/phone) *at rest* in the database (e.g., using SQL Server Always Encrypted, TDE, or application-level encryption) and always *in transit* (HTTPS).
    *   **Data Minimization:** Only collect and store data that is absolutely necessary.
    *   **Audit Logging:** Log all access and modifications to patient data, including who, what, and when.
6.  **API Security Best Practices:**
    *   **Rate Limiting:** Prevent abuse and DoS attacks.
    *   **Helmet/Security Headers:** Add headers like `X-Content-Type-Options`, `X-Frame-Options`, `Content-Security-Policy`.
    *   **Error Handling:** Don't leak sensitive information or stack traces in error responses. Return generic error messages.
    *   **Secret Management:** Store API keys, connection strings, certificates securely using Azure Key Vault, AWS Secrets Manager, or user secrets/.NET Secret Manager for development.

**Scalability:**

1.  **Stateless API:** Ensure API endpoints are stateless. State should be managed by the client or stored in a distributed cache/database if needed. Allows easy horizontal scaling.
2.  **Asynchronous Operations:** Use `async`/`await` throughout for all I/O operations (database calls, external API calls) to maximize thread utilization under load.
3.  **Efficient Data Access:**
    *   Use EF Core efficiently: async methods (`ToListAsync`, `SaveChangesAsync`), projection (`Select`) to query only needed data, compiled queries for hot paths.
    *   Implement appropriate database indexing.
4.  **Caching:** Use distributed caching (Redis, Memcached) for frequently accessed, relatively static data (e.g., lists of states, potentially payer information) to reduce database load. Implement cache invalidation strategies carefully.
5.  **Horizontal Scaling:** Deploy multiple instances of the API behind a load balancer (e.g., Azure Load Balancer, AWS ELB). Can be automated with Azure App Service scale-out or Kubernetes Horizontal Pod Autoscaler (HPA).
6.  **Database Scaling:** The database often becomes the bottleneck. Strategies include:
    *   Read Replicas: Offload read traffic.
    *   Vertical Scaling: Increase DB server resources.
    *   Sharding: Partition data across multiple databases (more complex).
7.  **Background Processing:** For non-critical post-registration tasks (e.g., sending welcome emails, triggering downstream workflows), use a background job queue (Hangfire, Azure Functions with Queue Trigger, AWS Lambda with SQS) to avoid blocking the registration response.

**Deployment:** Containerize the application (Docker) and deploy to a scalable platform like Azure Kubernetes Service (AKS), Azure App Service, AWS Elastic Beanstalk, or AWS EKS/ECS. Use CI/CD pipelines for automated builds, testing, and deployments. Implement health checks (`/health` endpoint) for the load balancer.

---

**12. How would you optimize a high-traffic billing application running in Java?**

Optimizing a high-traffic Java billing application involves a multi-faceted approach:

1.  **Profiling & Measurement:** *First, measure!* Use profiling tools (JProfiler, YourKit, VisualVM, Dynatrace, Datadog APM) to identify bottlenecks:
    *   CPU hotspots (which methods consume most CPU).
    *   Memory allocation patterns (excessive object creation leading to GC pressure).
    *   Thread contention (locks).
    *   Slow database queries or external service calls.
2.  **JVM Tuning:**
    *   **Heap Size:** Set appropriate `-Xms` (initial) and `-Xmx` (maximum) heap sizes based on profiling and load testing. Avoid excessive sizing (can increase GC pause times) or undersizing (leads to `OutOfMemoryError`).
    *   **GC Algorithm:** Choose the right Garbage Collector. For high-throughput, low-latency applications, G1GC is often a good default. For very large heaps or extremely low pause time requirements, explore ZGC or Shenandoah (available in newer JDK versions). Tune GC parameters based on observed behavior.
3.  **Code & Algorithm Optimization:**
    *   **Reduce Object Allocation:** Reuse objects where possible (object pooling), use primitive types instead of wrappers when appropriate, avoid unnecessary object creation in loops. String concatenation (`+`) in loops is a common culprit; use `StringBuilder`.
    *   **Efficient Data Structures:** Use appropriate collections (e.g., `ArrayList` vs. `LinkedList`, `HashMap` vs. `TreeMap`) based on usage patterns.
    *   **Caching:** Implement caching at various levels:
        *   **Application-Level Cache:** Use libraries like Ehcache, Caffeine, or Guava Cache for frequently accessed data within a single instance.
        *   **Distributed Cache:** Use Redis or Hazelcast for data shared across multiple instances, reducing database load.
4.  **Concurrency & Threading:**
    *   **Use `java.util.concurrent`:** Leverage efficient concurrent collections (`ConcurrentHashMap`), executors (`ExecutorService`), and synchronization primitives (`ReentrantLock`, `Semaphore`) instead of basic `synchronized` blocks where possible.
    *   **Minimize Lock Scope:** Keep critical sections protected by locks as small as possible.
    *   **Avoid Blocking:** Use asynchronous processing (see below) rather than blocking threads waiting for I/O.
5.  **Database Optimization:**
    *   **Indexing:** Ensure appropriate database indexes exist for common query predicates and joins. Analyze query plans (`EXPLAIN`).
    *   **Query Optimization:** Rewrite inefficient queries. Select only necessary columns. Use batch updates/inserts where applicable.
    *   **Connection Pooling:** Use a robust connection pool (HikariCP is highly recommended) and tune its size appropriately (not too large, not too small).
    *   **Database Scaling:** Consider read replicas to offload read traffic. For extreme write loads, sharding might be necessary.
6.  **Asynchronous Processing:**
    *   For long-running or I/O-bound tasks within the billing process (e.g., generating complex reports, sending notifications, calling external payment gateways), use asynchronous patterns:
        *   **Message Queues:** Offload tasks to background workers via Kafka, RabbitMQ, JMS, or cloud equivalents (SQS, Service Bus).
        *   **`CompletableFuture`:** Compose asynchronous operations within the application.
7.  **Infrastructure Scaling:**
    *   **Load Balancing:** Distribute traffic across multiple application instances.
    *   **Horizontal Scaling:** Add more application instances (requires the application to be stateless or manage state externally).
    *   **CDN:** Use a Content Delivery Network for static assets if applicable.
8.  **Network:** Minimize chatty interactions between services or between the application and the database. Use efficient serialization formats (e.g., Protocol Buffers over JSON where appropriate).

Optimization is an iterative process: profile, identify bottleneck, optimize, measure again, repeat.

---

**13. What is your experience with Azure and AWS?**

I have significant hands-on experience designing, deploying, and managing applications on both Azure and AWS. My experience includes:

*   **Core Compute:**
    *   **Azure:** Virtual Machines, App Services (including Web Apps, API Apps, Functions), Azure Kubernetes Service (AKS), Container Instances.
    *   **AWS:** EC2 instances, Elastic Beanstalk, Lambda, Elastic Kubernetes Service (EKS), Fargate, ECS.
*   **Storage:**
    *   **Azure:** Blob Storage, File Storage, Queue Storage, Managed Disks, Azure NetApp Files.
    *   **AWS:** S3, EBS, EFS, SQS.
*   **Databases:**
    *   **Azure:** Azure SQL Database (including Hyperscale, Serverless), Cosmos DB, Azure Cache for Redis, Database for PostgreSQL/MySQL.
    *   **AWS:** RDS (various engines like PostgreSQL, MySQL, SQL Server), Aurora, DynamoDB, ElastiCache (Redis/Memcached).
*   **Networking:**
    *   **Azure:** Virtual Networks (VNets), Subnets, Network Security Groups (NSGs), VPN Gateway, ExpressRoute, Azure Load Balancer, Application Gateway, Azure Front Door, Private Link.
    *   **AWS:** Virtual Private Cloud (VPC), Subnets, Security Groups, NACLs, VPN Gateway, Direct Connect, Elastic Load Balancing (ALB/NLB), CloudFront, PrivateLink.
*   **Security & Identity:**
    *   **Azure:** Azure Active Directory (Azure AD / Entra ID), Azure AD B2C, Key Vault, Security Center (Defender for Cloud), IAM (RBAC).
    *   **AWS:** Identity and Access Management (IAM), Cognito, Secrets Manager, Security Hub, GuardDuty, KMS.
*   **DevOps & Monitoring:**
    *   **Azure:** Azure DevOps (Repos, Pipelines, Boards, Artifacts), Azure Monitor (Metrics, Logs/Log Analytics, Application Insights), ARM templates, Bicep.
    *   **AWS:** CodeCommit, CodeBuild, CodeDeploy, CodePipeline, CloudWatch (Metrics, Logs, Alarms), CloudFormation, CDK.
*   **Cross-Platform Tools:** Experience using Terraform for Infrastructure-as-Code across both platforms.
*   **Migration & Modernization:** Involved in migrating on-prem applications (including .NET and Java) to both clouds using various strategies (Rehost, Refactor, Rearchitect). Deployed containerized applications and serverless functions.
*   **Cost Management:** Familiar with cost calculators, tagging strategies, budgets/alerts, and optimization techniques (right-sizing, reserved instances/savings plans) on both platforms.

I am comfortable choosing the appropriate services based on requirements, designing resilient and scalable architectures, implementing security best practices, automating deployments, and managing resources effectively on either cloud.

---

**14. What are some best practices for deploying .NET applications in Azure App Services or AWS Lambda?**

**General Best Practices (Apply to Both):**

1.  **CI/CD Pipelines:** Automate builds, tests, and deployments using Azure DevOps, GitHub Actions, Jenkins, AWS CodePipeline, etc.
2.  **Infrastructure as Code (IaC):** Define and manage your App Service Plan/App Service or Lambda function and related resources (IAM roles, API Gateway endpoints) using Bicep/ARM (Azure) or CloudFormation/SAM/CDK/Terraform (AWS).
3.  **Configuration Management:** Externalize configuration (connection strings, API keys).
    *   **App Service:** Use Application Settings (promoted as environment variables), potentially backed by Azure Key Vault references.
    *   **Lambda:** Use Environment Variables, potentially retrieving secrets from AWS Secrets Manager or Systems Manager Parameter Store at runtime.
4.  **Logging & Monitoring:** Implement structured logging (e.g., using Serilog with appropriate sinks).
    *   **App Service:** Integrate with Application Insights for comprehensive monitoring, distributed tracing, and log aggregation.
    *   **Lambda:** Leverage CloudWatch Logs (default) and CloudWatch Metrics. Enable X-Ray for distributed tracing.
5.  **Health Checks:** Implement health check endpoints (`/health`, `/ready`) for load balancers or orchestration systems to monitor application health.
6.  **Security:**
    *   **Least Privilege:** Ensure the App Service's Managed Identity or Lambda's Execution Role has only the minimum permissions required.
    *   **Secure Dependencies:** Regularly scan dependencies for vulnerabilities.

**Azure App Service Specific Best Practices:**

1.  **Choose the Right Tier:** Select an App Service Plan tier (Free, Basic, Standard, Premium, Isolated) that matches performance, scalability, and feature needs (e.g., Deployment Slots, VNet integration require Standard+).
2.  **Deployment Slots:** Use deployment slots (e.g., 'staging') for zero-downtime deployments. Deploy to staging, warm up, test, then swap with production. Also useful for A/B testing.
3.  **Auto-Scaling:** Configure auto-scaling rules based on metrics (CPU, memory, queue length) to handle varying loads cost-effectively.
4.  **Managed Identity:** Use Managed Identity for secure, credential-free access to other Azure resources (Key Vault, SQL Database, Blob Storage).
5.  **Networking:** Secure the App Service using VNet integration and Private Endpoints if necessary to restrict access. Configure Access Restrictions.
6.  **Platform Features:** Leverage built-in features like Authentication/Authorization, Backups, Custom Domains & SSL.
7.  **Publish Method:** Use Web Deploy (from Visual Studio, Azure DevOps, GitHub Actions) or Zip Deploy. Consider Run-From-Package for improved reliability and faster cold starts.

**AWS Lambda (.NET Runtime) Specific Best Practices:**

1.  **Function Granularity:** Keep functions small, focused on a single task (Single Responsibility Principle).
2.  **Manage Cold Starts:** Be aware of cold starts (latency on first invocation after idle). Strategies:
    *   Keep deployment package size small (tree-shaking, minimize dependencies).
    *   Use Provisioned Concurrency for latency-sensitive functions (at extra cost).
    *   Choose appropriate memory size (more memory = more CPU, potentially faster initialization).
    *   Use .NET ReadyToRun (R2R) compilation.
3.  **Dependency Injection:** Use the built-in `Microsoft.Extensions.DependencyInjection` configured in the function's startup or constructor for managing dependencies.
4.  **Package Size:** Optimize the deployment package size (.zip file). Avoid including unnecessary SDKs or large libraries. Use the .NET Lambda tooling's trimming options.
5.  **IAM Permissions:** Define granular IAM execution roles for each function following the principle of least privilege.
6.  **State Management:** Lambda functions should ideally be stateless. Persist state in external services like DynamoDB, S3, or RDS.
7.  **Error Handling & Retries:** Implement robust error handling. Understand how Lambda integrates with event sources (e.g., SQS, API Gateway) regarding retries and dead-letter queues (DLQs).
8.  **API Gateway Integration:** When using Lambda behind API Gateway, configure mappings, authorization (IAM, Cognito User Pools, Lambda Authorizers), request validation, and stage variables effectively.
9.  **Tooling:** Use the AWS Toolkit for Visual Studio, .NET CLI Lambda templates, or Serverless Framework / AWS SAM / CDK for development and deployment.

***
Okay, here are questions and answers for the topics you listed.

---

**React**

1.  **Topic: React - Virtual DOM**
    *   **Q:** What is the Virtual DOM in React, and why is it used?
    *   **A:** The Virtual DOM (VDOM) is an in-memory representation or abstraction of the actual browser DOM. React uses it to optimize updates. When state changes, React first updates the VDOM, then compares ("diffs") the updated VDOM with a previous snapshot. It calculates the minimal set of changes needed and applies only those changes to the real DOM, improving performance by reducing direct and potentially costly DOM manipulations.

2.  **Topic: React - Keys**
    *   **Q:** Why are `keys` important when rendering lists of elements in React?
    *   **A:** `Keys` help React identify which items in a list have changed, been added, or been removed. They should be stable, unique among siblings, and predictable. Using keys allows React to efficiently update the UI by matching elements between the previous and current renders, preventing unnecessary re-renders, state loss in list items, and potential bugs. Index should generally be avoided as a key if the list order can change or items can be inserted/deleted.

3.  **Topic: React - State Management**
    *   **Q:** What is state management in React, and what are some common approaches?
    *   **A:** State management refers to managing data that changes over time within a React application and affects the UI. It involves how state is stored, accessed, and updated. Common approaches include:
        *   **Local Component State:** Using `useState` or `useReducer` for state confined to a single component or its immediate children.
        *   **Context API:** Built-in React mechanism for sharing state across the component tree without prop drilling. Often combined with `useReducer` for more complex state logic.
        *   **External Libraries:** Libraries like Redux, Zustand, MobX, or Recoil provide more robust solutions for managing complex, application-wide state, often with features like middleware, dev tools integration, and optimized updates.

4.  **Topic: React - Hooks**
    *   **Q:** What are React Hooks, and what problem do they solve?
    *   **A:** Hooks are functions (like `useState`, `useEffect`, `useContext`) that let you "hook into" React state and lifecycle features from functional components. They solve the problem of needing class components solely for state or lifecycle methods, allowing developers to use simpler functional components for almost all use cases. Hooks promote code reuse, composition, and make complex components easier to understand.

5.  **Topic: React - Lifecycle Methods**
    *   **Q:** Explain the main phases of a React class component's lifecycle and name a key method for each (or its Hook equivalent).
    *   **A:** Class components have three main lifecycle phases:
        *   **Mounting:** The component is being created and inserted into the DOM. Key Method: `componentDidMount()` (runs after mounting). Hook Equivalent: `useEffect(() => { /* setup */ return () => { /* cleanup */ }; }, [])`.
        *   **Updating:** The component is re-rendering due to changes in props or state. Key Method: `componentDidUpdate()` (runs after updating). Hook Equivalent: `useEffect(() => { /* effect for update */ }, [dependency1, dependency2])`.
        *   **Unmounting:** The component is being removed from the DOM. Key Method: `componentWillUnmount()` (runs just before unmounting). Hook Equivalent: The cleanup function returned from `useEffect`.

6.  **Topic: React - Components**
    *   **Q:** What are React Components, and what are the two main types?
    *   **A:** Components are the fundamental building blocks of React applications. They are independent, reusable pieces of UI. They accept inputs called "props" and return React elements describing what should appear on the screen. The two main types are:
        *   **Functional Components:** Simple JavaScript functions that accept props and return JSX. With Hooks, they can manage state and lifecycle effects. This is the modern, preferred way.
        *   **Class Components:** ES6 classes that extend `React.Component`. They have built-in state management (`this.state`) and lifecycle methods.

7.  **Topic: React - Form Validation**
    *   **Q:** How is form validation typically handled in React?
    *   **A:** Form validation in React is often handled using controlled components, where the component's state holds the form data. Validation logic can be implemented:
        *   **On Change:** Validate input as the user types.
        *   **On Blur:** Validate when a field loses focus.
        *   **On Submit:** Validate all fields when the user tries to submit the form.
        State is used to track input values and error messages, which are then conditionally rendered in the UI. Libraries like `Formik` or `React Hook Form` can simplify complex form handling and validation.

8.  **Topic: React - Code Review**
    *   **Q:** What are key aspects to look for during a React code review?
    *   **A:** Key aspects include:
        *   **Component Design:** Are components small, focused, and reusable? Is logic separated appropriately (e.g., UI vs. business logic)?
        *   **State Management:** Is state managed effectively? Is the chosen approach appropriate (local, context, library)? Is state being lifted unnecessarily or is prop drilling excessive?
        *   **Props:** Are prop types defined (PropTypes or TypeScript)? Are props destructured cleanly?
        *   **Keys:** Are keys used correctly and effectively in lists?
        *   **Hooks Usage:** Are Hooks used correctly (following rules of Hooks)? Is `useEffect` dependency array correct? Is cleanup handled?
        *   **Performance:** Are there potential performance bottlenecks (e.g., unnecessary re-renders, large computations in render)?
        *   **Readability & Consistency:** Is the code clean, well-formatted, and consistent with project conventions?
        *   **Testing:** Are there corresponding unit or integration tests?

---

**Node.js**

9.  **Topic: Node - Architecture**
    *   **Q:** Describe the basic architecture of Node.js.
    *   **A:** Node.js uses an event-driven, non-blocking I/O model built on Google's V8 JavaScript engine. It operates on a single main thread with an event loop. When an asynchronous I/O operation (like reading a file or making a network request) is initiated, Node.js delegates it to the underlying system (often using a worker thread pool like libuv) and continues executing other JavaScript code. When the I/O operation completes, a callback (or Promise resolution) is placed onto the event queue, which the event loop processes when the call stack is empty. This allows Node.js to handle many concurrent connections efficiently without needing multiple threads for each connection.

10. **Topic: Node - Dependencies**
    *   **Q:** How are dependencies managed in a Node.js project?
    *   **A:** Dependencies (external libraries or modules) are managed using a package manager, typically `npm` (Node Package Manager) or `yarn`.
        *   `package.json`: A manifest file listing project metadata, scripts, and dependencies (`dependencies`, `devDependencies`).
        *   `package-lock.json` (or `yarn.lock`): Automatically generated file that locks down the exact versions of all installed dependencies and their sub-dependencies, ensuring consistent installations across different environments.
        *   `node_modules` folder: Where the actual dependency code is downloaded and stored.
        Commands like `npm install <package>`, `npm uninstall <package>`, and `npm update` are used to manage packages.

11. **Topic: Node - Database**
    *   **Q:** How does a Node.js application typically interact with a database?
    *   **A:** Node.js applications interact with databases using database drivers or Object-Relational Mappers (ORMs) / Object-Document Mappers (ODMs).
        *   **Drivers:** Low-level libraries specific to a database (e.g., `pg` for PostgreSQL, `mysql2` for MySQL, `mongodb` for MongoDB) that provide methods to connect and execute raw queries/commands.
        *   **ORMs/ODMs:** Higher-level abstractions (e.g., Sequelize, Prisma, TypeORM for SQL; Mongoose for MongoDB) that map database tables/collections to JavaScript/TypeScript objects, simplifying data access, migrations, and validation.
        All database operations in Node.js are typically asynchronous, using callbacks, Promises (`async`/`await`), to avoid blocking the event loop.

12. **Topic: Node - nextTick**
    *   **Q:** What is `process.nextTick()` in Node.js, and how does it differ from `setImmediate()`?
    *   **A:** `process.nextTick()` defers the execution of a function until the *very next* phase of the event loop, immediately after the current operation completes but *before* any other I/O events or timers are processed. Callbacks passed to `nextTick` are executed before callbacks passed to `setImmediate`. `setImmediate()` schedules a callback to run in the "check" phase of the event loop, which occurs after the "poll" phase (I/O) and "timer" phases. Use `nextTick` sparingly, as recursive calls can starve the event loop, blocking I/O.

13. **Topic: Node - Static Files**
    *   **Q:** How are static files typically served in a Node.js application (e.g., using Express)?
    *   **A:** In frameworks like Express, static files (HTML, CSS, JavaScript, images) are typically served using built-in middleware. For Express, this is `express.static()`. You configure the middleware by providing the path to the directory containing the static assets (e.g., `app.use(express.static('public'))`). When a request comes in that matches a file in the specified directory, the middleware serves that file directly without hitting other routes.

14. **Topic: Node.js - Code Review**
    *   **Q:** What are important points to consider during a Node.js code review?
    *   **A:** Key points include:
        *   **Asynchronous Patterns:** Correct use of Callbacks, Promises, and especially `async`/`await`. Proper error handling in async operations.
        *   **Error Handling:** Robust error handling strategy (e.g., centralized error handling middleware, distinguishing operational vs. programmer errors). Are errors being logged appropriately?
        *   **Security:** Checking for common vulnerabilities like SQL injection, Cross-Site Scripting (XSS), insecure dependency usage, proper input validation, rate limiting.
        *   **Performance:** Avoiding blocking operations on the main thread, efficient database queries, proper use of streams, caching strategies.
        *   **Code Structure:** Modularity (separating concerns), adherence to project structure conventions, readability.
        *   **Dependency Management:** Using appropriate packages, keeping them updated, checking for known vulnerabilities (`npm audit`).
        *   **Testing:** Adequate test coverage (unit, integration, end-to-end).
        *   **Logging:** Sufficient and structured logging for monitoring and debugging.

---

**.NET**

15. **Topic: .NET - Entity Framework**
    *   **Q:** What is Entity Framework (EF) in .NET?
    *   **A:** Entity Framework (specifically EF Core in modern .NET) is an open-source Object-Relational Mapper (ORM) for .NET applications. It enables developers to work with databases using .NET objects, eliminating the need for most of the data-access code (like writing ADO.NET or raw SQL) they usually need to write. EF Core supports LINQ queries, change tracking, updates, and schema migrations.

16. **Topic: .NET Security**
    *   **Q:** What are some key security considerations in .NET application development?
    *   **A:** Key security considerations include:
        *   **Authentication:** Verifying user identity (e.g., using ASP.NET Core Identity, JWT, OAuth).
        *   **Authorization:** Controlling what authenticated users can access (e.g., using roles, policies, claims).
        *   **Input Validation:** Preventing injection attacks (SQL Injection, XSS) by validating and sanitizing all user input.
        *   **Data Protection:** Encrypting sensitive data both at rest and in transit (using HTTPS). Using .NET Data Protection APIs for sensitive application data like tokens.
        *   **Secret Management:** Storing sensitive configuration (API keys, connection strings) securely, not in source code (e.g., using User Secrets, Azure Key Vault, environment variables).
        *   **Cross-Site Request Forgery (CSRF) Protection:** Using anti-forgery tokens.
        *   **Dependency Security:** Regularly scanning dependencies for known vulnerabilities.
        *   **Secure Headers:** Configuring appropriate HTTP security headers (CSP, HSTS).

17. **Topic: .NET - Action Methods**
    *   **Q:** What is an Action Method in ASP.NET Core?
    *   **A:** An Action Method is a public method on a Controller class in an ASP.NET Core application (MVC or Web API) that handles incoming HTTP requests. Routing middleware typically maps a request's URL and HTTP verb (GET, POST, PUT, DELETE, etc.) to a specific action method. The method processes the request (often interacting with models or services), performs actions, and returns an `IActionResult` (or a type implicitly convertible to one), which represents the response (e.g., a View, JSON data, a status code, a redirect).

18. **Topic: .NET - Diffs** *(Assuming "Differences", e.g., in source control or object comparison)*
    *   **Q:** In the context of .NET development, where might you encounter the need to analyze "diffs" (differences)?
    *   **A:** Analyzing differences ("diffs") is common in several .NET development scenarios:
        *   **Source Control:** Comparing code changes between commits, branches, or local modifications using tools like Git (e.g., `git diff`).
        *   **Database Migrations:** EF Core Migrations generates code representing schema changes. Reviewing these migrations involves understanding the "diff" between the current model and the database schema. Tools can also compare database schemas directly.
        *   **Object Comparison:** Programmatically comparing two object instances to identify changes, often used in auditing, change tracking, or unit testing.
        *   **Configuration:** Comparing configuration files (`appsettings.json`, `web.config`) between environments or versions.
        *   **Code Review:** Review tools present changes as diffs for reviewers to analyze.

19. **Topic: .NET - Middleware**
    *   **Q:** What is Middleware in ASP.NET Core?
    *   **A:** Middleware refers to software components that are assembled into an application pipeline to handle requests and responses. Each component chooses whether to pass the request to the next component in the pipeline, potentially performing work before and after the next component executes. They are configured in the `Program.cs` (or `Startup.cs`) file. Examples include middleware for authentication, authorization, routing, static file serving, exception handling, logging, and CORS. The order of middleware registration is crucial as it defines the order in which they process requests and responses.

20. **Topic: .NET - Code Review**
    *   **Q:** What specific aspects should be focused on during a .NET code review?
    *   **A:** Focus areas for a .NET code review include:
        *   **Correctness & Logic:** Does the code fulfill the requirements accurately?
        *   **Async/Await Usage:** Proper use of `async` and `await`, avoiding blocking calls (`.Result`, `.Wait()`), configuring await (`ConfigureAwait(false)` where appropriate).
        *   **Dependency Injection (DI):** Correct registration and usage of services. Following DI principles (e.g., constructor injection). Lifetime management (`Singleton`, `Scoped`, `Transient`).
        *   **EF Core Usage:** Efficient LINQ queries (avoiding N+1 problems, using projections), correct change tracking usage, transaction management.
        *   **Error Handling & Logging:** Robust exception handling (`try-catch`), appropriate logging levels and content.
        *   **Security:** Checking for vulnerabilities (see .NET Security Q&A), proper use of security features.
        *   **Performance:** Identifying potential bottlenecks, inefficient algorithms or data structures, memory usage (e.g., large object allocations, disposal of `IDisposable` objects).
        *   **SOLID Principles & Design Patterns:** Adherence to good object-oriented design principles.
        *   **Readability & Conventions:** Following .NET naming conventions, code formatting, clear variable names, comments where necessary.
        *   **Testing:** Is the code testable? Are there sufficient unit/integration tests?

---

**T-SQL**

21. **Topic: T-SQL - Filter**
    *   **Q:** How do you filter rows in a T-SQL query?
    *   **A:** You filter rows in T-SQL using the `WHERE` clause in a `SELECT`, `UPDATE`, or `DELETE` statement. The `WHERE` clause specifies a condition that must be true for a row to be included in the result set or affected by the operation. Conditions can involve comparisons (`=`, `>`, `<`, `<>`, `!=`), logical operators (`AND`, `OR`, `NOT`), range checks (`BETWEEN`), list checks (`IN`), pattern matching (`LIKE`), and checking for nulls (`IS NULL`, `IS NOT NULL`).

22. **Topic: T-SQL - SPA** *(Assuming Stored Procedures / Functions, not Single Page App)*
    *   **Q:** What are Stored Procedures and User-Defined Functions in T-SQL, and why use them?
    *   **A:**
        *   **Stored Procedures (SPs):** Pre-compiled collections of one or more T-SQL statements stored in the database. They can accept input parameters, perform operations (queries, data modifications), and return output parameters or result sets.
        *   **User-Defined Functions (UDFs):** Routines that accept parameters, perform an action (like a complex calculation or query), and return the result of that action as a value (scalar UDF) or a table (table-valued UDF). UDFs generally cannot modify database state.
        *   **Why Use Them:** Encapsulation of logic, reusability, improved performance (SPs can have cached execution plans), enhanced security (granting permissions on the SP/UDF instead of underlying tables), reduced network traffic (multiple statements executed on the server).

23. **Topic: T-SQL - HAVING**
    *   **Q:** What is the purpose of the `HAVING` clause in T-SQL?
    *   **A:** The `HAVING` clause is used to filter groups based on a specified condition *after* aggregation has been performed using the `GROUP BY` clause. While `WHERE` filters individual rows *before* they are grouped and aggregated, `HAVING` filters the grouped results based on aggregate functions (like `COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()`).

24. **Topic: T-SQL - JOINS**
    *   **Q:** Explain the purpose of `JOIN` clauses in T-SQL and name common types.
    *   **A:** `JOIN` clauses are used to combine rows from two or more tables based on a related column between them. They allow you to retrieve data spread across multiple tables in a single result set. Common types include:
        *   `INNER JOIN`: Returns only rows where the join condition is met in both tables.
        *   `LEFT JOIN` (or `LEFT OUTER JOIN`): Returns all rows from the left table and the matched rows from the right table. If there's no match, NULLs are returned for columns from the right table.
        *   `RIGHT JOIN` (or `RIGHT OUTER JOIN`): Returns all rows from the right table and the matched rows from the left table. If there's no match, NULLs are returned for columns from the left table.
        *   `FULL OUTER JOIN`: Returns all rows when there is a match in either the left or the right table. Returns NULLs for columns where there is no match in the corresponding table.
        *   `CROSS JOIN`: Returns the Cartesian product of the two tables (all possible combinations of rows).

25. **Topic: T-SQL - Transaction**
    *   **Q:** What is a Transaction in T-SQL, and why is it important?
    *   **A:** A transaction is a sequence of T-SQL operations performed as a single logical unit of work. It ensures that all operations within the unit either complete successfully (`COMMIT`) or are entirely undone (`ROLLBACK`) if any single operation fails. Transactions guarantee the ACID properties (Atomicity, Consistency, Isolation, Durability), which are crucial for maintaining data integrity, especially during complex operations involving multiple statements or tables. Key commands are `BEGIN TRANSACTION`, `COMMIT TRANSACTION`, and `ROLLBACK TRANSACTION`.

26. **Topic: T-SQL - OPTIMIZE**
    *   **Q:** What are some common ways to optimize T-SQL query performance?
    *   **A:** Common optimization techniques include:
        *   **Indexing:** Creating appropriate indexes (Clustered, Non-Clustered, Covering, Filtered) on columns used in `WHERE` clauses, `JOIN` conditions, and `ORDER BY` clauses.
        *   **Efficient Query Writing:** Avoiding `SELECT *`, using specific column names. Writing SARGable (Search ARGumentable) predicates in `WHERE` clauses so indexes can be used effectively.
        *   **Analyzing Execution Plans:** Using SQL Server Management Studio (SSMS) or other tools to view graphical or XML execution plans to identify bottlenecks like table scans, costly joins, or missing indexes.
        *   **Minimizing Data Transfer:** Filtering data as early as possible (`WHERE` vs. `HAVING`).
        *   **Updating Statistics:** Ensuring database statistics are up-to-date so the query optimizer can make good choices.
        *   **Avoiding Cursors/Loops:** Using set-based operations instead of row-by-row processing where possible.
        *   **Appropriate Data Types:** Using the most efficient data types for columns.

27. **Topic: T-SQL - CODE REVIEW**
    *   **Q:** What should you look for when reviewing T-SQL code (queries, SPs, functions)?
    *   **A:** Key areas for T-SQL code review:
        *   **Correctness:** Does the code produce the intended results? Does it handle edge cases and NULLs correctly?
        *   **Performance:** Are queries efficient? Are appropriate indexes likely available/used? (Check execution plans if possible). Are SARGable predicates used? Are cursors or loops used unnecessarily? Is `NOLOCK` used appropriately (or inappropriately)?
        *   **Readability & Formatting:** Is the code well-formatted, consistently styled, and easy to understand? Are aliases used effectively?
        *   **Security:** Is the code vulnerable to SQL Injection (especially if constructing dynamic SQL)? Are permissions handled correctly?
        *   **Error Handling:** Is `TRY...CATCH` used appropriately in Stored Procedures? Is transaction handling correct (`COMMIT`/`ROLLBACK`)?
        *   **Maintainability:** Is the code modular (using SPs/UDFs)? Are comments used where logic is complex? Are naming conventions followed?
        *   **Best Practices:** Avoiding deprecated features, using appropriate data types, consistency with project standards.

---

**General Software Development**

28. **Topic: GENERAL - REST**
    *   **Q:** What is REST (Representational State Transfer)?
    *   **A:** REST is an architectural style, not a protocol or standard, for designing networked applications, primarily web services. It relies on a stateless, client-server communication model where resources (identified by URIs) are manipulated using a uniform interface. Key principles include:
        *   **Client-Server Separation:** Clients and servers evolve independently.
        *   **Statelessness:** Each request from client to server must contain all information needed to understand and process the request. The server does not store client context between requests.
        *   **Cacheability:** Responses must implicitly or explicitly define themselves as cacheable or not.
        *   **Uniform Interface:** Using standard methods (HTTP verbs like GET, POST, PUT, DELETE, PATCH), resource identification (URIs), resource representations (like JSON, XML), and hypermedia (HATEOAS - links in responses to guide the client).
        *   **Layered System:** Clients cannot ordinarily tell whether they are connected directly to the end server or an intermediary.

29. **Topic: General - Microservices**
    *   **Q:** Describe the Microservices architectural style.
    *   **A:** Microservices is an architectural style that structures an application as a collection of small, autonomous, loosely coupled services. Each service:
        *   Focuses on a specific business capability.
        *   Runs in its own process.
        *   Is independently deployable and scalable.
        *   Communicates with other services over a network, often using lightweight protocols like HTTP/REST or asynchronous messaging.
        *   Can be developed, deployed, and managed independently by small, focused teams.
        *   Can use different technology stacks.
        Benefits include improved scalability, resilience, faster development cycles, and technology diversity. Challenges include operational complexity, distributed transactions, inter-service communication overhead, and monitoring.

30. **Topic: General - Micro frontends**
    *   **Q:** What are Micro frontends?
    *   **A:** Micro frontends are an architectural approach to frontend web development inspired by microservices. The idea is to decompose a large, monolithic frontend application into smaller, more manageable, semi-independent "micro apps" or fragments. Each micro frontend can be developed, tested, and deployed independently by different teams, potentially using different technologies or frameworks, and then composed together into a cohesive user experience at runtime (e.g., via client-side or server-side composition). This allows for greater team autonomy, scalability of development, and easier upgrades or technology migrations.

31. **Topic: General - Function** *(Assuming context of FaaS/Serverless)*
    *   **Q:** In a modern cloud or distributed systems context, what does "Function" often refer to?
    *   **A:** In modern contexts, particularly cloud computing, "Function" often refers to **Function-as-a-Service (FaaS)** or **serverless functions**. These are small, single-purpose pieces of code deployed to a cloud platform (like AWS Lambda, Azure Functions, Google Cloud Functions) that run in response to events (e.g., HTTP requests, database changes, file uploads). The platform manages the underlying infrastructure (servers, scaling, patching). Developers only provide the code, and typically pay only for the execution time and resources consumed. They are stateless and event-driven by nature.

32. **Topic: General - Circuit Breaker**
    *   **Q:** What is the Circuit Breaker pattern?
    *   **A:** The Circuit Breaker is a design pattern used in distributed systems to improve resilience when calling remote services. It acts like an electrical circuit breaker, monitoring calls to a service. It has three states:
        *   **Closed:** Calls pass through normally. If failures exceed a threshold within a certain time, the breaker trips to the Open state.
        *   **Open:** Calls fail immediately without attempting to contact the service. A timeout period starts.
        *   **Half-Open:** After the timeout, the breaker allows a limited number of test calls through. If they succeed, the breaker resets to Closed. If they fail, it returns to Open.
        This pattern prevents an application from repeatedly trying to execute an operation that's likely to fail, saving resources and preventing cascading failures across the system.
***
Certainly! Here’s a simple example of how you might structure a Codility test using an API in C#. This example will demonstrate how to create a basic API and a test function that interacts with it.

Step 1: Create a Basic API

First, let's create a simple API using ASP.NET Core.

Copy the code
***
    using Microsoft.AspNetCore.Builder;
    using Microsoft.AspNetCore.Hosting;
    using Microsoft.AspNetCore.Http;
    using Microsoft.Extensions.DependencyInjection;
    using Microsoft.Extensions.Hosting;

    public class Startup
    {
        public void ConfigureServices(IServiceCollection services)
        {
            services.AddControllers();
        }

        public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
        {
            if (env.IsDevelopment())
            {
                app.UseDeveloperExceptionPage();
            }

            app.UseRouting();

            app.UseEndpoints(endpoints =>
            {
                endpoints.MapControllers();
            });
        }
    }

     public class WeatherForecastController : ControllerBase
    {
        [HttpGet("weather")]
        public IActionResult GetWeather()
        {
            var weatherData = new { Temperature = 72, Condition = "Sunny" };
            return Ok(weatherData);
        }
    }

Step 2: Create a Codility Test Function

Next, let's create a function that will call this API and process the response.

Copy the code
***
    using System;
    using System.Net.Http;
    using System.Threading.Tasks;

    public class CodilityTest
    {
        private static readonly HttpClient client = new HttpClient();

        public async Task<string> GetWeatherAsync()
        {
            HttpResponseMessage response = await client.GetAsync("http://localhost:5000/weather");
            response.EnsureSuccessStatusCode();
            string responseBody = await response.Content.ReadAsStringAsync();
            return responseBody;
        }

        public void RunTest()
        {
            var weatherTask = GetWeatherAsync();
            weatherTask.Wait();
            string weatherData = weatherTask.Result;
            Console.WriteLine($"Weather Data: {weatherData}");
        }
    }

Step 3: Run the Application

To run this application:

Ensure you have the .NET SDK installed.
Create a new ASP.NET Core project and replace the Startup.cs and WeatherForecastController.cs files with the code provided.
Create a new console application for the Codility test and add the CodilityTest class.
Run the API project and ensure it is listening on http://localhost:5000.
Run the console application to see the test in action.

This example demonstrates a simple API and a test function that interacts with it. You can expand this by adding more complex logic and additional endpoints as needed.

***
    // Define an interface
    public interface IVehicle
    {
        string Brand { get; }
        int Speed { get; }
        void Drive();
    }

    // Implement the interface in a class
    public class Car : IVehicle
    {
        public string Brand { get; private set; }
        public int Speed { get; private set; }

        // Constructor
        public Car(string brand, int speed)
        {
            Brand = brand;
            Speed = speed;
        }

        // Implementing the interface method
        public void Drive()
        {
            Console.WriteLine($"The {Brand} car is driving at {Speed} km/h.");
        }
    }

    // Example usage
    class Program
    {
        static void Main()
        {
            IVehicle myCar = new Car("Toyota", 100);
            myCar.Drive();
        }
    }

We'll now implement a while loop to traverse the matrix. This loop will continue until we have covered all the cells in the matrix. As we "visit" each cell, we'll add the value in the cell to our array.
***
    class Solution {
        public static int[] ColumnTraverse(int[,] matrix) {
            int rows = matrix.GetLength(0);
            int cols = matrix.GetLength(1);
            string direction = "up";
            int row = rows - 1;
            int col = cols - 1;
            int[] output = new int[rows * cols];
            int index = 0;

            while (index < rows * cols) {
                output[index++] = matrix[row, col];

                if (direction == "up") {
                    if (row - 1 < 0) {
                        direction = "down";
                        col -= 1;
                    } else {
                        row -= 1;
                    }
                } else {
                    if (row + 1 == rows) {
                        direction = "up";
                        col -= 1;
                    } else {
                        row += 1;
                    }
                }
            }

            return output;
        }

        public static void Main(string[] args) {
            int[,] matrix = {
                {1, 2, 3, 4},
                {5, 6, 7, 8},
                {9, 10, 11, 12}
            };

            int[] result = ColumnTraverse(matrix);
            foreach (int num in result) {
                Console.Write(num + " ");
            }
        }
    }
Here's how we can implement this reverse traversal:
***
    class Solution {
        public static int[] ReverseTraverse(int[,] matrix) {
            int rows = matrix.GetLength(0);
            int cols = matrix.GetLength(1);
            int[] output = new int[rows * cols];
            int index = 0;

            for (int row = rows - 1; row >= 0; --row) {
                for (int col = cols - 1; col >= 0; --col) {
                    output[index++] = matrix[row, col];
                }
            }

            return output;
        }

        public static void Main(string[] args) {
            int[,] matrix = {
                {1, 2, 3, 4},
                {5, 6, 7, 8},
                {9, 10, 11, 12}
            };

            int[] result = ReverseTraverse(matrix);
            foreach (int num in result) {
                Console.Write(num + " ");
            }
        }
    }
***
    using System;
    using System.Collections.Generic;

    class Program {
        public static void Main(string[] args) {
            int[,] library = {
                {1, 3, 5, 7},
                {2, 4, 6, 8},
                {9, 11, 13, 15}
            };

            int row = library.GetLength(0) - 1;
            int col = library.GetLength(1) - 1;
            bool goingUp = true;

            List<int> result = new List<int>();

            while (col >= 0) {
                result.Add(library[row, col]);
                if (goingUp) {
                    if (row == 0) {
                        goingUp = false;
                        col -= 1;
                    } else {
                        row -= 1;
                    }
                } else {
                    if (row == library.GetLength(0) - 1) {
                        goingUp = true;
                        col -= 1;
                    } else {
                        row += 1;
                    }
                }
            }

            foreach (int num in result) {
                Console.Write(num + " ");
            }
        }
    }
transposing the matrix. For every element in the original matrix, we want to move it from the ith row and jth column to the jth row and ith column of the transposed matrix. A straightforward nested for-loop can effortlessly execute this swap for all elements of the matrix.
***
    class Solution {

        public static int[,] TransformMatrix(int[,] matrix) {
            int rows = matrix.GetLength(0);
            int cols = matrix.GetLength(1);
            int[,] result = new int[cols, rows];

            for (int i = 0; i < rows; ++i) {
                for (int j = 0; j < cols; ++j) {
                    result[j, i] = matrix[i, j];
                }
            }
            return result;
        }

        public static void Main(string[] args) {
            // Initial matrix (2D array)
            int[,] matrix = {
                {1, 2, 3},
                {4, 5, 6}
            };

            // Call our function on the matrix and output the result
            int[,] transposed = TransformMatrix(matrix);
            for (int i = 0; i < transposed.GetLength(0); ++i) {
                for (int j = 0; j < transposed.GetLength(1); ++j) {
                    Console.Write(transposed[i, j] + " ");
                }
                Console.WriteLine();
            }
        }
    }
reflecting the original matrix over its secondary diagonal
***
    using System;

    class Program {

        public static int[,] ReflectOverSecondaryDiagonal(int[,] matrix) {
            int size = matrix.GetLength(0);
            int[,] newMatrix = new int[size, size];
            for (int i = 0; i < size; ++i) {
                // TODO: Complete the code to obtain the reflected square matrix in newMatrix.
                for (int j = 0; j < size ; ++j) {
                    newMatrix[i, j] = matrix[size-1-j, size-i-1];
                    newMatrix[size-1-j, size-i-1] = matrix[i, j];
            
                }
            
            }
            return newMatrix;
        }

        public static void Main(string[] args) {
            // Example square matrix to reflect over the secondary diagonal
            int[,] squareMatrix = {
                {1, 2, 3},
                {4, 5, 6},
                {7, 8, 9}
            };

            // TODO: Call the function on squareMatrix and store the result in transformedMatrix.
            // Print the transformed matrix.
            int[,] transformedMatrix = ReflectOverSecondaryDiagonal(squareMatrix);
            for (int i = 0; i < transformedMatrix.GetLength(0); ++i) {
                for (int j = 0; j <transformedMatrix.GetLength(1); ++j) {
                    Console.Write(transformedMatrix[i, j] + " ");
                }
                Console.WriteLine();
            }
        
        }
    }
***
     public static void Main()
        {
            int N = 10;
            for (int i =0; i <N; i++)
            {
            for (int j =0; j < N-i-1; j++)
            Console.Write(" ");
            for (int k=0; k < (2*i+1); k++)
            Console.Write("*");  
            Console.WriteLine();  
            }
        
        
        }
***
    using System.Collections.Generic;
    using System.Linq;
    using System;

    namespace Container
    {
      public class Container: IContainer
      {
       private List<int> numbers;
        public Container()
        {
          // write your code here
          numbers = new List<int>();
        }

        public void Add(int value)
        {
          // write your code here
          numbers.Add(value);
          Console.Writeline(numbers)      
        }

        public bool Delete(int value)
        {
          if(numbers.Contains(value)){
            return numbers.Remove(value);
          }
          // write your code here
          else
            return false;
        }

        public int GetMedian()
        {
          // write your code here
          if(numbers.Count == 0) {
            throw new Exception("Empty");
          }
          numbers.Sort();
          int mid = numbers.Count/2;
          return numbers[mid];
          //return 0;
        }
      }
    }
***
    <div class="container">
        <button id = "incrementButton">
            Click Me!
        </button>
        <div class="counter">
            <span class="counter-label">Times Clicked:</span>
            <span class="counter-value" id = "counter">0</span>
        </div>
    </div>
    <script>
        let count = 0;
        function increaseCounter(){
            count++;
            document.getElementById("counter").innerText = count;
        }
        document.addEventListener("DOMContentLoaded", function() {
            document.getElementById("incrementButton").addEventListener("click", increaseCounter)
        })
    </script>

***
    using System.Collections.Generic;
    using System;
    namespace Solution
    {
      public class IntegerContainer : IntegerContainerBase
      {
        private List<int> numbers = new List<int>();

      // TODO: implement interface methods here
        public override int Add(int value) {
      
          numbers.Add(value);
          Console.WriteLine($"Add value {value}");
          Console.WriteLine($"Add {numbers.Count}");
          return numbers.Count;
         }
     
         public override bool Delete(int value) {
          Console.WriteLine($"Delete value {value}");
          Console.WriteLine($"Delete {numbers.Count}");
          return numbers.Remove(value);
         }
      }
    }
***
    using System.Collections.Generic;
    using System;
    namespace Solution
    {
      public class IntegerContainer : IntegerContainerBase
      {
        private List<int> numbers = new List<int>();

      // TODO: implement interface methods here
        public override int Add(int value) {
  
          numbers.Add(value);
          Console.WriteLine($"Add value {value}");
          Console.WriteLine($"Add {numbers.Count}");
          return numbers.Count;
         }
 
         public override bool Delete(int value) {
          Console.WriteLine($"Delete value {value}");
          Console.WriteLine($"Delete {numbers.Count}");
          return numbers.Remove(value);
         }
     
         public override int? GetMedian() {
          // default implementation
          numbers.Sort();
      
          Console.WriteLine($"GetMedian count {numbers.Count}");
          foreach(var item in numbers) {
            Console.WriteLine($"GetMedian numbers {item}");
          }
          int mid;
          if(numbers.Count != 0) {
            if (numbers.Count % 2 !=0)
            mid = numbers.Count/2;
            else 
            mid = numbers.Count/2 -1;
            Console.WriteLine($"GetMedian mid {mid}");
            return numbers[mid];
          }
      
          else {
            Console.WriteLine($"GetMedian mid {null}");
            return null;
          }
      
        }
      }
    }

***
        //using System;
    //using System.Collections.Generic;

    //private HashSet<int> container = new HashSet<int>();

    string[] solution(string[][] queries) {

        //IntegerContainer container = new IntegerContainer();
            //HashSet<int> container = new HashSet<int>();
            List<int> container = new List<int>();
            List<string> results = new List<string>();

            foreach (var query in queries)
            {
                string command = query[0];
                string value = query[1];
            
                //Console.WriteLine($"{command} {value}");
                //foreach (var item in results) {
                    //Console.WriteLine($"{item}");
                //}

                if (command == "ADD") {
                    container.Add(int.Parse(value));
                    results.Add("");
                }
                else if (command == "REMOVE") {
                    var tmp = container.Remove(int.Parse(value));
                    results.Add(tmp ? "true" : "false");
                }    
                else if (command == "GET_NEXT") {
                    container.Sort();
                    string found = "";
                    foreach(var item in container){
                        if(item > int.Parse(value)){
                            found = item.ToString();
                            break;
                        }
                    }
                    results.Add(found);
                }
                else if (command == "EXISTS") {
                    results.Add(container.Contains(int.Parse(value)) ? "true" : "false");
                }
                //foreach (var item in results) {
                  //  Console.WriteLine($"{item}");
                //}
            }
        
            foreach (var item in results) {
                    Console.WriteLine($"{item}");
                }

            return results.ToArray();
    }
***
    function solution(line) {
      var atLeastOneDigit = false;
      if (line[line.length - 1] === '#') {
        var i = 0;
        var base = 0;
        while (i < line.length - 1 && '0' <= line[i] && line[i] <= '9') {
                base = base * 10 + (line.charCodeAt(i) - '0'.charCodeAt(0));
                i++;
            }
        if (base < 2 || base > 16) {
          return false;
        }
        i++;
        while (i < line.length - 1) {
          if (line[i] !== '_') {
            var digit = -1;
            if ('a' <= line[i] && line[i] <= 'f') {
              digit = line.charCodeAt(i) - 'a'.charCodeAt(0) + 10;
            }
            if ('A' <= line[i] && line[i] <= 'F') {
              digit = line.charCodeAt(i) - 'A'.charCodeAt(0) + 10;
            }
            if ('0' <= line[i] && line[i] <= '9') {
              digit = line.charCodeAt(i) - '0'.charCodeAt(0);
            }
            if (0 <= digit && digit < base) {
              atLeastOneDigit = true;
            }
            else {
              return false;
            }
          }
          i++;
        }
      }
      else {
        for (var i = 0; i < line.length; i++) {
          if (line[i] !== '_') {
            if ('0' <= line[i] && line[i] <= '9') {
              atLeastOneDigit = true;
            }
            else {
              return false;
            }
          }
        }
      }
      return atLeastOneDigit;
    }
***
    int solution(int n) {
        string nSt = n.ToString();
        int sum =0;
        foreach(char c in nSt){
            Console.WriteLine(c.ToString(), sum);
            sum += int.Parse(c.ToString());
        }
        return sum;
    }
***
    int[] solution(int[] heights) {
    
        List<int> highlightOrder = new List<int>();
        var heightsL = heights.ToList<int>();
    
        foreach (var item in heightsL)
        {
            List<int> highlights = GetHighlights(item);
            //foraech (var one in highlights ) {
                //Console.WriteLine(one);
            //}
        
            if (highlights.Count == 0)
            break;
        
            int minHighlightIndex = highlights[0];
            for (int i = 1; i < highlights.Count; i++){
                if(heights[highlights[i]] < heights[minHighlightIndex]){
                    minHighlightIndex = highlights[i];
                }
            }
            highlightOrder.Add(heights[minHighlightIndex]);
            heightsL.RemoveAt(minHighlightIndex);
            //return highlightOrder.ToArray();
        }
    //var sorted = heights.Sort();
        return highlightOrder.ToArray();
    }

    static List<int> GetHighlights(List<int> heights){
        List<int> highlights = new List<int>();
        int n = heights.Count;
        for(int i=0; i< n; i++){
            if((i==0 || heights[i] > heights[i-1]) && (i == n-1 || heights[i] > heights[i+1])){
                highlights.Add(i);
            }
        }
        return highlights;
    }

## 1. Arrays & Hashing

### [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/)
Given an integer array nums, return true if any value appears at least twice in the array, and return false if every element is distinct.
***
BRUT FORCE
***
    public class Solution {
        public bool HasDuplicate(int[] nums) {
            for (int i = 0; i < nums.Length; i++) {
                for (int j = i + 1; j < nums.Length; j++) {
                    if (nums[i] == nums[j]) {
                        return true;
                    }
                }
            }
            return false;
        }
    }

***
Sorting
***
    public class Solution {
        public bool HasDuplicate(int[] nums) {
            Array.Sort(nums);
            for (int i = 1; i < nums.Length; i++) {
                if (nums[i] == nums[i - 1]) {
                    return true;
                }
            }
            return false;
        }
    }
Hash Set
***
HashSet<int> set = new HashSet<int>();
set.Contains(x)
***

    public class Solution {
        public bool ContainsDuplicate(int[] nums) {
            HashSet<int> set = new HashSet<int>();
        
            foreach (int x in nums){
                if (set.Contains(x)) return true;
                set.Add(x);
            }
            return false;
        }
    }
Hash Set Length
***

    public class Solution {
         public bool HasDuplicate(int[] nums) {
             return new HashSet<int>(nums).Count < nums.Length;
         }
     }

***
### [Valid Anagram](https://leetcode.com/problems/valid-anagram/)
Given two strings s and t, return true if t is an anagram of s, and false otherwise.

An Anagram is a word or phrase formed by rearranging the letters of a different word or phrase, typically using all the original letters exactly once.
1. Sorting
***
    public class Solution {
        public bool IsAnagram(string s, string t) {
            if (s.Length != t.Length) {
                return false;
            }

            char[] sSort = s.ToCharArray();
            char[] tSort = t.ToCharArray();
            Array.Sort(sSort);
            Array.Sort(tSort);
            return sSort.SequenceEqual(tSort);
        }
    }
***
Hash Table
Dictionary<char, int> sCounts = new Dictionary<char, int>();
sCounts[s[i]] = 1 + (sCounts.ContainsKey(s[i]) ? sCounts[s[i]] : 0);
***
    public class Solution {
        public bool IsAnagram(string s, string t) {
           if (s.Length != t.Length) {
                return false;
           }

            Dictionary<char, int> countS = new Dictionary<char, int>();
            Dictionary<char, int> countT = new Dictionary<char, int>();
            for (int i = 0; i < s.Length; i++) {
                countS[s[i]] = countS.GetValueOrDefault(s[i], 0) + 1;
                countT[t[i]] = countT.GetValueOrDefault(t[i], 0) + 1;
            }
            return countS.Count == countT.Count && !countS.Except(countT).Any();
        }
    }

3. Hash Table (Optimal)
***
     public class Solution {
         public bool IsAnagram(string s, string t) {
             if (s.Length != t.Length) {
                 return false;
             }

             int[] count = new int[26];
             for (int i = 0; i < s.Length; i++) {
                 count[s[i] - 'a']++;
                 count[t[i] - 'a']--;
             }

             foreach (int val in count) {
                 if (val != 0) {
                     return false;
                 }
             }
             return true;
         }
     }

### [Two Sum](https://leetcode.com/problems/two-sum/)
Given an array of integers nums and an integer target, return indices of the two numbers such that they add up to target.

You may assume that each input would have exactly one solution, and you may not use the same element twice.

You can return the answer in any order.

1. Brute Force
***
    public class Solution {
        public int[] TwoSum(int[] nums, int target) {
            for (int i = 0; i < nums.Length; i++) {
                for (int j = i + 1; j < nums.Length; j++) {
                    if (nums[i] + nums[j] == target) {
                        return new int[]{i, j}; 
                    }
                }
            }
            return new int[0]; 
        }
    }

2. Sorting
***
    public class Solution {
        public int[] TwoSum(int[] nums, int target) {
            List<int[]> A = new List<int[]>();
            for (int idx = 0; idx < nums.Length; idx++) {
                A.Add(new int[]{nums[idx], idx});
            }

            A.Sort((a, b) => a[0].CompareTo(b[0]));

            int i = 0, j = nums.Length - 1;
            while (i < j) {
                int cur = A[i][0] + A[j][0];
                if (cur == target) {
                    return new int[]{
                        Math.Min(A[i][1], A[j][1]), 
                        Math.Max(A[i][1], A[j][1])
                    };
                } else if (cur < target) {
                    i++;
                } else {
                    j--;
                }
            }
            return new int[0];
        }
    }

3. Hash Map (Two Pass)
***
    public class Solution {
        public int[] TwoSum(int[] nums, int target) {
            // val -> index
            Dictionary<int, int> indices = new Dictionary<int, int>();  

            for (int i = 0; i < nums.Length; i++) {
                indices[nums[i]] = i;
            }

            for (int i = 0; i < nums.Length; i++) {
                int diff = target - nums[i];
                if (indices.ContainsKey(diff) && indices[diff] != i) {
                    return new int[]{i, indices[diff]};
                }
            }

            return new int[0];
        }
    }
Hash Map (One Pass)
***
Dictionary<int, int> indices = new Dictionary<int, int>();
indices.ContainsKey(diff)
***
    public class Solution {
        public int[] TwoSum(int[] nums, int target) {
            Dictionary<int, int> prevMap = new Dictionary<int, int>();

            for (int i = 0; i < nums.Length; i++) {
                var diff = target - nums[i];
                if (prevMap.ContainsKey(diff)) {
                    return new int[] {prevMap[diff], i};
                }
                prevMap[nums[i]] = i;
            }
            return null;
        }
    }

***
    public class Solution {
        public int[] TwoSum(int[] nums, int target) {
            Dictionary<int, int> indices = new Dictionary<int, int>();

            for (int i = 0; i < nums.Length; i++) {
                var diff = target - nums[i];
                if (indices.ContainsKey(diff)) {
                    return new int[] {indices[diff], i};
                }
                indices[nums[i]] = i;
            }
            return null;
        }
    }

### [Group Anagrams](https://leetcode.com/problems/group-anagrams/)
Given an array of strings strs, group the anagrams together. You can return the answer in any order.

An Anagram is a word or phrase formed by rearranging the letters of a different word or phrase, typically using all the original letters exactly once.
***
var groups = new Dictionary<string, IList<string>>();
char[] hash = new char[26];
***
    public class Solution {
        public IList<IList<string>> GroupAnagrams(string[] strs) {
            var groups = new Dictionary<string, IList<string>>();

            foreach (string s in strs) {
                char[] hash = new char[26];
                foreach (char c in s) {
                    hash[c - 'a']++;
                }
            
               string key = new string(hash);
                if (!groups.ContainsKey(key)) {
                    groups[key] = new List<string>();
                }
                groups[key].Add(s);
            }
            return groups.Values.ToList();
       }
    }

### [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/)
Given an integer array nums and an integer k, return the k most frequent elements. You may return the answer in any order.
***

    int[] arr = new int[k];
    var dict = new Dictionary<int, int>();
***

    public class Solution {
       public int[] TopKFrequent(int[] nums, int k) {
            int[] arr = new int[k];
            var dict = new Dictionary<int, int>();
            for (int i = 0; i < nums.Length; i++)
            {
                if (dict.ContainsKey(nums[i]))
                {
                    dict[nums[i]]++;
                }
                else
                {
                    dict.Add(nums[i], 1);    
                }
            }
        
            var pq = new PriorityQueue<int, int>();
            foreach (var key in dict.Keys)
            {
                pq.Enqueue(key, dict[key]);
                if (pq.Count > k) pq.Dequeue();
            }
            int i2 = k;
            while (pq.Count > 0) {
                arr[--i2] = pq.Dequeue();
            }
            return arr;
        }
    }

### [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/)
Given an integer array nums, return an array answer such that answer[i] is equal to the product of all the elements of nums except nums[i].

The product of any prefix or suffix of nums is guaranteed to fit in a 32-bit integer.

You must write an algorithm that runs in O(n) time and without using the division operation.
***
    int[] res = new int[nums.Length];    
***
    public class Solution {
        public int[] ProductExceptSelf(int[] nums) {
            int prefix = 1, postfix = 1;
            int[] res = new int[nums.Length];        
        
            for(int i = 0; i < nums.Length; i++){
                res[i] = prefix;
                prefix *= nums[i];             
            }
        
            for(int i = nums.Length-1; i>=0; i--){
                res[i] *= postfix;
                postfix *= nums[i];          
            }
            return res;
        }
    }

### [Encode and Decode Strings](https://www.lintcode.com/problem/659/)
Design an algorithm to encode a list of strings to a string. The encoded string is then sent over the network and is decoded back to the original list of strings.

Please implement encode and decode
***
    return string.Concat(strs.SelectMany(s=>  $"{s.Length}#{s}"));
    var res = new List<string>();
    int.TryParse(s.Substring(i, j-i), out var len);
***
    public class Codec {

       public string encode(IList<string> strs) {
          return string.Concat(strs.SelectMany(s=>  $"{s.Length}#{s}"));
       }

       public IList<string> decode(string s) {
          var res = new List<string>();
    
          var i = 0;
          while (i < s.Length) {
             var j = i;
             while (s[j] != '#') {
                ++j;
             }

             int.TryParse(s.Substring(i, j-i), out var len);
             j++;
             res.Add(s.Substring(j, len));
             i = j + len;
          }

          return res;
       }
    }

### [Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/)
Given an unsorted array of integers nums, return the length of the longest consecutive elements sequence.

You must write an algorithm that runs in O(n) time.
***
    public class Solution {
        public int LongestConsecutive(int[] nums) {
            if (nums.Length < 2) return nums.Length;
        
            var set = new HashSet<int>(nums);
            var longest = 0;
            foreach (var n in set)
            {
                if (!set.Contains(n-1))
                {
                    var length = 0;
                    while (set.Contains(n+length))
                    {
                        length++;
                        longest = Math.Max(longest, length);
                    }
                }
            }
        
            return longest;
        }
    }


## 2. Two Pointers

### [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/)
A phrase is a palindrome if, after converting all uppercase letters into lowercase letters and removing all non-alphanumeric characters, it reads the same forward and backward. Alphanumeric characters include letters and numbers.

Given a string s, return true if it is a palindrome, or false otherwise.

1. Reverse String
Time complexity: O(n)
Space complexity: O(n)
***
    public class Solution {
        public bool IsPalindrome(string s) {
            string newStr = "";
            foreach (char c in s) {
                if (char.IsLetterOrDigit(c)) {
                    newStr += char.ToLower(c);
                }
            }
            return newStr == new string(newStr.Reverse().ToArray());
        }
    }

2. Two Pointers
***
    public class Solution {
        public bool IsPalindrome(string s) {
            int l = 0, r = s.Length - 1;

            while (l < r) {
                while (l < r && !AlphaNum(s[l])) {
                    l++;
                }
                while (r > l && !AlphaNum(s[r])) {
                    r--;
                }
                if (char.ToLower(s[l]) != char.ToLower(s[r])) {
                    return false;
                }
                l++; r--;
            }
            return true;
        }

        public bool AlphaNum(char c) {
            return (c >= 'A' && c <= 'Z' || 
                    c >= 'a' && c <= 'z' || 
                    c >= '0' && c <= '9');
        }
    }

### [3Sum](https://leetcode.com/problems/3sum/)
Given an integer array nums, return all the triplets [nums[i], nums[j], nums[k]] such that i != j, i != k, and j != k, and nums[i] + nums[j] + nums[k] == 0.

Notice that the solution set must not contain duplicate triplets.
***
    public class Solution {
        public IList<IList<int>> ThreeSum(int[] nums) {
            List<IList<int>> res = new List<IList<int>>();
            int left, right;
            Array.Sort(nums);
        
            for(int i = 0; i < nums.Length; i++){
                if(i > 0 && nums[i] == nums[i-1]){
                    continue;
                }
            
                left = i+1;
                right = nums.Length-1;
            
                while(left < right){
                    if(nums[i] + nums[left] + nums[right] > 0){
                        right--;                    
                    }else if(nums[i] + nums[left] + nums[right] < 0){
                        left++;
                    }else {
                        res.Add(new List<int> {nums[i], nums[left], nums[right]});
                        left++;
                        while(nums[left] == nums[left-1] && left < right){
                            left++;
                        }
                    }
                }
            }
            return res;
        }
    }

### [Container With Most Water](https://leetcode.com/problems/container-with-most-water/)
You are given an integer array height of length n. There are n vertical lines drawn such that the two endpoints of the ith line are (i, 0) and (i, height[i]).

Find two lines that together with the x-axis form a container, such that the container contains the most water.

Return the maximum amount of water a container can store.

Notice that you may not slant the container.
***
    public class Solution {
        public int MaxArea(int[] height) {
            int res = 0, area = 0, left = 0, right = height.Length-1;
        
            while (left < right){
           
                area = (Math.Min(height[left], height[right])) * (right - left);
                res = Math.Max(area, res);
            
                if(height[left] < height[right]){
                    left++;
                }else{
                    right--;
                }
            
            }
            return res;
        }
    }


## 3 Sliding Window
### [Best Time to Buy And Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)
You are given an array prices where prices[i] is the price of a given stock on the ith day.

You want to maximize your profit by choosing a single day to buy one stock and choosing a different day in the future to sell that stock.

Return the maximum profit you can achieve from this transaction. If you cannot achieve any profit, return 0.

***

    public class Solution {
        public int MaxProfit(int[] prices) {
            int maxProfit = 0;
            int minPrice = prices[0];

            for (int i = 1; i < prices.Length; i++) {
                int currPrice = prices[i];
                minPrice = Math.Min(minPrice, currPrice);
                maxProfit = Math.Max(maxProfit, currPrice - minPrice);
            }
            return maxProfit;
        }
    }

### [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/)
Longest Substring Without Repeating Characters
https://leetcode.com/problems/longest-substring-without-repeating-characters/

Given a string s, find the length of the longest substring without repeating characters.
***

    public class Solution {
        public int LengthOfLongestSubstring(string s) {
            int leftPointer = 0, rightPointer = 0, maxLength = 0;
            HashSet<int> chars = new HashSet<int>();

            while (rightPointer < s.Length) {
                char currChar = s[rightPointer];
                if (chars.Contains(currChar)) { // Move left pointer until all duplicate chars removed
                    chars.Remove(s[leftPointer]);
                    leftPointer++;
                } else {
                    chars.Add(currChar);
                    maxLength = Math.Max(maxLength, rightPointer - leftPointer + 1);
                    rightPointer++;
                }
            }
            return maxLength;
        }
    }

### [Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/)
You are given a string s and an integer k. You can choose any character of the string and change it to any other uppercase English character. You can perform this operation at most k times.

Return the length of the longest substring containing the same letter you can get after performing the above operations.
***
    public class Solution {
        public int CharacterReplacement(string s, int k) {
            int left = 0, maxLength = 0;
            int mostFrequentLetterCount = 0; // Count of most frequent letter in the window
            int[] charCounts = new int[26]; // Counts per letter

            for (int right = 0; right < s.Length; right++) {
                charCounts[s[right] - 'A']++;
                mostFrequentLetterCount = Math.Max(mostFrequentLetterCount, charCounts[s[right] - 'A']);

                int lettersToChange = (right - left + 1) - mostFrequentLetterCount;
                if (lettersToChange > k) { // Window is invalid, decrease char count and move left pointer
                    charCounts[s[left] - 'A']--;
                    left++;
                }

                maxLength = Math.Max(maxLength, (right - left + 1));
            }
            return maxLength;
        }
    }

### [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/)
Given two strings s and t of lengths m and n respectively, return the minimum window substring of s such that every character in t (including duplicates) is included in the window. If there is no such substring, return the empty string "".

The testcases will be generated such that the answer is unique.
***
    public class Solution
    {

        public string MinWindow(string s, string t)

        {
            if (string.IsNullOrEmpty(t)) return string.Empty;

            var countT = new Dictionary<char, int>();
            var window = new Dictionary<char, int>();

            foreach (var c in t)
            {
                AddCharToDictionary(c, countT);
            }

            var have = 0;
            var need = countT.Count;
            var left = 0;
            var res = new[] { -1, -1 };
            var resultLength = int.MaxValue;
            for (var right = 0; right < s.Length; right++)
            {
                var c = s[right];
                AddCharToDictionary(c, window);

                if (countT.ContainsKey(c) && window[c] == countT[c]) have++;

                while (have == need)
                {
                    // update our result
                    var windowSize = right - left + 1;
                    if (windowSize < resultLength)
                    {
                        res = new[] { left, right };
                        resultLength = windowSize;
                    }

                    // pop from the left of our window
                    window[s[left]]--;
                    if (countT.ContainsKey(s[left]) && window[s[left]] < countT[s[left]])
                    {
                        have--;
                    }

                    left++;
                }
            }

            return resultLength == int.MaxValue
               ? string.Empty
               : s.Substring(res[0], res[1] - res[0] + 1);
        }

        private void AddCharToDictionary(char c, IDictionary<char, int> dict)
        {
            if (dict.ContainsKey(c)) dict[c]++;
            else dict.Add(c, 1);
        }
    }

## 4. Stack

### [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/)
Given a string s containing just the characters '(', ')', '{', '}', '[' and ']', determine if the input string is valid.

An input string is valid if:

Open brackets must be closed by the same type of brackets.
Open brackets must be closed in the correct order.
Every close bracket has a corresponding open bracket of the same type.
***
    public class Solution {
        public bool IsValid(string s) {
            var stack = new Stack<char>();
            var pairs = new Dictionary<char, char>() {
                [')'] = '(',
                [']'] = '[',
                ['}'] = '{'
            };

            foreach (char c in s) {
                if (!pairs.ContainsKey(c)) {
                    stack.Push(c);
                } else if (stack.Count == 0 || stack.Pop() != pairs[c]) {
                    return false;
                }
            }

            return stack.Count == 0;
        }
    }

## 5. Binary Search
### [Find Minimum In Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/)
Suppose an array of length n sorted in ascending order is rotated between 1 and n times. For example, the array nums = [0,1,2,4,5,6,7] might become:

[4,5,6,7,0,1,2] if it was rotated 4 times.
[0,1,2,4,5,6,7] if it was rotated 7 times.
Notice that rotating an array [a[0], a[1], a[2], ..., a[n-1]] 1 time results in the array [a[n-1], a[0], a[1], a[2], ..., a[n-2]].

Given the sorted rotated array nums of unique elements, return the minimum element of this array.

You must write an algorithm that runs in O(log n) time.
***
    public class Solution {
        public int FindMin(int[] nums) {
            int left = 0, right = nums.Length - 1;
            while (left <= right) {
                if (nums[left] <= nums[right]) {
                    return nums[left];
                }
                int mid = (left + right) / 2;
                if (nums[mid] >= nums[left]) {
                    left = mid + 1;
                }
                else {
                    right = mid;
                }
            }
            return 0;
        }
    }

### [Search In Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/)
There is an integer array nums sorted in ascending order (with distinct values).

Prior to being passed to your function, nums is possibly rotated at an unknown pivot index k (1 <= k < nums.length) such that the resulting array is [nums[k], nums[k+1], ..., nums[n-1], nums[0], nums[1], ..., nums[k-1]] (0-indexed). For example, [0,1,2,4,5,6,7] might be rotated at pivot index 3 and become [4,5,6,7,0,1,2].

Given the array nums after the possible rotation and an integer target, return the index of target if it is in nums, or -1 if it is not in nums.

You must write an algorithm with O(log n) runtime complexity.
***
    public class Solution {
        public int Search(int[] nums, int target) {
            int low = 0;
            int high = nums.Length - 1;
        
            while(low <= high) {
                var mid = (low + high) / 2;
            
                if(nums[mid] == target) {
                    return mid;
                } else if(nums[low] <= nums[mid]) {
                    if(target > nums[mid] ||  target < nums[low]) 
                        low = mid + 1;
                    else high = mid - 1;
                } else {
                    if(target < nums[mid] || target > nums[high]) 
                        high = mid - 1;
                    else low = mid + 1;
                }
            }
        
        
            return -1;
        }
    }

## 6. Linked List
### [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/)
Given the head of a singly linked list, reverse the list, and return the reversed list.
***
    /**
     * Definition for singly-linked list.
     * public class ListNode {
     *     public int val;
     *     public ListNode next;
     *     public ListNode(int val=0, ListNode next=null) {
     *         this.val = val;
     *         this.next = next;
     *     }
     * }
     */
    public class Solution
    {
        public ListNode ReverseList(ListNode head)
        {
            ListNode prev = null, curr = head;

            while (curr != null)
            {
                var temp = curr.next;
                curr.next = prev;
                prev = curr;
                curr = temp;
            }
            return prev;
        }
    }
### [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/)


You are given the heads of two sorted linked lists list1 and list2.

Merge the two lists in a one sorted list. The list should be made by splicing together the nodes of the first two lists.

Return the head of the merged linked list.
***
    /**
     * Definition for singly-linked list.
     * public class ListNode {
     *     public int val;
     *     public ListNode next;
     *     public ListNode(int val=0, ListNode next=null) {
     *         this.val = val;
     *         this.next = next;
     *     }
     * }
     */
    public class Solution {
        public ListNode MergeTwoLists(ListNode list1, ListNode list2) {
            var dummy = new ListNode();
            var tail = dummy;
        
            while(list1 is not null && list2 is not null) {
                if(list1.val < list2.val) {
                    tail.next = list1;
                    list1 = list1.next;
                }
                else {
                    tail.next = list2;
                    list2 = list2.next;
                }
                tail = tail.next;
            }
        
            if(list1 is not null)
                tail.next = list1;
            else if(list2 is not null)
                tail.next = list2;
        
            return dummy.next;
        }
    }

## 7. Trees
### [Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/)
Given the root of a binary tree, invert the tree, and return its root.
***
    /**
     * Definition for a binary tree node.
     * public class TreeNode {
     *     public int val;
     *     public TreeNode left;
     *     public TreeNode right;
     *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
     *         this.val = val;
     *         this.left = left;
     *         this.right = right;
     *     }
     * }
     */
    public class Solution
    {
        public TreeNode InvertTree(TreeNode root)
        {
            if (root == null) return null;

            var tmp = root.left;
            root.left = root.right;
            root.right = tmp;

            InvertTree(root.left);
            InvertTree(root.right);

            return root;
        }
    }
### [Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/)
Given the root of a binary tree, return its maximum depth.

A binary tree's maximum depth is the number of nodes along the longest path from the root node down to the farthest leaf node.
***
    /**
     * Definition for a binary tree node.
     * public class TreeNode {
     *     public int val;
     *     public TreeNode left;
     *     public TreeNode right;
     *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
     *         this.val = val;
     *         this.left = left;
     *         this.right = right;
     *     }
     * }
     */
    public class Solution
    {
        public int MaxDepth(TreeNode root)
        {
            if (root == null) return 0;

            return 1 + Math.Max(MaxDepth(root.left), MaxDepth(root.right));
        }
    }

### [Same Tree](https://leetcode.com/problems/same-tree/)
Given the roots of two binary trees p and q, write a function to check if they are the same or not.

Two binary trees are considered the same if they are structurally identical, and the nodes have the same value.
***
    /**
     * Definition for a binary tree node.
     * public class TreeNode {
     *     public int val;
     *     public TreeNode left;
     *     public TreeNode right;
     *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
     *         this.val = val;
     *         this.left = left;
     *         this.right = right;
     *     }
     * }
     */
    public class Solution {
        public bool IsSameTree(TreeNode p, TreeNode q) {
            if (p == null || q == null)
                return p == q;
        
            return
                p.val == q.val &&
                IsSameTree(p.left, q.left) &&
                IsSameTree(p.right, q.right);
        }
    }
### [Subtree of Another Tree](https://leetcode.com/problems/subtree-of-another-tree/)
Given the roots of two binary trees root and subRoot, return true if there is a subtree of root with the same structure and node values of subRoot and false otherwise.

A subtree of a binary tree tree is a tree that consists of a node in tree and all of this node's descendants. The tree tree could also be considered as a subtree of itself.
***
    /**
     * Definition for a binary tree node.
     * public class TreeNode {
     *     public int val;
     *     public TreeNode left;
     *     public TreeNode right;
     *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
     *         this.val = val;
     *         this.left = left;
     *         this.right = right;
     *     }
     * }
     */
    public class Solution {
        public bool IsSubtree(TreeNode root, TreeNode subRoot) {
            if (root == null) return root == subRoot;
            if (root.val == subRoot?.val && IsSameTree(root, subRoot)) return true;

            return IsSubtree(root.left, subRoot) || IsSubtree(root.right, subRoot);
        }

        public bool IsSameTree(TreeNode p, TreeNode q) {
            if (p == null || q == null) return p == q;

            return p.val == q.val 
                && IsSameTree(p.left, q.left) 
                && IsSameTree(p.right, q.right);
        }
    }


## 8. Tries
## 9. Heap / Priority Queue
## 10. Backtracking
## 11. Graphs
## 12. Advanced Graphs
## 13. 1-D Dynamic Programming
## 14. 2-D Dynamic Programming

## 15. Bit Manipulation
### [Number of 1 Bits](https://leetcode.com/problems/number-of-1-bits/)
Write a function that takes the binary representation of an unsigned integer and returns the number of '1' bits it has (also known as the Hamming weight).

Note:

Note that in some languages, such as Java, there is no unsigned integer type. In this case, the input will be given as a signed integer type. It should not affect your implementation, as the integer's internal binary representation is the same, whether it is signed or unsigned.
In Java, the compiler represents the signed integers using 2's complement notation. Therefore, in Example 3, the input represents the signed integer. -3.
***
    public class Solution {
        public int HammingWeight(uint n) {
            var binary = Convert.ToString(n, 2);
            var hammingWeight = 0;
            for (int i = 0; i < binary.Length; i++)
            {
                hammingWeight += binary[i] - '0';
            }
            return hammingWeight;
        }
    }
[Contains Duplicate](https://github.com/realestateexplorer/relatedToCh/wiki#contains-duplicate)
### Contains Duplicate | Easy |  
### Valid Anagram | Easy |  
### Two Sum | Easy |  
### Group Anagrams | Medium |  
### Top K Frequent Elements | Medium |  
### Encode and Decode Strings | Medium |  
### Product of Array Except Self | Medium |  
### Valid Sudoku | Medium |
  
You are given a a 9 x 9 Sudoku board board. A Sudoku board is valid if the following rules are followed:

Each row must contain the digits 1-9 without duplicates.
Each column must contain the digits 1-9 without duplicates.
Each of the nine 3 x 3 sub-boxes of the grid must contain the digits 1-9 without duplicates.
Return true if the Sudoku board is valid, otherwise return false
Note: A board does not need to be full or be solvable to be valid.
***
    public class Solution {
        public bool IsValidSudoku(char[][] board) {
            for (int row = 0; row < 9; row++) {
                HashSet<char> seen = new HashSet<char>();
                for (int i = 0; i < 9; i++) {
                    if (board[row][i] == '.') continue;
                    if (seen.Contains(board[row][i])) return false;
                    seen.Add(board[row][i]);
                }
            }
        
            for (int col = 0; col < 9; col++) {
                HashSet<char> seen = new HashSet<char>();
                for (int i = 0; i < 9; i++) {
                    if (board[i][col] == '.') continue;
                    if (seen.Contains(board[i][col])) return false;
                    seen.Add(board[i][col]);
                }
            }
        
            for (int square = 0; square < 9; square++) {
                HashSet<char> seen = new HashSet<char>();
                for (int i = 0; i < 3; i++) {
                    for (int j = 0; j < 3; j++) {
                        int row = (square / 3) * 3 + i;
                        int col = (square % 3) * 3 + j;
                        if (board[row][col] == '.') continue;
                        if (seen.Contains(board[row][col])) return false;
                        seen.Add(board[row][col]);
                    }
                }
            }
        
            return true;
        }
    }
### Longest Consecutive Sequence | Medium |  
### Valid Palindrome | Easy |  
### Two Sum II Input Array Is Sorted | Medium |  
### 3Sum | Medium |  
### Container With Most Water | Medium |  
### Trapping Rain Water | Hard |
1. Brute Force
public class Solution {
    public int Trap(int[] height) {
        if (height == null || height.Length == 0) {
            return 0;
        }
        int n = height.Length;
        int res = 0;

        for (int i = 0; i < n; i++) {
            int leftMax = height[i];
            int rightMax = height[i];

            for (int j = 0; j < i; j++) {
                leftMax = Math.Max(leftMax, height[j]);
            }
            for (int j = i + 1; j < n; j++) {
                rightMax = Math.Max(rightMax, height[j]);
            }

            res += Math.Min(leftMax, rightMax) - height[i];
        }

        return res;
    }
}
2. Prefix & Suffix Arrays
public class Solution {
    public int Trap(int[] height) {
        int n = height.Length;
        if (n == 0) {
            return 0;
        }

        int[] leftMax = new int[n];
        int[] rightMax = new int[n];

        leftMax[0] = height[0];
        for (int i = 1; i < n; i++) {
            leftMax[i] = Math.Max(leftMax[i - 1], height[i]);
        }

        rightMax[n - 1] = height[n - 1];
        for (int i = n - 2; i >= 0; i--) {
            rightMax[i] = Math.Max(rightMax[i + 1], height[i]);
        }

        int res = 0;
        for (int i = 0; i < n; i++) {
            res += Math.Min(leftMax[i], rightMax[i]) - height[i];
        }
        return res;
    }
}
3. Stack
public class Solution {
    public int Trap(int[] height) {
        if (height.Length == 0) {
            return 0;
        }

        Stack<int> stack = new Stack<int>();
        int res = 0;

        for (int i = 0; i < height.Length; i++) {
            while (stack.Count > 0 && height[i] >= height[stack.Peek()]) {
                int mid = height[stack.Pop()];
                if (stack.Count > 0) {
                    int right = height[i];
                    int left = height[stack.Peek()];
                    int h = Math.Min(right, left) - mid;
                    int w = i - stack.Peek() - 1;
                    res += h * w;
                }
            }
            stack.Push(i);
        }
        return res;
    }
}
4. Two Pointers
public class Solution {
    public int Trap(int[] height) {
        if (height == null || height.Length == 0) {
            return 0;
        }

        int l = 0, r = height.Length - 1;
        int leftMax = height[l], rightMax = height[r];
        int res = 0;
        while (l < r) {
            if (leftMax < rightMax) {
                l++;
                leftMax = Math.Max(leftMax, height[l]);
                res += leftMax - height[l];
            } else {
                r--;
                rightMax = Math.Max(rightMax, height[r]);
                res += rightMax - height[r];
            }
        }
        return res;
    }
}

### Best Time to Buy And Sell Stock | Easy |  
### Longest Substring Without Repeating Characters | Medium |  
Given a string s, find the length of the longest substring without duplicate characters.

A substring is a contiguous sequence of characters within a string.

Example 1:

Input: s = "zxyzxyz"

Output: 3
Explanation: The string "xyz" is the longest without duplicate characters.

Example 2:

Input: s = "xxxx"

Output: 1
Constraints:

0 <= s.length <= 1000
s may consist of printable ASCII characters.
1. Brute Force
public class Solution {
    public int LengthOfLongestSubstring(string s) {
        int res = 0;
        for (int i = 0; i < s.Length; i++) {
            HashSet<char> charSet = new HashSet<char>();
            for (int j = i; j < s.Length; j++) {
                if (charSet.Contains(s[j])) {
                    break;
                }
                charSet.Add(s[j]);
            }
            res = Math.Max(res, charSet.Count);
        }
        return res;
    }
}
2. Sliding Window
public class Solution {
    public int LengthOfLongestSubstring(string s) {
        HashSet<char> charSet = new HashSet<char>();
        int l = 0;
        int res = 0;

        for (int r = 0; r < s.Length; r++) {
            while (charSet.Contains(s[r])) {
                charSet.Remove(s[l]);
                l++;
            }
            charSet.Add(s[r]);
            res = Math.Max(res, r - l + 1);
        }
        return res;
    }
}
3. Sliding Window (Optimal)
public class Solution {
    public int LengthOfLongestSubstring(string s) {
        Dictionary<char, int> mp = new Dictionary<char, int>();
        int l = 0, res = 0;
        
        for (int r = 0; r < s.Length; r++) {
            if (mp.ContainsKey(s[r])) {
                l = Math.Max(mp[s[r]] + 1, l);
            }
            mp[s[r]] = r;
            res = Math.Max(res, r - l + 1);
        }
        return res;
    }
}
### Longest Repeating Character Replacement | Medium |
You are given a string s consisting of only uppercase english characters and an integer k. You can choose up to k characters of the string and replace them with any other uppercase English character.

After performing at most k replacements, return the length of the longest substring which contains only one distinct character.

Example 1:

Input: s = "XYYX", k = 2

Output: 4
Explanation: Either replace the 'X's with 'Y's, or replace the 'Y's with 'X's.

Example 2:

Input: s = "AAABABB", k = 1

Output: 5
Constraints:

1 <= s.length <= 1000
0 <= k <= s.length
1. Brute Force
public class Solution {
    public int CharacterReplacement(string s, int k) {
        int res = 0;
        for (int i = 0; i < s.Length; i++) {
            Dictionary<char, int> count = new Dictionary<char, int>();
            int maxf = 0;
            for (int j = i; j < s.Length; j++) {
                if (count.ContainsKey(s[j])) {
                    count[s[j]]++;
                } else {
                    count[s[j]] = 1;
                }
                maxf = Math.Max(maxf, count[s[j]]);
                if ((j - i + 1) - maxf <= k) {
                    res = Math.Max(res, j - i + 1);
                }
            }
        }
        return res;
    }
}
2. Sliding Window
public class Solution {
    public int CharacterReplacement(string s, int k) {
        int res = 0;
        HashSet<char> charSet = new HashSet<char>(s);

        foreach (char c in charSet) {
            int count = 0, l = 0;
            for (int r = 0; r < s.Length; r++) {
                if (s[r] == c) {
                    count++;
                }

                while ((r - l + 1) - count > k) {
                    if (s[l] == c) {
                        count--;
                    }
                    l++;
                }

                res = Math.Max(res, r - l + 1);
            }
        }
        return res;
    }
}
3. Sliding Window (Optimal)
public class Solution {
    public int CharacterReplacement(string s, int k) {
        Dictionary<char, int> count = new Dictionary<char, int>();
        int res = 0;

        int l = 0, maxf = 0;
        for (int r = 0; r < s.Length; r++) {
            if (count.ContainsKey(s[r])) {
                count[s[r]]++;
            } else {
                count[s[r]] = 1;
            }
            maxf = Math.Max(maxf, count[s[r]]);

            while ((r - l + 1) - maxf > k) {
                count[s[l]]--;
                l++;
            }
            res = Math.Max(res, r - l + 1);
        }

        return res;
    }
}
### Permutation In String | Medium |
You are given two strings s1 and s2.

Return true if s2 contains a permutation of s1, or false otherwise. That means if a permutation of s1 exists as a substring of s2, then return true.

Both strings only contain lowercase letters.

Example 1:

Input: s1 = "abc", s2 = "lecabee"

Output: true
Explanation: The substring "cab" is a permutation of "abc" and is present in "lecabee".

Example 2:

Input: s1 = "abc", s2 = "lecaabee"

Output: false
Constraints:

1 <= s1.length, s2.length <= 1000
1. Brute Force
public class Solution {
    public bool CheckInclusion(string s1, string s2) {
        char[] s1Arr = s1.ToCharArray();
        Array.Sort(s1Arr);
        string sortedS1 = new string(s1Arr);

        for (int i = 0; i < s2.Length; i++) {
            for (int j = i; j < s2.Length; j++) {
                char[] subStrArr = s2.Substring(i, j - i + 1).ToCharArray();
                Array.Sort(subStrArr);
                string sortedSubStr = new string(subStrArr);

                if (sortedSubStr == sortedS1) {
                    return true;
                }
            }
        }
        return false;
    }
}
2. Hash Table
public class Solution {
    public bool CheckInclusion(string s1, string s2) {
        Dictionary<char, int> count1 = new Dictionary<char, int>();
        foreach (char c in s1) {
            if (count1.ContainsKey(c)) {
                count1[c]++;
            } else {
                count1[c] = 1;
            }
        }

        int need = count1.Count;
        for (int i = 0; i < s2.Length; i++) {
            Dictionary<char, int> count2 = new Dictionary<char, int>();
            int cur = 0;
            for (int j = i; j < s2.Length; j++) {
                char c = s2[j];
                if (count2.ContainsKey(c)) {
                    count2[c]++;
                } else {
                    count2[c] = 1;
                }

                if (!count1.ContainsKey(c) || count1[c] < count2[c]) {
                    break;
                }

                if (count1[c] == count2[c]) {
                    cur++;
                }

                if (cur == need) {
                    return true;
                }
            }
        }
        return false;
    }
}
3. Sliding Window
public class Solution {
    public bool CheckInclusion(string s1, string s2) {
        if (s1.Length > s2.Length) {
            return false;
        }

        int[] s1Count = new int[26];
        int[] s2Count = new int[26];
        for (int i = 0; i < s1.Length; i++) {
            s1Count[s1[i] - 'a']++;
            s2Count[s2[i] - 'a']++;
        }

        int matches = 0;
        for (int i = 0; i < 26; i++) {
            if (s1Count[i] == s2Count[i]) {
                matches++;
            }
        }

        int l = 0;
        for (int r = s1.Length; r < s2.Length; r++) {
            if (matches == 26) {
                return true;
            }

            int index = s2[r] - 'a';
            s2Count[index]++;
            if (s1Count[index] == s2Count[index]) {
                matches++;
            } else if (s1Count[index] + 1 == s2Count[index]) {
                matches--;
            }

            index = s2[l] - 'a';
            s2Count[index]--;
            if (s1Count[index] == s2Count[index]) {
                matches++;
            } else if (s1Count[index] - 1 == s2Count[index]) {
                matches--;
            }
            l++;
        }

        return matches == 26;
    }
}

### Minimum Window Substring | Hard |  
### Sliding Window Maximum | Hard |  
### Valid Parentheses | Easy |
You are given a string s consisting of the following characters: '(', ')', '{', '}', '[' and ']'.

The input string s is valid if and only if:

Every open bracket is closed by the same type of close bracket.
Open brackets are closed in the correct order.
Every close bracket has a corresponding open bracket of the same type.
Return true if s is a valid string, and false otherwise.

Example 1:

Input: s = "[]"

Output: true
Example 2:

Input: s = "([{}])"

Output: true
Example 3:

Input: s = "[(])"

Output: false
Explanation: The brackets are not closed in the correct order.

Constraints:

1 <= s.length <= 1000
1. Brute Force
public class Solution {
    public bool IsValid(string s) {
        while (s.Contains("()") || s.Contains("{}") || s.Contains("[]")) {
            s = s.Replace("()", "");
            s = s.Replace("{}", "");
            s = s.Replace("[]", "");
        }
        return s == "";
    }
}
2. Stack
public class Solution {
    public bool IsValid(string s) {
        Stack<char> stack = new Stack<char>();
        Dictionary<char, char> closeToOpen = new Dictionary<char, char> {
            { ')', '(' },
            { ']', '[' },
            { '}', '{' }
        };

        foreach (char c in s) {
            if (closeToOpen.ContainsKey(c)) {
                if (stack.Count > 0 && stack.Peek() == closeToOpen[c]) {
                    stack.Pop();
                } else {
                    return false;
                }
            } else {
                stack.Push(c);
            }
        }
        return stack.Count == 0;
    }
}
### Min Stack | Medium | 
Design a stack class that supports the push, pop, top, and getMin operations.

MinStack() initializes the stack object.
void push(int val) pushes the element val onto the stack.
void pop() removes the element on the top of the stack.
int top() gets the top element of the stack.
int getMin() retrieves the minimum element in the stack.
Each function should run in 
O
(
1
)
O(1) time.

Example 1:

Input: ["MinStack", "push", 1, "push", 2, "push", 0, "getMin", "pop", "top", "getMin"]

Output: [null,null,null,null,0,null,2,1]

Explanation:
MinStack minStack = new MinStack();
minStack.push(1);
minStack.push(2);
minStack.push(0);
minStack.getMin(); // return 0
minStack.pop();
minStack.top();    // return 2
minStack.getMin(); // return 1
Constraints:

-2^31 <= val <= 2^31 - 1.
pop, top and getMin will always be called on non-empty stacks.
1. Brute Force
public class MinStack {
    private Stack<int> stack;

    public MinStack() {
        stack = new Stack<int>();
    }
    
    public void Push(int val) {
        stack.Push(val);
    }
    
    public void Pop() {
        stack.Pop();
    }
    
    public int Top() {
        return stack.Peek();
    }
    
    public int GetMin() {
        Stack<int> tmp = new Stack<int>();
        int mini = stack.Peek();

        while (stack.Count > 0) {
            mini = System.Math.Min(mini, stack.Peek());
            tmp.Push(stack.Pop());
        }
        
        while (tmp.Count > 0) {
            stack.Push(tmp.Pop());
        }
        
        return mini;
    }
}
2. Two Stacks
public class MinStack {
    
    private Stack<int> stack;
    private Stack<int> minStack;

    public MinStack() {
        stack = new Stack<int>();
        minStack = new Stack<int>();
    }

    public void Push(int val) {
        stack.Push(val);
        val = Math.Min(val, minStack.Count == 0 ? val : minStack.Peek());
        minStack.Push(val);
    }

    public void Pop() {
        stack.Pop();
        minStack.Pop();
    }

    public int Top() {
        return stack.Peek();
    }

    public int GetMin() {
        return minStack.Peek();
    }
}
3. One Stack
public class MinStack {
    private long min;
    private Stack<long> stack;

    public MinStack() {
        stack = new Stack<long>();
    }

    public void Push(int val) {
        if (stack.Count == 0) {
            stack.Push(0L);
            min = val;
        } else {
            stack.Push(val - min);
            if (val < min) min = val;
        }
    }

    public void Pop() {
        if (stack.Count == 0) return;

        long pop = stack.Pop();

        if (pop < 0) min -= pop;
    }

    public int Top() {
        long top = stack.Peek();
        return top > 0 ? (int)(top + min) : (int)(min);
    }

    public int GetMin() {
        return (int)min;
    }
} 
### Evaluate Reverse Polish Notation | Medium |  
### Generate Parentheses | Medium |  
### Daily Temperatures | Medium |  
### Car Fleet | Medium |  
### Largest Rectangle In Histogram | Hard |  
### Binary Search | Easy |  
### Search a 2D Matrix | Medium |  
### Koko Eating Bananas | Medium |  
### Find Minimum In Rotated Sorted Array | Medium |  
### Search In Rotated Sorted Array | Medium |  
### Time Based Key Value Store | Medium |  
### Median of Two Sorted Arrays | Hard |  
### Reverse Linked List | Easy |  
### Merge Two Sorted Lists | Easy |
You are given the heads of two sorted linked lists list1 and list2.

Merge the two lists into one sorted linked list and return the head of the new sorted linked list.

The new list should be made up of nodes from list1 and list2.

Example 1:



Input: list1 = [1,2,4], list2 = [1,3,5]

Output: [1,1,2,3,4,5]
Example 2:

Input: list1 = [], list2 = [1,2]

Output: [1,2]
Example 3:

Input: list1 = [], list2 = []

Output: []
Constraints:

0 <= The length of the each list <= 100.
-100 <= Node.val <= 100
1. Recursion
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     public int val;
 *     public ListNode next;
 *     public ListNode(int val=0, ListNode next=null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */
 
public class Solution {
    public ListNode MergeTwoLists(ListNode list1, ListNode list2) {
        if (list1 == null) {
            return list2;
        }
        if (list2 == null) {
            return list1;
        }
        if (list1.val <= list2.val) {
            list1.next = MergeTwoLists(list1.next, list2);
            return list1;
        } else {
            list2.next = MergeTwoLists(list1, list2.next);
            return list2;
        }
    }
}
2. Iteration
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     public int val;
 *     public ListNode next;
 *     public ListNode(int val=0, ListNode next=null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */
 
public class Solution {
    public ListNode MergeTwoLists(ListNode list1, ListNode list2) {
        ListNode dummy = new ListNode(0);
        ListNode node = dummy;

        while (list1 != null && list2 != null) {
            if (list1.val < list2.val) {
                node.next = list1;
                list1 = list1.next;
            } else {
                node.next = list2;
                list2 = list2.next;
            }
            node = node.next;
        }

        if (list1 != null) {
            node.next = list1;
        } else {
            node.next = list2;
        }

        return dummy.next;
    }
}  
### Linked List Cycle | Easy |
Given the beginning of a linked list head, return true if there is a cycle in the linked list. Otherwise, return false.

There is a cycle in a linked list if at least one node in the list can be visited again by following the next pointer.

Internally, index determines the index of the beginning of the cycle, if it exists. The tail node of the list will set it's next pointer to the index-th node. If index = -1, then the tail node points to null and no cycle exists.

Note: index is not given to you as a parameter.

Example 1:



Input: head = [1,2,3,4], index = 1

Output: true
Explanation: There is a cycle in the linked list, where the tail connects to the 1st node (0-indexed).

Example 2:

Input: head = [1,2], index = -1

Output: false
Constraints:

1 <= Length of the list <= 1000.
-1000 <= Node.val <= 1000
index is -1 or a valid index in the linked list.

1. Hash Set
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     public int val;
 *     public ListNode next;
 *     public ListNode(int val=0, ListNode next=null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */

public class Solution {
    public bool HasCycle(ListNode head) {
        HashSet<ListNode> seen = new HashSet<ListNode>();
        ListNode cur = head;
        while (cur != null) {
            if (seen.Contains(cur)) {
                return true;
            }
            seen.Add(cur);
            cur = cur.next;
        }
        return false;
    }
}
2. Fast And Slow Pointers
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     public int val;
 *     public ListNode next;
 *     public ListNode(int val=0, ListNode next=null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */

public class Solution {
    public bool HasCycle(ListNode head) {
        ListNode slow = head, fast = head;

        while (fast != null && fast.next != null) {
            fast = fast.next.next;
            slow = slow.next;
            if (slow.Equals(fast)) return true;
        }
        return false;
    }
}
### Reorder List | Medium |  
### Remove Nth Node From End of List | Medium |  
### Copy List With Random Pointer | Medium |  
### Add Two Numbers | Medium |  
### Find The Duplicate Number | Medium |  
### LRU Cache | Medium |  
### Merge K Sorted Lists | Hard |  
### Reverse Nodes In K Group | Hard |  
### Invert Binary Tree | Easy |  
### Maximum Depth of Binary Tree | Easy |  
### Diameter of Binary Tree | Easy |
The diameter of a binary tree is defined as the length of the longest path between any two nodes within the tree. The path does not necessarily have to pass through the root.

The length of a path between two nodes in a binary tree is the number of edges between the nodes.

Given the root of a binary tree root, return the diameter of the tree.

Example 1:



Input: root = [1,null,2,3,4,5]

Output: 3
Explanation: 3 is the length of the path [1,2,3,5] or [5,3,2,4].

Example 2:

Input: root = [1,2,3]

Output: 2
Constraints:

1 <= number of nodes in the tree <= 100
-100 <= Node.val <= 100
1. Brute Force
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left;
 *     public TreeNode right;
 *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

public class Solution {
    public int DiameterOfBinaryTree(TreeNode root) {
        if (root == null) {
            return 0;
        }

        int leftHeight = MaxHeight(root.left);
        int rightHeight = MaxHeight(root.right);
        int diameter = leftHeight + rightHeight;
        int sub = Math.Max(DiameterOfBinaryTree(root.left), 
                           DiameterOfBinaryTree(root.right));
        return Math.Max(diameter, sub);
    }

    public int MaxHeight(TreeNode root) {
        if (root == null) {
            return 0;
        }
        return 1 + Math.Max(MaxHeight(root.left), MaxHeight(root.right));
    }
}
2. Depth First Search
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left;
 *     public TreeNode right;
 *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

public class Solution {
    
    public int DiameterOfBinaryTree(TreeNode root) {
        int res = 0;
        DFS(root, ref res);
        return res;
    }

    private int DFS(TreeNode root, ref int res) {
        if (root == null) {
            return 0;
        }
        int left = DFS(root.left, ref res);
        int right = DFS(root.right, ref res);
        res = Math.Max(res, left + right);
        return 1 + Math.Max(left, right);
    }
}
3. Iterative DFS
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left;
 *     public TreeNode right;
 *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

public class Solution {
    public int DiameterOfBinaryTree(TreeNode root) {
        if (root == null) {
            return 0;
        }

        Stack<TreeNode> stack = new Stack<TreeNode>();
        Dictionary<TreeNode, (int, int)> mp = new Dictionary<TreeNode, (int, int)>();
        stack.Push(root);

        while (stack.Count > 0) {
            TreeNode node = stack.Peek();

            if (node.left != null && !mp.ContainsKey(node.left)) {
                stack.Push(node.left);
            } else if (node.right != null && !mp.ContainsKey(node.right)) {
                stack.Push(node.right);
            } else {
                node = stack.Pop();

                int leftHeight = 0, leftDiameter = 0;
                if (node.left != null && mp.ContainsKey(node.left)) {
                    (leftHeight, leftDiameter) = mp[node.left];
                }

                int rightHeight = 0, rightDiameter = 0;
                if (node.right != null && mp.ContainsKey(node.right)) {
                    (rightHeight, rightDiameter) = mp[node.right];
                }

                int height = 1 + Math.Max(leftHeight, rightHeight);
                int diameter = Math.Max(leftHeight + rightHeight, 
                               Math.Max(leftDiameter, rightDiameter));

                mp[node] = (height, diameter);
            }
        }

        return mp[root].Item2;
    }
}
### Balanced Binary Tree | Easy |
Given a binary tree, return true if it is height-balanced and false otherwise.

A height-balanced binary tree is defined as a binary tree in which the left and right subtrees of every node differ in height by no more than 1.

Example 1:



Input: root = [1,2,3,null,null,4]

Output: true
Example 2:



Input: root = [1,2,3,null,null,4,null,5]

Output: false
Example 3:

Input: root = []

Output: true
Constraints:

The number of nodes in the tree is in the range [0, 1000].
-1000 <= Node.val <= 1000
1. Brute Force
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left;
 *     public TreeNode right;
 *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

public class Solution {
    public bool IsBalanced(TreeNode root) {
        if (root == null) return true;

        int left = Height(root.left);
        int right = Height(root.right);
        if (Math.Abs(left - right) > 1) return false;
        return IsBalanced(root.left) && IsBalanced(root.right);
    }

    public int Height(TreeNode root) {
        if (root == null) {
            return 0;
        }

        return 1 + Math.Max(Height(root.left), Height(root.right));
    }
}
2. Depth First Search
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left;
 *     public TreeNode right;
 *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

public class Solution {
    
    public bool IsBalanced(TreeNode root) {
        return Dfs(root)[0] == 1;
    }

    private int[] Dfs(TreeNode root) {
        if (root == null) {
            return new int[]{1, 0};
        }

        int[] left = Dfs(root.left);
        int[] right = Dfs(root.right);

        bool balanced = (left[0] == 1 && right[0] == 1) &&
                        (Math.Abs(left[1] - right[1]) <= 1);
        int height = 1 + Math.Max(left[1], right[1]);

        return new int[]{balanced ? 1 : 0, height};
    }
}
3. Depth First Search (Stack)
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left;
 *     public TreeNode right;
 *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

public class Solution {
    public bool IsBalanced(TreeNode root) {
        Stack<TreeNode> stack = new Stack<TreeNode>();
        TreeNode node = root, last = null;
        Dictionary<TreeNode, int> depths = new Dictionary<TreeNode, int>();

        while (stack.Count > 0 || node != null) {
            if (node != null) {
                stack.Push(node);
                node = node.left;
            } else {
                node = stack.Peek();
                if (node.right == null || last == node.right) {
                    stack.Pop();
                    
                    int left = (node.left != null && depths.ContainsKey(node.left)) 
                                ? depths[node.left] : 0;
                    int right = (node.right != null && depths.ContainsKey(node.right)) 
                                ? depths[node.right] : 0;

                    if (Math.Abs(left - right) > 1) return false;

                    depths[node] = 1 + Math.Max(left, right);
                    last = node;
                    node = null;
                } else {
                    node = node.right;
                }
            }
        }
        return true;
    }
}
### Same Binary Tree | Easy |
Given the roots of two binary trees p and q, return true if the trees are equivalent, otherwise return false.

Two binary trees are considered equivalent if they share the exact same structure and the nodes have the same values.

Example 1:



Input: p = [1,2,3], q = [1,2,3]

Output: true
Example 2:



Input: p = [4,7], q = [4,null,7]

Output: false
Example 3:



Input: p = [1,2,3], q = [1,3,2]

Output: false
Constraints:

0 <= The number of nodes in both trees <= 100.
-100 <= Node.val <= 100
1. Depth First Search
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left;
 *     public TreeNode right;
 *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

public class Solution {
    public bool IsSameTree(TreeNode p, TreeNode q) {
        if (p == null && q == null) {
            return true;
        }
        if (p != null && q != null && p.val == q.val) {
            return IsSameTree(p.left, q.left) && IsSameTree(p.right, q.right);
        } else {
            return false;
        }
    }
}
2. Iterative DFS
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left;
 *     public TreeNode right;
 *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

public class Solution {
    public bool IsSameTree(TreeNode p, TreeNode q) {
        var stack = new Stack<(TreeNode, TreeNode)>();
        stack.Push((p, q));
        
        while (stack.Count > 0) {
            var (node1, node2) = stack.Pop();
            
            if (node1 == null && node2 == null) continue;
            if (node1 == null || node2 == null || node1.val != node2.val) {
                return false;
            }
            stack.Push((node1.right, node2.right));
            stack.Push((node1.left, node2.left));
        }
        
        return true;
    }
}
3. Breadth First Search
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left;
 *     public TreeNode right;
 *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

public class Solution {
    public bool IsSameTree(TreeNode p, TreeNode q) {
        var q1 = new Queue<TreeNode>(new[] { p });
        var q2 = new Queue<TreeNode>(new[] { q });

        while (q1.Count > 0 && q2.Count > 0) {
            for (int i = q1.Count; i > 0; i--) {
                var nodeP = q1.Dequeue();
                var nodeQ = q2.Dequeue();

                if (nodeP == null && nodeQ == null) continue;
                if (nodeP == null || nodeQ == null || nodeP.val != nodeQ.val) {
                    return false;
                }

                q1.Enqueue(nodeP.left);
                q1.Enqueue(nodeP.right);
                q2.Enqueue(nodeQ.left);
                q2.Enqueue(nodeQ.right);
            }
        }

        return true;
    }
}
### Subtree of Another Tree | Easy |
Given the roots of two binary trees root and subRoot, return true if there is a subtree of root with the same structure and node values of subRoot and false otherwise.

A subtree of a binary tree tree is a tree that consists of a node in tree and all of this node's descendants. The tree tree could also be considered as a subtree of itself.

Example 1:



Input: root = [1,2,3,4,5], subRoot = [2,4,5]

Output: true
Example 2:



Input: root = [1,2,3,4,5,null,null,6], subRoot = [2,4,5]

Output: false
Constraints:

0 <= The number of nodes in both trees <= 100.
-100 <= root.val, subRoot.val <= 100
1. Depth First Search (DFS)
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left;
 *     public TreeNode right;
 *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

public class Solution {
    
    public bool IsSubtree(TreeNode root, TreeNode subRoot) {
        if (subRoot == null) {
            return true;
        }
        if (root == null) {
            return false;
        }

        if (SameTree(root, subRoot)) {
            return true;
        }
        return IsSubtree(root.left, subRoot) || 
               IsSubtree(root.right, subRoot);
    }

    public bool SameTree(TreeNode root, TreeNode subRoot) {
        if (root == null && subRoot == null) {
            return true;
        }
        if (root != null && subRoot != null && root.val == subRoot.val) {
            return SameTree(root.left, subRoot.left) && 
                   SameTree(root.right, subRoot.right);
        }
        return false;
    }
}
2. Serialization And Pattern Matching
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left;
 *     public TreeNode right;
 *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

public class Solution {
    public string Serialize(TreeNode root) {
        if (root == null) {
            return "$#";
        }
        return "$" + root.val + 
                Serialize(root.left) + Serialize(root.right);
    }

    public int[] ZFunction(string s) {
        int[] z = new int[s.Length];
        int l = 0, r = 0, n = s.Length;
        for (int i = 1; i < n; i++) {
            if (i <= r) {
                z[i] = Math.Min(r - i + 1, z[i - l]);
            }
            while (i + z[i] < n && s[z[i]] == s[i + z[i]]) {
                z[i]++;
            }
            if (i + z[i] - 1 > r) {
                l = i;
                r = i + z[i] - 1;
            }
        }
        return z;
    }

    public bool IsSubtree(TreeNode root, TreeNode subRoot) {
        string serialized_root = Serialize(root);
        string serialized_subRoot = Serialize(subRoot);
        string combined = serialized_subRoot + "|" + serialized_root;
        
        int[] z_values = ZFunction(combined);
        int sub_len = serialized_subRoot.Length;
        
        for (int i = sub_len + 1; i < combined.Length; i++) {
            if (z_values[i] == sub_len) {
                return true;
            }
        }
        return false;
    }
}
### Lowest Common Ancestor of a Binary Search Tree | Medium |  
### Binary Tree Level Order Traversal | Medium |  
### Binary Tree Right Side View | Medium |  
### Count Good Nodes In Binary Tree | Medium |  
### Validate Binary Search Tree | Medium |  
### Kth Smallest Element In a Bst | Medium |  
### Construct Binary Tree From Preorder And Inorder Traversal | Medium |  
### Binary Tree Maximum Path Sum | Hard |  
### Serialize And Deserialize Binary Tree | Hard |  
### Kth Largest Element In a Stream | Easy |
Design a class to find the kth largest integer in a stream of values, including duplicates. E.g. the 2nd largest from [1, 2, 3, 3] is 3. The stream is not necessarily sorted.

Implement the following methods:

constructor(int k, int[] nums) Initializes the object given an integer k and the stream of integers nums.
int add(int val) Adds the integer val to the stream and returns the kth largest integer in the stream.
Example 1:

Input:
["KthLargest", [3, [1, 2, 3, 3]], "add", [3], "add", [5], "add", [6], "add", [7], "add", [8]]

Output:
[null, 3, 3, 3, 5, 6]

Explanation:
KthLargest kthLargest = new KthLargest(3, [1, 2, 3, 3]);
kthLargest.add(3);   // return 3
kthLargest.add(5);   // return 3
kthLargest.add(6);   // return 3
kthLargest.add(7);   // return 5
kthLargest.add(8);   // return 6
Constraints:

1 <= k <= 1000
0 <= nums.length <= 1000
-1000 <= nums[i] <= 1000
-1000 <= val <= 1000
There will always be at least k integers in the stream when you search for the kth integer.
1. Sorting
public class KthLargest {
    private List<int> arr;
    private int K;

    public KthLargest(int k, int[] nums) {
        arr = new List<int>(nums);
        K = k;
    }

    public int Add(int val) {
        arr.Add(val);
        arr.Sort();
        return arr[arr.Count - K];
    }
}
2. Min-Heap
public class KthLargest {
    
    private PriorityQueue<int, int> minHeap;
    private int k;

    public KthLargest(int k, int[] nums) {
        this.k = k;
        this.minHeap = new PriorityQueue<int, int>();
        foreach (int num in nums) {
            minHeap.Enqueue(num, num);
            if (minHeap.Count > k) {
                minHeap.Dequeue();
            }
        }
    }

    public int Add(int val) {
        minHeap.Enqueue(val, val);
        if (minHeap.Count > k) {
            minHeap.Dequeue();
        }
        return minHeap.Peek();
    }
}
### Last Stone Weight | Easy |
You are given an array of integers stones where stones[i] represents the weight of the ith stone.

We want to run a simulation on the stones as follows:

At each step we choose the two heaviest stones, with weight x and y and smash them togethers
If x == y, both stones are destroyed
If x < y, the stone of weight x is destroyed, and the stone of weight y has new weight y - x.
Continue the simulation until there is no more than one stone remaining.

Return the weight of the last remaining stone or return 0 if none remain.

Example 1:

Input: stones = [2,3,6,2,4]

Output: 1
Explanation:
We smash 6 and 4 and are left with a 2, so the array becomes [2,3,2,2].
We smash 3 and 2 and are left with a 1, so the array becomes [1,2,2].
We smash 2 and 2, so the array becomes [1].

Example 2:

Input: stones = [1,2]

Output: 1
Constraints:

1 <= stones.length <= 20
1 <= stones[i] <= 100
1. Sorting
public class Solution {
    public int LastStoneWeight(int[] stones) {
        List<int> stoneList = new List<int>(stones);
        while (stoneList.Count > 1) {
            stoneList.Sort();
            int cur = stoneList[stoneList.Count - 1] - stoneList[stoneList.Count - 2];
            stoneList.RemoveAt(stoneList.Count - 1); 
            stoneList.RemoveAt(stoneList.Count - 1); 
            if (cur != 0) {
                stoneList.Add(cur); 
            }
        }

        return stoneList.Count == 0 ? 0 : stoneList[0];
    }
}
2. Binary Search
public class Solution {
    public int LastStoneWeight(int[] stones) {
        Array.Sort(stones);
        int n = stones.Length;

        while (n > 1) {
            int cur = stones[n - 1] - stones[n - 2];
            n -= 2;
            if (cur > 0) {
                int l = 0, r = n;
                while (l < r) {
                    int mid = (l + r) / 2;
                    if (stones[mid] < cur) {
                        l = mid + 1;
                    } else {
                        r = mid;
                    }
                }
                int pos = l;
                Array.Resize(ref stones, n + 1);
                for (int i = n; i > pos; i--) {
                    stones[i] = stones[i - 1];
                }
                stones[pos] = cur;
                n++;
            }
        }
        return n > 0 ? stones[0] : 0;
    }
}
3. Heap
public class Solution {
    public int LastStoneWeight(int[] stones) {
        PriorityQueue<int, int> minHeap = new PriorityQueue<int, int>();
        foreach (int s in stones) {
            minHeap.Enqueue(-s, -s);
        }

        while (minHeap.Count > 1) {
            int first = minHeap.Dequeue();
            int second = minHeap.Dequeue();
            if (second > first) {
                minHeap.Enqueue(first - second, first - second);
            }
        }

        minHeap.Enqueue(0, 0);
        return Math.Abs(minHeap.Peek());
    }
}
4. Bucket Sort
public class Solution {
    public int LastStoneWeight(int[] stones) {
        int maxStone = 0;
        foreach (int stone in stones) {
            maxStone = Math.Max(maxStone, stone);
        }

        int[] bucket = new int[maxStone + 1];
        foreach (int stone in stones) {
            bucket[stone]++;
        }

        int first = maxStone, second = maxStone;
        while (first > 0) {
            if (bucket[first] % 2 == 0) {
                first--;
                continue;
            }

            int j = Math.Min(first - 1, second);
            while (j > 0 && bucket[j] == 0) {
                j--;
            }

            if (j == 0) {
                return first;
            }

            second = j;
            bucket[first]--;
            bucket[second]--;
            bucket[first - second]++;
            first = Math.Max(first - second, second);
        }

        return first;
    }
}
### K Closest Points to Origin | Medium |  
### Kth Largest Element In An Array | Medium |  
### Task Scheduler | Medium |  
### Design Twitter | Medium |  
### Find Median From Data Stream | Hard |  
### Subsets | Medium |  
### Combination Sum | Medium |  
### Combination Sum II | Medium |  
### Permutations | Medium |  
### Subsets II | Medium |  
### Word Search | Medium |  
### Palindrome Partitioning | Medium |  
### Letter Combinations of a Phone Number | Medium |  
### N Queens | Hard |  
### Implement Trie Prefix Tree | Medium |  
### Design Add And Search Words Data Structure | Medium |  
### Word Search II | Hard |  
### Number of Islands | Medium |  
### Max Area of Island | Medium |  
### Clone Graph | Medium |  
### Walls And Gates | Medium |  
### Rotting Oranges | Medium |  
### Pacific Atlantic Water Flow | Medium |  
### Surrounded Regions | Medium |  
### Course Schedule | Medium |  
### Course Schedule II | Medium |  
### Graph Valid Tree | Medium |  
### Number of Connected Components In An Undirected Graph | Medium |  
### Redundant Connection | Medium |  
### Word Ladder | Hard |  
### Network Delay Time | Medium |  
### Reconstruct Itinerary | Hard |  
### Min Cost to Connect All Points | Medium |  
### Swim In Rising Water | Hard |  
### Alien Dictionary | Hard |  
### Cheapest Flights Within K Stops | Medium |  
### Climbing Stairs | Easy |
You are given an integer n representing the number of steps to reach the top of a staircase. You can climb with either 1 or 2 steps at a time.

Return the number of distinct ways to climb to the top of the staircase.

Example 1:

Input: n = 2

Output: 2
Explanation:

1 + 1 = 2
2 = 2
Example 2:

Input: n = 3

Output: 3
Explanation:

1 + 1 + 1 = 3
1 + 2 = 3
2 + 1 = 3
Constraints:

1 <= n <= 30
1. Recursion
public class Solution {
    public int ClimbStairs(int n) {     
        return Dfs(n, 0);
    }

    public int Dfs(int n, int i) {
        if (i >= n) return i == n ? 1 : 0;
        return Dfs(n, i + 1) + Dfs(n, i + 2);
    }
}

2. Dynamic Programming (Top-Down)
public class Solution {
    int[] cache;
    public int ClimbStairs(int n) { 
        cache = new int[n];
        for (int i = 0; i < n; i++) {
            cache[i] = -1;
        }    
        return Dfs(n, 0);
    }

    public int Dfs(int n, int i) {
        if (i >= n) return i == n ? 1 : 0;
        if (cache[i] != -1) return cache[i];
        return cache[i] = Dfs(n, i + 1) + Dfs(n, i + 2);
    }
}
3. Dynamic Programming (Bottom-Up)
public class Solution {
    public int ClimbStairs(int n) {
        if (n <= 2) {
            return n;
        }
        int[] dp = new int[n + 1];
        dp[1] = 1;
        dp[2] = 2;
        for (int i = 3; i <= n; i++) {
            dp[i] = dp[i - 1] + dp[i - 2];
        }
        return dp[n];
    }
}
4. Dynamic Programming (Space Optimized)
public class Solution {
    public int ClimbStairs(int n) {
        int one = 1, two = 1;
        
        for (int i = 0; i < n - 1; i++) {
            int temp = one;
            one = one + two;
            two = temp;
        }
        
        return one;
    }
}
5. Matrix Exponentiation
public class Solution {
    public int ClimbStairs(int n) {
        if (n == 1) return 1;

        int[,] M = new int[,] {{1, 1}, {1, 0}};
        int[,] result = MatrixPow(M, n);

        return result[0, 0];
    }

    private int[,] MatrixMult(int[,] A, int[,] B) {
        return new int[,] {
            {A[0, 0] * B[0, 0] + A[0, 1] * B[1, 0],
             A[0, 0] * B[0, 1] + A[0, 1] * B[1, 1]},
            {A[1, 0] * B[0, 0] + A[1, 1] * B[1, 0],
             A[1, 0] * B[0, 1] + A[1, 1] * B[1, 1]}
        };
    }

    private int[,] MatrixPow(int[,] M, int p) {
        int[,] result = new int[,] {{1, 0}, {0, 1}};  
        int[,] baseM = M;

        while (p > 0) {
            if (p % 2 == 1) {
                result = MatrixMult(result, baseM);
            }
            baseM = MatrixMult(baseM, baseM);
            p /= 2;
        }

        return result;
    }
}
6. Math
public class Solution {
    public int ClimbStairs(int n) {     
        double sqrt5 = Math.Sqrt(5);
        double phi = (1 + sqrt5) / 2;
        double psi = (1 - sqrt5) / 2;
        n++;
        return (int) Math.Round((Math.Pow(phi, n) -
                     Math.Pow(psi, n)) / sqrt5);
    }
} 
### Min Cost Climbing Stairs | Easy |
You are given an array of integers cost where cost[i] is the cost of taking a step from the ith floor of a staircase. After paying the cost, you can step to either the (i + 1)th floor or the (i + 2)th floor.

You may choose to start at the index 0 or the index 1 floor.

Return the minimum cost to reach the top of the staircase, i.e. just past the last index in cost.

Example 1:

Input: cost = [1,2,3]

Output: 2
Explanation: We can start at index = 1 and pay the cost of cost[1] = 2 and take two steps to reach the top. The total cost is 2.

Example 2:

Input: cost = [1,2,1,2,1,1,1]

Output: 4
Explanation: Start at index = 0.

Pay the cost of cost[0] = 1 and take two steps to reach index = 2.
Pay the cost of cost[2] = 1 and take two steps to reach index = 4.
Pay the cost of cost[4] = 1 and take two steps to reach index = 6.
Pay the cost of cost[6] = 1 and take one step to reach the top.
The total cost is 4.
Constraints:

2 <= cost.length <= 100
0 <= cost[i] <= 100
1. Recursion
public class Solution {
    public int MinCostClimbingStairs(int[] cost) {
        return Math.Min(Dfs(cost, 0), Dfs(cost, 1));
    }
    
    private int Dfs(int[] cost, int i) {
        if (i >= cost.Length) {
            return 0;
        }
        return cost[i] + Math.Min(Dfs(cost, i + 1),
                                  Dfs(cost, i + 2));
    }
}
2. Dynamic Programming (Top-Down)
public class Solution {
    int[] memo;
    
    public int MinCostClimbingStairs(int[] cost) {
        memo = new int[cost.Length];
        Array.Fill(memo, -1);
        return Math.Min(Dfs(cost, 0), Dfs(cost, 1));
    }
    
    private int Dfs(int[] cost, int i) {
        if (i >= cost.Length) {
            return 0;
        }
        if (memo[i] != -1) {
            return memo[i];
        }
        memo[i] = cost[i] + Math.Min(Dfs(cost, i + 1),
                                     Dfs(cost, i + 2));
        return memo[i];
    }
}
3. Dynamic Programming (Bottom-Up)
public class Solution {
    public int MinCostClimbingStairs(int[] cost) {
        int n = cost.Length;
        int[] dp = new int[n + 1];
        
        for (int i = 2; i <= n; i++) {
            dp[i] = Math.Min(dp[i - 1] + cost[i - 1],
                             dp[i - 2] + cost[i - 2]);
        }
        
        return dp[n];
    }
}
4. Dynamic Programming (Space Optimized)
public class Solution {
    public int MinCostClimbingStairs(int[] cost) {
        for (int i = cost.Length - 3; i >= 0; i--) {
            cost[i] += Math.Min(cost[i + 1], cost[i + 2]);
        }
        return Math.Min(cost[0], cost[1]);
    }
}
### House Robber | Medium |  
### House Robber II | Medium |  
### Longest Palindromic Substring | Medium |  
### Palindromic Substrings | Medium |  
### Decode Ways | Medium |  
### Coin Change | Medium |  
### Maximum Product Subarray | Medium |  
### Word Break | Medium |  
### Longest Increasing Subsequence | Medium |  
### Partition Equal Subset Sum | Medium |  
### Unique Paths | Medium |  
### Longest Common Subsequence | Medium |  
### Best Time to Buy And Sell Stock With Cooldown | Medium |  
### Coin Change II | Medium |  
### Target Sum | Medium |  
### Interleaving String | Medium |  
### Longest Increasing Path In a Matrix | Hard |  
### Distinct Subsequences | Hard |  
### Edit Distance | Medium |  
### Burst Balloons | Hard |  
### Regular Expression Matching | Hard |  
### Maximum Subarray | Medium |  
### Jump Game | Medium |  
### Jump Game II | Medium |  
### Gas Station | Medium |  
### Hand of Straights | Medium |  
### Merge Triplets to Form Target Triplet | Medium |  
### Partition Labels | Medium |  
### Valid Parenthesis String | Medium |  
### Insert Interval | Medium |  
### Merge Intervals | Medium |  
### Non Overlapping Intervals | Medium |  
### Meeting Rooms | Easy |
Given an array of meeting time interval objects consisting of start and end times [[start_1,end_1],[start_2,end_2],...] (start_i < end_i), determine if a person could add all meetings to their schedule without any conflicts.

Example 1:

Input: intervals = [(0,30),(5,10),(15,20)]

Output: false
Explanation:

(0,30) and (5,10) will conflict
(0,30) and (15,20) will conflict
Example 2:

Input: intervals = [(5,8),(9,15)]

Output: true
Note:

(0,8),(8,10) is not considered a conflict at 8
Constraints:

0 <= intervals.length <= 500
0 <= intervals[i].start < intervals[i].end <= 1,000,000
1. Brute Force
/**
 * Definition of Interval:
 * public class Interval {
 *     public int start, end;
 *     public Interval(int start, int end) {
 *         this.start = start;
 *         this.end = end;
 *     }
 * }
 */

public class Solution {
    public bool CanAttendMeetings(List<Interval> intervals) {
        int n = intervals.Count;
        for (int i = 0; i < n; i++) {
            Interval A = intervals[i];
            for (int j = i + 1; j < n; j++) {
                Interval B = intervals[j];
                if (Math.Min(A.end, B.end) > Math.Max(A.start, B.start)) {
                    return false;
                }
            }
        }
        return true;
    }
}
2. Sorting
/**
 * Definition of Interval:
 * public class Interval {
 *     public int start, end;
 *     public Interval(int start, int end) {
 *         this.start = start;
 *         this.end = end;
 *     }
 * }
 */

public class Solution {
    public bool CanAttendMeetings(List<Interval> intervals) {
        intervals.Sort((i1, i2) => i1.start.CompareTo(i2.start));

        for (int i = 1; i < intervals.Count; i++) {
            Interval i1 = intervals[i - 1];
            Interval i2 = intervals[i];

            if (i1.end > i2.start) {
                return false;
            }
        }

        return true;
    }
}
### Meeting Rooms II | Medium |  
### Minimum Interval to Include Each Query | Hard |  
### Rotate Image | Medium |  
### Spiral Matrix | Medium |  
### Set Matrix Zeroes | Medium |  
### Non-Cyclical Number | Easy | 
A non-cyclical number is an integer defined by the following algorithm:

Given a positive integer, replace it with the sum of the squares of its digits.
Repeat the above step until the number equals 1, or it loops infinitely in a cycle which does not include 1.
If it stops at 1, then the number is a non-cyclical number.
Given a positive integer n, return true if it is a non-cyclical number, otherwise return false.

Example 1:

Input: n = 100

Output: true
Explanation: 1^2 + 0^2 + 0^2 = 1

Example 2:

Input: n = 101

Output: false
Explanation:
1^2 + 0^2 + 1^2 = 2
2^2 = 4
4^2 = 16
1^2 + 6^2 = 37
3^2 + 7^2 = 58
5^2 + 8^2 = 89
8^2 + 9^2 = 145
1^2 + 4^2 + 5^2 = 42
4^2 + 2^2 = 20
2^2 + 0^2 = 4 (This number has already been seen)

Constraints:

1 <= n <= 1000
1. Hash Set
public class Solution {
    public bool IsHappy(int n) {
        HashSet<int> visit = new HashSet<int>();

        while (!visit.Contains(n)) {
            visit.Add(n);
            n = SumOfSquares(n);
            if (n == 1) {
                return true;
            }
        }
        return false;
    }

    private int SumOfSquares(int n) {
        int output = 0;

        while (n > 0) {
            int digit = n % 10;
            digit = digit * digit;
            output += digit;
            n /= 10;
        }
        return output;
    }
}
2. Fast And Slow Pointers - I
public class Solution {
    public bool IsHappy(int n) {
        int slow = n, fast = sumOfSquares(n);

        while (slow != fast) {
            fast = sumOfSquares(fast);
            fast = sumOfSquares(fast);
            slow = sumOfSquares(slow);
        }

        return fast == 1;
    }

    private int sumOfSquares(int n) {
        int output = 0;
        while (n != 0) {
            output += (n % 10) * (n % 10);
            n /= 10;
        }
        return output;
    }
}
3. Fast And Slow Pointers - II
public class Solution {
    public bool IsHappy(int n) {
        int slow = n, fast = sumOfSquares(n);
        int power = 1, lam = 1;

        while (slow != fast) {
            if (power == lam) {
                slow = fast;
                power *= 2;
                lam = 0;
            }
            lam++;
            fast = sumOfSquares(fast);
        }

        return fast == 1;
    }

    private int sumOfSquares(int n) {
        int output = 0;
        while (n != 0) {
            output += (n % 10) * (n % 10);
            n /= 10;
        }
        return output;
    }
}
### Plus One | Easy |
You are given an integer array digits, where each digits[i] is the ith digit of a large integer. It is ordered from most significant to least significant digit, and it will not contain any leading zero.

Return the digits of the given integer after incrementing it by one.

Example 1:

Input: digits = [1,2,3,4]

Output: [1,2,3,5]
Explanation 1234 + 1 = 1235.

Example 2:

Input: digits = [9,9,9]

Output: [1,0,0,0]
Constraints:

1 <= digits.length <= 100
0 <= digits[i] <= 9
1. Recursion
public class Solution {
    public int[] PlusOne(int[] digits) {
        if (digits.Length == 0)
            return new int[] { 1 };

        if (digits[digits.Length - 1] < 9) {
            digits[digits.Length - 1] += 1;
            return digits;
        } else {
            int[] newDigits = new int[digits.Length - 1];
            Array.Copy(digits, 0, newDigits, 0, digits.Length - 1);
            int[] result = PlusOne(newDigits);
            Array.Resize(ref result, result.Length + 1);
            result[result.Length - 1] = 0;
            return result;
        }
    }
}
2. Iteration
public class Solution {
    public int[] PlusOne(int[] digits) {
        int one = 1;
        int i = 0;
        bool carry = true;

        for (int j = digits.Length - 1; j >= 0; j--) {
            if (carry) {
                if (digits[j] == 9) {
                    digits[j] = 0;
                } else {
                    digits[j]++;
                    carry = false;
                }
            }
        }
        if (carry) {
            int[] result = new int[digits.Length + 1];
            result[0] = 1;
            for (int j = 0; j < digits.Length; j++) {
                result[j + 1] = digits[j];
            }
            return result;
        }
        return digits;
    }
}
3. Iteration (Optimal)
public class Solution {
    public int[] PlusOne(int[] digits) {
        int n = digits.Length;
        for (int i = n - 1; i >= 0; i--) {
            if (digits[i] < 9) {
                digits[i]++;
                return digits;
            }
            digits[i] = 0;
        }
        int[] result = new int[n + 1];
        result[0] = 1;
        return result;
    }
}
### Pow(x, n) | Medium |  
### Multiply Strings | Medium |  
### Detect Squares | Medium |  
### Single Number | Easy |
You are given a non-empty array of integers nums. Every integer appears twice except for one.

Return the integer that appears only once.

You must implement a solution with 
O
(
n
)
O(n) runtime complexity and use only 
O
(
1
)
O(1) extra space.

Example 1:

Input: nums = [3,2,3]

Output: 2
Example 2:

Input: nums = [7,6,6,7,8]

Output: 8
Constraints:

1 <= nums.length <= 10000
-10000 <= nums[i] <= 10000
1. Brute Force
public class Solution {
    public int SingleNumber(int[] nums) {
        for (int i = 0; i < nums.Length; i++) {
            bool flag = true;
            for (int j = 0; j < nums.Length; j++) {
                if (i != j && nums[i] == nums[j]) {
                    flag = false;
                    break;
                }
            }
            if (flag) {
                return nums[i];
            }
        }
        return -1;
    }
}
2. Hash Set
public class Solution {
    public int SingleNumber(int[] nums) {
        var seen = new HashSet<int>();
        foreach (int num in nums) {
            if (seen.Contains(num)) {
                seen.Remove(num);
            } else {
                seen.Add(num);
            }
        }
        foreach (int num in seen) {
            return num; 
        }
        return -1; 
    }
}
3. Sorting
public class Solution {
    public int SingleNumber(int[] nums) {
        Array.Sort(nums);
        int i = 0;
        while (i < nums.Length - 1) {
            if (nums[i] == nums[i + 1]) {
                i += 2;
            } else {
                return nums[i];
            }
        }
        return nums[i];
    }
}
4. Bit Manipulation
public class Solution {
    public int SingleNumber(int[] nums) {
        int res = 0;
        foreach (int num in nums) {
            res ^= num;
        }
        return res;
    }
} 
### Number of 1 Bits | Easy |  
### Counting Bits | Easy |
Given an integer n, count the number of 1's in the binary representation of every number in the range [0, n].

Return an array output where output[i] is the number of 1's in the binary representation of i.

Example 1:

Input: n = 4

Output: [0,1,1,2,1]
Explanation:
0 --> 0
1 --> 1
2 --> 10
3 --> 11
4 --> 100

Constraints:

0 <= n <= 1000
1. Bit Manipulation - I
public class Solution {
    public int[] CountBits(int n) {
        int[] res = new int[n + 1];
        for (int num = 1; num <= n; num++) {
            for (int i = 0; i < 32; i++) {
                if ((num & (1 << i)) != 0) {
                    res[num]++;
                }
            }
        }       
        return res;
    }
}
2. Bit Manipulation - II
public class Solution {
    public int[] CountBits(int n) {
        int[] res = new int[n + 1];
        for (int i = 1; i <= n; i++) {
            int num = i;
            while (num != 0) {
                res[i]++;
                num &= (num - 1);
            }
        }
        return res;
    }
}
3. In-Built Function
public class Solution {
    public int[] CountBits(int n) {
        int[] res = new int[n + 1];
        for (int i = 0; i <= n; i++) {
            res[i] = Convert.ToString(i, 2).Count(c => c == '1');
        }
        return res;
    }
}
4. Bit Manipulation (DP)
public class Solution {
    public int[] CountBits(int n) {
        int[] dp = new int[n + 1];
        int offset = 1;

        for (int i = 1; i <= n; i++) {
            if (offset * 2 == i) {
                offset = i;
            }
            dp[i] = 1 + dp[i - offset];
        }
        return dp;
    }
}
5. Bit Manipulation (Optimal)
public class Solution {
    public int[] CountBits(int n) {
        int[] dp = new int[n + 1];
        for (int i = 1; i <= n; i++) {
            dp[i] = dp[i >> 1] + (i & 1);
        }
        return dp;
    }
}
### Reverse Bits | Easy |
Given a 32-bit unsigned integer n, reverse the bits of the binary representation of n and return the result.

Example 1:

Input: n = 00000000000000000000000000010101

Output:    2818572288 (10101000000000000000000000000000)
Explanation: Reversing 00000000000000000000000000010101, which represents the unsigned integer 21, gives us 10101000000000000000000000000000 which represents the unsigned integer 2818572288.
1. Brute Force
public class Solution {
    public uint ReverseBits(uint n) {
        string binary = "";
        for (int i = 0; i < 32; i++) {
            if ((n & (1 << i)) != 0) {
                binary += "1";
            } else {
                binary += "0";
            }
        }
        
        uint res = 0;
        for (int i = 0; i < 32; i++) {
            if (binary[31 - i] == '1') { 
                res |= (1u << i);
            }
        }
        
        return res;
    }
}
2. Bit Manipulation
public class Solution {
    public uint ReverseBits(uint n) {
        uint res = 0;
        for (int i = 0; i < 32; i++) {
            uint bit = (n >> i) & 1;
            res += (bit << (31 - i));
        }
        return res;
    }
}
3. Bit Manipulation (Optimal)
public class Solution {
    public uint ReverseBits(uint n) {
        uint ret = n;
        ret = (ret >> 16) | (ret << 16);
        ret = ((ret & 0xff00ff00) >> 8) | ((ret & 0x00ff00ff) << 8);
        ret = ((ret & 0xf0f0f0f0) >> 4) | ((ret & 0x0f0f0f0f) << 4);
        ret = ((ret & 0xcccccccc) >> 2) | ((ret & 0x33333333) << 2);
        ret = ((ret & 0xaaaaaaaa) >> 1) | ((ret & 0x55555555) << 1);
        return ret;
    }
}
### Missing Number | Easy |
Given an array nums containing n integers in the range [0, n] without any duplicates, return the single number in the range that is missing from nums.

Follow-up: Could you implement a solution using only O(1) extra space complexity and O(n) runtime complexity?

Example 1:

Input: nums = [1,2,3]

Output: 0
Explanation: Since there are 3 numbers, the range is [0,3]. The missing number is 0 since it does not appear in nums.

Example 2:

Input: nums = [0,2]

Output: 1
Constraints:

1 <= nums.length <= 1000
1. Sorting
public class Solution {
    public int MissingNumber(int[] nums) {
        int n = nums.Length;
        Array.Sort(nums);
        for (int i = 0; i < n; i++) {
            if (nums[i] != i) {
                return i;
            }
        }
        return n;
    }
}
2. Hash Set
public class Solution {
    public int MissingNumber(int[] nums) {
        HashSet<int> numSet = new HashSet<int>(nums);
        int n = nums.Length;
        for (int i = 0; i <= n; i++) {
            if (!numSet.Contains(i)) {
                return i;
            }
        }
        return -1;
    }
}
3. Bitwise XOR
public class Solution {
    public int MissingNumber(int[] nums) {
        int n = nums.Length;
        int xorr = n;  
        for (int i = 0; i < n; i++) {
            xorr ^= i ^ nums[i];
        }
        return xorr;
    }
}
4. Math
public class Solution {
    public int MissingNumber(int[] nums) {
        int res = nums.Length;

        for (int i = 0; i < nums.Length; i++) {
            res += i - nums[i];
        }
        return res;
    }
}  
### Sum of Two Integers | Medium |  
### Reverse Integer | Medium |
