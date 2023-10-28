This document assumes you are using VS Code as IDE.

**VS Code**  
Install the PHP Debug extension.

**Vagrant**  
Issue the following commands to enable XDebug:

```
vagrant ssh
sudo phpenmod xdebug
sudo service php8.1-fpm restart
```

