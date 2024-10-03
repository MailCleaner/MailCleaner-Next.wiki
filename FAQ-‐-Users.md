## How to report an incorrectly classified mail (False-Positive or False-Negative)

MailCleaner was designed as a community and collaborative anti-spam software. To be more precise, the MailCleaner core team maintains many databases in real-time to improve the spam detection based on reports for all of our users.

When a user reports a mis-classified email to us we will train those databases, add entries to our reputation databases and possibly create SpamC (SpamAssassin rules) to address targeted issues so that you and all other users can benefit from those reports.

For each of the following reports, when we ask you to send it to a specific email address, we are expecting that you use your mail reader to forward a copy of the email as an attachment to that address. This can be done in the following mail readers by:

* Outlook 2013-2016 - On the spam message, near the "Forward" Button, click on "More ▼", then click on "Forward as attachment".
* Outlook 2007-2010 - Click on the spam message, then in Home tab, click on the more button (subcategory Respond), then click on "Forward as attachment".
* Thunderbird - Right click on the spam message, "Forward and Redirect", "As Attachment"
* Others - Try to find the "Forward as attachment" button, usually near the "Forward" button or by right clicking the message.

### False-Positives

If you get messages that you think should not have been stopped by MailCleaner but they were, please report those to nospam@mailcleaner.net

### False-Negatives Spams

If you get messages that you think should have been stopped by MailCleaner but they were not, please report those to spam@mailcleaner.net

### False-Negative Newsletters

If you get messages that you think should have been classified as newsletter but they were not, please report those to newsletter@mailcleaner.net

### False-Negative Phishing E-mails

If you get messages that you think should have been classified as phishing but they were not, please report those to phishing@mailcleaner.net

### False-Negative Viruses

If you get messages that you think should have been detected as virus but they were not, please report those to virus@mailcleaner.net

### Notes

You will not get a dedicated response to these reports, or necessarily see immediate effectiveness from the analysis that was done. Our Bayesian analysis system is a form of machine learning which can require several instances of similar messages to reinforce the training enough to have a consistent impact.

Community Edition users will only download the latest Bayes data once per month. Enterprise Edition will download it up to every 15 minutes (typically a few times per day).

Email reported to spam@mailcleaner.net are processed daily by a human-assisted parser. One of the features is to detect the URLs used in the message to blacklist them. If these staff reviewers notice regular, or particularly egregious patterns in the mails, they may opt to make a more general adjustment via SpamAssassin rules which are made available to Enterprise Edition users only.

Email reported to virus@mailcleaner.net are shared daily with our anti-virus partners so that they can generate new virus signatures.

## How do I release an item blocked in the Content Quarantine

Only an administrator can release items from the Content Quarantine.

When an attachment is stripped, the email will contain an attachment like `AttentionVirus.txt`. This will contain details of the stripped attachment including an ID like:

    host1:20240101/1abcde-00000000000-1234

You can provide this ID to one of your system administrators. If you don't know who this is, check the Headers of any incoming email and look for the email address in the `X-MailCleaner-Information` header.

If you are using the MailCleaner Cloud Service, please use this form to request that the item be released:

    http://www.mailcleaner.net/support/dangerous-content-release.html
