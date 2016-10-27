After [installing](Server-Installation) Voxel Globe, start the VoxelGlobe server by

```
./just start
```

Once all the services have started, open a web browser to `https://localhost/`. Unless you have added a custom [signed certificate](Lets-Encrypt), you should see a warning message from your web browser.

[[images/untrusted.png]]

This is a normal warning for the unsigned certificate used. Click “Advanced" and scroll down and click the “Add Exception…” button, check “Permanently store this exception,” if you can, and then “Confirm Security Exception”.

The link https://localhost/ will automatically route you to a login page. All content on VoxelGlobe is SSL encrypted and password protected, including your session information and images.

[[images/login.png]]

The default username and password are `vip`. (See [here](Change-Django-Password) change the username and password)

Upon logging in, you should see the main page similar to:

[[images/main_page.png]]