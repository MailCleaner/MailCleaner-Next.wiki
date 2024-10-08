See [General Administration and Maintenance Issues](https://github.com/MailCleaner/MailCleaner-Next/wiki/General-Administration-and-Maintenance-Issues) for periodic issues that might arise which require a system administrator to correct problems from the command line.

## Making filter adjustments for False-Positives and False-Negatives

For False-Positives and False-Negatives for normal spam and phishing emails, see [this section in the User's FAQ](https://github.com/MailCleaner/MailCleaner-Next/wiki/FAQ-%E2%80%90-Users#how-to-report-an-incorrectly-classified-mail-false-positive-or-false-negative).

### Virus False-Negative recommendations

If you are experiencing issues with too many viruses or dangerous content making it through the filter, you may wish to check the various Content Protection filters:

* [`Configuration->Content Protection->Global settings->disable content controls in archives`](https://github.com/MailCleaner/MailCleaner-Next/wiki/Administrator-Interface#Global-settings) - Should not be checked. If this is checked, MailCleaner will *NOT* look for viruses inside archives.
* [`Configuration->Content Protection->Global settings->Content control maximum archive depth`](https://github.com/MailCleaner/MailCleaner-Next/wiki/Administrator-Interface#Global-settings) - Should be set to about 4. All archives nested more deeply than this value are blocked. Archives nested more deeply than 4 level are probably trying to avoid being scanned and can be assumed to be dangerous.

Be sure to block attachment filenames that your user's do not have a legitimate need to receive from [`Configuration->Content Protection->Attachment name`](https://github.com/MailCleaner/MailCleaner-Next/wiki/Administrator-Interface#Attachment-name). We recommend, at a minimum:
* `.bat$`
* `.cmd$`
* `.com$`
* `.exe$`
* `.hta$`
* `.mhtml$`
* `.pif$`
* `.reg$`
* `.scr$`
* `.vb[es]$`
* `.jse$`
* `.ws[cfh]$`

You can allow identify attachments by their Mime Type using [`Configuration->Content Protection->Attachment type`](https://github.com/MailCleaner/MailCleaner-Next/wiki/Administrator-Interface#Attachment-type). These will do a string search within the description of the file type description (the output of `file` in Linux), and we recommend blocking at least:

* ELF
* executable
* Registry
* script
* self-extract

If you don't currently have the ClamAV Unofficial Signatures enabled, you can do so by including this exact string in `/var/mailcleaner/spool/mailcleaner/clamav-unofficial-sigs`:

```
I have read the terms of use at: https://sanesecurity.com/usage/linux-scripts/
```

This will add a set of signatures that are more experimental. It should increase the catch rate, but will be more likely to cause false-positives.

### Virus False-Positive recommendations

See the info in the User's FAQ for normal false-positive reports. Note that for ClamAV, you can address false-positive reports [directly to them](https://docs.clamav.net/faq/faq-malware-fp-reports.html). However, ensure that the signature does not contain 'UNOFFICIAL' as these signatures do not come from ClamAV themselves. MailCleaner Enterprise Edition provides a wide variety of additional signatures from SecuriteInfo. Please open a ticket if you find a problematic signature with this in the name.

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

## Whitelisting 

When you set the feature [`Configuration->Content Protection->Message format controls->Password protected archives`](https://github.com/MailCleaner/MailCleaner-Next/wiki/Administrator-Interface#Message-format-controls), all password protected archive files (eg. `.zip` files) will be blocked as if they contain viruses.

You may have the occasional domain which has a legitimate use-case for sending these types of files. In fact, we will actually recommend that you have senders place attachments into a password-protected archiveif they are having a problem with it getting caught by another Content Protection rule, or a virus false-positive. In order to allow this, you can whitelist some domains so that this setting is not enforced.

To do so, please connect to your MailCleaner server (if you use MailCleaner in cluster mode connect to the master). You will need to use the script `/usr/mailcleaner/bin/manage_wh_passwd_archives.sh` in order to add or remove these exceptions. 

To add `domain.tld` to the whitelist for this feature, use `/usr/bin/mailcleaner/manage_wh_passwd_archives.sh add domain.tld`.

To remove `domain.tld` to the whitelist for this feature, use `/usr/mailcleaner/bin/manage_wh_passwd_archives.sh del domain.tld`

For each server, you then need to restart the Filtering MTA (MailScanner). If you prefer to do it on command line of each machine with `/usr/mailcleaner/etc/init.d/mailscanner restart ms`.