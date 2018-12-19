# Main setup
This WordPress setup has been modified to work on **Localhost** and **Production** enviroments, so this package includes modified versions of:

- wp-config-sample.php
- wp-admin/setup-config.php
- .htaccess-sample _(new)_

The default theme installed is:
- WebsiteBase

And added:
- Admin Panel CSS & JS injections
- Admin Menu Editor (Plugin)
- Advanced Custom Fields (Plugin)
- Classic Editor (Plugin)
- Custom Post Type UI (Plugin)
- Enhaced Context Help (Plugin)
- Gutenberg Editor (Plugin)
- Loco Translate (Plugin)
- Login reCaptcha (Plugin)
- Mail SMTP (Plugin)
- Migrate DB (Plugin)
- Resize Image After Upload (Plugin)
- Simple Custom Post Order (Plugin)
- Simple History (Plugin)
- TinyMCE (Plugin)
- User Role Editor (Plugin)

  Go to **Rewrite for localhost and production enviroments** and edit the folder route with your own in the _Localhost_ section `RewriteRule . /websitebase/wordpress/index.php [L]`. If in in _Production_ you will have the website in the root folder keep it as `RewriteRule . /index.php [L]`.

# Login & connect
To log in on Wordpress you can access through the normal login url, for example: http://localhost/websitebase/wordpress/wp-admin using the next credentials:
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