# Requirements:
* Node.js (version 4 or higher)
* Bower v1.7.9

## How To:
1. Install [Node.js](https://nodejs.org/en/): https://nodejs.org/en/download/package-manager/
2. <code>npm install -g bower</code>
3. <code>cd $PROJECT_ROOT/rest_service/src/main/resources/static/</code>
4. <code>bower install</code>

### Bower Dependencies 
(These are resolved by bower)
<code>

    "angular": "~1.4.0",
    "angular-route": "~1.4.0",
    "jquery": "1.9.1 - 2",
    "bootstrap": "~3.3.0",
    "leaflet": "^0.7.7",
    "ui-leaflet": "^1.0.0",
    "angular-ui-layout": "^1.4.2"

</code>

### local execution 
- needed to prevent SOP error, see [stackoverflow](http://stackoverflow.com/questions/6653825/error-access-to-restricted-uri-denied)
- solved by using a local http server like mentioned here: [stackoverflow answer](http://stackoverflow.com/a/14540048/2332210)
 - `python -m SimpleHTTPServer`