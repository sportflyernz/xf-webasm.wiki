Welcome to the xf-webasm wiki!

This wiki will be used to describe lots of things and thinking's.  A lot will change, hopefully always to the best.

# Background:

I am professional software developer and started getting interested in building distributed applications using xforms and xhtml/css.  This was at a time when the dominant browser was Internet Explorer.  As part of a commercial contract we developed a hosted application for a client that was based on Microsoft Silverlight that did all of the data prep using the ActiveX Silverlight container and then used XML-RPC (SOAP 1.2) to talk to our servers.

Then of course Microsoft did not get what they wanted and all was lost in the Silverlight space.  The best solution for us was to move our client code into an xform based application.  There were a number of embrionic solutions at the time but the most capable solution was Firefox with the XForms 1.1 extension.  It actually worked, and unlike the IE HTML engine and associated hacks was great to develop with.

I decided at the time to develop our clients applications using Firefox on the basis of get the job done properly first, then figure out how to make it work in the Corporate world's IE environment.

The result of this was an open source project that was an ActiveX wrapper around the Mozilla rendering engine.  It is still there from 2013 at [MozzIE](https://sourceforge.net/projects/mozzie/).  Required building Firefox and that became a real nightmare when they lost interest in XForms 1.1 and moved to their rapid deployment CI/CD model.

So that meant we had no viable solution to XForms for the new XHTML 5 browsers based on WebKit (Chrome etc) as they don't support a plugin style.  Fortunately Alain had produced the [XSLT XForms](https://www.agencexml.com/xsltforms) engine.  We integrated that into our back-end web server and our product was alive again.  We now have hundreds of users for this technology.

# Rationale for this project:

Once again this is commercially driven.  While it works some of our forms are very large with many instances and models and are highly interactive.  The XSLTForms design is great, but the processing engine based on Javascript is well tardy at best.  Not that there is anything incorrect about it, its just the usual scale issue.  Javascript may do a lot but when you are evaluating a million MIP's on 20-30 models being only 50% of the speed of a C++ implementation is really significant.

So that's the goal.  Replace the JS parts of XSLTForms with a WebAssembly implementation written in C++.  It will use the Apache Xerces-C and Xalan-C as the core xform model.

All of the graphics and display bindings of XSLTForms will stay the same (We have written lots of extensions for custom controls).

# Very high level project plan:

## Stage 1 - collect the bits.

This is basically done, I have forked the basline xforms code at [My Mozilla Page](https://github.com/sportflyernz/mozilla-cvs-history.git) and have put the relative files into the project under the src directory.

There are git externals to the xalan and xerces projects.

## Stage 2 - what's missing.

Since the extension code is very well written by Alan at the time and I did some bug work on it, I have a reasonable idea of what will be missing.  Basically all of the DOM and event system, string management, memory management and general utilities.  Not really a lot !

## Stage 3 - Refactoring

A large part of the complexity to the XForms implementation has been the support of Javascript! seems weird as this is going to support it again.  There is a mozilla IDL compiler that generates the automation stubs that allow the gecko engine to access the extension from Javascript.  Basically what the webasm is going to do but I have to refactor this to use emscripten.

So this is where Gemini is my friend.  I have been testing taking an IDL definition, and some very detailed instruction to convert the IDL files into pure virtual base classes that will replace the very complex interface.  There are probably 200 interfaces to be done and all of them need to be done manually.  But hey Gemini does 90% of the work!

## Stage 4 - Initial build and hit-list development.

Hopefully this won't take too long, but it is the most tedious path.  We are trying to get the core deliverables running - MIP Engine, Event Engine, Submission Engine, XPath engine

## Stage 5 - Test cases

Need to figure out a suitable test runner etc.  Will likely be CPP unit as I  have a lot of other work using that engine.  Our test cases will be from the xforms 1.1 compliance sheet (at least the tests that are relevant).

I will need to do some work on how we test the exposed webasm api to XSLT forms.  But that will come.

## Stage 6 - XSLT forms

This will mean taking the 1.x version we have from Alain with our bug fixes and enhancements and replace the engine stuff.  Does have the possibility of ending up with an orphan I guess but the fixes we have make it that way in any case.

# Conclusion.

Well that is my goal for this project.  To breath life back into a lost code base and turbo charge the XSLTForms project with the best possible performing XForms engine I can achieve.

## Want to Help?

Absolutely welcome your input, particularly useful if you worked on the original XForms implementation inside Mozilla, but there is lots to do in the carefull refactoring of XSLTForms as well, documentation, testing, bug fixing, polishing code, insightfull tips.  All welcome