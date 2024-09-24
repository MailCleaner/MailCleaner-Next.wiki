# Home

The Admin home screen, presented upon login or after clicking the MailCleaner logo in the top-left of the interface, provides an overall summary of system health, statistics and news.

### InfoBox

The InfoBox loads a list of messages from the MailCleaner servers with important administrator news and alerts. These often include important changelogs, like the availability new packages (normally installed automatically), suggested settings changes (eg. accommodations for changes made by major mail hosts), or other information.

### Today's Counts

Presents daily high-level statistics for message traffic. 

### Overall system's status

Presents overall system health, registration status, and user counts.

Status warnings are a summary of the same errors presented in the System Status element at the top-right corner of every page. These are, in turn, a summary of concerning metrics from Monitoring->Status.

### System Warnings (aka Watchdogs)

This box will only appear if there are active watchdog alerts. There can be a variety of warnings from any node in the cluster, each of which is documented [here](/MailCleaner/MailCleaner-Next/wiki/Watchdogs).

# Configuration

## Base System

These settings apply only to the machine that you are currently connected to. If you need to change any of these values for a specific cluster node, ensure that your navigate directly to that machine's Admin interface.

This section is the only one that applies to only the one node. All other sections are to be applied to the primary node and will be have those settings duplicated to each other cluster node also. If you apply different settings to a secondary node before adding it to the cluster, only the Base System settings will be preserved after it joins.

### Wizard (to be removed)

In the current MailCleaner release, some configuration is done using a web-based wizard, available on port 4242. This configurator can be disabled via the Network Settings after the initial setup is complete, at which time the Wizard item will no longer appear on this page. When it is there, it is simply a link to port 4242 at the same base URL.

For MailCleaner-Next, all of the configuration from this web-based wizard was instead unified into the commandline installation script to streamline the process.

### Network Settings

This page allows for basic configuration of any available non-local network interface. The values from this form are read from and written to `/etc/network/interfaces`.

#### Configure IPv4

* Disabled

Disables the interface at the system level. Connections to it will not be possible via IPv4.

* Manually

Allows for manual configuration of the interface settings below.

* Dynamically through DCHP

Each of the next 4 settings will be configured automatically by the DHCP server for that network.

#### IPv4 address

The IPv4 address for that MailCleaner node.

#### Network mask

The network mask to define the scope of network addresses which don't need to transit your gateway to be reached. eg. 255.255.255.0 means that anything which shares the first 3 octets are part of the same local network; anything that does not is outside your local network and will need to route via your Gateway.

#### Gateway

The IPv4 address of the Gateway device which provides access to the wider internet, usually your firewall.

#### Additional IPv4 addresses

Extra IPs that this interface can bind to, one per line. Should typically be left blank.

#### Enable configurator interface (to be removed)

Enables or disables the Wizard menu item, linking to the Configurator that is used for initial setup.

#### Configure IPv6

* Disabled

Disables the interface at the system level. Connections to it will not be possible via IPv6.

* Manually

Allows for manual configuration of the interface settings below.

* Dynamically through DCHP

Each of the next 3 settings will be configured automatically by the DHCP server for that network.

#### IPv6 address

The IPv6 address for that MailCleaner node.

#### Prefix length

Similar to the Netmask, this is a single decimal number suffix (CIDR notation), which indicates how many of the leading bits are shared within your network. eg. If this is set to 64, it means that the first 64 bits (the first 4 blocks) are shared by your network. Any machine sharing those bits will route internally, and anything that does not will route externally via the Gateway.

#### Gateway

The IPv6 address of the Gateway device which provides access to the wider internet, usually your firewall.

### DNS Settings

Nameserver configuration options. These values, except the HELO option, are written and read directly from `/etc/resolv.conf`.

#### Domain search

This defines the default domain name to search if a DNS query has 0 dots. eg. If there is a query for 'example' and your domain search value is 'domain.com', it will automatically append that domain and search for 'example.domain.com'.

#### Primary DNS server

The first nameserver to be queried. 

It is recommended that you set this to `127.0.0.1` (localhost). This will cause queries to be sent to the `bind` service running locally on MailClenaer. `bind` supports DNS caching, so although it will not know the answer the first time that it is asked, it will cache the result that is discovered downstream and reuse that result for as long as it remains in the cache. This will greatly speed up DNS lookups which can potentially cut down significantly on processing times.

If you already have a caching DNS server within your local network, then it would also be acceptable to use this instead of `127.0.0.1`.

