## General Work Flow  (createSnippet)

Create snippet takes the custom user preferences and merges them with handlebar templates (hbs) and less templates to generate final html and css files.   (compileHBS/ compileLESS)

These html, css, and the template js files are then converted into strings and stored in the database on chat a new chat entity. (chat.save)

A snippet template is then compiled, replacing the word #BANANA with the chat entity id.  This snippet can then be pasted into a webpage to call our database and download the previously referenced html/css/js files as strings. 

The snippet is uglified, so that it will take up less space and be harder to read, then returned to the backend to be displayed to the user.

### Main function

function createSnippet(req,res){}

### Worker functions for createSnippet

function compileHBS(data,hbs){}

function compileLESS(data,less){}

function loadHBS(filename){}

function loadLESS(resolve,reject){}

function loadDefaultLessVariables(resolve,reject){}

function loadDefaultBaseLess(resolve,reject){}

function loadJS(resolve,reject){}

function loadSnippet(resolve,reject){}