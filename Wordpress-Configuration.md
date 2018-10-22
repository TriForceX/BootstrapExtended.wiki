# Main configure
Before using this project, you need edit 3 main files:

- **wp-config.php**

  Go to **MySQL settings** and change the `$database` data _(name, user, password and host)_ with your own for _localhost_, _custom domain_, or _production_. Next go to **Authentication Unique Keys and Salts** and generate your own keys in https://api.wordpress.org/secret-key/1.1/salt and replace the existing ones below.

- **.htaccess**

  Go to **Rewrite for localhost and production enviroments** and edit the folder route with your own in the _Localhost_ section `RewriteRule . /websitebase/wordpress/index.php [L]`. If in in _Production_ you will have the website in the root folder keep it as `RewriteRule . /index.php [L]`.

- **wp-bd/websitebase.sql**

  Do a "Search & Replace" and change all `admin@gznetwork.com` with your own, for the administration account e-mail. Next change all `support@gznetwork.com` with another e-mail for the website e-mail. Note: Is recommended to create this database in `utf8mb4_unicode_ci`.

Finally you can create th

# Login & connect
To log in on Wordpress you can access through the normal login url, for example: http://localhost/websitebase/wordpress/admin using the next credentials:
<table>
<tbody>
<tr>
<th>User</th>
<th>Password</th>
</tr>
<tr>
<td>admin</td>
<td>websitebase</td>
</tr>
</tbody>
</table>