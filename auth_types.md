$cfg['Servers'][$i]['auth_type']
Type:	string
Default value:	'cookie'
Use of configuration, cookie, signon or HTTP authentication on this server.

'Config' ( ) authentication is the old way: the username and password are stored in .$auth_type = 'config'config.inc.php
The 'cookie' authentication mode ( ) allows you to log in as any valid MySQL user with the help of cookies.$auth_type = 'cookie'
The 'http' authentication mode allows you to log in as any valid MySQL user using HTTP-Auth.
The 'signon' ( ) authentication mode allows you to log in using prepared PHP session data or via a supplied PHP script.$auth_type = 'signon'