When you use [two factor auth](https://github.com/nextcloud/twofactor_totp), you will notice that you will get an 401 from the server. 

This is solved very easily.
To to personal settings, then find `App passwords` (as shown below).
![](http://i.imgur.com/lAuRPj4.png)

Create a new app password, eg `passman-extension` and click on `Create new app password`
Nextcloud will show the username and a new password.

You have to use this password in the extension.