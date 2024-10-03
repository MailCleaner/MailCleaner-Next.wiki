## How do I release an item blocked in the Content Quarantine

Only an administrator can release items from the Content Quarantine.

When an attachment is stripped, the email will contain an attachment like `AttentionVirus.txt`. This will contain details of the stripped attachment including an ID like:

    host1:20240101/1abcde-00000000000-1234

You can provide this ID to one of your system administrators. If you don't know who this is, check the Headers of any incoming email and look for the email address in the `X-MailCleaner-Information` header.

If you are using the MailCleaner Cloud Service, please use this form to request that the item be released:

    http://www.mailcleaner.net/support/dangerous-content-release.html
