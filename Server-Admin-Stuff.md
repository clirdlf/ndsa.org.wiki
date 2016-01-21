## Domain Name

The domain [ndsa.org](http://ndsa.org) uses a redirect to point to [ndsa.diglib.org](http://ndsa.diglib.org). This is currently set on the server to use a [301 redirect](https://support.google.com/webmasters/answer/93633) in a an `.htaccess` file. To update the location, log on to the server and edit the file in vim. 

```
$ cd path/to/html_root
$ vim .htaccess
```

From there, type `3wDA` and the new url. Then, `ESC` and `:x`. 

The top line should read something like this:

```
Redirect 301 / http://ndsa.diglib.org
```