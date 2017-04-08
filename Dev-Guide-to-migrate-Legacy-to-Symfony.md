# Introduction
The OpenCATS legacy code is stored in the root of the OpenCATS project, while the code of OpenCATS Symfony it's on the src/ folder. 

The legacy application was intended to be light and conceptually to understand. It separated the code in three main areas:
* **Modules:** A module consists of the user interface logic and one or more “templates” to render the HTML page. Some of the modules in OpenCATS are Home, Candidates, Contacts, Calendar, etc.
* **Library components:** Library components are PHP objects which encapsulate lower-level functionality, such as interfacing with a database, parsing addresses, sending e-mail, etc. For each module, there is a roughly corresponding library component but not all libraries directly correspond to a module.
* **Templates:** HTML/CSS/js code with some light logic. 

## OpenCATS Legacy Request Flow
Most of OpenCATS request went through index.php and ajax.php files which acted as “router” or delegator to the modules.

1. A page request is sent to index.php or ajax.php file
1. index.php parses the URL and sends the request to the corresponding module (specified by m= in the URL) for further processing
1. A module parses the “action” (specified by a= in the URL) and invokes the corresponding method within the module.
1. The method processes the request, often using library components
1. The function displays a template file, if necessary, and fills in the appropriate data and renders the HTML page

## OpenCATS Legacy URLs
OpenCATS Legacy URLs were designed to be intuitive and easy to use for developers. E.g. HTTP://OpenCATS.org/index.php?m=clients&a=show&clientID=239 means:

m = clients
a = show
clientID = 329

Translation: index.php sends the URL to the “clients” module. The clients module processes the action “show” for clientID 329. We want to display details of client 239.

# Decisions
In order to simplify deployment and installation, the default mode for running OpenCATS will be docker (on all platform). 

# Migration challenges
90% of the time is spent on updating test code. 
What's causing the issue? Mainly selenium and the PHP frameworks being used do not play well nor work reliable with:
* code that's using blocking javascript alert and confirm functions
* code that's using iframes

# How Legacy OpenCATS and Symfony OpenCATS work together?

# How to migrate code from legacy folders to OpenCATS