#### Secondary DNS server

The first fallback nameserver in case the primary is unavailable or does cannot find a valid result.

It is highly recommended that you have some form of back-up DNS enabled, since resolving hostnames is critically important for filtering and mail routing. In the event that the primary server is not available or not working as expected, it is good to have at least one back-up which can be expected to be very reliable. This can be your ISP's nameservers or public nameservers such as CloudFlare (`1.1.1.1` and `1.0.0.1`) or Google (`8.8.8.8` and `8.8.4.4`).

#### Tertiary DNS servers

An additional back-up nameserver in the event that the first two fail.

#### Force HELO / EHLO identity with

A value which will be used inside the SMTP transaction in place of that machines actual configured hostname.

This can be useful in the event that you have a cluster with a unique hostname for each node (eg. `mx1.domain.com` and `mx2.domain.com`), but then you have traffic load balanced with a single MX record (eg. `mx.domain.com`). The HELO name should always match the public hostname, otherwise some remote machines will disconnect due to a possible man-in-the-middle attack. In this example, you can configure both nodes to force the HELO name `mx.domain.com` so that this is shown instead of the real hostname of each.

### Localization

These settings are used to configure the appropriate timezone for that node.

#### Continent

Narrow the selection of cities down by which continent your machine is located on.

#### Nearest city

The nearest city which shares your timezone.

### Date and time

System time configuration via NTP or manual configuration.

#### Use time server

When enabled, the time of your machine will be automatically synced with the NTP server defined in the next box. The manual settings below are still shown since they allow you to see the values fetched from that server, but if changed they will be overwritten the next time the NTP daemon runs a sync operation.

#### NTP server

The Network Time Protocol server which you would like to use to fetch the current date and time. This is a comma-separated list of server hostnames or IPs. Default: `0.debian.pool.ntp.org, 1.debian.pool.ntp.org, 2.debian.pool.ntp.org, 3.debian.pool.ntp.org`

#### Date

If 'Use time server' is disabled, you can manually set the Date for the machine. If it is enabled, this value will be overwritten by the NTP daemon.

#### Time

If 'Use time server' is disabled, you can manually set the Time for the machine. If it is enabled, these values will be overwritten by the NTP daemon.

### Proxies

These settings provide the option to to proxy any outgoing traffic via HTTP(S) and/or SMTP through a proxying host in the event that your MailCleaner machine does not have a direct path to the internet, or if you would like to obscure the IP of your machine without using NAT.

#### HTTP proxy

Defines the server to use to proxy port 80 and port 443 traffic.

#### SMTP proxy

Defines the server to use to proxy port 25 traffic.

### Registration

#### Change Host ID

The unique ID of the appliance within your cluster. It is strongly discouraged to change this ID after the machine has already been in production, since the ID is save along with quarantined items and you will no longer be able to release items stored by that node prior to the ID change.

#### Request an Enterprise Edition trial

Links to a request form for a Enterprise Edition Trial if you are not already signed up for Enterprise Edition.

#### Free trial for MailCleaner options (Enterprise Edition) / Get commercial Add-ons (Community Edition)

Links to the relevant contact form to try one or more of our commercial options.

#### Register for Enterprise Edition

Form to submit registration details for Enterprise Edition. This form executes `/usr/mailcleaner/bin/register_mailcleaner.sh` which will use the authentication details to download some features and theming changes immediately, enable premium support SSH keys and 

#### Register for Community Edition

Form to register your machine for Community Edition. This form executes `/usr/mailcleaner/bin/register_ce.sh` which, once enabled, will allow for downloading of bayes data and uploading of anonymous statistics.

#### Unregister your MailCleaner

This will unregister from either Enterprise Edition or Community Edition. This form will execute `/usr/mailcleaner/bin/unregister_mailcleaner.sh`. In either case, it will send a request to the MailCleaner registration servers. For Enterprise Edition it will also remove the premium support SSH keys, revert theming to Community Edition and remove proprietary RBLs and data sources.

## General Settings

### Defaults

Global settings for the installation.

#### User GUI language

This is the default language for the User Interface prior to selecting a language at login. Note that the Admin interface is only available in English.

#### Default domain

This is the domain that will be assumed if a user tries to login without providing a domain. eg. If this is set to 'domain.com' and the user just enters the username 'alice', it will attempt to authenticate as 'alice@domain.com'.

It will also be the domain that is pre-selected if the next setting is enabled. 

#### Display domain selector

