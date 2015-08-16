Here is the local `.htaccess` file I used.

```
Options +ExecCGI
AddHandler cgi-script .cgi
RewriteEngine On
RewriteBase   /~andy/thermopolis/
RewriteRule ^$ welcome.cgi [L,NC]
````
