# Libraries - Free, BSD, MIT, Apache,etc. - excerpt from Understanding AJAX, Joshua Eichorn

# Front End Scripting
License: Free
[AJAX Toolbox](http://ajaxtoolbox.com/request/) - AJAX Toolbox is a comrprehensice XMLHttpRequest wrapper. It features progress monitoring, request grouping, and AJAX form submission. The project is well documented and includes source code and examples. The main drawback is the nonstandard license.


License: BSD
[Bajax](https://developer.berlios.de/projects/bajax/) - Bajax is a small AJAX library with support for asynchfonous reqquests. Automatic URL encoding  of parameters is supported, but building  the argument list fron a form is not. The API is set up to be used a  simple entry point to a URL-ecoded RPC system and easily include new HTML content.


License:BSD or Academic Free
[Dojo Toolkit](www.dojotoolkit.org) - Dojo is a complete framework for bulding JS applications. It includes support for managing events and AJAX comm. and for building widgets using templates. Dojo ships with a wide variety of widgets - from application style menus to Google Map's integration. Dojo is focused on building rich applications and provides a rich set of features for doing so. It's not the sort of library you want to drop in just for AJAX support, but if you want to build applications with JS as a primary development lang., it's a good choice. AJAX includes RPC style calls through JSON support. It also supports AJAX form submission and a document oriented JS API.


License: BSD Compatible
[libXmlRequest](www.whitefrost.com/reference/2005/09/09/libXmlRequest.html) - libXmlRequest is an AJAX comm. library with an XML focus. It supports asynchronous and synchronous operation, including support for cached GET requests. The XNL support includes an XPath and an XSL wrapper that works in Firefox and IE. Other browsers are supported for basic comm., but the XML features won't work.

License: MIT or Academic Free
[MochiKit](http://mochikit.com/) - MochiKit is a complete JS library that is designed to be a  base for building rich Web applications. Features include visual effects, drag-and -drop support , JOSN serialization and safe evauluation, string and date formatting, event management, and number of other dev. tools. AJAX comm. supportis documented at the API level, but there is little high level documentation exploaining how it all fits together. Althoufh MockKit is a large library, it takes strides to be well name spaced so that it can be used with other libraries.


License: Apache 2.0
[Rico](http://openrico.org/) - Rico is an AJAX and general DHTML library that provides many effects and tools that are useful in AJAX applications. Rico includes cinematic effects, drag and drop support, and widgets called behaviors. Like scriptaculous, Rico builds on the prototype library and is compareable in scope wto scriptaculous. Rico is known for its high quality widgets, such as its accordion and datagrid widgets. Basic AJAX comm. support is provided by singleton comm. manager.


License: MIT

[Simple AJAX Code-Kit (SACK)](http://twilightuniverse.com/projects/sack/) - SACK is a simple Javascript library that provides AJAX comm. support. Its focus is on ease of use and simplicity. Requests are made by creating a single object, which contains support for URL encoding data. There is no direct support for RPC or JSON, buth the library is simple enough that it would be easy to extend. Support for managing errors is minimal but loading notification is provided by adding event-handling functions.


License: LGPL
[ThyAPI](http://sourceforge.net/projects/thyapi/) - ThyAPI is a framework for creating rich applications. It needs a server component but will work with any server-side language that supports XML-RPC. (Currently only a PHP back end exists) The API is similiar to client GUI frame-works, such as Java's Swing, and includes a number of widgets, including a rich text editor, a calendar, dialog boxes, and windows. ThyAPI also supports drag and drop support, animations, and sound playback. (Uses Flash plug-in)


License: LGPL
[Qooxdoo](http://qooxdoo.org/) - Qooxdoo is a rich application framework with a focus on AJAX powered widgets. It has a large set of core features, includidng broser detection, event management, drag and drop suport, a cookie API, and AJAX comm. The focus of the project is on API layout and widgets; the API layout procides an experience similar to using standard graphical APIs, such as Swing in Java. Widgets include menus, toolbars, combo boxes, and windows. Qooxdoo is extremely large, so it won't be a good choice for mixing and matching with other colutions. 


License: CC
[XHConn](http://xkr.us/code/javascript/XHConn/) - XHConn is an extremely lightweight wrapper that provides cross-browser XMLHttpRequest support. It's a good choice if you dont want to bother with cross browser support but want to take care of the rest of the details yourself. The implementation is simple enough that you eeasily make your version using Chapter 1.


License: BSD
[Yahoo! UI](http://developer.yahoo.com/yui/) - The Yahoo! UI Library is a large JS API that provides support for all aspects of rich application dev. It includes event management, drag and drop suport, visual effects, animation, and AJAX communications. It also includes a number of widgets; these include an AutoComplete search widget and a calendar widget. The AJAX API is document based on a single asynchronous request method. AJAX form submission is supported, and an object-ooriented API for managing connections and erros is provided. The libarry includes excellent documentation; it also includes a design patterns library that shows how to combine the various widgets and effects.

# Dynamic Websites

License: BSD
[Accesskey Underlining Library (AUL)](www.gerv.net/software/aul/) - AUL is a JS library that, when included, adds additional behaviors to your HTML page based on existing accesskey attributes. It works by taking HTML elements that have accesskey attributes and adding underlines under the matching characters within the label. For expample, a button defined as button accesskey, etc. would be displayed with an underline undeth the b. This allows yout to esliy match accesskey display standards without filing your HTML with extra markup.


License: BSD
[Behaviour](http://bennolan.com/behaviour/) - Behaviour is a small library that is used to attach JS events to an HTML page without adding aaddl markup. Thiss is  accomplished by using CSS selectors, which aplly JS to matching HTML elements. Such a mathcing systme is useful for keeping markup clean , and it helps make your JS more reusable. The library is bundled with HTML_AJAX, and its usage is explained in Chapter 9.


License: LGPL
[cssQuery()](http://dean.edwards.name/my/cssQuery/) - cssQuery()is a cross browser JS function that allos youto query the DOM using CSS selectors. It includes support for CSS1 and CSS2 selectors and for parts of CSS3. Its useful for creating your own behaviors, such as functionality, and for trying out new CSS3 selectors that are not yet supported in all browsers. 

License: LGPL
[Dean Edwards IE7](gttp://dean.edwards.name/IE7/) - Dean Edwards IE7 is a browser compatability library that uses JS to extend IE 5 and 6, gving these browsers support for newer CSS standards. It also fixes various layout bugs and contain a fix for transparent PNGS. It works quite well and can be ana easy addition for a site that is trageted toward a standards complieant browser that later needs to be made to wirk in IE. On large and complex sites, IE7 cna add some attional Load times anc can cause page relows after the intitial layout is done. However, if you use IE& enough to understand its drawbacks, it can be a useful tool for suporting IE6.


License: Free
[DOM-Drag](www.youngpup.net/2001/domdrag/) - DOM Drag is an extremely lightweight 4kb library that makes DOM elements draggable. It includes support for making part of the element the dragging handle and for limiting the ara to which the graggable element can be dragged. It doesnt support drop targets or ghosting, as is the cas with sarissa or scriptaculous, but it is much smaller.


License: GPL/LGPL/MPL
[Javascript Shell](www.squarefree.com/shell/) - JS shell is a command-line intereface for JS and DOM that allows you to interactively write JS code. Accesible as a stand alone toool or from a bookmarket, it is useful as a debugging and developement tool and includes tab completion of function names. It also includes extra functions for interacting with the DOM.


License: CC
[Lightbox](www.huddletogether.com/projects/lightbox/) - This is an unobtrucive JS library that makes it easy to overlay images on the current page. It is used on many sites to show the larger images of thumbnamils within articles. Tho use it, you simply need to include the library and add rel light light attributes to an a href link that lingsks to the image you want to overlay.


License: MIT
[Moo.fx](http://moofx.mad4milk.net/) - Moo.fx is a lightweight library for providing JS visual effects. Rather than bundle effects in the manner that scriptaculous does, Moo.fxsprovides tools to animate with width, height and opacity of elements. This foscus allows for 6kb of file size for basic operatiosn. An extension package procides a number of additional features including an accordion widget, support for combination effects, memory of last effect position through cookiet storage, and text resizing. this doulbles the size of the library but adds its features in only a graction of the size of other libraries.


License: GPL
[Nifty Corners Cube](www.html.it/articoli/niftycube/index.html) - WIth Nifty Corners Cube, you can add rounded corners to HTMl elements in a cross browser manner, without adding additional images or HTML markup to your pages. The library rounds the elements by calling a single JS function and providing CSS selectors for the elelments you want rounded. Nifty Concers Cube also provides parameters for controlling transparent display, rounding sizes, creating buttons to make fake columns.


License: Artistic
[overLIB](www.bosrup.com/web/overlib/) - overLIB is a large, geature-filled library for producing ToolTips. It can be used for anything form standard Tool Tips to pop up message boxes. A plug-in in API is provided, and plug ins are avialable for tasks such as moving  the pop up message box while scroling the page or adding drop shadows to the pop-up message box itself, over LIB contains a huge number of features, making it suitable for many tasks, but it can be overkill if you are adding just a few ToolTips to a asite.


License: MIT
[Sorttable](http://kryogenix.org/code/browser/sorttable/) - Sorttable is an unobtrusice JS library that makes a table's columns sortable without server interactions. Sorting is enabled by giving  the table a class of "sortable". Sorting is allowed on one column per table and works in ascending or descending mode.


License: MIT Compatible
[Tooltip.js](http://tooltip.crtx.org/) - Tooltip.js is an unobtrusive behavior-style library built on top of scriptaculous that adds simple ToolTips to Web sites. ToolTips can be added by using specially named CSS classes or by ising a simple JS API. Tooltip.js has fewer features than overLIB, but is much smaller isf you already using scriptaculous. However, if you're pulling in scriptaculous just for ToolTIPS, then it's the same size.


License: LGPL
[WZ_jsgraphics](www.walterzorn.com/jsgraphics/jsgraphics_e.htm) - WZ_jsgraphics adds a vector graphics drwaing implementation in pure JS. It supports multiple browsers and allows for drawing, including lines, boxes, ploygons, and ellipses. Arbitrary positioning of images and text is also supported. The library includes a mode to make the drawings printable and workds by building the lines out of DIV elements. Thus it will have some performance limitaitons, but it works fas enough for many tasks.


License: LGPL
[WZ_dragdrop](www.walterzorn.com/dragdrop/dragdrop_e.htm) - WZ-dradrop is a DHTML drag and drop library; it offers highly functional drag and drop support and an addl DMTL API. With this API you can make elements resizable, clonde nodes, and perform basic animation. The only missing functionality is built in support for drop targets, which is useful for tasks such as sorting or ordering.

# Server Side Scripting

License:Apache
[PHP - AjaxAC](http://ajax.zervaas.com.au/) - AjaxAC is a widget based AJAX library in which minimal JS is written. New widgets are written as PHP classes, and they use an eventAPI for attaching AJAX actions to normal JS events. Small amounts of glue JS are included inside the PHP class, whcih can make for a complex dev. process. On the client, a mix of custom, handwritten JS and framework-generated JS is used to implement applications.


License: LGPL
[PHP - HTML_AJAX](http://pear.php.net/package/HTML_AJAX/) - HTML_AJAX provides a stand alone JS and PHP API fo AJAX requests. Its part of the PHP PEAR library project. PHP integration includes exposing PHP classes through proxy JS objects and helper functions for JS generation. RPC comm. takes place using JOSON, ahtough other formats are supported through a pluggable architecture. Easy AJAX form submission and the generation of JS from AJAX requests are also supported. The library is covered in detail in Chapter 9.


License: LGPL
[PHP - PAJAJ](http://pajaj.sourceforge.net/) - PAJAJ is an object oriented, event driven AJAX libarry for PHP5. you can develop applications by using the PAJAJ HTML generation tools to build your HTML and to attach events on the server side; you can also use a JS API to bind events to already exisint HTML pages. PHP classes exposed to JS by creating a PHP page for each class extented the "base ajax server" class. This requirement of extending a base class can be troublesome for some frameworks that already contain base clases. JSON is used for all communication between JS and PHP.


License: LGPL
[PHP - TinyAjax](www.metz.se/tinyajax/) - Tiny Ajax is a PHP% solution that provides a simple API that is similar to SAJAX. It works by exporting individual PHP functions to JS and generating JS from a set of PHP helper methods. These helper methods include functions for grabbing the values from an HTML form and setting the inner HTML of DOM elements. Basic TinyAJAX applications can be written without writing any JS code.


License: LGPL
[PHP - Xajax](www.xajaxproject.org) - Xajax works by exporting PHP classes that return AJAX action objects from each call. These return actions can update the attributes of any DOM element and new custom JS to the application. This functionality is similar to HTML_AJAX_Action (Chapter() and is designed to allow you to implement  AJAX almost completely form the servier side. Data serailaixation is handeled using a custom XML format.


License: PHP
[PHP - XOAD](http://wiki.xoad.org/index.php?title=Wiki_Home) - XOAD provides RPCstyle AJAX by exporting PHP classes to JS. It includes a number of helper classes for generating the needed JS during this process. JSON is used for comm. between the client and server. XOAD also includes a number of addl features, including action based returns (chapter 9) and custom event model. The event model is desined to allow you to fire an event on one client and catch it on another. This makes it easy to write chat applications.


License: Apache 2.0
[Java - AjaxTags](http://ajaxtags.sourceforge.net) - AjacTags is a set of JSP tags designed to make it easy to add AJAX to Java JSP sites. Each tag implements a specific widget. These tags include support for an auto complete text box, pop up balloons, multistep select boxes, tabbed panels, and area displays. Tags are also offered for making HTML content replacement. Prototype, scriptaculous, and OverLIB are used on the client side. XML is used for comm betrwwen the client and the server.


License: Apache
[Java - Direct Web Remoting](http://getahead.ltd.uk/dwr/overview/dwr) - DWR offers an easy way to export Java classes and make them accessible from JS applications. DWR does this by generating JS proxy classes that match the Hava ones. This operation works much like HTML_AJAX's RPC mechanism (chapter 9). The Java classes can be configured using XML or annotations. A number of utility JS functions are included to make standard DOM manipulation tasks easier.


License: Apache and Free
[Java - Googe Web Toolkit](http://code.google.com/webtoolkit/) - Google Web Toolkit allows Java developers to make AJAX applications without writing JS. The heart of the toolkit is a special compiler that translates the Java application into JS and HTML. The toolkit includes a UI libarry with a large number of widgets, including standard HTML form elements of the application. A custom event model based on a listener pattern is provided, as is an API for managing sytle sheets. RPC support is provided using code generation to hide the hard work, and data serialization is provided for most basic Jaca tupes. The toolkit also incudes back-button management and debugging tools.


License: GPL and Commercial
[Java - ZK](http://zkl.sourceforge.net/) - ZK is a componenet and widget based AJAX library. It allows yout o build AJAX applications without writing JS. Its widgets are geared toward building complete application; thus it would be hard from a style and usabuilty perspective to integrate it into exisitn Web sites. (This isnt unique to ZK; many widget-baksed toolits have a similary problem.) ZK has a large set of widgets, from standard HTML form elements to trrees and modal dialog boxes. ZK applications are developed using a custom ZUML markup lang. (sim to Moxillas XUL ) with embedded Java.


License: Public Domain
[C#/.NET - Ajax.NET](www.ajaxpro.info/default.aspx) - Ajax.NET provides AjaX support for ASP.NET 2.0 applications. It includes contraol for AJAX versions of standard HTML elements and allows you to create your own custom controls. It includes the ability to expose .NET classes to JS, handling type mappling automatically. This mapping is implemented using JSON.


License: Public Domain
[C#/.NET - Anthem.NET](http://anthem-dot-net.sourceforge.net/) - Anthem.NET provides AJAX support to ASP.NET 1.1 and 2.0 Like most .NET libraries, it provides indirect AJAX, where protions of your templates are rewritten by the library to make AJAX calls. It works by mappling the standard ASP.NET control model into an AJAX environment. This includes full support for view state and servier side events.


License: Free
[C#/.NET - Atlas](http://atlas.asp.net/) - Atlas in MS AJAX toolkit that procides tight integration with ASP.NET 2.0 and Visual Studio. The toolkit is designed so that .NET developers can add AJAX to their applications by using widgets and indirect AJAX and without editing code. In indirect AJAX, the Atlas code takes current ASP.NET templates and rewrites their links and form actions, making them post to the server using AJAX calls. The toolkit also includes visual effects, drag and drop support, automatic user profiles, data binding widgets, and support for Windows Live widgets.

License: LGPL
[C#/.NET - MagicAJAX.NET](http://www.magicajax.net/) - MagicAJAX.NET focuses on providing AJAX support without your needing to write JS code. You can do this by adding an AJAX control to your pages and then rewriting current controls. MajicAJAX.NET also has some support for writing JS from >NET  (Including helper methods). Comm. with the server is done with URL encoded POsts to the server. In such situations, the server returns JS code.



License: GPL and LGPL
[PERL CPAINT](http://cpaint.booleansystems.com/) - CPAINT is an AJAX library that is focused on communications and supports XML and text-return types. The JS API supports RPC calls and can be used in asynchonous or sycnhronous mode. Results are encapsulated ina a CPAINT result object and can be generated automatically using a proxy API.


License: Apache
[Python - Rialto](rialto.application-servers.com/wiki/) - Rialto is a JS widget library with support for a number of different server languages thorugh pluggable back ends. The widgets include drag and drop , tree view, popup, calendar, and forms. The pages are created using an object oreiented  API in JS, and page development can be done using pure JS or a server API. Server specific code includes an objected oriented API for creating widgets as well as an API for dealing with AJAX requests. Java JSP suport is the most mature, but others are in early development.