This option enables a drop-down box of all active domains hosted by the MailCleaner machine. For ease of use, you may wish to enable this for your users. However, you may also wish to disable it if you wish to keep the list of other domains hosted by MailCleaner a secret from other domains' users. Note that MX records are public information, so the domains in this list is not a secret for knowledgeable enough spammers or malicious senders.

### Support address

This is the email address that will receive administrator alerts (such as watchdog alerts) and also the address that will be included in email headers and other support notices. It should be a valid address which is periodically checked by an administrator.

### System mail sender address

This will be the sender address which is used by the postmaster (ie. by the Exim daemon and for MailCleaner summary reports and other emails). It should be an email address at a domain hosted by your MailCleaner in order to ensure deliverability, however it can be a 'noreply' address and does not need to be monitored.

### False negative reporting address

This is an address which should receive reports of mail that the users thinks should have been caught as spam, but which were not. Historically, this was used with the Outlook plugin which is now no longer supported.

You can send emails as an attachment `spam` AT `mailcleaner.net`. They must contain valid MailCleaner headers, otherwise they will be discarded. These reports may be used to flag IPs or domains to be added to our RBLs, to train the bayesian analysis database, or to go under manual review for new SpamC rules or other changes.

### False positive reporting address

This is an address which should receive reports of mail that was caught as spam but which the users thinks should not have been. In practice, this address is used when the user clicks to 'request filter adjustment' for an item in their quarantine.

You can send emails as an attachment `spam` AT `mailcleaner.net`. They must contain valid MailCleaner headers, otherwise they will be discarded. These reports may be used to flag IPs or domains to be added to our RBLs, to train the bayesian analysis database, or to go under manual review for new SpamC rules or other changes. We do not guarantee that any report will result directly in any changes to filtering behaviour.

### Company

These contact details are set up when the appliance is initially configured. They are actually not currently used for anything.

### Auto-configuration

The auto-configuration is used to download the settings from our reference implementation which represent the current recommendations for a generic use-case. These settings try to find a balanced strictness level which should be appropriate for most domains and are changed very infrequently.

It applies to most settings in Configuration->SMTP/Anti-Spam/Content protection. It does not apply to list items like Blacklists and Whitelists.

#### Download and set reference configuration

This button will download the recommended settings once and apply them.

#### Enable auto-configuration

This will subscribe your machines to the reference configuration and will periodically download and apply them. Since most settings don't apply until the relevant service restarts, so if you make a change, it will typically get reverted at midnight. If you wish to make changes which persist, you can just download the reference implementation once and not enable this.

If there are important recommended changes in the future, they will generally either be forced by an update (eg. disabling an RBL which is no longer functional), or we will post about it in the InfoBox.

### Quarantines

Parameters for the global quarantine settings.

#### Spam retention time

The number of days to keep quarantined spam/newsletter messages. After this expiry time, these messages will get deleted and can no longer be recovered.

#### Dangerous content retention time

The number of days to keep attachments in the Content Quarantine. After this expiry time, these attachments will get deleted and can no longer be recovered.

### Periodic tasks

The time or days at which certain tasks should be run.

#### Daily tasks run at

The time to run daily tasks. Most significantly, this includes the daily quarantine reports for users. This is also when watchdog alert emails are sent, if there are any.

#### Weekly tasks run on

The day of the week to run weekly tasks. Currently this only applies to quarantine reports for users who are configured to receive them weekly.

#### Monthly tasks run at day

The date in the month to run monthly tasks. Currently this only applies to quarantine reports for users who are configured to receive them monthly.

### Logging

Alternative logging options.

#### Use syslog logging

This enables duplication of `syslog` messages with `rsyslog`.

#### Syslog server

This is the destination hostname/IP and port where the `rsyslog` server is running.

### Archiving

This form is for enabling the backing up of all delivered messages via the email archiving protocol (eg. MailArchiva).

Note that messages are archived as they leave MailCleaner. This means that outbound relayed messages get archived by Exim Stage 1 as the deliver is attempted to the remote recipient. Inbound messages are archived only upon delivery to the destination server by Exim Stage 4. ie. Messages that are quarantined but never released will not be sent to the archiver. This will prevent you from archiving spam, but also means that you could fail to archive false-positives if they are not released.

There is currently no support for archiving the messages internally.

#### Archiving mode

* none

Simply disables the feature

* external

Allows for defining a archiver server with the next field.

# Work in progress

Remaining pages of the Admin to be documented soon