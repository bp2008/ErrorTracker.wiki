## Deprecation warning

This wiki page is deprecated and will no longer be updated, as ErrorTracker 2.0+ has settings documentation embedded into the admin interface.

This page describes the settings available on the Admin > Settings page of the web interface.  Only users with admin privilege can access the Admin configuration interface.

## Settings

### systemName
A short display name for your system, used mainly in page titles.

### port_http
The TCP port number for the web server to listen on for unsecured HTTP.

### port_https
The TCP port number for the web server to listen on for TLS-secured HTTPS.

### appPath
The path you are hosting the server at.  Default: `/`.  If you are using a reverse proxy server that listens on a virtual directory, (e.g. `https://example.com/EventTracker/`), then set the virtual directory path here (e.g. `/EventTracker/`).

### certificatePath
The embedded web server automatically generates a self-signed certificate.  If you wish to use a different certificate, you can set the path to a `.pfx` file here.

### certificatePassword
If you've chosen `.pfx` file that requires a password, set the password here.

### loginStyle
The login page has a few styles to choose from.  The default style (`wallpaper`) loads a different image every day from bing.com.

### geolocationWebServiceBaseUrl
If you have a [GeolocationWebService](https://github.com/bp2008/GeolocationWebService) instance you'd like to use with ErrorTracker, you can set the URL of that server here.  (e.g. `http://127.0.0.1:52280/`).  ErrorTracker will use the geolocation web service to show location data when you click items in "Login History" tables.  To simplify firewall rules and configuration, all requests to the geolocation web service are made by the ErrorTrackerService process, never by the client's web browser.

### trustedProxyIPs
If you are using a reverse proxy server, you may want to pass real client IP addresses to the ErrorTracker service for logging purposes.  ErrorTracker supports learning real client IPs from the `X-Real-IP` or `X-Forwarded-For` headers, but first you must add the IP address of your reverse proxy server(s) here.

### useXRealIP
If checked, ErrorTracker will read the `X-Real-IP` header if the request comes from a trusted reverse proxy server IP address.  **Requires server restart for changes to take effect.**

### useXForwardedFor
If checked, ErrorTracker will read the `X-Forwarded-For` header if the request comes from a trusted reverse proxy server IP address. 
**Requires server restart for changes to take effect.**

### smtpHost
SMTP host name or IP address to send mail through. Required for email-based password reset functionality and internal error reporting features to be available.

### smtpPort
Port number for the SMTP connection.

### smtpSsl
Whether or not to use SSL for the SMTP connection.

### smtpUser
User name to use when authenticating with the SMTP server. (optional)

### smtpPass
Password to use when authenticating with the SMTP server. (optional)

### smtpSendFrom
Email address to send mail from.

### defaultErrorEmail
Email address or addresses, separated by semicolons or commas, to send error emails to.  This is for Error Tracker to notify the administrator of certain errors.

### verboseSubmitLogging
If checked, all event submissions will be logged to a file for debugging purposes.

### serviceWorkerEnabled
If checked, ErrorTracker will provide a service worker to connected clients to handle PUSH notifications.  PUSH notifications require the service worker to be enabled, and also require an HTTPS connection and a web browser that implements Web Push.

### backup
If checked, backups of all the databases will be saved in the configured backup folder shortly after midnight each morning.  Backups are automatically deleted as they age.

### backupPath
Folder path to save backups in.

### sevenZipCommandLineExePath
Path to 7za executable. Required for database backups.