# How to enable HTTPS for the connection
**It is highly recommended to use HTTPS to protect your connection!**

## Let's Encrypt or similar (recommended)
1. Generate a certificate and key for your domain. You can use Google/YouTube if you don't know how. There are tons of tutorials out there. It is not difficult.
2. Import the **key** and **certificate** file via the web interface or the apps
3. Enable HTTPS in the settings and restart the server / reload the plugin
4. Access the web interface over **https://\<your domain\>:\<your port\>** or add a new server to the apps and use **https://\<your domain\>:\<your port\>** as the server address

## Self-signed certificate
If you using an IP address or don't want to use Let's Encrypt you can use a self-signed certificate. 
1. Login via the web interface or the apps and choose "Generate certificate" in the settings
2. Put in your domain or IP address that you are using to access the web interface or you put in in the apps
3. The plugin will generate a certificate for you and provide a file called "rootCA.cer" in the "plugins/ServerCtrl" folder
4. You need to install this certificate on all devices that will access the web interface of the plugin. For Windows have a look at this Video: https://thomas-leister.de/en/how-to-import-ca-root-certificate/#system
