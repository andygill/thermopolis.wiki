Here is how we setup things on the deployment build.

File layout

````
 /var/www/thermopolis/https/
  |- thermopolis-debug.cgi <-- the unauthenticated  version
  |- home/
     |- thermpolis-debug.cgi
````

http is redirected into https, and you need authentication to see inside home/.



