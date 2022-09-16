## Security headers

When creating a new CloudFront distribution we should use the "Security Headers Policy" provided by AWS. This will add helpful headers like:
- x-frame-options: SAMEORIGIN
- strict-transport-security: max-age=31536000

This option is available in the Cache key and origin requests section under optional response headers

<img width="353" alt="Screen Shot 2022-09-16 at 2 40 11 PM" src="https://user-images.githubusercontent.com/353360/190808551-908e7862-d892-4bb0-9f06-79e1c99f4db8.png">

Lack of these headers on CloudFront served sites will cause security audit flags. Here is an example of an audit report:

```
The remote web server is not enforcing HSTS, as defined by RFC 6797. HSTS is an optional response header
that can be configured on the server to instruct the browser to only communicate via HTTPS. The lack of
HSTS allows downgrade attacks, SSL-stripping man-in-the-middle attacks, and weakens cookie-hijacking
protections.
```

```
The remote web server does not set an X-Frame-Options response header or a Content-Security-Policy
'frame-ancestors' response header in all content responses. This could potentially expose the site to a
clickjacking or UI redress attack, in which an attacker can trick a user into clicking an area of the vulnerable
page that is different than what the user perceives the page to be. This can result in a user performing
fraudulent or malicious transactions.
X-Frame-Options has been proposed by Microsoft as a way to mitigate clickjacking attacks and is currently
supported by all major browser vendors.
Content-Security-Policy (CSP) has been proposed by the W3C Web Application Security Working Group, with
increasing support among all major browser vendors, as a way to mitigate clickjacking and other attacks.
The 'frame-ancestors' policy directive restricts which sources can embed the protected resource.
Note that while the X-Frame-Options and Content-Security-Policy response headers are not the only
mitigations for clickjacking, they are currently the most reliable methods that can be detected through

automation. Therefore, this plugin may produce false positives if other mitigation strategies (e.g., frame-
busting JavaScript) are deployed or if the page does not perform any security-sensitive transactions.
```

You can review the status of these headers with curl:

<img width="721" alt="Screen Shot 2022-09-16 at 2 42 18 PM" src="https://user-images.githubusercontent.com/353360/190809620-310363b5-6aa5-450b-b374-50f2247a4e56.png">

<img width="385" alt="Screen Shot 2022-09-16 at 2 50 22 PM" src="https://user-images.githubusercontent.com/353360/190809692-00db47a3-3260-4555-be8b-ef8cb7766923.png">
