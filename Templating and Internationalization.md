# Templating and Internationalization

- status: incomplete
- version: 0.9.x

## Overview

nodeGame serves all the static files for the browser from the
`public/` folder of a a game directory. 

However, it is possible to dynamically create HTML pages by adding
 inside the `views/` folder.

The `views/` folder is further divided in two sub-folders:
`templates/`, and `/contexts/`.

The `templates/` folder contains [Jade](http://jade-lang.com/) files
to format HTML elements. Templates support dynamic code, and allow to
reuse and extends components across pages.  For instructions how to
format Jade templates refer to the Jade
[language reference](http://jade-lang.com/reference/).

The `/contexts/` contains JavaScript files exporting the local context
for a template files, that is the variables that will be used to
fill-in the content of the templates.

Moreover, it is possible to dynamically alter the local context of
each template upon request of every new page by specifying a callback handler.

## Templating rules

When a client requests a page at the address
`http://myserver/mygame/mypage.html` the following operations are
performed:

1. First, the page is looked up inside the `public/` folder, and if
found it is served immediately.

2. If not found, the page is looked up inside the `views/templates/`
folder.

3. If found, the related context files will be located in
`views/contexts/`. If found, the context will be applied to build the
template.

4. The template is rendered and sent to the client.

5. If no template was found, a 404 Page Not Found code is sent to the
client.

## Internationalization

Templates permits to achieve internationalize games easily. 

To do so, just create sub-directories inside the `views/contexts/`
folder, for example `views/contexts/en/`, and
`views/contexts/de/`. 

When the address `http://myserver/mygame/LANG/mypage.html` is
requested, the template `views/templates/mypage.jade` will be rendered
using the context `views/templates/LANG/mypage.js`.

TODO: Explain languageInfo. languageSelector, context files export,
and context handlers.



