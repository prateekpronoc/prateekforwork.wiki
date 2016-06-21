Welcome to the prateekforwork wiki!

After initial Setup.

Replace the following code with the code suggested, in the file **server.js** inside gulp folder

`
browserSync.instance = browserSync.init({
        startPath: '/',
        server: server,
        browser: browser
    });

`


Suggested Code

`
browserSync.instance = browserSync.init({
        startPath: '/',
        server: server,
        browser: browser,
        open: false "this option will stop automatically open of URL in default brower"
    });

`
