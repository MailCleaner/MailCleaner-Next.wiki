## How to release a message from the Content Quarantine

Only an administrator can release items from the Content Quarantine.

When an attachment is stripped, the recipient will find that the email instead contains an attachment like `AttentionVirus.txt`. This will contain details of the stripped attachment including an ID like:

    host1:20240101/1abcde-00000000000-1234

You should request this ID from them if they did not already provide it. Then you  will be able to use it to search for the message in Management->Content Quarantine and use your judgement as to whether it is safe to release. Otherwise, you can search based on their recipient address (and the sender, if they provided it), but this increases the risk that you might accidentally release an attachment that should not have.

If you need to inspect the item before releasing it, it will be located with a directory with the name of the ID (less the hostname) within `/var/mailcleaner/spool/mailscanner/quarantine`.

## Configuring an SSL Certificate

By default, MailCleaner uses a self-signed certificate when you enable HTTPS for the web interface and when you enable STARTTLS for SMTP connections. It is strongly encouraged that you don't leave this in place for production use. If you do, users will see warnings when they connect to the web interface, and many servers will SMTP connections with your machine(s).

You can configure any valid certificate provided by a recognized certification authority (RapidSSL, Thawte, Comodo, etc.), or generate your own with a service like Let's Encrypt to resolve these issues.

You will generally be provided with:

* A private key
* A 'full chain' certificate or an intermediate chain certificate(s) and a local server certificate

The 'full chain' certificate is just the local certificate and the intermediate certificate(s) in the same file.

Each certificate is formatted

```
-----BEGIN CERTIFICATE-----
<CERTIFICATE>
-----END CERTIFICATE-----
```

The format expected by Apache and Exim are different, so you just need to understand that you will either need to split the first certificate from the full chain, or append the intermediates to the local, as described below.

### SMTP

In `Configuration->SMTP->SSL/TLS` you will need to select `Enable SSL/TLS` if you have not already. Then there will be two fields:

* Encoded SSL certificate - paste in the full chain (the local server certificate, followed by the intermediate chain certificates)
* Encoded SSL private key - paste in the private key

Upon submitting, you will need to restart Exim Stage 1 and Exim Stage 4 on each node for the new certificate to apply. You may want to test your certificate with [an online tool](https://checktls.com).

Note that it is important that the hostname of the certificate, the public hostname of your machine (HELO name) and the hostname provided by your MX record all match. If you have multiple machines with unique private hostnames behind the same public hostname, you may need to [force a different HELO name](https://github.com/MailCleaner/MailCleaner-Next/wiki/Administrator-Interface#force-helo--ehlo-identity-with).

See [this article](https://github.com/MailCleaner/MailCleaner-Next/wiki/Outgoing-Relay-Deliverability-Tips) for other changes which can ensure that SMTP connections are more likely to be accepted.

### HTTPS

In `Configuration->Services->Web Interface` you will need to select `Enable SSL (HTTPS)` if you have not already. Then there will be three fields:

* Encoded SSL certificate - paste in the local server certificate only
* Encoded SSL private key - paste in the private key
* Encoded SSL certificate chain - paste in all of the intermediate chain certificates

Upon submitting, you will need to restart Apache on each node for the new certificate to apply. Your browser should tell you if the certificates appear to be valid, although you may need to do a hard refresh (Ctrl+Shift+R) for the new certificate to be seen. The hostname of the machine will need to match one of the Subjects of the certificate.

### Automating certificate updates

There is a tool `/usr/mailcleaner/tools/update_cert.sh` which can automate the deployment of a new certificate by directly inserting into the correct fields of the database and restarting all necessary services. This script requires that the new full chain certificate be provided in a single file, as well as the private key in another and is called like:

```
/usr/mailcleaner/tools/update_cert.sh /path/to/fullchain.pem /path/to/private.key
```

You can add this procedure to any automation tools that you might use, such as with a post installation hook for Let's Encrypt's Certbot.