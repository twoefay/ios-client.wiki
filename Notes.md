
#### APN Server Requirements
The APN servers have strict requirements for notification requests.

The providing server must:

* send POST requests via HTTP/2
* support TLSv1.2 or greater
* issue requests using HPACK header compression using specific semantics as outlined here.
* provide valid certificate (provided by Apple from Member Center)

#### APN Tokens Changing

When the application is reinstalled or OS is updated/restored from backup the APNs issued tokens can change as specified by Apple.

The application should have a mechanism for detecting stale tokens and update accordingly. Additionally, the providing server should have a mechanism to update stale tokens in DB.

**This is not a required feature for the purposes of our project, but would be necessary in a production environment.**
