## 30.17.3 (2026-12-24)

### Bug Fixes

* **Dependencies:** bump phpseclib/phpseclib from 4.0.4 to 4.0.5 

  Bumps [phpseclib/phpseclib](https://github.com/phpseclib/phpseclib) from 4.0.4 to 4.0.5.
  - [Release notes](https://github.com/phpseclib/phpseclib/releases)
  - [Changelog](https://github.com/phpseclib/phpseclib/blob/master/CHANGELOG.md)
  - Commits

## 30.17.2 (2026-12-11)

### Bug Fixes

* **CNIC Registrar Module:** clean up old lookup provider suggestion settings once, wrappers included 

  The lookup provider settings form deleted the leftover settings
  "suggestions" and "suggestionsnoweighted" every time WHMCS built it, and
  only those of registrar cnic. An upgrade step now removes them once, for
  cnic and its wrappers; no manual step after the upgrade is needed.

  Refs: RSRMID-3184

## 30.17.1 (2026-12-10)

### Bug Fixes

* **CNIC Admin Config Addon:** no error when saving additional fields without changes 

  Saving the additional fields of a TLD without any change says "No changes
  made." as information, instead of reporting "Failed to save fields." as an
  error.

  Refs: RSRMID-3247
* **CNIC Admin Config Addon:** show DNS records, zone names and error details as plain text 

  DNS records and zone names from the API are shown as plain text in the DNS
  zones list and the records dialog, so a record value with markup, such as
  a TXT record, can't run script in the admin area. The error details of the
  event list and the Traditional PHP dialog of the additional fields are shown
  as plain text too.

  Refs: RSRMID-3247
* **CNIC Admin Config Addon:** show save results in view, not at the top of the page 

  The pages of the CNIC Configuration addon show their results, such as a
  saved form, a validation message or an error, at the top right of the
  screen, below the admin header, wherever the page is scrolled to. Before,
  they appeared at the top of the page, out of view on long pages like the
  additional fields of .dk or .fr.

  - Errors and warnings stay until closed. Success and info messages fade
    out after 5 seconds, but not while the pointer or the keyboard focus is
    on them, nor while the browser tab is hidden.
  - Each page shows one current result: a newer one replaces the previous
    one, so a retried action leaves no contradicting message. Switching the
    registrar, starting a new lookup, Cancel, Reset or Start over remove the
    page's earlier messages.
  - Messages are plain text. Registrar settings shows two API errors on two
    lines, and the DNS records dialog shows why loading failed.
  - Screen readers announce each message once, errors and warnings
    assertively.
  - The DNS zones page no longer removes its own notices, such as "no zones
    found", when it shows a message.

  Refs: RSRMID-3247

# 30.17.0 (2026-12-10)

### Upgrade Notes

* **CNIC Hosting Module:** To keep the usage statistics of CNIC cPanel Hosting services
current, turn on "Update Usage Statistics" under Configuration > System
Settings > Automation Settings.

Refs: RSRMID-3176


### Bug Fixes

* **CNIC Hosting Module:** bandwidth usage and server location in the client area 

  The disk usage was stored as bandwidth usage. The bandwidth usage is now read
  from the API's bandwidth statistics, the traffic of all protocols added up (0
  without traffic). The server location was empty: it is now shown.

  Refs: RSRMID-3176
* **CNIC Hosting Module:** usage statistics from the WHMCS cron 

  The service page showed the disk and bandwidth usage of the previous visit,
  asked the API twice on every view, and wrote the figures to every service of
  the server with the same domain. The usage of all accounts is now read once a
  day by the WHMCS cron, as for other hosting modules, and written to each
  service only; the page shows the figures of the last run. An unlimited quota is
  stored as no limit. Accounts that couldn't be read are named in the activity
  log, without passwords in the module log.
* **CNIC SSL Module:** offer the stored private key and drop the prefilled CSR without one 

  The client area proposed a CSR whose private key was thrown away: a client who
  submitted it got a certificate nobody could install. It no longer proposes one.

  A private key from Automatic CSR generation, or entered for the automatic
  installation, was stored but never shown. The client area now offers it to
  copy or download, as long as it belongs to the certificate's CSR (not after a
  reissue with another key).

  A CSR and private key generated in a configuration the client left before its
  last step were stored with the next certificate configured in the same
  session. Each certificate's configuration now keeps its own.

  Refs: RSRMID-3176


### Features

* **CNIC Pricing Import Addon:** keep SSL products using a wrapper account as they are 

  The SSL import manages the products with Registrar CNIC. A certificate class
  whose product uses a wrapper module's account (cnic1, ...) is listed with a
  link to that product and isn't imported: its prices stay as they are and no
  second product with the same name is created.

  Refs: RSRMID-3176
* **CNIC SSL Module:** order certificates through the account of a wrapper registrar module 

  The SSL module always used the CNR account of the cnic registrar module. The
  product setting "Registrar" now lists the active CentralNic Reseller accounts:
  CNIC (the cnic module, as before) and the wrapper modules such as cnic1.

  A certificate is ordered through the account the product selects, and that
  account is stored with the order: every later call for the certificate,
  including the daily reissue reminders, uses it, also when the product's
  Registrar is changed later or the service moves to another product.
  Certificates ordered before the update stay with the cnic account. Existing
  products keep CNIC.

  A product whose wrapper module was deactivated keeps its Registrar, listed as
  inactive; configuring a certificate then fails with "The registrar module
  cnicN is required" instead of an API login error.

  Refs: RSRMID-3176

## 30.16.2 (2026-12-10)

### Bug Fixes

* **CNIC Registrar Module:** no client details in the additional fields in the admin area 

  When an admin adds an order, the additional domain fields were prefilled
  with the details of the client the admin last used "Login as Client" for,
  e.g. that client's VAT ID and .dk registrant type, whatever client the order
  was for. In the admin area the fields now get the defaults of an unknown
  client, as for a guest: WHMCS doesn't tell the module the order's client
  there.

  The CNIC Config addon's Traditional Configuration export, which runs in the
  admin area, therefore contains only the configured defaults and standard
  values, not the details of the client in the session.

  Refs: RSRMID-3251
  Refs: RSRMID-3249
* **CNIC Registrar Module:** no warnings in the additional fields without client details 

  Without a client in the session, with a failed client lookup or with a client
  language that is not one of the WHMCS locales, building the additional domain
  fields raised "Undefined array key" warnings for the language, country and
  registrant type. The country field is now prefilled only when the client's
  country is known; the language and registrant type keep their standard values.

  Refs: RSRMID-3246
* **CNIC Registrar Module:** preselect English in language fields without a client language 

  The standard language was set in lower case ("en"), while the options are
  upper case ("EN"), so no option was selected and the dropdown showed the
  first one, e.g. Bulgarian for the .eu registrant language. It is now matched
  against the options like the client's language.

  Refs: RSRMID-3246
* **CNIC Registrar Module:** preselect the shop language for guests in the additional fields 

  Language fields, e.g. the .eu registrant language, follow the language the
  shop is shown in. Guests didn't get it, as the language was only read for a
  logged-in client.

  Refs: RSRMID-3252

## 30.16.1 (2026-12-09)

### Upgrade Notes

* **CNIC Admin Config Addon:** Saving the default values page of the CNIC Configuration addon
(TLD Additional Fields) used to store the first option of a dropdown as its
default, e.g. "Individual" as .dk registrant type, even if you only changed
another field. Such a default overrides what the cart prefills from your client's
profile. Check your dropdown defaults and set the ones you didn't choose to
"- no default -".

Refs: RSRMID-3162


### Bug Fixes

* **CNIC Admin Config Addon:** mark required fields by their definition, remove tickbox defaults 

  The default values page marks a field as required by its definition, no longer
  by the word "required" anywhere in the field, e.g. in an option "Not required",
  and without the extra " *" WHMCS adds; fields required only under a condition
  keep that " *". Unticking a tickbox and saving the page now removes its default.

  Refs: RSRMID-3162
* **CNIC Admin Config Addon:** offer "- no default -" in the additional field dropdowns 

  Saving a TLD's default values stored the first option of every dropdown without
  an empty choice as default, e.g. "Individual" as .dk registrant type, also when
  only another field was meant. That default then stopped the type being prefilled
  from the client's data. Dropdowns now preselect only the stored default and
  otherwise their empty choice or "- no default -"; selecting it and saving
  removes a default. A stored default that none of the options carries stays
  selectable, so saving the page keeps it.
* **CNIC Registrar Module:** shorter admin dashboard widget title 

  The admin dashboard widget is titled with the brand name only, without the
  "Dashboard Widget" suffix. Its notice to install or upgrade the module names
  the registrar again instead of showing "{ $widgetTitleWithCompany }".

  Refs: RSRMID-3162
* **CNIC Registrar Module:** show only stored defaults on the CNIC Config addon page 

  The addon's default values page saves every field. The module prefilled them
  there as in the cart, e.g. the registrant type, the language or the VAT ID of
  the client in the admin's session, so saving the page stored those values as
  defaults for all clients. The page now shows only the stored defaults.

  Refs: RSRMID-3162

# 30.16.0 (2026-12-09)

### Bug Fixes

* **CNIC Registrar Module:** a wrapper's admin notifications follow the wrapper's settings 

  When a notification came without the notification setting, e.g. the missing
  premium price notice, the cnic registrar's "Incident Notification Mode" was
  used even for a domain of a cnicN wrapper. Now the setting of the registrar the
  domain belongs to is used, and cnic's only if that registrar has none saved.

  Refs: RSRMID-3180
* **CNIC Registrar Module:** name a missing curl extension in the requirement check 

  The module checked only for the openssl and json PHP extensions, so without curl
  it failed on its first API call instead of naming the missing extension. The
  check now covers curl, json and openssl and names the missing ones.

  Refs: RSRMID-3180
* **CNIC Registrar Module:** run the transfer pre-check for .biz domains 

  The pre-check before a transfer order listed .bin instead of .biz, so a .biz
  transfer was ordered without checking the domain's transfer status first.

  Refs: RSRMID-3180


### Features

* **CNIC Registrar Module:** resend or cancel a pending incoming transfer from the admin area 

  A domain in Pending Transfer now offers "Resend Transfer Approval Email" and
  "Cancel Transfer" on its admin domain page while CNR still processes the
  transfer. The resend isn't offered for .be and .eu, nor for a transfer between
  two CNR accounts; if CNR sent no approval email for the transfer, it says so.
  After a cancel, once CNR reports the transfer as failed, the domain transfer sync
  sets the domain to Cancelled and sends the client WHMCS' "Domain Transfer
  Failed" email, as for any failed transfer.

  Refs: RSRMID-3180

## 30.15.19 (2026-12-09)

### Bug Fixes

* **CNIC Migration Addon:** mark the transfers it starts 

  The gaining registrar gets the Migrator's transfers marked, so the CentralNic
  Reseller module sends no manual renewal notice for them and leaves their due
  dates as the Migrator set them.

  Refs: RSRMID-3241
* **CNIC Registrar Module:** due dates of a transfer without renewal follow the expiry date 

  Transfers that add no year (.uk, .at, .ch, ...) left the next due date one
  year after the order, which can be after the domain's expiry date: the module
  returned the due dates from TransferSync, which WHMCS ignores. Once such a
  transfer has completed, the next due and invoice dates follow the expiry date
  at the registry, unless WHMCS' "Sync Next Due Date" did that already, the
  client paid for the transfer itself (domain add-ons left out) or the Domain
  Migrator moved the domain. The notice to renew the domain by hand comes only
  when the client paid for the transfer; when the registrar charges for a
  transfer the client paid nothing for, you get a cost notice instead.

  Refs: RSRMID-3241

## 30.15.18 (2026-12-08)

### Bug Fixes

* **CNIC Domain Import Addon:** clear errors for premium domains and new clients, default client language 
  - Importing a premium domain whose registrar module has no premium pricing shows "Unable to import: The
    registrar module doesn't support premium domains." instead of an untranslated message.
  - When the registrar can't return the registrant, the import shows the registrar's error instead of
    "Registrant has no Email Address assigned.".
  - When WHMCS can't create the client, its error message (or a translated one) is shown, and the domain can be
    retried.
  - Clients created by the import get the WHMCS default language instead of always English.
  - Creating a client no longer writes PHP warnings to the log, and error texts are shown as text, not as HTML.

  Refs: RSRMID-3179
* **CNIC Domain Monitoring Addon:** price review of failed registrations, right action, no debug console 
  - For a failed premium registration, the price review shows the registration cost and stores it as the
    domain's cost, so the retried registration uses the current price; before, the transfer cost was stored. It
    can be applied only when the registrar returned that cost.
  - After a price review, the addon asks to retry the pending registration, transfer or renewal; registrations
    were called transfers.
  - A price review for an entry that no longer matches its domain fails with a message instead of storing a cost.
  - Delete removes the monitoring entry together with its to-do item.
  - The admin page no longer turns on the Smarty debug console.

  Refs: RSRMID-3179

## 30.15.17 (2026-12-08)

### Bug Fixes

* **CNIC Admin Config Addon:** domain expiry sync covers each domain once and reports every failure 
  - Domains are synced in order of their id, batch after batch, so a large sync neither skips nor repeats domains,
    also when domains change status while it runs.
  - A TLD-specific sync takes only domains of exactly that TLD: `.uk` no longer includes `.co.uk` domains. The
    TLD search lists the TLDs of the registrar's active domains, IDN TLDs included.
  - With "Sync Next Due Date" on in WHMCS, the next due date and next invoice date are corrected also for domains
    whose expiry date is already right, as WHMCS's own domain sync does; with "Notify only" on, they are left
    alone. A changed expiry date restarts the renewal reminders for the new term.
  - A domain the registrar returns no valid expiry date or an error for, or whose sync fails otherwise, is listed
    as failed with its name and written to the Activity Log; the sync goes on with the next domain.
  - The sync completes once, after the last batch. Failures found before a cancel or an error are logged too.
  - A slow batch is retried after 30 seconds instead of ending the sync. Cancel and a new start work at every
    stage, and a running sync keeps the settings it was started with.
  - A sync request without a domain or TLD, or with an unknown sync method, syncs no domain instead of all.
  - The sync page no longer claims to continue when you leave it, and the "Force Update Expiry date" help no
    longer says it is needed for the next due date.
  - DNS Zone Management describes external zones correctly: zones without a domain in your CentralNic Reseller
    account.

  Refs: RSRMID-3178

## 30.15.16 (2026-12-08)

### Upgrade Notes

* **CNIC Migration Addon:** The Domain Migrator's settings take effect again with this release: emails to
admins and clients ("Send mails to admins", "Send mails to clients"), "Log activity" and "Renew
if expired". Check them under System Settings > Addon Modules > CNIC Migrator before the next
renewals run.

Refs: RSRMID-3177


### Bug Fixes

* **CNIC Admin Config Addon:** no longer offer TPP Wholesale in Domain Expiry Sync 

  TPP Wholesale is deprecated, and its registrar module is WHMCS' own, which the addon's tools
  aren't checked against. Domain Expiry Sync now offers the CentralNic Reseller, Internet.bs and
  Moniker registrar modules only.

  Refs: RSRMID-3177
* **CNIC Migration Addon:** apply the addon's settings again 

  Since v27.0.0 the Migrator read none of its settings: no emails to admins or clients, no logs,
  and "Renew if expired" had no effect, so expired domains were migrated instead of renewed. The
  settings are applied again.
* **CNIC Migration Addon:** premium check, mapping order, emails and the Migrate button 
  - Premium domains: the addon asks the gaining registrar's module whether the domain is premium
    there, with that registrar's own settings, whether or not premium domains are turned on in
    WHMCS. A regular domain that is premium at the gaining registrar isn't migrated. With premium
    domains on, migrations to Internet.bs and Moniker no longer fail on this check. A premium domain
    is transferred to CentralNic Reseller at its current premium transfer price, confirmed with the
    transfer; before, the renewal price was sent.
  - Where several mappings apply, the most specific one wins on every database: one for the TLD
    before one for all TLDs, then one for the registrar before one for all registrars. Depending on
    the database collation, a mapping for all TLDs could win before. Upcoming Migrations no longer
    lists domains whose mapping keeps them at their registrar.
  - Renewals of domains no mapping applies to are left to WHMCS: no admin email, no log entry. If
    the mapping lookup fails, the renewal goes ahead at the current registrar.
  - The transfer gets the domain's additional fields (TLD-specific data), and a domain that was
    locked is locked again when its transfer fails. .uk domains are also released to the gaining
    registrar when it is a CentralNic Reseller wrapper registrar (cnic1, cnic2, ...).
  - A failed transfer is no longer sent a second time to registrar modules other than ours.
  - The Logs tab records the migration cases also with "Log activity" off; that setting now only
    controls the WHMCS Activity Log.
  - Admin emails no longer contain the registrars' settings (credentials among them) or the EPP
    code, and WHMCS notifications carry the migration's status data only. With "None" as a
    mapping's email template, the client gets no email. WHMCS' "Domain Renewal Failed" email is
    suppressed only while the started transfer is pending.
  - Migrate and the Bulk Migration Wizard pass the same domain data as a renewal, e.g. the premium
    price. A domain the addon wouldn't migrate is reported as not migrated and isn't renewed.
  - The renewal message reads "Renewal processed. Domain Migration skipped." and names the case.
  - The Support button, which mailed diagnostic data with PHP mail(), is removed; the Documentation
    link opens the Domain Migrator guide.
  - TPP Wholesale is no longer offered as a gaining registrar; it can still be the losing one.

  Refs: RSRMID-3177

## 30.15.15 (2026-12-07)

### Bug Fixes

* **CNIC Registrar Module:** add URL and FRAME records to a new DNS zone too 

  Saving DNS records for a domain without a DNS zone creates the zone, but the URL and FRAME records
  (web forwardings) were left out, e.g. those of a DNS template applied right after the registration.
  They are added now as well.

  Refs: RSRMID-3175
* **CNIC Reseller DNS Addon:** apply the template of the product of the domain's hosting service 

  A template assigned to hosting products was looked up with the service ID instead of the product
  ID, so domains got the default template or another product's template. The template now comes
  from the product of the domain's client's hosting service for the domain: of several services,
  the newest one whose product has a template, else the newest one; services of other clients and
  cancelled, terminated or fraud services don't count. `%ip%` uses the IP address of the same
  service, and is skipped without PHP warnings when there is none. Bulk Apply now passes the
  domain's ID, so an older domain entry of the same name no longer gets in the way, and a domain
  that no longer exists is logged as ERROR. MX records without a priority no longer raise PHP
  warnings.

  Refs: RSRMID-3175
* **CNIC Reseller DNS Addon:** let unticking all products remove them from a template 

  Saving a template with no product ticked kept its earlier product assignments. Now the template
  is no longer assigned to any product.

  Refs: RSRMID-3175
* **CNIC Reseller DNS Addon:** list only domains of the CentralNic Reseller modules in Bulk Apply 

  Bulk Apply also listed domains of the Internet.bs and Moniker modules, and applying a template
  to them always ended with ERROR. It now lists the domains of the cnic registrar module and its
  wrappers only.

  Refs: RSRMID-3175

## 30.15.14 (2026-12-07)

### Upgrade Notes

* **CNIC Pricing Import Addon:** If you had configurable options of your own before importing SSL certificates, check them under
Configurable Options. Earlier imports may have renamed one of your option groups to "<provider> <certificate> Options",
changed the maximum quantity of its options or changed their prices. After the update, the activity log names, under
"[cnic] Products & Pricing Import", the options to check, hide or delete. Then run the SSL import again for the
certificates you sell.
Refs: RSRMID-3173
* **CNIC Pricing Import Addon:** If you imported SSL certificates with Round to Next or a fixed margin, run the SSL import again for
the certificates you sell, or hide the "Additional Domains (SAN)" options of certificates without additional domains
under Configurable Options by hand.

Refs: RSRMID-3173


### Bug Fixes

* **CNIC Pricing Import Addon:** correct the rounding and margin of new prices in the import list 
  - Configurable options of SSL certificates (additional domains) are rounded by their own
    cents, not by those of the certificate: 3.70 with "x.49" became 3.49, now 4.49.
  - Prices already ending in the chosen cents no longer go up by a whole unit: 110.00 with
    "x.00" showed 111.00 and 210.99 with "x.99" showed 211.99 (floating point), and that price
    was imported.
  - Certificates without additional domains no longer get a configurable option for them:
    with rounding or a fixed margin, the list priced their option from the rounding or the
    margin alone, and the import created a paid option from it.
  - The new margin showed NaN% or Infinity% for a product with a cost of 0; it now shows 0 %,
    as the current margin does.
  - After an import with "No Rounding", the form shows it selected again.

  Refs: RSRMID-3173
* **CNIC Pricing Import Addon:** hide the SAN option of certificates without additional domains 

  Earlier imports created an "Additional Domains (SAN)" option for SSL certificates that support
  no additional domains, priced from the margin or rounding alone, and WHMCS allows an unlimited
  quantity of it. Importing such a certificate again now hides that option from the order form;
  existing services keep their values.
* **CNIC Pricing Import Addon:** keep the cents of all prices with "No Rounding" 

  With "Apply rounding to all currencies" on, "No Rounding" cut every price down to its whole
  number (12.49 became 12.00), in the default currency and in all others: the form posts -1 for
  it, and roundPrice() treated that as a rounding ending. It now only converts, to the cent.

  Refs: RSRMID-3173
* **CNIC Pricing Import Addon:** keep the monthly prices you set up on imported products 

  Price updates without "Enable monthly pricing" (all SSL imports, cPanel imports with the
  switch off) disabled the monthly billing cycle of existing products. They now leave it as
  configured, as the docs say.

  Refs: RSRMID-3173
* **CNIC Pricing Import Addon:** name the missing server module and drop VPS from the description 
  - A missing CNIC SSL or cPanel Hosting server module is reported as missing, with the folder
    to upload it to, instead of asking to "install and activate" it (server modules have no
    activation).
  - The addon description and the Marketplace listing no longer mention VPS products, which the
    addon doesn't import.

  Refs: RSRMID-3173
* **CNIC Pricing Import Addon:** open the SSL and cPanel lists with products without an annual price 

  The list failed with a TypeError when an imported product had no annual price in the default
  currency: no pricing row (WHMCS' AddProduct API creates none without prices, and adding a
  currency creates none for existing products) or the annual billing cycle disabled. Such a
  product now shows "-" as its current price and margin; an import sets its prices.

  Refs: RSRMID-3173
* **CNIC Pricing Import Addon:** price SSL SAN options where WHMCS reads them 
  - The import writes the prices of the "Additional Domains (SAN)" options where WHMCS reads
    them. Until now, on installs with configurable options of their own, the option showed for
    free or at another option's price in the order form, and imports renamed one of the
    admin's option groups, changed the quantity limits of its options and added prices to it.
  - The update repairs the SAN prices written so far, once. It changes only SAN options the
    import created, keeps prices set in WHMCS, and names in the activity log the options to
    check. SSL imports wait until the repair has run.
  - Imports change only the product's own SAN options and option group. A SAN option deleted
    in WHMCS, or left without a sub-option, is created again in the product's group. Groups
    other products link keep their name and get no SAN options. Options of your own in the
    group keep their quantity limit.
  - A SAN option you hid stays hidden when an import updates its price.
  - The SSL list shows "-" for a SAN option without an annual price.
  - The CNIC modules' upgrade steps run once, also when several admin pages load at the same
    time or a request ends early, and a failing step no longer stops the others.
* **CNIC Pricing Import Addon:** set monthly cPanel prices to a twelfth of the annual price 

  With "Apply rounding to all currencies" on, the monthly price was rounded up to the chosen
  ending as well, so a year paid monthly cost up to 12 times the ending more (120.00 a year
  with x.99: 10.99 a month instead of 10.00). The ending now applies to the annual price only;
  monthly prices go down to the exact twelfth with the next import.

  Refs: RSRMID-3173
* **CNIC Pricing Import Addon:** stop the warnings of imports with switches off 

  Imports with "Generate product descriptions", "Enable monthly pricing" or automatic setup off
  logged an "Undefined array key" warning per product.

  Refs: RSRMID-3173

## 30.15.13 (2026-12-04)

### Upgrade Notes

* **CNIC Registrar Module:** If "Enable DNSSEC automatically" is ticked in the DNS Manager addon settings, new DNS zones are now signed with DNSSEC, including those created outside the DNS Manager (DNS management activated after a transfer, email forwarding). Untick it to keep new zones unsigned.

Refs: RSRMID-3172


### Bug Fixes

* **CNIC DNS Manager Addon:** show Web Forwarding only with DNS management, fix the breadcrumb link 

  The Web Forwarding sidebar entry showed for every cnic/ibs/moniker domain and led
  domains without DNS management back to the domain list. It now shows only for
  domains with DNS management. The last breadcrumb item linked to an empty domain id.

  Refs: RSRMID-3172
* **CNIC Registrar Module:** sign new DNS zones when "Enable DNSSEC automatically" is ticked 

  The DNS Manager addon setting was compared with "1", but WHMCS stores a ticked
  yes/no setting as "on", so new zones were never signed. It now applies to every
  new DNS zone while the DNS Manager addon is active, also to zones created when
  DNS management is activated after a transfer or for email forwarding.

## 30.15.12 (2026-12-04)

### Upgrade Notes

* **CNIC Registrar Module:** if you sell .name or .cn, run the TLD & Pricing Sync again to import their corrected prices and terms.

Refs: RSRMID-3232


### Bug Fixes

* **CNIC Registrar Module:** import .cn, .name and .tw from their main zone in the TLD & pricing sync 

  Some TLDs have a second zone for part of their domain names: cnidn and
  twidn hold the IDNs under .cn and .tw, name_thirdlevel the third-level
  names under .name. The zone list names the TLD for both zones, and the
  sync imported the TLD from the one listed last, so on LIVE .name came in
  at the third-level price (9.64 instead of 13.74 USD, below the cost of a
  second-level .name) and .cn at the IDN price with 1 to 5 years (34.06
  instead of 24.72 USD, 1 to 10 years).

  Each TLD is now imported from its main zone, the zone named like it. The
  other zones drop the TLD, and one left without a TLD is left out of the
  sync. A TLD whose main zone has no usable price isn't imported at
  another zone's price: the activity log lists it as left out. A TLD
  listed by several zones without a main zone is imported from the first
  of them the sync can import, and the activity log names it with that
  zone; no TLD needs that today.

## 30.15.11 (2026-12-03)

### Upgrade Notes

* **CNIC Registrar Module:** run the TLD & Pricing Sync again to import the corrected terms, and check the activity log afterwards.

Refs: RSRMID-3161


### Bug Fixes

* **CNIC Registrar Module:** import all registration and renewal terms in the TLD & pricing sync 

  The sync read term ranges ("1-10y") as no terms and dropped the
  registration terms of every TLD with explicit renewal, so about 1,000
  extensions came in with 1 year only. A TLD now gets the terms it can be
  both registered and renewed for (e.g. 1 to 9 years for .org), and 1 year
  if it renews automatically every year (.de, .nl).

  A TLD without any such term (e.g. .pa, .net.bd, .gi, .tt) doesn't fit
  WHMCS' single list of terms and is left out; set it up by hand. TLDs with
  a setup fee now get all their terms instead of the shortest only: WHMCS
  multiplies the setup fee by the term, so registrations of more than 1 year
  are priced above the cost.

  After each sync, the WHMCS activity log names the TLDs with a setup fee
  and a term above 1 year, and every TLD left out, with the reason: no
  fitting term, a zone the API's zone information doesn't know, a price
  that couldn't be converted to the default currency (e.g. .ae and .qa,
  which were dropped silently before), or a failed API call. An unchanged
  list is logged at most once a day.

  A failed API call no longer makes the sync process the previous group of
  30 zones again, and an unknown zone named differently in the error
  message no longer makes it retry until PHP's time limit. TLD lists with
  an empty label are skipped instead of ending the whole sync.
* **CNIC Registrar Module:** stop the TLD & pricing sync failing on the .it zone 

  QueryZoneList lists the TLD of some zones with a leading dot (".it" on OT&E
  and LIVE, ".lt" on OT&E). The IDN conversion failed on the empty label in
  front of it, which ended the whole sync, on LIVE too. The dot is now dropped
  before the conversion.

  Refs: RSRMID-3161

## 30.15.10 (2026-12-02)

### Bug Fixes

* **CNIC Registrar Module:** explain a pending trade instead of "536 Domain already flagged" 

  While a trade of the domain is still pending (e.g. a .lu trade, approved by
  the admin contact), a further owner change fails on the ACCEPT-TRADE=1 retry
  with "536 Domain already flagged for transfer". The contact save now tells
  the client and admin that an owner change of the domain is still pending, for
  .lu that the domain's admin contact approves it by email. Only when
  StatusDomainTransfer reports the pending transfer as TRADE: a move to another
  CNR reseller account (USERTRANSFER) gets the same 536 and keeps the API's
  text. The admin area's transfer status no longer warns when the API returns
  no TRANSFERSTATUS.

  Refs: RSRMID-3218

## 30.15.9 (2026-12-02)

### Bug Fixes

* **CNIC Registrar Module:** stop the PHP warning on every client area page except clientarea.php 

  The module's client area footer runs on every page, but WHMCS sets the
  client area action only on clientarea.php, and most pages have no
  action or domain id either. Reading them without a default raised an
  "Undefined array key" warning on the cart, the homepage, the domain
  search and other pages. They now default to empty, and the domain's
  registrar is only looked up when there is a domain id.

  Refs: RSRMID-3207
* **CNIC Registrar Module:** warn about DNSSEC only when disabling DNS Management 

  On the domain addons page, disabling ID Protection or Email Forwarding
  of a DNSSEC-signed domain showed the warning meant for disabling DNS
  Management, after a needless DNS zone lookup at the registry. The
  warning and the lookup now happen only when DNS Management is disabled.

  Refs: RSRMID-3207


### Performance Improvements

* **CNIC Registrar Module:** no development-environment check on every page 

  Admin and client area pages no longer resolve the WHMCS System URL's
  host on every load to detect our development environment, and no longer
  carry development-only JavaScript in their footer.

  Refs: RSRMID-3207

## 30.15.8 (2026-12-01)

### Bug Fixes

* **CNIC Registrar Module:** retry an owner change as a trade on .pt, .es, .gr and .hk too 

  An owner change on .pt, .es, .gr and .hk that the registry only accepts
  as a trade failed with an error. It's now repeated as a trade, as on
  .se, .nu, .lu and .it. On these TLDs any change of the owner's data is
  processed as a trade, even a phone number, and may be billable.

  Refs: RSRMID-3193

## 30.15.7 (2026-12-01)

### Bug Fixes

* **CNIC Registrar Module:** return no premium price to WHMCS if it lacks the price's currency 

  WHMCS' GetPremiumPrice got the premium cost prices in the CNR account
  currency even if WHMCS lacks that currency. WHMCS then takes the amount
  in its default currency, e.g. 11,819 EUR as 11,819 USD. No known WHMCS
  function uses it today; this is a safeguard.

  GetPremiumPrice now returns no price in that case, as the IBS module
  does, and the activity log names the currency to add, at most once a
  day per currency and registrar. The Domain Monitoring and Domain Import
  addons still name the missing currency themselves.

  Refs: RSRMID-3213

## 30.15.6 (2026-12-01)

### Bug Fixes

* **CNIC Registrar Module:** show premium domains as taken if WHMCS lacks their price's currency 

  If the currency of a premium price (the CNR account currency) wasn't
  configured in WHMCS, the availability check failed for its whole batch
  of up to 32 TLDs: every result fell back to WHOIS without pricing, so an
  available premium domain was offered at the regular TLD price (GitHub
  issue 272), and the results before the failing one were listed twice.

  Now only that domain is affected: it is reported as reserved, so WHMCS
  offers it neither for registration nor for transfer at the regular TLD
  price. The admin is notified as set in Incident Notification Mode, at
  most once a day per currency and registrar. Any other failure while
  checking one domain now affects only that domain as well.

  Refs: RSRMID-3165

## 30.15.5 (2026-11-30)

### Upgrade Notes

* **CNIC Domain Search Addon:** a custom Domain Search theme copied from 30.15.4 or earlier still shows the visitor switch
"Show domain suggestion based on my location" in html_components/Container/Search/additional-config.html.
It has no effect: remove it from your copy. The lookup provider's "Consider customer's ip address" decides.

Refs: RSRMID-3174
* **CNIC Domain Search Addon:** A custom theme copied from the v2 theme now runs like v2:
it gets the v2 fonts, the appearance settings, sorting by price and the
hidden page title and breadcrumb. Check its look after the update, and
set "base": "v1" in its theme.json to keep the previous behaviour.

Refs: RSRMID-3174


### Bug Fixes

* **CNIC Domain Search Addon:** apply the lookup provider's suggestion settings to name ideas 

  The lookup provider settings for suggestions (numbers, dashes, IDNs, the
  content filter, the client's IP address and language) didn't reach the
  addon's suggestions: WHMCS passes them only when it calls the registrar
  itself, so the addon requested every suggestion with all of them off. The
  addon now loads them; its own TLDs and paging still replace the lookup
  provider's TLD selection and maximum number of suggestions. The search
  option "Show domain suggestion based on my location" is gone: it never had
  an effect, and the lookup provider's "Consider customer's ip address"
  decides that now.
* **CNIC Domain Search Addon:** check at most 10 domains per bulk transfer, as the page says 

  The transfer texts promise "Up to 10 domains", but a bulk transfer checked
  every line at once, each with a cart call of its own. A search now checks
  the first 10 domains, lists the others and puts them back into the input,
  one per line, for the next search. An empty line between the domains no
  longer makes the search fail.

  Refs: RSRMID-3174
* **CNIC Domain Search Addon:** explain the transfer format in Portuguese, not German 

  The Brazilian Portuguese texts showed the German help for the transfer
  input's format.

  Refs: RSRMID-3174
* **CNIC Domain Search Addon:** keep text in the brand colour readable in the dark appearance 

  The v2 theme colours links, outline buttons and other accents with the
  reseller's brand colour. Picked for a light page, it is usually dark and
  nearly vanished on the dark surfaces, e.g. the "Whois lookup" link of a
  taken domain. Text now takes --ds-brand-text: the brand colour, and in the
  dark appearance the dark palette's readable accent. Fills keep the brand
  colour.

  Refs: RSRMID-3212
* **CNIC Domain Search Addon:** make "Suppress .com and .net tlds" work on name ideas 

  The switch is offered on Name ideas, but only the Search tab's handler read
  it, into a suggestion setting nothing used any more. Name ideas now leave
  out .com and .net; a .com or .net domain typed in full is still checked.

  Refs: RSRMID-3210
* **CNIC Domain Search Addon:** run a custom theme like the shipped theme it was copied from 

  With a custom theme path set, the addon ran the theme like v1, also a copy
  of the v2 theme: it lost the v2 fonts, the appearance settings, sorting by
  price and the hidden page title and breadcrumb, and a template the copy
  lacked broke its part of the page. A custom theme now runs like its base,
  the shipped theme it was copied from: "base" in its theme.json, else
  detected from its files (css/design-system.css is v2, css/style.css v1;
  with both, the v1-only template Container/Search/checkout-btn.html
  decides), else the Client theme setting. A template, text, font or main
  stylesheet the copy lacks loads from the shipped theme of that base,
  cached per addon version, so it follows updates. The settings show the
  base found under Custom theme path, also a stored path that leads to no
  theme, and the rows of one theme only follow it. The shipped themes have
  new versions, so browsers load their changed templates and texts.
* **CNIC Domain Search Addon:** show the search page's default of Include taken domains in settings 

  Until the setting is saved, the v2 theme hides taken domains, and the v1
  theme and a custom theme show them, but the settings showed it on for all.
  Both now read the same value, and the toggle follows a change of the
  client theme or the custom theme path while the setting is unsaved.

  Refs: RSRMID-3174
* **CNIC Domain Search Addon:** show the sticky mobile menu setting only for the v1 theme 

  Only the v1 theme has a sticky tab menu on mobile; the v2 theme shows a
  section selector instead. The setting is now listed as a v1 setting and
  hidden while the v2 theme runs, like the other settings of one theme only.

  Refs: RSRMID-3174
* **CNIC Domain Search Addon:** show the transfer check's outcome on transfer rows, in input order 

  The Transfer tab checks no availability, so every row was built as
  registered: each one said "This domain is already taken" and "Taken", even
  next to WHMCS' "You cannot transfer a domain that isn't registered", and a
  transfer in the cart said "It's available". The rows now say whether the
  transfer is being checked, is in the cart, or can't be done, with no status
  word, and keep the order the domains were entered in instead of being
  sorted by name. A domain whose transfer is in the cart says "Ready to
  transfer" on the other tabs too.

  Refs: RSRMID-3209
* **CNIC Domain Search Addon:** take a transfer's auth code only from the word after its domain 

  The transfer input stored each domain with its own name as the code until
  a code followed. A domain typed in upper case or as punycode then didn't
  match its name and was sent with itself as the code, without the "no
  transfer code" message. Now the word after a domain is its code; a dotted
  one only counts as the next domain if it ends in a TLD we sell, as codes
  may contain dots. Further words up to the next domain are ignored, a
  domain entered twice keeps its code, and a domain that can't be read is
  left out together with its code.

  Refs: RSRMID-3174
* **CNIC Domain Search Addon:** take search terms as entered, title the page in the client's language 

  The search page passed the posted values through PHP's FILTER_SANITIZE_STRING,
  deprecated since PHP 8.1, on top of the HTML encoding WHMCS applies to every
  request value, and three places decoded the result again. It now restores
  the search terms, name idea candidates and paging cursors as entered, once;
  the other values stay as WHMCS encodes them. Search logs, in the activity
  log and through a cnic_logSearch hook, get the terms HTML-escaped. A search
  posted from WHMCS' own domain form with its Transfer button opened the
  Search tab instead of the Transfer tab, and a search term with "&" lost its
  rest on the way. The page title came from the v1 theme's texts and was
  empty for a language without a file of its own, e.g. French or WHMCS'
  "portuguese"; it now comes from the active theme's texts in WHMCS' active
  language, the language override included, and falls back to English.

  Refs: RSRMID-3174

## 30.15.4 (2026-11-30)

### Upgrade Notes

* **CNIC Domain Search Addon:** The Marketplace tab of the Domain Search addon is now shown only while premium domains are enabled in WHMCS (Configuration > System Settings > Domain Pricing). If you sell aftermarket domains, turn premium domains on there, or the Marketplace stays hidden. Aftermarket orders paid while premium domains were off fail at registration: cancel and refund them, and the client orders again.

Refs: RSRMID-3182, RSRMID-3183


### Bug Fixes

* **CNIC Domain Search Addon:** name the lookup provider as in WHMCS' list of registrars 

  The Lookup Provider section said "IS CentralNic Reseller" for every one of
  our registrar modules, also for a wrapper such as cnic2, and didn't name
  any other provider. It now names the configured one as WHMCS' list of
  registrars does, e.g. "CNR 2 v30.15.2" or "Standard WHOIS" (another
  vendor's registrar by its module name), and follows a change made in the
  Choose Lookup Provider dialog at once. One of our modules counts as lookup
  provider only while WHMCS uses a registrar for lookups.

  Refs: RSRMID-3205
* **CNIC Domain Search Addon:** show suggestions and TLD prices again on PHP 8 
  - Domain suggestions failed with an internal server error for every
    search: the registrar lists a few TLDs with a leading dot (e.g. ".it"),
    which made the IDN conversion throw on PHP 8. Such entries are now read
    without the dot.
  - The TLD price list failed when a TLD has no price for its first
    registration period. Such a TLD is now left out, as one without a
    register or renew price always was.

  Refs: RSRMID-3204
* **CNIC Domain Search Addon:** show the Marketplace only with premium domains, keep category flags 
  - Aftermarket domains are sold as premium domains: the Marketplace tab,
    the aftermarket search and the admin's Aftermarket feature now follow
    WHMCS' Premium Domains setting, also when it is turned off under Domain
    Pricing. While it is off, the admin shows Aftermarket off and disabled,
    and its stored state and position are kept: turned on again, the
    Marketplace comes back after the feature it followed.
  - Turning premium domains off with the addon's own toggle also switches
    Aftermarket off, and so does choosing a lookup provider without premium
    support in the addon, as WHMCS' own dialog does.
  - Editing a category no longer drops its "active by default" flag, and
    categories edited before count as active by default again; the client
    search no longer fails on such a category. A blank category name is
    refused, and saving a category without changes no longer reports a
    failure.
  - Feature moves stay as made while they are saved, and quick moves are
    saved in the order made.
  - A setting switch whose save failed goes back to its stored state, and
    the admin area tells why Aftermarket stays off or is hidden.
* **CNIC Registrar Module:** buy an aftermarket domain only at the price the client was charged 
  - An aftermarket purchase without a known price (no bid stored at checkout
    and no premium cost from WHMCS) is refused before any API call, instead
    of being sent with BID=0.00 and rejected after the client had paid.
  - An aftermarket order that records no premium cost is refused instead of
    being bought at the seller's price: most likely Premium Domains was off
    in WHMCS when the domain was added to the cart, so the client paid the
    regular fee. The error says to check the invoice and, if so, to cancel
    and refund the order and have the client order again with premium
    domains on: re-pricing the order doesn't help.

  Refs: RSRMID-3183
* **CNIC Registrar Module:** let an aftermarket domain into the cart only while premium is on 

  The add-to-cart check made a listed domain orderable whenever its price was
  in the session, also from a search made before Premium Domains was turned
  off. Such a domain now shows as taken, as the cart would charge the
  regular fee.

  Refs: RSRMID-3183

## 30.15.3 (2026-11-27)

### Bug Fixes

* **CNIC DNS Manager Addon:** name the module as its folder in whmcs.json, for "Use App" 

  "Use App" in WHMCS' Apps & Integrations failed with "Invalid Module
  Name": WHMCS activates the module named in whmcs.json, which was
  cnicdnsmanager-addon.

  Refs: RSRMID-3203
* **Software Bundle:** name the addons as their folders in whmcs.json, for "Use App" 

  "Use App" in WHMCS' Apps & Integrations failed with "Invalid Module
  Name" for the Admin Config, Reseller DNS, Domain Monitoring, Domain
  Search and Pricing Import addons: WHMCS activates the module named in
  whmcs.json, which carried an "-addon" suffix.

  Refs: RSRMID-3203

## 30.15.2 (2026-11-26)

### Bug Fixes

* **CNIC Registrar Module:** accept registrants from Åland and the EU's outermost regions 

  The EU check behind the .eu and .it validation knew only the 27 member states,
  so a registrant whose country is the Åland Islands, French Guiana, Guadeloupe,
  Martinique, Réunion, Mayotte or Saint-Martin was rejected, e.g. a non-EU
  citizen living in Réunion registering a .eu domain. These are part of the EU
  (Article 355 TFEU) and now count.

  RSRMID-3197

## 30.15.1 (2026-11-25)

### Bug Fixes

* **CNIC Domain Import Addon:** link the homepage to www.centralnicreseller.com 

  It still pointed to www.hexonet.net.

  Refs: RSRMID-3196
* **CNIC Migration Addon:** send support requests to middleware@centralnic.com 

  The Support button mailed diagnostic data to the obsolete HEXONET address
  middleware@hexonet.net, and the addon's support link pointed to
  hexonet.support. Both now go to CentralNic Reseller.

  Refs: RSRMID-3196

# 30.15.0 (2026-11-25)

### Upgrade Notes

* **CNIC Registrar Module:** Domain trades are now billed by the daily cron job once the
trade has completed, at what CentralNic Reseller booked for it, instead of
at the contact save. Invoices or to-do items for trades therefore come with a
delay of up to a day after completion. The cron job is part of the cnic
registrar module's hooks, so the cnic registrar has to be activated. Trade
invoices are now taxed if the WHMCS tax settings apply tax to domains.

Refs: RSRMID-3158
* **CNIC Registrar Module:** Update the cnicN wrapper registrar modules (e.g. cnic1, cnic2) together with this release. Older wrappers lack the new "Domain Owner" page and the resend commands, which are then not offered for their domains.

Refs: RSRMID-3146


### Bug Fixes

* **CNIC Registrar Module:** bill domain trades on completion, at the booked cost plus margin 

  The trade invoice or to-do item was created at the contact save, before the
  save ran, on every save for a trade TLD: also for saves that failed, left the
  owner unchanged, or whose trade was later denied, expired or replaced. CNR
  charges a trade only once it completed, days later for one that needs approval.

  A contact save now goes without ACCEPT-TRADE. Only when the API answers that
  the change needs a trade, it is repeated with ACCEPT-TRADE=1, and the request
  is recorded for the domain. So a save that leaves the owner unchanged no
  longer fails on .at ("Frame contains no update operation"), and a change the
  registry takes as a plain update is no longer charged as a trade.

  A daily cron job bills each recorded trade once it completed: once the
  reseller account has a TRADE_DOMAIN_<TLD> booking for the domain and the owner
  has changed - or two or more bookings came up, for trades back to the owner
  before. The invoice is for the booked cost plus the trade margin of the
  registrar settings, in the client's currency, converted with the WHMCS
  exchange rates; without one the admin gets the to-do item instead. A fixed
  amount margin is in the WHMCS default currency. The invoice is taxed like
  WHMCS' own domain invoices, if tax is enabled and applied to domains. Each
  booking is billed once; a record without a completed trade is removed after
  30 days.

  A save the API runs as a plain update is not billed, also not on a trade TLD
  where it changes the owner (e.g. .at on OT&E): no trade is booked for it.
* **CNIC Registrar Module:** buy aftermarket IDNs by their punycode name 

  WHMCS passes an IDN in unicode, and BuyDomain sent it that way. Sedo takes
  IDNs in ACE form only, and CNR's BuyDomain passes DOMAIN on to Sedo without
  converting it, so buying an aftermarket IDN would likely fail after the client
  paid. BuyDomain now sends WHMCS' domain_punycode, which works either way.

  Whether BuyDomain accepts both spellings like AddDomain, and if not to add
  it, is asked in GDOM-5279.

  Refs: RSRMID-3188
* **CNIC Registrar Module:** find aftermarket IDNs at checkout 

  The aftermarket session cache was keyed by the search result's domain, which
  WHMCS gives in punycode for an IDN, while WHMCS stores the ordered domain in
  unicode. Checkout didn't find an IDN in the cache, so it wasn't marked as an
  aftermarket domain and was registered with AddDomain instead of bought.

  The cache is now keyed by the domain in unicode, lowercase, on every side.

  Refs: RSRMID-3188
* **CNIC Registrar Module:** price aftermarket domains with WHMCS' exchange rates 

  The aftermarket search converted the TLD's transfer price into the reseller
  account's currency with CNR's exchange rates, and WHMCS converted the sum back
  into the client's currency with its own - so the transfer part drifted, and a
  WHMCS currency CNR doesn't know (541 Unknown Currency) left the Aftermarket tab
  empty, logged only.

  The transfer price is now converted with WHMCS' rates, looked up once per TLD,
  and with CNR's only where WHMCS has no rate. For an account currency WHMCS
  doesn't have, the price is given in the WHMCS default currency instead of
  showing nothing, while BuyDomain still bids in the account currency: the bid is
  stored with the order at checkout. Without a rate at WHMCS or CNR, one search
  result tells why rather than none. A TLD without a transfer price no longer
  takes the previous domain's, and a bid like 1.10 is no longer rounded up to
  1.11.

  Refs: RSRMID-3188
* **CNIC Registrar Module:** send all additional domain fields with a contact save 

  On a contact save from a form that posts the additional domain fields, only
  the fields whose value changed were sent. A registry may need them for the
  new owner contact of an owner change, e.g. .ro's ID card number, so such a
  save failed with "Missing X-RO-Extensions" unless the client changed the
  field too. All posted fields are sent now, the unchanged ones included.

  Refs: RSRMID-3158
* **CNIC Registrar Module:** show the admin domain buttons for the state after a command 

  WHMCS calls cnic_AdminCustomButtonArray twice per admin domain page view:
  before it runs a registrar action and again to draw the buttons. The second
  call returned the first result, so after a module button ran, the page still
  offered the buttons from before it: "Suspend" instead of "Unsuspend", the
  transfer out buttons for a request already answered, a resend button for an
  owner change that changed meanwhile. The first result is now reused only on
  page views without an action.

  Refs: RSRMID-3146
* **Dependencies:** bump esbuild from 0.27.7 to 0.28.2 

  Bumps [esbuild](https://github.com/evanw/esbuild) from 0.27.7 to 0.28.2.
  - [Release notes](https://github.com/evanw/esbuild/releases)
  - [Changelog](https://github.com/evanw/esbuild/blob/main/CHANGELOG.md)
  - Commits


### Features

* **CNIC Registrar Module:** show and manage contact validation, verification and owner changes 
  - a "Domain Owner" page in the client area, in every theme: the owner's email
    verification with its suspension deadline, a pending owner change with the
    requested new owner and its approval deadline, and what to do about them
  - a short notice on the domain overview, and the contacts' validation issues
  - resend the verification email or the outstanding approval email from the
    client and the admin area
  - the requested new owner shown read only in the admin area and the WHMCS API;
    its data is ignored on save. Our addons get the current contacts only, so the
    domain import costs no extra lookups; its API calls are logged under the addon
  - fix the contact type filter on save matching e.g. any type starting with
    "Registrant"
  - the domain pages skip the status lookups for a domain that isn't at the
    registrar (yet or any more), and a failed lookup isn't repeated within the
    same page view

## 30.14.2 (2026-11-23)

### Bug Fixes

* **Dependencies:** bump phpseclib/phpseclib from 4.0.3 to 4.0.4 

  Bumps [phpseclib/phpseclib](https://github.com/phpseclib/phpseclib) from 4.0.3 to 4.0.4.
  - [Release notes](https://github.com/phpseclib/phpseclib/releases)
  - [Changelog](https://github.com/phpseclib/phpseclib/blob/master/CHANGELOG.md)
  - Commits

## 30.14.1 (2026-11-16)

### Upgrade Notes

* **CNIC Registrar Module:** After updating, end all active client sessions (for example
by clearing the PHP session storage) so that no cart keeps a domain price
from before the update.


### Bug Fixes

* **CNIC Registrar Module:** price aftermarket domains from the registrar listing only 

  Adding an aftermarket domain to the cart now uses the price the registrar
  listed for that domain. Prices sent with the add-to-cart request are
  ignored, and domains that were not part of an aftermarket listing go
  through the regular availability check.

# 30.14.0 (2026-11-12)

### Bug Fixes

* **CNIC Admin Config Addon:** restore titles, buttons and alerts in the WHMCS 9.1 iris theme 

  With the iris admin theme the configuration pages showed an invisible page
  title, colourless action buttons and plain uncoloured alerts, and the
  dashboard ran wider than the page. Titles, buttons and success, error and
  info messages now display in their intended colours, the pages fit the
  content area, the "Recently Configured TLDs" shortcuts show their full label,
  and the TLD lookup field and its "Configure Fields" button stay aligned.
* **CNIC Migration Addon:** avoid PHP 8.4 deprecation notices 
* **CNIC Migration Addon:** fit the EPP Codes tab to the page in the WHMCS 9.1 iris admin theme 
* **CNIC Pricing Import Addon:** avoid PHP 8.4 deprecation notices 
* **CNIC Registrar Module:** price aftermarket domains with the next available transfer fee 

  When a TLD has no transfer price for its shortest registration period, the
  domain search now adds the transfer price of the next period that has one to
  an aftermarket domain's price, instead of showing the price without it.
* **CNIC Registrar Module:** redesign the dashboard widget for the WHMCS 9.1 iris admin theme 

  The account balance widget on the admin dashboard now shows the logo, an
  "Up to date" or "update available" badge, the balance in large type with the
  reseller account below it, and the installed version in a footer. It fits
  narrow dashboard columns without cutting off the balance or the logo, and
  matches both the new iris admin theme and the classic blend theme.

  A negative account balance is now shown in red as intended.
* **CNIC Registrar Module:** translate the .dk domain fields into all languages 

  The .dk registrant fields (CVR number, P number, secondary email, mobile
  phone, sole proprietorship and the Punktum dk user agreement) are now
  translated into Arabic, Dutch, French and Spanish, and their Yes/No choices
  are translated in every language.
* **CNIC SSL Module:** avoid PHP 8.4 deprecation notices 
* **CNIC SSL Module:** reject a CSR without subject details as invalid 

  A certificate signing request without subject details is now rejected with
  "Invalid CSR" instead of failing with an error.


### Features

* **CNIC Registrar Module:** .dk improvements and format checks for additional domain fields 

  .dk domains:
  - The registrant type and CVR number are prefilled from the client's company
    name or VAT number.
  - A domain whose registration is still pending at Punktum dk links from the
    admin domain page to its registration events in the CNIC Configuration addon.

  Additional domain fields (with "Additional Fields Validation" enabled):
  - The shopping cart now checks phone numbers, email addresses and dates before
    the order is placed, for every domain in the cart and also at checkout.
  - Fields the registry does not allow for the chosen registrant type, such as a
    .dk CVR number for an individual, are reported in the cart instead of
    failing the registration.
  - A new Validation tab in the CNIC Configuration addon lets you set simple
    format rules per field (characters, length, fixed start like a country code)
    without regular expressions, try them out, and turn single checks off.
    Customers see the rule as a hint under the field.
  - Values removed from an existing domain no longer come back as prefilled
    defaults on the domain pages.
  - .eu: individuals with an Icelandic, Liechtenstein or Norwegian citizenship
    or address are accepted.
* **CNIC Registrar Module:** support PHP 8.4 

  The module and its add-ons now run on PHP 8.4 as well as 8.3; PHP 8.3 remains
  the minimum. On PHP 8.4 the ionCube Loader for PHP 8.4 is required. On any
  other PHP version the admin area keeps showing a notice naming the supported
  versions instead of failing.

## 30.13.4 (2026-11-10)

### Upgrade Notes

* **CNIC Pricing Import Addon:** Import your cPanel hosting products again to correct their prices. Hosting services you have already sold keep their old, too low price: open each service, tick "Recalculate on Save" and save, so that its next invoice uses the new price. To import hosting from an additional account, first add a cPanel hosting server with that account's username.

Refs: RSRMID-3156
* **CNIC Hosting Module:** Open the Module Settings of your cPanel hosting products. If Package or Default Location shows "CheckHosting - Authorization failed" or is empty, select the package and location again and save. Hosting orders that failed to set up can be set up again with the "Create" button of the service.

Refs: RSRMID-3156


### Bug Fixes

* **CNIC Hosting Module:** make cPanel hosting work with your CentralNic Reseller account again 

  Since version 30.0.4, cPanel hosting could not connect to CentralNic Reseller. Creating, suspending and terminating hosting accounts, the cPanel login and the account details all failed with "Authorization failed", and welcome emails were sent without the server and login details. Hosting now uses the account set up in the CNIC registrar module again.

  Hosting now also works with your additional CentralNic Reseller accounts, the ones set up in the registrar modules cnic1, cnic2 and so on. Enter the account's username as the username of the hosting server, and that server uses the account. A hosting server without a username uses the account of the CNIC registrar module, as before.

  In a hosting product's Module Settings, the Package and Default Location lists failed with the same error, and saving the product replaced the chosen package and location with the error text. The lists load again and show the packages of the server's account. If they can't be loaded, the saved package and location are kept and the reason is shown next to the field.

  The "Test Connection" button of the hosting server now checks the connection to CentralNic Reseller, and tells you when no registrar module uses the server's username.
* **CNIC Pricing Import Addon:** price cPanel hosting by its monthly cost 

  CentralNic Reseller charges cPanel hosting per GB of disk space per month. The Products & Pricing Import took that monthly cost for a yearly one, so imported hosting products were priced at a twelfth of their cost, and products you had priced by hand showed a far too high margin. The import now shows the yearly cost, twelve times the monthly cost, and calculates prices and margins from it.

  Packages are now priced by their exact disk space; a 7500 MB package was priced as 8 GB. Packages with unlimited disk space are no longer offered for import at a price of 0. If your account has no cPanel hosting price, the import says so instead of failing to load.

  Hosting can also be imported from your additional CentralNic Reseller accounts (registrar modules cnic1, cnic2, ...): choose the registrar above the list. The imported products are assigned to a server group with that account's hosting server, so that WHMCS sets them up in that account. Each package is one product, so importing it from another account moves the product to that account; services you have already sold stay with their account. If two registrar modules use the same username, the import tells you, because their hosting servers could not be told apart.

  Rounding prices, for example to x.99, no longer adds 1.00 to the price in your default currency. This also applied to SSL certificates.

## 30.13.3 (2026-11-05)

### Bug Fixes

* **Dependencies:** bump phpseclib/phpseclib from 4.0.2 to 4.0.3 

  Bumps [phpseclib/phpseclib](https://github.com/phpseclib/phpseclib) from 4.0.2 to 4.0.3.
  - [Release notes](https://github.com/phpseclib/phpseclib/releases)
  - [Changelog](https://github.com/phpseclib/phpseclib/blob/master/CHANGELOG.md)
  - Commits

## 30.13.2 (2026-10-28)

### Bug Fixes

* **CNIC DNS Manager Addon:** keep long records editable and stop showing the platform nameserver 

  A long record, such as a DKIM key, no longer stretches the DNS records list wider than the page, so the Save button of the record form stays in view.
  The zone settings no longer show the primary nameserver of the DNS platform, which confused clients of resellers using their own nameservers.
  The record form is easier to read, and Web Forwarding shows a single button to add the first forwarding.

## 30.13.1 (2026-10-16)

### Bug Fixes

* **CNIC Registrar Module:** stop .ca orders that hide WHOIS data for organisations 

  CIRA only allows hiding contact data from public WHOIS for individual
  registrants. When "Additional Fields Validation" is enabled in the registrar
  settings, checkout now tells the customer this for any other legal type,
  instead of the registration being rejected by the registry.

# 30.13.0 (2026-10-15)

### Upgrade Notes

* **CNIC DNS Manager Addon:** DNS records are saved one at a time when clients save or
delete a record; the "Save Changes" and "Cancel Changes" buttons are gone.

Refs: RSRMID-3129, RSRMID-3130, RSRMID-3131


### Features

* **CNIC DNS Manager Addon:** redesign the client area with per-record editing 

  The DNS Manager and Web Forwarding pages have a new, cleaner design that
  also works well on phones.

  DNS records are listed as plain rows with their type, value and a readable
  TTL. Clients can search, filter by record type, sort by column and page
  through large zones. Adding and editing a record use one form: it shows
  labels and examples for the selected record type, a summary of what the
  record does ("www.example.com points to 192.0.2.10") and a choice of TTL,
  and it can be saved once the input is valid. Deleting asks for confirmation.

  Each change is saved straight away: a confirmation appears, the saved
  record is highlighted briefly, and nothing changes if saving fails.

  Zone settings (SOA), import and export open from the toolbar. On phones,
  records are tappable cards, forms open as bottom sheets and Add record stays
  at the bottom of the screen. The pages can be used with the keyboard alone.

  Web forwardings are listed in a table with Edit and Delete. The form offers
  the forwarding type as three options, shows the domain next to the source
  host name and summarises the forwarding before it is saved. Forwardings no
  longer show the domain twice in their name.

  All texts are available in English, German, Italian and Arabic.

# 30.12.0 (2026-10-15)

### Features

* **CNIC DNS Manager Addon:** let clients edit the SOA of existing DNS zones 

  Existing zones could only have their SOA changed per zone in the
  CentralNic Reseller control panel, which WHMCS resellers and their
  customers don't have access to.

  The DNS Manager now has an SOA Settings panel for zones on cnic and its
  wrapper registrars. It shows the current SOA, lets clients change RName,
  Refresh, Retry, Expire and Minimum TTL within the ranges the control panel
  validates (ModifyDNSZone::SOA_RANGES), and sends only the changed fields
  through ModifyDNSZone. The MName stays read-only and the serial is left to
  the DNS platform. Each change is written to the activity log. The new
  addon setting "Allow clients to edit SOA" (default on) turns the panel off.

  The SOA, import/export and add record panels now share one compact layout:
  the toolbar buttons show which panel is open and only one panel is open at
  a time, import and export take a third of the previous height, and the type
  select matches the height of the text inputs, in the panels and table rows.

  Refs: RSRMID-3128

# 30.11.0 (2026-10-15)

### Features

* **CNIC DNS Manager Addon:** add SOA Refresh, Retry, Expire and MinTTL settings for new DNS zones 

  The DNS Manager addon only allowed customizing SOA RNAME and MNAME for new
  DNS zones, and the CentralNic Reseller control panel only offers SOA
  overrides per zone, so resellers had no way to set SOA timing defaults.

  New optional addon settings SOA Refresh, Retry, Expire and MinTTL are passed
  to AddDNSZone when set within the ranges the control panel validates;
  empty or out-of-range values fall back to the API defaults. Existing zones
  are not touched. A lower MinTTL shortens how long resolvers cache negative
  answers, e.g. for the DNSSEC keys after signing a zone.

  Refs: RSRMID-3127

## 30.10.2 (2026-10-14)

### Upgrade Notes

* **CNIC DNS Manager Addon:** If the "KeyDNS Nameservers" setting of a CNIC registrar module contains an invalid entry, WHMCS will refuse to save that module's settings until the entry is corrected or the field is emptied to use the default nameservers.


### Bug Fixes

* **CNIC DNS Manager Addon:** send clients to their domain list when a domain cannot be managed 

  When the DNS Manager is opened for a domain that cannot be managed there, for example a domain of another client account, a domain without DNS management or one not managed through a CentralNic registrar module, the client is now taken to their domain list. Previously they landed on the client area home page, and every such request added a 'requested template file ".tpl" which could not be found' entry to the WHMCS Activity Log. The redirect works with every Friendly URLs setting and for WHMCS installations in a subfolder.

  The DNS Manager no longer shows unreadable nameservers in its "This zone is not active" notice, and no longer reports a zone as inactive because of them. The "KeyDNS Nameservers" setting of the CNIC registrar module and of its additional account modules (cnic1, cnic2, ...) now ignores entries that are not valid nameserver hostnames, and uses the default nameservers ns1.dnsres.net, ns2.dnsres.net and ns3.dnsres.net when no valid entry is left. Saving the registrar settings with an invalid entry, for example nameservers separated by semicolons or spaces instead of commas, is now refused with a message naming the entry, so that it can be corrected.

## 30.10.1 (2026-10-13)

### Bug Fixes

* **CNIC DNS Manager Addon:** only let clients manage DNS of their own domains 

  The DNS Manager now checks that a domain belongs to the logged-in client before it shows or changes the domain's DNS records, web forwarding or zone file. Opening the DNS Manager for a domain of another client account, for example through an old link or after switching between client accounts, now returns to the client area instead of failing with "The domain name input is empty". We recommend installing this update.

  Web forwarding now also works for domains assigned to an additional CentralNic Reseller account (wrapper registrar modules such as cnic1 and cnic2). Until now the Web Forwarding page returned to the client area for these domains.
* **CNIC Registrar Module:** no checkout error when the session expired with a contact selected 

  Checkout no longer ends on a "Forbidden" error page when the client's session expired, or the client logged out in another browser tab, while an existing contact was selected for the domain registration. WHMCS now continues with its usual checkout flow and asks the customer to log in or complete the required details.

# 30.10.0 (2026-10-08)

### Features

* **CNIC SSL Module:** smoother certificate reissue and reliable wildcard certificates 

  Reissuing an SSL certificate is now easier and clearer for your customers, and wildcard certificates work correctly from order to reissue.

  Reissue
  - The Reissue screen is fully translated, with a short explanation of what happens next.
  - Customers see a confirmation after submitting a reissue, or a clear error message if it fails.
  - Wildcard certificates can now be reissued successfully.
  - The link in the reissue notification email now points to the right page.
  - Phone and fax numbers sent with a reissue are formatted correctly, so they are no longer rejected.
  - Certificates stay linked to the correct active certificate after a reissue, including for existing orders.

  Wildcard certificates
  - The CSR generated for wildcard domains is now correct.
  - HTTP validation is no longer offered for wildcard domains, as it is not possible for them.
  - Wildcard certificate types are now shown with the right specifications.

  Administration
  - Admins can now change the remote order ID of a certificate in the admin area.

  Compatibility and pricing
  - Works with the updated phpseclib 4 library.
  - The Pricing Import add-on now imports SSL prices correctly when they are quoted per day or month instead of per year.

## 30.9.3 (2026-10-01)

### Bug Fixes

* **CNIC Registrar Module:** show a clear error when the cron runs on an unsupported PHP version 

  The WHMCS cron can run with a different PHP version than your website, for
  example the server's default command line PHP. When that version was not
  supported (PHP 8.3 is required), domain synchronisation tasks such as the
  Domain Transfer Status Synchronisation stopped with the misleading error
  'Class "CNIC\ClientFactory" not found'. The module now reports the actual
  reason as the domain's synchronisation error, including the PHP version and
  PHP binary the cron runs with, so you know to point the cron job at PHP 8.3.

  RSRMID-3104

## 30.9.2 (2026-09-30)

### Bug Fixes

* **CNIC Registrar Module:** always include the owner contact in domain transfers (e.g. .com/.net) 

  Registries now require an owner contact when a domain transfer is requested
  (registry compliance requirements incl. NIS2 and escrow deposit, live since
  28 September 2026). Transfers for domain extensions using the email based
  transfer authorization (FOA) were sent without contacts, so transfers of
  Verisign domains such as .com and .net failed with "Missing required
  attribute; Registry requires owner contact on transfer". Transfers now include
  the owner contact wherever the domain extension requires it.

  RSRMID-3101

## 30.9.1 (2026-09-29)

### Bug Fixes

* **CNIC Registrar Module:** send the correct IDN language for IDN registrations and transfers 

  Language settings reported for a domain extension were not picked up, so
  registrations and transfers of internationalized domain names (IDNs) could be
  submitted without the required language. The module now detects these settings
  reliably and sends the matching IDN language to the registry.

  RSRMID-3102

# 30.9.0 (2026-09-28)

### Upgrade Notes

* **CNIC Admin Config Addon:** The showtranslationkeys URL parameter of the shopping cart has been removed. Translation keys and texts of the additional domain fields are now managed in CNIC Configuration > TLD Additional Fields > Translations.


### Features

* **CNIC Admin Config Addon:** translate additional domain fields per client language 

  You can now change the texts of a TLD's additional domain fields for each
  client language, for example to explain "Sole Proprietorship" to your
  Danish customers in your own words.

  Open CNIC Configuration > TLD Additional Fields, load a TLD and switch to
  "Translations":

  - pick a client language and edit the label, help text and dropdown
    options of each field, with the English original shown for reference
  - a live customer view shows the field the way your customers see it in
    the shopping cart
  - find a text by searching, and filter for texts that are not translated
    yet or that you have customised
  - the language list shows how much of each language is translated
  - reset any text to its default with one click

  Your texts are saved in the standard WHMCS language override file
  lang/overrides/<language>.php, so module and WHMCS updates keep them.
  Your own entries in that file stay as they are. Translations and
  default values apply while the TLD is assigned to the CNIC registrar
  module or one of its wrapper modules.

  Danish and German texts have been added for the .DK fields.

  Refs: RSRMID-3098

## 30.8.1 (2026-09-24)

### Bug Fixes

* **CNIC Admin Config Addon:** show current registry fields when loading a TLD 

  When you load a TLD on the TLD Additional Fields page, its additional
  fields are now fetched fresh from the registry. Registry changes show up
  right away on this page and in your shopping cart, instead of up to 24
  hours later.

  Selecting a TLD now loads its fields immediately. Use "Configure Fields"
  to reload the TLD you already have selected.

  If the registry can't be reached, the page and cart keep showing the
  last known fields.

# 30.8.0 (2026-09-16)

### Features

* **CNIC Registrar Module:** show .DK model and Punktum dk opt-in URL in admin panel 

  Adds two .dk rows to the domain configuration page, showing the domain's Punktum dk management model without needing to log in to a CentralNic account.

  A badge shows whether the domain is REGISTRAR or REGISTRANT managed. Since .dk moved to the Registrar Model on 2026-07-01, domains registered before that date remain registrant managed until transitioned, with registry-side restrictions on what can be changed.

  When registrant opt-in is required, the opt-in URL is shown with a copy button so it can be forwarded directly to the registrant, covering pending registrations, transfers and existing domains being transitioned to the Registrar Model.

# 30.8.0 (2026-09-16)

### Features

* **CNIC Registrar Module:** show .DK model and Punktum dk opt-in URL in admin panel 

  Adds two .dk rows to the domain configuration page, showing the domain's Punktum dk management model without needing to log in to a CentralNic account.

  A badge shows whether the domain is REGISTRAR or REGISTRANT managed. Since .dk moved to the Registrar Model on 2026-07-01, domains registered before that date remain registrant managed until transitioned, with registry-side restrictions on what can be changed.

  When registrant opt-in is required, the opt-in URL is shown with a copy button so it can be forwarded directly to the registrant, covering pending registrations, transfers and existing domains being transitioned to the Registrar Model.

## 30.7.1 (2026-08-31)


### Bug Fixes

* **cnic admin config addon:** improve TLD additional fields configuration

* the TLD additional fields page now explains why no fields are available instead of always showing "No Additional Fields Required", including when the TLD is not assigned to a CNIC registrar module or when the registrar lookup fails; TLDs from additional CNR accounts (wrapper modules) can now be configured as well, which previously only worked for the main account, and the same applies to the DNS zone overview
* "Load Traditional PHP Code for Additional Fields" now works for registry dropdown fields such as .co.ae, .dk and .it, and generated configurations are accepted by WHMCS without internal helper data, with the correct TLD keys and conditional requirements; the instructions now use resources/domains/additionalfields.php instead of dist.additionalfields.php, which is overwritten by WHMCS updates and should not be edited
* TLD selection and lookup handling now supports TLDs with or without a leading dot, prevents duplicate entries and repeated lookups, clears stale fields after a failed lookup, and no longer shares cached field definitions between different CNR accounts 

# 30.7.0 (2026-08-17)


### Features

* **domain search addon:** Domain Search v2 - new client theme, on-device name ideas, redesigned admin

Second generation of the domain search add-on, aimed at resellers who embed
it as their storefront search.

Client theme v2 (new)
* New `client_theme_v2` storefront theme alongside the existing one: landing
  state with hero copy, featured TLD pricing cards and promotions, and an
  app-style Search / Transfer / Whois / Aftermarket mode switcher.
* Result rows rebuilt - inline premium/aftermarket badges, honest price
  suffixes when renewal matches registration, collapsed runs of taken
  domains, best-match priority and a confident whois summary.
* Mobile-first: condensed sticky search shell, single-row toolbar, bottom
  sheets for filters and sorting stacked above a sticky priced cart bar.
* Appearance tokens drive radii, spacing, dividers, glass materials and dark
  mode; RTL plus all four shipped languages (en/de/ar/pt-BR) updated.
* Optional hiding of the host page title and breadcrumb so the add-on owns
  the page.

Semantic name ideas
* New `src/domain-ideas` engine generates keyword-relevant domain ideas in
  the browser: thesaurus/synonym shards, a trained phrase-fluency model, and
  relevance + scoring passes, so suggestions read like real names instead of
  keyword mashups. Shards are bundled at build time - no extra round trips.
* Server side only plans and trims the work: `SuggestionRequestPlanner`,
  `SemanticCandidatePayload` and the registrar-side `SuggestionEnhancer`.
  Client-generated candidates no longer force an availability batch.
* Zones are ordered by the reseller's configured priority, spotlights first;
  featured zones stay reachable for semantic candidates.
* Progressive loading streams results in groups behind a kinetic word-level
  loader, with bounded auto-load and recovery from stalled requests.
* Price filtering on results, with matching sort and filter controls.

Admin
* Schema-driven settings page (`SettingsSchema`) with grouped, conditional
  fields replacing the old flat form and jQuery-UI accordion.
* Shared cnic admin design-system base, consumed by domain search: flat pill
  navigation, consistent settings rows, loading placeholders, visible focus
  rings, and layouts that survive narrow viewports.

Also
* Fix BalanceWidget redeclaration SyntaxError on the admin dashboard.
* PHPUnit coverage for the suggestion planner, payload, enhancer, pricing
  service and common helper; Node tests for idea generation, keyword
  handling, price filter, progressive load groups, whois summary and zone
  ranking.
* APPEARANCE.md customisation guide, README/CONTRIBUTING refresh, marketplace
  listing drafts, and asset versioning for cache-busting client bundles. 

## 30.6.6 (2026-08-07)


### Bug Fixes

* **cnic registrar module:** improve formatting of registration periods in ZoneInfo class 
* **cnic registrar module:** prevent invalid expiry dates from being synced to WHMCS

The Domain Sync could store an unusable expiry date on a domain when the API returned a renewal, paid-until or expiration date that could not be interpreted. Affected domains ended up with an expiry date of 1969-12-31 or 1970-01-01 (depending on the server's timezone), or with the current date, and WHMCS applied that value to the domain's Next Due Date and Next Invoice Date as well when "Set Next Due Date on Sync" is enabled. As a follow-up, WHMCS moved those domains to Expired, Grace or Redemption, cancelled or re-created their renewal invoices, and - if "Suspend Domain on Expiration" is enabled - the domain got suspended at the registry even though it was still paid for.
A second case affected domains using renewal mode RENEWONCE on TLDs that do not publish explicit renewal periods (for example .nl): the calculated expiry date could fall back to 1970 or lose the renewal period entirely.
With this release, the Domain Sync no longer derives an expiry date from data it cannot interpret. It reports the affected domain instead - visible in the module log and in the Domain Synchronisation cron report - and leaves the domain's expiry date, next due date and status untouched. For RENEWONCE domains, a renewal period of 1 year is now used when the TLD does not provide one, and the expiration date returned by the API is used if the renewal calculation fails.
Please note that this fix prevents new incorrect data only. Domains that already carry a wrong expiry date need to be corrected: set their status back to Active first (the Domain Sync only processes Active and Pending Registration domains), then re-run the Domain Sync or the Expiry Date Bulk Sync, and check your WHMCS system or registrar account for domains that were suspended by mistake. 
* **deps:** bump phpseclib/phpseclib from 3.0.55 to 3.0.56

Bumps [phpseclib/phpseclib](https://github.com/phpseclib/phpseclib) from 3.0.55 to 3.0.56.
- [Release notes](https://github.com/phpseclib/phpseclib/releases)
- [Changelog](https://github.com/phpseclib/phpseclib/blob/master/CHANGELOG.md)
- Commits 

## 30.6.5 (2026-08-05)


### Bug Fixes

## 30.6.4 (2026-07-28)


### Bug Fixes

* **cnic registrar module:** hide registrar lock UI for TLDs without transfer lock
WHMCS renders the "Domain Currently Unlocked!" alert whenever $lockstatus
is "unlocked", so TLDs that do not support a transfer lock at all (e.g. .qa)
told the customer to enable something that cannot be enabled.

Only our own themes suppressed it (via a $managementoptions.locking override
in clientareadomaindetails.tpl); stock and third-party themes did not. Handle
it in the ClientAreaPageDomainDetails hook instead so it works theme-agnostic.

Refs RSRMID-2928 

## 30.6.3 (2026-07-24)


### Bug Fixes

* **cnic registrar module:** improved environment validation and shows system requirements banner in admin area 

## 30.6.2 (2026-07-09)


### Bug Fixes

* **dns manager addon:** enhance dns manager addon experience for custom themes like Lagom 

## 30.6.1 (2026-07-07)


### Bug Fixes

* **cnic registrar module:** flag domains transferred via registrar-detected `Internal Transfers or User Transfers` for manual renewal review 

# 30.6.0 (2026-07-06)


### Features

* **domain search addon:** cache compiled templates, migrate to @lit/task and ref directive, fix WHOIS container styling and eval risk 

## 30.5.1 (2026-07-03)


### Bug Fixes

* **cnic registrar module:** resolves Undefined constant CNIC_VERSION error in some older WHMCS versions 

# 30.5.0 (2026-07-01)


### Features

* **cnic registrar module:** implement upgrade support, migrates .DK additional field values to new supported values 

## 30.4.1 (2026-07-01)


### Bug Fixes

* **cnic dns manager:** improve DNS zones handling when contain duplicate records 

# 30.4.0 (2026-06-30)


### Features

* **cnr registrar module:** improved DNSSEC key management 

## 30.3.1 (2026-06-22)


### Bug Fixes

* **cnic registrar module:** additional-fields support for Nexus cart and .dk fields implemented with boolean fallback for empty option labels and updated user type value 

# 30.3.0 (2026-06-16)


### Features

* **dns manager addon:** redesign deletion UX, add copy-to-clipboard, and inline validation 

## 30.2.1 (2026-06-15)


### Bug Fixes

* **cnic dns manager:** Fix DNS manager TXT/SPF saves 
* **cnic registrar module:** improve handling of TestMode and ProxyServer parameters 

# 30.2.0 (2026-06-04)


### Features

* **cnic registrar module:** add IDN language tag support for domain registration and transfer 

## 30.1.2 (2026-05-28)


### Bug Fixes

* **cnic registrar:** make StatusDomain more failsafe 

## 30.1.1 (2026-05-26)


### Bug Fixes

* **cnic registrar module:** prevent errors on domain detail pages when domain context is unavailable and resolve registrar ID not being detected correctly in addon and hook contexts 
* **DNS Manager Addon:** resolve DNS management page not loading for domains using supported registrars 

# 30.1.0 (2026-05-19)


### Features

* **cnic registrar module:** implemented NSENTRIES removal button for .de domains via domain configurations page in admin panel 

## 30.0.14 (2026-05-19)


### Bug Fixes

* **deps:** bump ws from 8.20.0 to 8.20.1 

## 30.0.13 (2026-05-15)


### Bug Fixes

* **dns manager addon:** patch false nameserver warning and the CheckDNSZone request without the TLD 

## 30.0.12 (2026-05-14)


### Bug Fixes

* **deps:** bump lit from 3.3.2 to 3.3.3 

## 30.0.11 (2026-05-14)


### Bug Fixes

* **cnic registrar module:** patches issue where `toArray()` warning was shown in some cases in the client area domains section 

## 30.0.10 (2026-05-08)


### Bug Fixes

* **cnic registrar module:** implement validation and handling for .DE General Request and Abuse Contact additional fields 

## 30.0.9 (2026-05-07)


### Bug Fixes

* **cnic registrar module:** patched an issue which blocked aftermarket domain registrations 

## 30.0.8 (2026-05-06)


### Bug Fixes

* **cnic registrar module:** improved validation and patches error in client area my domains section 
* **cnic ssl:** improve CSR handling 

## 30.0.7 (2026-05-01)


### Bug Fixes

* **cnic registrar module:** handle unknown TLD status in availability check fallback to WHMCS whois lookup 

## 30.0.6 (2026-04-29)


### Bug Fixes

* **cnic registrar module:** implement fallback to WHMCS whois lookup for TLDs that are not supported by CentralNic Reseller 

## 30.0.5 (2026-04-28)


### Bug Fixes

* **cnic registrar module:** resolve DNS Manager addon bug where record‑type selector failed to load, plus improved SPF record processing 

## 30.0.4 (2026-04-28)


### Bug Fixes

* **cnic pricing importer:** fixes 'Check Authorisation' issue on products import 

## 30.0.3 (2026-04-28)


### Bug Fixes

* **cnic registrar:** fix regression in api client leading to some addons unable to make requests 

## 30.0.2 (2026-04-27)


### Bug Fixes

* **cnic pricing importer:** pass registrar settings to HostingImporter constructor and update CheckHosting requests 

## 30.0.1 (2026-04-22)


### Bug Fixes

* **cnic registrar module:** improve domain validation during registration; patches error `Call to a member function toArray()` 

# 30.0.0 (2026-04-16)


### Bug Fixes

* **cnic admin config addon:** extend CNIC configuration addon features with registrar selector for improved domain management 
* **cnic dns manager:** patch fallback logo path 
* **cnic domain search addon:** make domain search compatible with cnic wrappers 
* **cnic registrar module:** fix useless GetProperty call in case no credentials are yet configured 
* **cnic registrar module:** pick module name from whmcs.json to allow white-labeling 
* **cnic registrar module:** review Domain Sync in direction of expirydate detection 
* **cnic registrar module:** switch from hook subscription to template change 
* **cnic registrar module:** update lookup provider handling and improve parameter initialization 


### Features

* **cnic registrar module:** fully revamped domain name suggestion engine 
* **cnic registrar module:** multi-account/wrapper module support and improved/dymamic domain registrars overview UI 
* **cnic registrar module:** review domain contact information (validation + verification) 


### BREAKING CHANGES

* **cnic registrar module:** We revamped our lookup provider settings and the underlying domain name suggestion
engine. There are downward incompatible changes and by that we recommend updating the Lookup
Provider Settings.
* **cnic registrar module:** This commit reviews the registar module in direction of supporting the use of so-called wrapper registrar modules. These modules can be build and used by resellers if they have multiple reseller accounts with CentralNic and want to use them all in WHMCS. The code refactoring should ensure that the wrapper modules benefit of the same features by reusing the core logic of the main CNIC registrar module. The review includes changes to the module's configuration, hooks, and core functions to allow for this flexibility and reuse of code.
* **cnic registrar module:** Switch from hook subscription to template change for more reliability. Check our themes for details in file clientareadomaindetails.tpl.
* **cnic registrar module:** We reviewed the expirydate detection, the registrar's _Sync function though, in
direction of some missing cases and issues we noticed. With did this with the help of our API Core
Devs and tested this change. Running a Bulk Sync using our Expirydate Bulk Sync Tool is recommended.

## 29.1.6 (2026-04-09)


### Bug Fixes

* **deps:** bump centralnic-reseller/php-sdk from 13.1.3 to 13.1.4 

## 29.1.5 (2026-04-08)


### Bug Fixes

* **deps:** bump centralnic-reseller/php-sdk from 13.1.2 to 13.1.3 

## 29.1.4 (2026-04-02)


### Bug Fixes

* **deps:** bump idna-uts46-hx from 6.1.5 to 6.1.7 

## 29.1.3 (2026-03-30)


### Bug Fixes

* **cnic registrar module:** Patched an issue which prevented client domain details access 

## 29.1.2 (2026-03-30)


### Bug Fixes

* **cnic registrar module:** show non validated contacts warnings in client area domain details 

## 29.1.1 (2026-03-24)


### Bug Fixes

* **deps:** bump centralnic-reseller/php-sdk from 13.1.1 to 13.1.2 

# 29.1.0 (2026-03-23)


### Bug Fixes

* **deps:** bump phpseclib/phpseclib from 3.0.49 to 3.0.50 


### Features

* **cnic registrar module:** add incident reporting and implemented configurable notification modes (todo items, support tickets, and/or email notifications) 

## 29.0.4 (2026-03-18)


### Bug Fixes

* **cnic registrar module:** improved additional fields handling, domain transfer logic and patched issue with nexus child template 

## 29.0.3 (2026-03-16)


### Bug Fixes

* **cnic registrar module:** include nameservers for .IN domain transfers 
* **cnic registrar module:** include nameservers for .IT domain transfers 

## 29.0.2 (2026-03-16)


### Bug Fixes

* **cnic registrar module:** update domain suggestion logic to prioritize TLD requests; now supports tlds as batch requests 

## 29.0.1 (2026-03-13)


### Bug Fixes

* **cnic-registrar:** improve hostname normalization logic for URL forwardings 

# 29.0.0 (2026-03-12)


### Features

* **cnic registrar module:** fully revamped domain name suggestion engine 


### BREAKING CHANGES

* **cnic registrar module:** We revamped our lookup provider settings and the underlying domain name suggestion
engine. There are downward incompatible changes and by that we recommend updating the Lookup
Provider Settings.

## 28.9.6 (2026-03-11)


### Bug Fixes

* **cnic registrar module:** include contacts for .DE, .FR and .CN Domain Transfers 

## 28.9.5 (2026-03-09)


### Bug Fixes

* **cnr registrar module:** add fallback for domain transfers by retrying with owner contact when the API reports missing transfer contact data 

## 28.9.4 (2026-03-06)


### Bug Fixes

* **deps:** bumped some deps to latest version 

## 28.9.3 (2026-03-03)


### Bug Fixes

* **deps:** bump idna-uts46-hx from 6.1.1 to 6.1.3 

## 28.9.2 (2026-03-03)


### Bug Fixes

* **dependencies:** update centralnic-reseller/php-sdk to v13.1.1 

## 28.9.1 (2026-03-02)


### Bug Fixes

* **cnic registrar module:** reviewed API Command used for generating eppcodes (issues with .de) 

# 28.9.0 (2026-03-01)


### Features

* **cnic-pricingimport:** ability to choose product group on hosting product import 
* **cnichosting:** implement welcome email 

## 28.8.2 (2026-02-27)


### Bug Fixes

* **cnic registrar module:** improve .DK domain registration status check and sync logic for foreign transfers 
* **deps:** bump idna-uts46-hx from 6.1.0 to 6.1.1 

## 28.8.1 (2026-02-19)


### Bug Fixes

* **cnic registrar module:** update domain status handling to mark pending registrations as active efficiently 

# 28.8.0 (2026-02-17)


### Features

* **cnic ssl addon:** add pending reissue email notifications via daily cron 

## 28.7.1 (2026-02-10)


### Bug Fixes

* **cnic registrar module:** remove json file type from denied .htaccess list 

# 28.7.0 (2026-02-10)


### Bug Fixes

* **cnic registrar module:** ensure success status reflects actual DNSSEC actions submitted 


### Features

* **cnic domain search:** Add client theme variant configuration and implemented dark theme support 
* **dns manager addon:** Web forwarding as dedicated tab, import/export zone files, new DNS record types 

## 28.6.10 (2026-02-09)


### Bug Fixes

* **cnic registrar module:** review additional domain fields for AFNIC TLDs (.fr, .re et al) 

## 28.6.9 (2026-02-09)


### Bug Fixes

* **cnic registrar module:** transferred away detection based on QueryEventList reviewed for IDNs 

## 28.6.8 (2026-02-06)


### Bug Fixes

* **software bundle:** build process to consider hidden files (missing .htaccess earlier) 

## 28.6.7 (2026-02-06)


### Bug Fixes

* **software bundle:** block web crawlers indexing of folder /resources/cnic via .htaccess 

## 28.6.6 (2026-02-05)


### Bug Fixes

* **build-release:** clean up debug logging export in workflow, TEST RELEASE DO NOT UPDATE TO THIS RELEASE 


### Performance Improvements

* **build-release:** enable debug logging for semantic-release in the container, TEST RELEASE NO NEED TO UPGRADE 
* **build-release:** update working directory handling in Docker exec commands, DO NOT UPGRADE TEST RELEASE 

## 28.6.6 (2026-02-05)


### Bug Fixes

* **build-release:** clean up debug logging export in workflow, TEST RELEASE DO NOT UPDATE TO THIS RELEASE 


### Performance Improvements

* **build-release:** enable debug logging for semantic-release in the container, TEST RELEASE NO NEED TO UPGRADE 
* **build-release:** update working directory handling in Docker exec commands, DO NOT UPGRADE TEST RELEASE 

## 28.6.7 (2026-02-05)


### Performance Improvements

* **build-release:** update working directory handling in Docker exec commands, DO NOT UPGRADE TEST RELEASE 

## 28.6.6 (2026-02-05)


### Bug Fixes

* **build-release:** clean up debug logging export in workflow, TEST RELEASE DO NOT UPDATE TO THIS RELEASE 


### Performance Improvements

* **build-release:** enable debug logging for semantic-release in the container, TEST RELEASE NO NEED TO UPGRADE 

## 28.6.5 (2026-02-05)


### Bug Fixes

* **cnic registrar module:** fix key gen for data cache 

## 28.6.4 (2026-02-05)


### Performance Improvements

* **cnic registrar module:** improve data load by cache for StatusDomain 

## 28.6.3 (2026-02-03)


### Bug Fixes

* **deps:** bump @isaacs/brace-expansion from 5.0.0 to 5.0.1 

## 28.6.2 (2026-02-03)


### Bug Fixes

* **cnic registrar module:** review Buttons for Transfers in AdminCustomButtonArray 

## 28.6.1 (2026-02-03)


### Performance Improvements

* **cnic registrar module:** add Cache to AdminCustomButtonArray Function as WHMCS calls it twice 

# 28.6.0 (2026-02-02)


### Features

* **domain search addon:** add cart support for Nexus cart WHMCS v9 

# 28.5.0 (2026-01-29)


### Features

* **cnic registrar module:** add child theme support for Nexus theme in WHMCS 9.0 

## 28.4.6 (2026-01-28)


### Bug Fixes

* **cnic domain search & admin config addon:** updated template files related to FontAwesome icons and FontAwesome stylesheet path to ensure compatibility with WHMCS v9 

## 28.4.5 (2026-01-27)


### Bug Fixes

* **deps:** bump phpseclib/phpseclib from 3.0.48 to 3.0.49 

## 28.4.4 (2026-01-27)


### Bug Fixes

* **cnic registrar module:** do not show "Suspend" button if yet suspensded by TLD Provider 

## 28.4.3 (2026-01-27)


### Bug Fixes

* **cnic registrar module:** fix show required contact verification after registration (RAA) 

## 28.4.2 (2026-01-21)


### Bug Fixes

* **deps:** bump lodash-es from 4.17.21 to 4.17.23 

## 28.4.1 (2026-01-12)


### Bug Fixes

* **cnic monitoring addon:** enhance premium pricing mismatch detection for renewals 

# 28.4.0 (2026-01-06)


### Bug Fixes

* **pricing-importer:** avoid kidnapping existing hosting product group 


### Features

* **pricing-import:** allow monthly rates for hosting products 

# 28.3.0 (2025-12-23)


### Bug Fixes

* **deps:** bump phpseclib/phpseclib from 3.0.47 to 3.0.48 


### Features

* **cnic registrar module:** add setting to disable automatic domain restoration during renewals 

## 28.2.11 (2025-12-11)


### Bug Fixes

* **cnic registrar module:** in case of too early restore, fallback to renewal 

## 28.2.10 (2025-12-04)


### Bug Fixes

* **cnic dns manager:** correct DNSSEC link and update breadcrumb URLs 
* **cnic dns manager:** review menu entry url to our DNS Manager Addon 

## 28.2.9 (2025-12-02)


### Bug Fixes

* **cnic pricing importer:** patch link to the Domain Pricing Importer of WHMCS 

## 28.2.8 (2025-12-01)


### Bug Fixes

* **cnic registrar module:** generate activity log entry when requesting a new eppcode/auth code 
* **cnic registrar module:** patched activity log generator 

## 28.2.7 (2025-11-25)


### Bug Fixes

* **release workflow:** try new way of releasing to whmcs marketplace (dep install) 

## 28.2.6 (2025-11-25)


### Bug Fixes

* **release workflow:** testing new GH PAT (don't upgrade) 

## 28.2.5 (2025-11-25)


### Bug Fixes

* **cnic-domain-search:** show all TLDs in domain results; remove CNIC-only TLD restriction 

## 28.2.4 (2025-11-18)


### Bug Fixes

* **deps:** bump glob from 10.4.5 to 10.5.0 

## 28.2.3 (2025-11-14)


### Performance Improvements

* **cnic config addon:** Refactor sync interface to enhance user experience and performance 

## 28.2.2 (2025-11-12)


### Bug Fixes

* **cnic registrar module:** fully api-driven auth code retrieval aka. Get EPP Code 

## 28.2.1 (2025-11-12)


### Bug Fixes

* **Domain Search Addon:** reviewed overrides custom language file path from /lang/overrides/<language>.json to /lang/overrides/cnic-domain-search-addon-<language>.json to 

# 28.2.0 (2025-11-12)


### Features

* **cnr registrar module:** show status inactive in domain detail view in admin area as well 

# 28.1.0 (2025-11-10)


### Features

* **cnic admin config addon:** add traditional additional fields copy feature for dist.additionalfields.php 

## 28.0.5 (2025-11-10)


### Bug Fixes

* **cnic addons:** making sure cnic addon language files are unecrypted 

## 28.0.4 (2025-11-10)


### Bug Fixes

* **cnic registrar module:** PHP 8.3 code improvements 

## 28.0.3 (2025-11-07)


### Bug Fixes

* **cnic registrar module:** patched logger and CONTACT related PHP issues 

## 28.0.2 (2025-11-07)


### Bug Fixes

* **cnic registrar module:** patched  issue where WHMCS incorrectly returning Sync Not Supported by Registrar Module 

## 28.0.1 (2025-11-05)


### Bug Fixes

* **cnic registrar module:** fix saving url forwarding in case the dnszone is not present yet 

# 28.0.0 (2025-11-04)


### Bug Fixes

* **cnic ssl addon:** improve error handling on CSR and Private Key generation 


### chore

* **ispapi registrar module:** official deprecation and cleanup of Brand HEXONET, ISPAPI 


### Code Refactoring

* **cnic ssl addon:** remove hexonet/ispapi support from ssl module 


### Features

* **cnic cpnael hosting addon:** add server module for CNIC cPanel hosting support 
* **cnic price importer addon:** Implement Hosting Import UI and product group import 
* **cnic price importer addon:** implement module upgrade procedure 
* **cnic price importer addon:** refactoring for pricing import 
* **cnic ssl addon:** pricing import logic moved to cnic price importer addon 


### BREAKING CHANGES

* **cnic ssl addon:** ISPAPI is no longer supported in the SSL modules as customers have been migrated
* **cnic ssl addon:** the pricing import functionality of the SSL addon has been moved to the cnic price importer addon for better UX and achieving a single place of trust for CNIC pricing imports.

re RSRMID-2386 and RSRMID-2428
* **ispapi registrar module:** This release removes the legacy ISPAPI (HEXONET) Integration from our
software bundle and its support in our addons. Use v27 if you still need support for it.

## 27.16.4 (2025-10-28)


### Bug Fixes

* **deps:** bump idna-uts46-hx in /domain-search-src-files 

## 27.16.3 (2025-10-28)


### Bug Fixes

* **dns manager addon:** Patched an issue which was causing dnssec to disappear 

## 27.16.2 (2025-10-27)


### Bug Fixes

* **deps:** bump tar-fs from 2.1.3 to 2.1.4 

## 27.16.1 (2025-10-23)


### Bug Fixes

* **cnic registrar module:** patch issue where an incorrect client ID was assigned to activity log entries 

# 27.16.0 (2025-10-14)


### Features

* **cnic admin addon:** add force update option for expiry date synchronization including next due date 

## 27.15.4 (2025-10-13)


### Bug Fixes

* **cnic admin addon:** streamline due date calculation in domain expiry sync 

## 27.15.3 (2025-10-13)


### Bug Fixes

* **cnic admin addon:** enhance error handling and add detailed status information for domain sync and improve expiry logic 

## 27.15.2 (2025-10-07)


### Bug Fixes

* **cnic monitoring addon:** improve accessibility and event handling for premium domains pricing fix now button 

## 27.15.1 (2025-10-06)


### Bug Fixes

* **deps:** bump phpseclib/phpseclib from 3.0.46 to 3.0.47 

# 27.15.0 (2025-09-24)


### Features

* **event list:** implement event list feature with navigation, backend, and frontend components & extended domain expiration date sync to support filter by TLDs 

# 27.14.0 (2025-09-15)


### Bug Fixes

* **domain search addon:** add initial loader skeleton for domain search engine 


### Features

* **cnic registrar module:** add additional domain fields validator on checkout page 

## 27.13.3 (2025-09-05)


### Bug Fixes

* **cnic registrar module:** cleaning up whitespace from postal code for .SE tld 

## 27.13.2 (2025-09-03)


### Bug Fixes

* **cnic ssl addon:** fixed issue related to sslcert deletion 

## 27.13.1 (2025-09-03)


### Bug Fixes

* **cnic registrar module:** reviewed hook regarding software dependency load 

# 27.13.0 (2025-09-02)


### Features

* **cnic registrar settings:** added registrar settings page to configure "renewal mode" and "include renewals for internal transfer" 

## 27.12.5 (2025-08-28)


### Bug Fixes

* **cnic ssl addon:** fix PHP error related to missing APIHelper class 

## 27.12.4 (2025-08-28)


### Bug Fixes

* **cnic registrar module:** review domain search case TLD NOT SUPPORTED (more fine grained) 

## 27.12.3 (2025-08-26)


### Bug Fixes

* **cnic registrar module:** domain synchronization to better cover outgoing transfers 

## 27.12.2 (2025-08-21)


### Bug Fixes

* **cnic registrar module:** fix unintended two year renewals in ARGP 

## 27.12.1 (2025-08-20)


### Bug Fixes

* **cnic registrar module:** sanitize error messages by removing command prefixes from client area 

# 27.12.0 (2025-08-20)


### Features

* **cnic registrar module:** replace data refresh on sync by a CNIC Config Addon Tool 

## 27.11.2 (2025-08-20)


### Bug Fixes

* **cnic registrar module:** add transfer term parameter conditionally (e.g. .qa, .se) 

## 27.11.1 (2025-08-14)


### Bug Fixes

* **cnic registrar module:** improved contact details handling for Save Contact Details 

# 27.11.0 (2025-08-12)


### Features

* **cnic admin addon:** add support to show all DNSZones from CentralNic Reseller account 

# 27.10.0 (2025-08-07)


### Features

* **cnic registrar module:** show special stati (suspended et al) (set at registrar or registry) 

## 27.9.4 (2025-08-06)


### Bug Fixes

* **cnic registrar module:** review renewal endpoint for EXPIRATION parameter 

## 27.9.3 (2025-08-05)


### Bug Fixes

* **cnic registrar module:** remove EXPIRATION parameter from domain renewal process 

## 27.9.2 (2025-08-05)


### Bug Fixes

* **cnic registrar module:** retry transfer without period parameter (if returned as not supported) 

## 27.9.1 (2025-08-05)


### Bug Fixes

* **cnic registrar module:** do not include nameservers in transfer requests in general - except .be 

# 27.9.0 (2025-08-04)


### Features

* **cnic admin addon:** add bulk expiry date sync functionality with modern UI 

# 27.8.0 (2025-08-04)


### Features

* **cnic registrar module:** add dutch language support 
* **cnic registrar module:** add spanish language support 

## 27.7.2 (2025-07-29)


### Bug Fixes

* **cnic registrar module:** do not submit empty nameserver parameters as part of a domain update 

## 27.7.1 (2025-07-29)


### Bug Fixes

* **cnic registrar module:** do not return a middlename contact data field; refactored code base 

# 27.7.0 (2025-07-29)


### Features

* **cnic registrar module:** extend registrar settings with Enable EPP Code (sync TLD-specific EPP code requirements) for pricing sync 

# 27.6.0 (2025-07-29)


### Features

* **cnic registrar module:** automatic hide of optional additional domain fields 

## 27.5.14 (2025-07-25)


### Bug Fixes

* **cnic domain search:** improve handling of unassigned TLDs in categories to prevent showing them as unsupported 
* **cnic registrar module:** update registrar dropdown mappings for immediate domain deletion mode 

## 27.5.13 (2025-07-23)


### Bug Fixes

* **deps:** bump idna-uts46-hx in /domain-search-src-files 

## 27.5.12 (2025-07-23)


### Bug Fixes

* **cnic registrar module:** return registry contact handles as contact tab with empty input fields 

## 27.5.11 (2025-07-21)


### Bug Fixes

* **cnic registrar module:** prevent registered domains from showing as available in Domain Suggestions 

## 27.5.10 (2025-07-21)


### Bug Fixes

* **cnic registrar module:** availability check - add explicit cast to int of cnics code 

## 27.5.9 (2025-07-18)


### Bug Fixes

* **deps:** bump centralnic-reseller/php-sdk from 11.0.8 to 11.0.9 

## 27.5.8 (2025-07-18)


### Bug Fixes

* **dns manager addon:** update action URL to patch error modals on DNS form submission 

## 27.5.7 (2025-07-16)


### Bug Fixes

* **cnic dns addon:** support NS records with optional TTL and IN fields in DNS template handling 

# 27.6.0 (2025-07-15)


### Features

* **cnic registrar module:** add PERIOD parameter handling for domain transfer requests 

## 27.5.5 (2025-07-15)


### Bug Fixes

* **cnic ssl addon:** skip empty product groups on pricing/product import 

## 27.5.4 (2025-07-14)


### Bug Fixes

* **dns manager addon:** patched priority field handling for SRV Resource Records 

## 27.5.3 (2025-07-14)


### Bug Fixes

* **cnic registrar module:** explicit data refresh on domain sync / loading contact data 

## 27.5.2 (2025-07-14)


### Bug Fixes

* **cnic registrar module:** review contact information handling (not all/no contacts set) 

## 27.5.1 (2025-07-11)


### Bug Fixes

* **deps:** bump lit from 3.3.0 to 3.3.1 in /domain-search-src-files 

# 27.5.0 (2025-07-11)


### Bug Fixes

* **cnic registrar module:** auto-fallback to trade process if contact update fails respectively 
* **cnic registrar module:** identifying contacts to use whithin domain transfer process reviewed 
* **cnic registrar module:** return requested owner changes as pending 
* **cnic registrar module:** return the ownerchange status and expiry date 


### Features

* **cnic registrar module:** show change of registrant form and or upload link for whois updates 
* **cnic registrar module:** support showing fax form / doc upload link if necessary on ownerchange 

## 27.4.16 (2025-07-10)


### Bug Fixes

* **cnic registrar module:** do not auto-cancel domains during sync if not found at provider 

## 27.4.15 (2025-07-08)


### Bug Fixes

* **cnic registrar module:** handle redemption days and fees correctly in TLD pricing sync 

## 27.4.14 (2025-07-08)


### Bug Fixes

* **cnic registrar module:** add support in domain details view for renewal mode DEFAULT 

## 27.4.13 (2025-07-07)


### Bug Fixes

* **ispapi registrar module:** patch dnssec section (smarty php error on access) , closes #297

## 27.4.12 (2025-07-04)


### Bug Fixes

* **cnic registrar module:** .de registrations & nameservers 

## 27.4.11 (2025-07-02)


### Bug Fixes

* **cnic registrar module:** major review of the domain sync integration 

## 27.4.10 (2025-07-01)


### Bug Fixes

* **cnic registrar module:** reduced TLDs Sync Cache from 24h to 1h 

## 27.4.9 (2025-07-01)


### Bug Fixes

* **cnic registrar module:** patched an issue with balance widget toggle button 

## 27.4.8 (2025-06-30)


### Bug Fixes

* **deps:** bump phpseclib/phpseclib from 3.0.45 to 3.0.46 

## 27.4.7 (2025-06-27)


### Bug Fixes

* **cnic registrar module:** temp remove the Automatic DNS Zone deletion feature (post-migration) 

## 27.4.6 (2025-06-25)


### Bug Fixes

* **cnic registrar module:** fix Nameserver Update after Transfer (Transfer initiated via Admin Area) 

## 27.4.5 (2025-06-23)


### Bug Fixes

* **deps:** bump phpseclib/phpseclib from 3.0.44 to 3.0.45 

## 27.4.4 (2025-06-19)


### Bug Fixes

* **cnic dns manager:** normalize host to '@' when adding new DNS record if it matches dnszone 

## 27.4.3 (2025-06-17)


### Bug Fixes

* **cnic registrar module:** request eppcode using modifydomain (except the special tlds) 

## 27.4.2 (2025-06-17)


### Bug Fixes

* **cnic registrar module:** handle exceptions and hide dnszone status warning messages 

## 27.4.1 (2025-06-12)


### Bug Fixes

* **cnic registrar module:** fix domain search (premiums domains = off, offered for regular price) 
* **cnic registrar module:** skip the add. field for the allocation token for premiums 

# 27.4.0 (2025-06-06)


### Features

* **cnic dnsmanager/dnssec addon:** enhance DNSSEC management with new UI elements and backend logic, auto activate dnssec via dnsmanager 

# 27.3.0 (2025-05-28)


### Features

* **cnic config addon:** add CNICConfig for TLD additional field management 

## 27.2.7 (2025-05-26)


### Bug Fixes

* **cnic registrar module:** fix expirydate after renew (renewonce, wrong backend data, e.g. .ch) 

## 27.2.6 (2025-05-21)


### Bug Fixes

* **cnic registrar module:** fix nameserver update after transfer to cover all nameservers , closes #293

## 27.2.5 (2025-05-20)


### Bug Fixes

* **cnic registrar module:** review DNSSEC to be offered only for TLDs technically supporting it 

## 27.2.4 (2025-05-19)


### Bug Fixes

* **cnic registrar module:** reviewed auto transfer status caching to avoid unnecessary calls to the registrar API 

## 27.2.3 (2025-05-16)


### Bug Fixes

* **cnic registrar module:** improve contact field state handling by converting state codes from YK to YT 

## 27.2.2 (2025-05-16)


### Bug Fixes

* **software bundle:** trigger new release encrypted with ioncube encoder v14.0.2 

## 27.2.1 (2025-05-12)


### Bug Fixes

* **cnic register module:** update automatic transfer lock status handling and improve error messaging 

# 27.2.0 (2025-05-12)


### Features

* **cnic registrar module & domain importer addon:** Add support for importing premium domain names to WHMCS via the domain importer addon. 

# 27.1.0 (2025-05-06)


### Bug Fixes

* **cnic dnsmanager addon:** update algorithm and digest option references for DNSSEC template consistency 


### Features

* **cnic registrar module:** improve error handling and display registrar error messages in client domain area 

## 27.0.3 (2025-05-02)


### Bug Fixes

* **cnic dnsmanager addon:** correct template paths to resolve redirection issues 

## 27.0.2 (2025-05-02)


### Performance Improvements

* **cnic registrar module:** improve performance when loading private nameservers 

## 27.0.1 (2025-04-30)


### Bug Fixes

* **cnic dnsmanager addon:** enhance DNSSEC management UI and logic, improve template structure 
* **cnic registrar module:** review module logging for addons 

# 27.0.0 (2025-04-28)


### Bug Fixes

* **cnic registrar module:** consider settings (yes/no, default:true) even if initially not present 


### Features

* **cnic registrar module:** cleanup dnszones if domain identified as Cancelled or Transferred Away 
* **cnic registrar module:** TLD Settings / Pricing Import Review 


### BREAKING CHANGES

* **cnic registrar module:** Table `mod_cnic_zones` has been deprecated and can be removed from the database.

The TLD Settings / Pricing Import has been refactored to use a new cache mechanism.
This change improves performance and reliability when importing TLD settings.
Pricing Import is now also fully api-driven with further potential for improvements (pending backend requests).

We reviewed the Post-Transfer Update Process for Contact and Nameserver Data.
Saving Contacts and Handling of Domain Transfers has been reviewed and improved as well considering the new TLD Settings Mechanism.

## 26.2.2 (2025-04-17)


### Bug Fixes

* **deps:** bump idna-uts46-hx in /domain-search-src-files 

## 26.2.1 (2025-04-17)


### Bug Fixes

* **cnic registrar module:** updated return types for Add DNS Record and Enable DNSSec methods 

# 26.2.0 (2025-04-14)


### Features

* **cnic ssl:** add option to set cross-sell products on certificate pricing import 

## 26.1.4 (2025-04-11)


### Bug Fixes

* **deps:** bump lit from 3.2.1 to 3.3.0 in /domain-search-src-files 

## 26.1.3 (2025-04-10)


### Bug Fixes

* **cnic registrar module:** improve error handling for automatic transfer lock status retrieval via GetProperty CMD 

## 26.1.2 (2025-04-02)


### Bug Fixes

* **cnic registrar module:** reviewed: Domain Sync to return domains as cancelled 

## 26.1.1 (2025-04-02)


### Bug Fixes

* **cnic registrar module:** mark domains as cancelled if available for registration to improve domain status sync 

# 26.1.0 (2025-04-01)


### Features

* **cnic dns:** implement dnssec support for keydns zones 

# 26.0.0 (2025-03-28)


### Features

* **cnic registrar module:** implement domain automatic transfer lock status retrieval on registrar settings 


### BREAKING CHANGES

* **cnic registrar module:** The automatic transfer lock after registration and transfer has changed. Check the registrar module settings for details on how to activate it.

## 25.7.12 (2025-03-24)


### Bug Fixes

* **cnic dnsmanager addon:** streamline domain handling and sidebar generation 

## 25.7.11 (2025-03-19)


### Bug Fixes

* **cnic registar module:** resolve issues with detecting 3rd level TLDs (e.g., .pp.se) to improve domain zone accuracy 

## 25.7.10 (2025-03-17)


### Bug Fixes

* **deps:** bump idna-uts46-hx in /domain-search-src-files 

## 25.7.9 (2025-03-17)


### Bug Fixes

* **cnic registar module / dns manager:** review TXT resource record / address field handling, UI improvements for DNS manager addon 
* **cnic registrar module:** reviewed and optimised handling for contact verification in GetDomainInformation 

## 25.7.8 (2025-03-12)


### Bug Fixes

* **deps:** bump centralnic-reseller/php-sdk from 11.0.3 to 11.0.5 

## 25.7.7 (2025-03-11)


### Bug Fixes

* **ispapi & cnic registrar module:** ensure user is logged in before accessing DNS Management; improve Nameservers handling 

## 25.7.6 (2025-03-10)


### Bug Fixes

* **ispapi & cnr registrar module:** correct link and label for terms and conditions agreement for .dk tld 

## 25.7.5 (2025-03-10)


### Bug Fixes

* **ispapi & cnr registrar module:** enhance .dk terms and conditions checkout layout for Lagom and retable themes 

## 25.7.4 (2025-03-07)


### Bug Fixes

* **deps:** bump centralnic-reseller/php-sdk from 11.0.2 to 11.0.3 

## 25.7.3 (2025-02-28)


### Bug Fixes

* **deps:** bump centralnic-reseller/php-sdk from 11.0.1 to 11.0.2 

## 25.7.2 (2025-02-20)


### Bug Fixes

* **ispapi registrar module:** Transfer Sync to consider also domains that joined the reseller account differently (non-transfer way) 

## 25.7.1 (2025-02-20)


### Bug Fixes

* **ispapi registrar module:** add missing REGISTRANT-IDNUMBER and VATID fields for .SE and .NU domain transfers 

# 25.7.0 (2025-02-18)


### Features

* **ispapi registrar module:** add .dk checkout page translations for Arabic, French, and German 

## 25.6.1 (2025-02-17)


### Bug Fixes

* **cnic dns manager:** fix default nameserver set suggestion in DNS Management 

# 25.6.0 (2025-02-17)


### Features

* **cnic dns manager:** support custom settings for SOA MNAME, RNAME 

# 25.5.0 (2025-02-14)


### Features

* **cnic registrar module:** offer a global customizing of defaults for additional fields 

## 25.4.5 (2025-02-14)


### Bug Fixes

* **dns-manager-addon:** display KeyDNS nameservers warning and enhance UI for empty records 

## 25.4.4 (2025-02-13)


### Bug Fixes

* **cnic registrar module:** patch empty dnszones creation as part Domain Details View 

## 25.4.3 (2025-02-12)


### Bug Fixes

* **dns manager addon:** include file extension in import statement 

## 25.4.2 (2025-02-12)


### Bug Fixes

* **cnic/ispapi registrar & domain search addon:** Enhance TLD handling in domain suggestions & improve domain availability status handling 

## 25.4.1 (2025-02-07)


### Bug Fixes

* **deps:** bump centralnic-reseller/php-sdk from 11.0.0 to 11.0.1 

# 25.4.0 (2025-02-06)


### Features

* **CNIC DNS Manager Addon:** Introducing DNS Manager addon with responsive UI, error handling, and client area integration 

## 25.3.2 (2025-02-06)


### Bug Fixes

* **cnic registrar module:** .CA additional field handling: add preselection of Legal Type 

## 25.3.1 (2025-02-06)


### Bug Fixes

* **cnic / ispapi registrar module:** patch issues with missing DkTaCHandler Class 

# 25.3.0 (2025-01-31)


### Features

* **ispapi / cnic registrar module:** add multi-lang support for .dk checkout page 

## 25.2.1 (2025-01-30)


### Bug Fixes

* **cnic registrar module:** return .CA Legal Type as required additional field 

# 25.2.0 (2025-01-30)


### Features

* **ispapi / cnic registrar module:** .DK Order Process reviewed in direction of Flow 1 compliance 

## 25.1.2 (2025-01-22)


### Performance Improvements

* **hexonet registrar module:** upgrade php-sdk to v10 for improved connection handling 

## 25.1.1 (2025-01-22)


### Bug Fixes

* **hexonet registrar module:** update policies url for .ngo / .ong 

# 25.1.0 (2025-01-20)


### Features

* **domain monitoring addon:** Automate Premium Price & Domain Status Updates 

## 25.0.3 (2025-01-15)


### Bug Fixes

* **ispapi registrar module:** add .dk domain terms and conditions additional field 

## 25.0.2 (2025-01-14)


### Bug Fixes

* **hexonet registrar module:** transfers to auto-fallback to 0Y period (to early for 1Y period) , closes #283

## 25.0.1 (2025-01-14)


### Bug Fixes

* **deps:** bump centralnic-reseller/php-sdk from 8.0.17 to 9.1.0 

# 25.0.0 (2025-01-14)


### Bug Fixes

* **cnic ssl:** take into account included domains amount when validating csr 


### Build System

* **php:** drop php7.4 encryption support 


### Features

* **cnic ssl:** get certificate information from API 
* **cnic ssl:** implement certificate deletion upon product termination 
* **cnic ssl:** implement certificate reissuing 
* **cnic ssl:** implement CSR generation in order process 
* **cnic ssl:** only prompt for private key if autodeploy is enabled and webpros server is detected 
* **cnic ssl:** support wildcard and non-wildcard additional domains on base certs that allow that 


### BREAKING CHANGES

* **php:** Dropped support for PHP 7.4. Please use earlier versions of our module, if you can't upgrade to PHP 8.
* **cnic ssl:** You must reimport certificates using the CNIC SSL addon as additional required
information will get imported

RSRMID-2130

## 24.9.7 (2025-01-07)


### Bug Fixes

* **cnic registrar module:** Added Compatibility to Get EPP Codes for .cn tld 

## 24.9.6 (2025-01-07)


### Bug Fixes

* **domain search addon:** improve domain search functionality and domain search handling exact search terms 

## 24.9.5 (2025-01-07)


### Bug Fixes

* **cnic & ispapi registrar module:** Enhance tracking by passing client ID instead of user ID to logActivity 

## 24.9.4 (2024-12-16)


### Bug Fixes

* **deps:** bump phpseclib/phpseclib from 3.0.42 to 3.0.43 

## 24.9.3 (2024-12-12)


### Bug Fixes

* **cnic registrar module:** update .uk fields translations (to align with recent API changes) 

## 24.9.2 (2024-11-29)


### Bug Fixes

* **domain search addon:** improve handling of selected TLD categories in regular search tab 

## 24.9.1 (2024-11-22)


### Bug Fixes

* **cnic domain search addon:** Update tab action handling and improve domain transfer logic 

# 24.9.0 (2024-11-21)


### Features

* **cnic registrar module:** enhance domain suggestion functionality & added configuration to lookup provider 

## 24.8.3 (2024-11-19)


### Bug Fixes

* **deps:** bump idna-uts46-hx in /domain-search-src-files 

## 24.8.2 (2024-11-18)


### Bug Fixes

* **deps:** bump cross-spawn from 7.0.3 to 7.0.6 

## 24.8.1 (2024-11-14)


### Bug Fixes

* **cnic registrar module:** improve domain indexing and validation in CheckDomains command for the domain search 

# 24.8.0 (2024-11-14)


### Features

* **cnic registrar module:** Implement trade cost detection and logging for CNR Integration. Add To-Do List item for costs and invoice creation for end customers. 


### Performance Improvements

* **cnic registrar module:** optimize contact details fetch and save integration 

## 24.7.4 (2024-11-14)


### Performance Improvements

* **cnic registrar module:** optimize contact details fetch and save integration 

## 24.7.3 (2024-11-14)


### Bug Fixes

* **cnic registrar module:** review .au (and related 3rd level tlds) translations / texts 

## 24.7.2 (2024-11-11)


### Bug Fixes

* **cnic registrar module:** review .FI additional domain fields 

## 24.7.1 (2024-11-11)


### Bug Fixes

* **cnic registrar module:** switch fields gen back to non-tmp. workaround (issue with 3rd lvl tlds) 

# 24.7.0 (2024-11-08)


### Bug Fixes

* **cnic registrar module:** added partial missing translation for AFNIC TLDs 
* **cnic registrar module:** improve description for .EU citizenship field 
* **cnic registrar module:** reviewed API error handling within additional domain fields generator 


### Features

* **cnic registrar module:** add .abogado additional domain fields translations 
* **cnic registrar module:** add .aero additional domain fields translations 
* **cnic registrar module:** add .attorney additional fields translations 
* **cnic registrar module:** add .au additional fields translations 
* **cnic registrar module:** add .ca additional fields translations 
* **cnic registrar module:** add .cn additional fields translations and prefilling 
* **cnic registrar module:** add .com.br additional fields translations 
* **cnic registrar module:** add .coop additional fields translations 
* **cnic registrar module:** add .dk additional domain fields translations 
* **cnic registrar module:** add .es additional domain fields translations 
* **cnic registrar module:** add .fi additional domain fields translations 
* **cnic registrar module:** add .gay additional domain fields translations 
* **cnic registrar module:** add .HK additional domain fields translations 
* **cnic registrar module:** add .ie additional domain fields translations 
* **cnic registrar module:** add .LT additional domain fields translations 
* **cnic registrar module:** add .LV additional domain fields translations 
* **cnic registrar module:** add .MK additional domain fields translations 
* **cnic registrar module:** add .MY additional domain fields translations 
* **cnic registrar module:** add .NO additional domain fields translations 
* **cnic registrar module:** add .NU additional domain fields translations 
* **cnic registrar module:** add .NYC additional domain fields translations 
* **cnic registrar module:** add .PARIS additional domain fields translations 
* **cnic registrar module:** add .PT additional fields translations 
* **cnic registrar module:** add .RO additional domain fields translations 
* **cnic registrar module:** add .RU additional domain fields translations 
* **cnic registrar module:** add .SE additional domain fields translations 
* **cnic registrar module:** add .SG additional domain fields translations 
* **cnic registrar module:** add .SWISS additional domain fields translations 
* **cnic registrar module:** add .TRAVEL addditional domain fields translations 
* **cnic registrar module:** add .US additional domain fields translations 
* **cnic registrar module:** add .XXX additional domain fields translations 
* **cnic registrar module:** add Google TLD additional domain fields translations 
* **cnic registrar module:** add prefilling for .SWISS Owner Type field 
* **cnic registrar module:** add. fields: .IE lang preselection; default to EN for lang fields 

## 24.6.2 (2024-10-31)


### Bug Fixes

* **domain search addon:** Patch issue causing filters and additional options to ignore configurations 
* **ispapi & cnic registrar module:** Patch issue causing monitoring errors on Premium domains renewals 

## 24.6.1 (2024-10-23)


### Bug Fixes

* **domain search addon:** patched cache clearing ttl expiry timeout loops 

# 24.6.0 (2024-10-22)


### Features

* **domain search addon:** enhance caching and UI features for better user experience 

## 24.5.4 (2024-10-22)


### Bug Fixes

* **ispapi registrar module:** additional field issue (X-ACCEPT-SSL-REQUIREMENT) with contact updates 

## 24.5.3 (2024-10-16)


### Bug Fixes

* **cnic registrar module:** add platform config to composer to ensure PHP 7.4 emulation 

## 24.5.2 (2024-10-16)


### Bug Fixes

* **cnic:** ensure PHP 7.4 compatibility in vendor libs 

## 24.5.1 (2024-10-15)


### Bug Fixes

* **activity logging:** forward 0 as uid if there is no client session or uid present there 

# 24.5.0 (2024-10-11)


### Bug Fixes

* **cnic ssl:** fix php 7.4 compatibility 
* **cnic ssl:** prevent scenario where products are missing registrar property in db 


### Features

* **cnic ssl module:** implement automatic cert validation configuration and cert installation for Plesk/DirectAdmin/cPanel 

# 24.4.0 (2024-10-10)


### Features

* **cnic registrar module:** add translations for .uk additional fields 
* **cnic registrar module:** introduced registrar setting Automatic DNSSEC Deactivation on Transfer 

## 24.3.2 (2024-10-09)


### Bug Fixes

* **cnr domain registrar:** added ioncube support for php 8.1 and 8.2 

## 24.3.1 (2024-10-08)


### Bug Fixes

* **deps:** bump lit from 3.2.0 to 3.2.1 in /domain-search-src-files 

# 24.3.0 (2024-10-07)


### Features

* **hexonet & cnr registrar module:** added support for PHP 8.2 & support for WHMCS v8.11+ 

# 24.2.0 (2024-10-04)


### Features

* **cnic registrar module:** support for the High-Performance Setup via Registrar Module Settings 

# 24.1.0 (2024-10-02)


### Bug Fixes

* **domain-search-addon:** patched domain extraction and formatting logic 


### Features

* **cnic registrar module:** add additional field translations for .SK 

# 24.0.0 (2024-09-30)


### Bug Fixes

* **cnr registrar module:** additional domain fields: improvements for .eu, .fr, it 


### Features

* **cnr registrar module:** additional fields lang files/support: english, german, french, arabic (.de,.eu,.fr,.it for now) 


### BREAKING CHANGES

* **cnr registrar module:** For HEXONET/ispapi customers: please remove the include statements you have for our language files in your language override files under /lang/overrides.

## 23.13.2 (2024-09-27)


### Bug Fixes

* **domain-search-addon:** Improved domain cleaning logic to handle unsupported TLDs by merging and retaining only the matching TLD for search 

## 23.13.1 (2024-09-27)


### Bug Fixes

* **cnr registrar module:** consider fullphonenumber instead of phonenumber (missing phone-cc) 

# 23.13.0 (2024-09-17)


### Features

* **domain search addon:** support custom language files for official languages if available 

## 23.12.1 (2024-09-16)


### Bug Fixes

* **deps:** bump phpseclib/phpseclib from 3.0.41 to 3.0.42 

# 23.12.0 (2024-09-09)


### Bug Fixes

* **cnic ssl:** fix multiline file content handling for sectigo certificates 


### Features

* **cnic registrar module:** Extend domain renewal mode status and settings for TLDs that do not support explicit renewals via admin panel client domains configuration 

## 23.11.1 (2024-09-06)


### Bug Fixes

* **domain-search-addon:** Fix client theme path and premium domains toggle in search engine admin config 

# 23.11.0 (2024-09-02)


### Features

* **domain-search-addon:** Add support for custom languages 

## 23.10.7 (2024-08-26)


### Bug Fixes

* **ispapi registrar module:** .health transfer: skip additional fields (for registration only) 

## 23.10.6 (2024-08-22)


### Bug Fixes

* **cnic registrar module:** include .itregional TLDs in GetTldPricing import 

## 23.10.5 (2024-08-12)


### Bug Fixes

* **deps:** bump phpseclib/phpseclib from 3.0.39 to 3.0.41 

## 23.10.4 (2024-08-06)


### Bug Fixes

* **deps:** bump lit from 3.1.4 to 3.2.0 in /domain-search-src-files 

## 23.10.3 (2024-08-05)


### Bug Fixes

* **ispapi registrar module:** add missing registration prices for some premium domains 
* **ssl:** product configuration option is now hard linked to the product 


### Performance Improvements

* **domain-search-addon:** add custom.css stylesheet for custom styling 

## 23.10.2 (2024-07-29)


### Bug Fixes

* **domain-search-addon:** resolve 'TLD not supported' error in transfer results 

## 23.10.1 (2024-07-25)


### Bug Fixes

* **deps:** bump idna-uts46-hx in /domain-search-src-files 

# 23.10.0 (2024-07-25)


### Features

* **domain-search-addon:** introduced configuration to turn on/off mobile sticky menu and improved UI 

## 23.9.1 (2024-07-24)


### Bug Fixes

* **domain-search-addon:** resolve domain price range and default tab issues 
* **domain-search-addon:** resolved issue with suggestions tab causing no results to display in some cases 

# 23.9.0 (2024-07-23)


### Features

* **domain search addon:** Add functionality to reorder feature tabs for enhanced organization 

## 23.8.5 (2024-07-23)


### Bug Fixes

* **domain-search-addon:** resolve issue causing no results to display in some cases 

## 23.8.4 (2024-07-22)


### Bug Fixes

* **domain search addon:** correct TLD matching for third-level domains and improve domain extraction 

## 23.8.3 (2024-07-19)


### Bug Fixes

* **ispapi + cnic registrar module:** deactivate charset/collation setting when creating DB Tables 

## 23.8.2 (2024-07-17)


### Bug Fixes

* **cnic ssl module:** fix cert renew not updating cert id 

## 23.8.1 (2024-07-17)


### Bug Fixes

* **domain search addon:** reviewed and revamped menu for mobile and devices with smaller screens 

# 23.8.0 (2024-07-11)


### Features

* **domain search addon:** Remove additional scroll bar and implement infinite scrolling with browser scroll bar for better UX 

## 23.7.11 (2024-07-09)


### Bug Fixes

* **ispapi registrar module:** deprecation of Afternic and Namemedia aftermarket domains 

## 23.7.10 (2024-07-09)


### Bug Fixes

* **ispapi registrar module & domain search addon:** Changed aftermarket domain status to unavailable if no pricing, and domain search referrer from whmcs to system for reseller compatibility. 

## 23.7.9 (2024-07-08)


### Bug Fixes

* **ispapi registrar module:** patch .pm contact handling for transfers 

## 23.7.8 (2024-07-04)


### Bug Fixes

* **cnic registrar module:** fix pricing import (issue with IDN converter) 

## 23.7.7 (2024-07-04)


### Bug Fixes

* **ispapi registrar module:**  Reviewed and patched premium domains check which was flagging  premium domains as not available 

## 23.7.6 (2024-06-24)


### Bug Fixes

* **deps:** bump phpseclib/phpseclib from 3.0.38 to 3.0.39 

## 23.7.5 (2024-06-17)


### Bug Fixes

* **deps:** bump phpseclib/phpseclib from 3.0.37 to 3.0.38 

## 23.7.4 (2024-06-12)


### Bug Fixes

* **cnic dns & migration addon:** reviewed & fixed navbar styling and optimised user viewability 

## 23.7.3 (2024-06-06)


### Bug Fixes

* **cnic migrator addon:** patched format of displayed dates 

## 23.7.2 (2024-06-06)


### Bug Fixes

* **ispapi registrar module:** patch renewal mode shown/preselected 

## 23.7.1 (2024-06-05)


### Bug Fixes

* **deps:** bump lit from 3.1.3 to 3.1.4 in /domain-search-src-files 

# 23.7.0 (2024-06-05)


### Bug Fixes

* **cnic dns templating addon:** fix Template::apply to consider an optionally provided domain id 
* **ispapi registrar module:** SaveDNS using wrong TTL 


### Features

* **dns templating addon:** apply dns template after successful transfer 

## 23.6.1 (2024-06-03)


### Bug Fixes

* **cnic migrator & domain import addon:** reviewed & replaced deprecated php functions 

# 23.6.0 (2024-05-31)


### Features

* **ispapi registrar module:** creates an invoice when domain owner change is requested 

# 23.5.0 (2024-05-21)


### Bug Fixes

* **ispapi registrar module:** patch DNS Management's ALIAS RR in direction of type X-ALIAS-A 


### Features

* **cnic domain registrar:** mark non-instant domain registrations as pending registration status 

## 23.4.5 (2024-05-08)


### Performance Improvements

* **cnic registrar module:** perf. review of Registrar Lock Support Detection for UI update 
* **ispapi registrar module:** perf. review of Registrar Lock Support Detection for UI update 

## 23.4.4 (2024-05-07)


### Bug Fixes

* **ispapi registrar module:** cleanup var_dump 

## 23.4.3 (2024-05-02)


### Bug Fixes

* **ispapi/cnic registrar module:** fix icons / counter of widgets 

## 23.4.2 (2024-05-02)


### Bug Fixes

* **cnic registrar module:** review sync method to cover foreign transfers correctly 

## 23.4.1 (2024-05-02)


### Bug Fixes

* **ispapi registrar module:** cleanup relicts of old IDN Converter library 

# 23.4.0 (2024-05-02)


### Features

* **cnic domain search:** Enable Direct Link Search with Predefined Search Term to Skip Two-Step SearchProcess 

## 23.3.6 (2024-04-30)


### Bug Fixes

* **do not upgrade:** internal testing fix for the broken archives - do not upgrade 

## 23.3.5 (2024-04-30)


### Bug Fixes

* **archives:** this is just a test release to check broken archives - do not upgrade 

## 23.3.4 (2024-04-25)


### Bug Fixes

* **ispapi registrar module:** review .swiss additional fields to support natural persons 

## 23.3.3 (2024-04-18)


### Bug Fixes

* **release process:** building registrar logo with version number 
* **release process:** reviewed gulp tasks and gh secrets usage 

## 23.3.2 (2024-04-16)


### Bug Fixes

* **deps:** bump lit from 3.1.2 to 3.1.3 in /domain-search-src-files 

## 23.3.1 (2024-04-16)


### Bug Fixes

* **cnic registrar module:** patch PHP Warning in Command Library StatusDomain 

# 23.3.0 (2024-04-11)


### Bug Fixes

* **cnic ssl module:** avoid showing duplicate validation information in Client Area 
* **cnic ssl module:** fix revoke certificate in CNIC 
* **ispapi registrar module:** patch dns management in direction of IDNs in address field 


### Features

* **cnic ssl module:** improve wildcard domain handling in CSR parsing 


### Performance Improvements

* **ispapi registrar module:** reviewed & replaced api idn conversion with php-idn-converter 

## 23.2.5 (2024-04-10)


### Bug Fixes

* **deps:** bump idna-uts46-hx in /domain-search-src-files 

## 23.2.4 (2024-04-08)


### Bug Fixes

* **zip archive:** rebuild (docker container patch) 

## 23.2.3 (2024-04-06)


### Bug Fixes

* **cnic ssl module:** fix parsing of DNS records for Sectigo certificates 

## 23.2.2 (2024-04-05)


### Bug Fixes

* **deps:** bump centralnic-reseller/php-sdk from 8.0.16 to 8.0.17 

## 23.2.1 (2024-04-05)


### Bug Fixes

* **ispapi registrar module:** reviewed renewalmode UI for .at,.dk etc tlds 

# 23.2.0 (2024-03-20)


### Features

* **ispapi registrar module:** Allow resellers to change domain renewals to AUTODELETE on specific tlds e.g. (.DK, .AT, etc) from Domain Configurations via admin panel 

# 23.1.0 (2024-03-19)


### Features

* **cnic registrar module:** suppress api-side id protection service on demand 
* **ispapi registrar module:** suppress api-side id protection service on demand 

## 23.0.5 (2024-03-15)


### Bug Fixes

* **cnic ssl module:** fix centralnic dns validation method for some certificate classes 
* **cnic ssl module:** fix unable to order wildcard certificates with CNIC 
* **cnic ssl module:** improve CSR validation 
* **cnic ssl module:** improve handling of DNS and FILE validation methods in CNIC 

## 23.0.4 (2024-03-13)


### Performance Improvements

* **cnic domain search:** minifying javascript source files to improve the performance and user experience 

## 23.0.3 (2024-03-12)


### Bug Fixes

* **cnic domain search addon:** remove invalid characters from searched keywords 

## 23.0.2 (2024-03-12)


### Bug Fixes

* **cnic ssl module:** fix CNIC certificates not showing in status 

## 23.0.1 (2024-03-12)


### Bug Fixes

* **cnic migrator addon:** fix merge issue 

# 23.0.0 (2024-03-11)


### Features

* **cnic migrator addon:** switch email configuration files to email templates 


### BREAKING CHANGES

* **cnic migrator addon:** We switched from json configuration file based approach to using WHMCS built-in
email templating system. Check our Documentation at https://www.hexonet.support/hc/en-gb/articles/13653135500573-WHMCS-Domain-Migrator-Addon Section Client Email Templates and following.

## 22.7.5 (2024-3-7)


### Bug Fixes

* **cnic ssl module:** fix contact handling in CentralNic SSL module 

## 22.7.4 (2024-3-7)


### Performance Improvements

* **release automation:** to no longer use Chrome for web scripting 

## 22.7.3 (2024-3-6)


### Bug Fixes

* **ispapi registrar module:** additional fields: add description for field .IT PIN 
* **ispapi registrar module:** additional fields: add description for field .IT PIN (Transfer) 

## 22.7.2 (2024-3-6)


### Bug Fixes

* **software bundle:** patched issues with ioncube encryption mechanism 

## 22.7.1 (2024-3-5)


### Bug Fixes

* **cnic registrar module:** create todo item for 0Y term transfers only if pricing is not 0.00 
* **ispapi registrar module:** create todo item for 0Y term transfers only if pricing is not  0.00 

# 22.7.0 (2024-3-4)


### Bug Fixes

* **cnic dns templating addon:** review default nameservers for DNS Management 
* **dns addon:** fix handling of IDN domains 


### Features

* **dns addon:** add option to enforce registry nameservers when creating dns zone 
* **ispapi registrar module:** nameserver configuration setting for dns templating addon 

## 22.6.3 (2024-3-4)


### Bug Fixes

* **ispapi registrar module:** improved error messaging for domain transfers pre-checks 

## 22.6.2 (2024-3-4)


### Bug Fixes

* **cnic registrar module:** patch handling of contact data's middlename via firstname field 

## 22.6.1 (2024-3-1)


### Bug Fixes

* **deps:** bump idna-uts46-hx in /domain-search-src-files 

# 22.6.0 (2024-2-27)


### Features

* **ispapi/cnic registrar module:** client area nameserver update to show a provider-specific error 

# 22.5.0 (2024-2-27)


### Features

* **cnic registrar module:** add auto-loading custom hooks file (/resources/hooks_cnic_custom.php) 

## 22.4.9 (2024-2-26)


### Bug Fixes

* **deps:** bump phpseclib/phpseclib from 3.0.35 to 3.0.36 

## 22.4.8 (2024-2-26)


### Bug Fixes

* **hexonet registrar module:** (89) Show aftermarket domains as available via regular domain tab in cnic domain search addon and whmcs core search engine 

## 22.4.7 (2024-2-26)


### Bug Fixes

* **ispapi registrar module:** patch loading the list of existing email forwardings 

## 22.4.6 (2024-2-22)


### Bug Fixes

* **cnic / ispapi registrar module:** ignore Migrator Addon related Transfers in Post-Transfer Processing 

## 22.4.5 (2024-2-19)


### Bug Fixes

* **cnic migrator addon:** fix country code field forwarding to HEXONET integration 

## 22.4.4 (2024-2-16)


### Bug Fixes

* **cnr registrar module:** fix additional fields generator (.fr at least affected) 

## 22.4.3 (2024-2-15)


### Bug Fixes

* **cnic registrar module:** patched .EU domain transfers with too many contact data submitted 
* **cnic registrar module:** using unformatted phone number for registrations and transfers 

## 22.4.2 (2024-2-15)


### Bug Fixes

* **composer.json:** deprecated PHP version requirement 

## 22.4.1 (2024-2-9)


### Bug Fixes

* **cnr registrar module:** aftermarket integration: check for registrar id before processing 
* **cnr registrar module:** aftermarket integration: don't set a registration to pending transfer 
* **hooks:** fixed scope of hooks 
* **ispapi registrar module:** keep non-realtime registrations pending until completion e.g. .dk 

# 22.4.0 (2024-2-6)


### Features

* **cnr registrar module:** Implemented Transfer Status and Log integration for domains in "Pending Transfer" status 

## 22.3.8 (2024-2-3)


### Bug Fixes

* **migrator:** improve database performance 

## 22.3.7 (2024-2-2)


### Bug Fixes

* **cnic dns addon:** Ensure freshly created DNS Templates are available for Bulk Update 

## 22.3.6 (2024-2-2)


### Bug Fixes

* **ispapi registrar module:** fix SaveDNS integration (return error case of internal GetDNS call) 

## 22.3.5 (2024-2-2)


### Bug Fixes

* **cnr registrar module:** minor improvement for setting transferlock within registration process 

## 22.3.4 (2024-2-1)


### Bug Fixes

* **deps:** bump lit from 3.1.1 to 3.1.2 in /domain-search-src-files 

## 22.3.3 (2024-2-1)


### Bug Fixes

* **domain search addon:** enhance Compatibility for WHMCS Database Operations 


### Performance Improvements

* **css and javascripts:** preloading stylesheets and defer loading javascripts to improve UI 

## 22.3.2 (2024-1-30)


### Performance Improvements

* **css and js files:** reviewed and optimised css and js file with resource hints 

## 22.3.1 (2024-1-24)


### Bug Fixes

* **cnic and ibs registrar:** patch for adding to do items for  domain transfers without renewals 

# 22.3.0 (2024-1-22)


### Features

* **ispapi/cnr/ibs registrar module:** add todo item in case of free/0Y transfer 

## 22.2.1 (2024-1-18)


### Bug Fixes

* **ispapi & cnic registrar:** exclude invalid domains from appearing in the SearchEngine via API 

# 22.2.0 (2024-1-16)


### Features

* **domain search addon:** Added a quick link for Aftermarket domains in Regular/Suggestions tab search results, directing users to the Aftermarket search tab. 

## 22.1.2 (2024-1-16)


### Bug Fixes

* **domain search addon:** Marking Aftermarket domains as reserved in regular and suggestion tabs. 

## 22.1.1 (2024-1-15)


### Bug Fixes

* **domain search addon:** Fixed an issue that was preventing the adding domains to the cart for domain transfers. 

# 22.1.0 (2024-1-15)


### Features

* **domain search addon:** aftermarket domains integration for HX and CNIC 

## 22.0.5 (2024-01-11)


### Bug Fixes

* **ispapi registrar module:** .ES fields (X-ES-REGISTRANT-TIPO-IDENTIFICACION, add option VAT ID) 

## 22.0.4 (2024-01-10)


### Bug Fixes

* **deps:** bump lit from 3.1.0 to 3.1.1 in /domain-search-src-files 

## 22.0.3 (2024-01-10)


### Bug Fixes

* **domain search addon:** fixed the stylesheet loading issue for WHMCS installations in sub-folders 

## 22.0.2 (2024-01-10)


### Bug Fixes

* **ispapi registrar module:** temporarily deactivate premium domain data auto-cleanup 

## 22.0.1 (2024-01-09)


### Bug Fixes

* **deps:** bump phpseclib/phpseclib from 3.0.34 to 3.0.35 

# 22.0.0 (2024-01-09)


### Features

* **ssl:** implement new CNR SSL API 2.0 


### BREAKING CHANGES

* **ssl:** Existing legacy certificates must be migrated by opening the SSL Addon once.

## 21.6.13 (2024-01-08)


### Bug Fixes

* **cnr registrar:** fix ignored error on domain status when domain is transfered away 

## 21.6.12 (2023-12-15)


### Bug Fixes

* **cnr registrar:** make sure DNS zone is existing when saving records 
* **dns addon:** fix template failing to apply 

## 21.6.11 (2023-12-14)


### Bug Fixes

* **domain search addon:** Updated the link for transferring domains to our search engine addon URL, overriding the default Store > Transfer Domain To Us link. 

## 21.6.10 (2023-12-14)


### Bug Fixes

* **domain search addon:** Fixed the "cannot redeclare gettldlist" error issue for specific resellers. 

## 21.6.9 (2023-12-07)


### Bug Fixes

* **domain search addon:** Domain transfer authorization codes with dots (.) were not being processed correctly. 

## 21.6.8 (2023-11-24)


### Bug Fixes

* **cnic registrar module:** remove contact-related params NEW, PREVERIFY and AUTODELETE 

## 21.6.7 (2023-11-24)


### Bug Fixes

* **ispapi registrar module:** tLD & Pricing Import to ignore garbage data from API e.g. .nu (CA) 

## 21.6.6 (2023-11-17)


### Bug Fixes

* **deps:** bump lit from 3.0.2 to 3.1.0 in /domain-search-src-files 

## 21.6.5 (2023-11-10)


### Bug Fixes

* **ci:** test release process after rewrite (no need to upgrade) 
* **deps:** bump lit from 3.0.1 to 3.0.2 in /domain-search-src-files 
* **ispapi registrar module:** fix Transfer integration and use of additional fields (e.g. .dk) 
* **release process:** patch release process 

## 21.6.4 (2023-11-02)

### Bug Fixes

- **deps:** bump idna-uts46-hx in /domain-search-src-files 
- **deps:** bump lit from 3.0.0 to 3.0.1 in /domain-search-src-files 

## 21.6.3 (2023-10-30)

### Bug Fixes

- **ibs / cnic / ispapi registrar modules:** patch issue with if branch in dnssec template 

## 21.6.2 (2023-10-30)

### Bug Fixes

- **ibs / cnic / ispapi registrar modules:** review dnssec template for translation support , closes #271

## 21.6.1 (2023-10-25)

### Bug Fixes

- **ispapi registrar module:** reviewed handling of applications (premium domains, .swiss et al) 

# 21.6.0 (2023-10-20)

### Features

- **cnic registrar module:** add support for managing DS records in DNSSEC 
- **cnic registrar module:** automatically detect if DNSSEC supports DS records for TLD 
- **ibs registrar module:** automatically detect if DNSSEC supports DS records for TLD 
- **ispapi registrar module:** auto-detect which dnssec form is supported (dsdata or dnskey) 
- **ispapi registrar module:** revamped DNSSEC management feature 

## 21.5.4 (2023-10-12)

### Bug Fixes

- **ssl module:** fix default registrar fallback 

## 21.5.3 (2023-10-12)

### Bug Fixes

- **ispapi registrar module:** review additional domain fields for TLD .giving 

## 21.5.2 (2023-10-11)

### Bug Fixes

- **cnic registrar module:** deprecate & cleanup of feature "Daily Cron" 

## 21.5.1 (2023-10-11)

### Bug Fixes

- **cnic & ispapi registrar module:** Domain private Nameservers access and deletion functionality fixed. 

# 21.5.0 (2023-10-09)

### Features

- **cnic registrar module:** added AA buttons for approving/rejecting outgoing transfers 
- **ispapi registrar module:** added AA buttons for approving/rejecting outgoing transfers 

## 21.4.7 (2023-10-09)

### Bug Fixes

- **package.json:** bumped semantic-release-whmcs package depedency to 5.0.4 (no need to upgrade) 

## 21.4.6 (2023-10-02)

### Bug Fixes

- **cnic registrar module:** add DNSZone for EmailForwardings if not present 

## 21.4.5 (2023-09-29)

### Bug Fixes

- **ispapi/cnic registrar module:** additional domain fields validation scope & processing 

## 21.4.4 (2023-09-28)

### Bug Fixes

- **ispapi registrar module:** reviewed Get/SaveEmailforwarding. Create DNSZone dnsmanagement-like 

## 21.4.3 (2023-09-28)

### Bug Fixes

- **cnic domain monitoring addon:** patched an issue throwing an error on activation 

## 21.4.2 (2023-09-28)

### Bug Fixes

- **migrator addon:** store EPP codes without encoded HTML entities 

## 21.4.1 (2023-09-28)

### Bug Fixes

- **cnic domain monitoring addon:** delete record functionality patch 
- **cnic domain monitoring addon:** patch to recalculate premium prices manually with extended info 

# 21.4.0 (2023-09-27)

### Features

- **cnic domain monitoring addon:** Sync premium status and apply pricing updates to domains 

## 21.3.1 (2023-09-26)

### Bug Fixes

- **ispapi registrar module:** patch PHP Error in GetContactDetails in case of missing API data 

# 21.3.0 (2023-09-25)

### Features

- **cnic & ispapi registrar module:** implemented validation for additional fields on the domain cart page 

## 21.2.4 (2023-09-25)

### Bug Fixes

- **ispapi registrar module:** .eu domain registration error due to conflicting client data fields 

## 21.2.3 (2023-09-20)

### Bug Fixes

- **cnic search engine addon:** fixed ob_start conflict with zlib compression 

## 21.2.2 (2023-09-13)

### Bug Fixes

- **ispapi registrar:** add multiple improvements to DNS Management and detection of duplicate RRs , closes #267

## 21.2.1 (2023-09-06)

### Bug Fixes

- **cnic domain search addon:** patched an issue related to add/remove items to cart 

# 21.2.0 (2023-09-05)

### Features

- **cnic domain search addon:** notifications when adding items to cart; UI for info in transfer tab 

## 21.1.2 (2023-08-31)

### Bug Fixes

- **cnic domain search addon:** sidebar menu entries on review & checkout page 

## 21.1.1 (2023-08-31)

### Bug Fixes

- **cnic domain search addon:** patched a bug related to domain transfers auth code 

# 21.1.0 (2023-08-31)

### Features

- **ispapi registrar module:** to-Do List add: failed post-transfer updates + non-free domain trades 

## 21.0.3 (2023-08-29)

### Bug Fixes

- **readme:** updated path of readme.md file 

## 21.0.2 (2023-08-29)

### Bug Fixes

- **readme.md:** updated readme.md file 

## 21.0.1 (2023-08-28)

### Bug Fixes

- **cnic domain importer:** fix controller endpoints json response for http code 200 

# 21.0.0 (2023-08-28)

### Bug Fixes

- **cnic + ispapi registrar module:** inject private nameserver list now via child theme 
- **ispapi registrar module:** add global default TTL Setting for DNS RR 
- **ispapi registrar module:** deprecated add. fields injection in admin area (contact information) 
- **ispapi registrar module:** Dns Management replacement for RR deletion via wildcard 

### Features

- **cnic + ispapi registrar module:** add exact error of DNS Update to output and more record types (child theme) 
- **cnic + ispapi registrar module:** add support for TTL field for DNS Management Section 
- **cnic + ispapi registrar module:** review private nameserver deletion for better UX 
- **cnic registrar module:** add support for MXE resource record (internally covered via MX, A) 
- **cnic sex/twenty-one theme:** show success message for succeeded dns update 
- **ispapi registrar module:** offer more supported DNS Resource Records 

### BREAKING CHANGES

- **ispapi registrar module:** The way of doing the additional domain fields injection on contact information page in admin are wasn't compatible to all themes and were it did not work, we run into bugs. If you want to cover a contact update via admin area, please do the additional fields update via domain details first and then the contact update itself.
- **cnic + ispapi registrar module:** We use beneficial child themes now (compatible to WHMCS 8) to improve the DNS Management Section. We added a TTL field plus better error / success messaging and more supported resource records. Please ensure so update your template fields by taking over custom changes we applied to includes/alert.tpl and clientareadomaindns.tpl. Find our custom files under /templates/cnic-six or /templates/cnic-twenty-one. Custom changes are wrapped with comments to ease up taking them over.
- **cnic + ispapi registrar module:** Javascript-based way for private Nameserver List injection got replaced by
  injection over child theme.

## 20.0.4 (2023-08-28)

### Bug Fixes

- **cnic domain search addon:** input search fix for bulk domain transfers 

## 20.0.3 (2023-08-25)

### Bug Fixes

- **cnic registrar module:** .dk transfers to be initiated without contact data 

## 20.0.2 (2023-08-24)

### Bug Fixes

- **composer dependencies:** changed the way of producing the vendor directory 

## 20.0.1 (2023-08-04)

### Bug Fixes

- **cnic & ispapi registrar module:** patch for pre-select domain addons on checkout 

# 20.0.0 (2023-08-04)

### Bug Fixes

- **cnic registrar module:** patch GetContactDetails to return all contact even if not set 
- **ispapi registrar module:** improved description for .NO "Registrant ID Number" additional field 
- **ispapi registrar module:** inject additional fields via Child Theme (deprecate JS solution) 

### BREAKING CHANGES

- **ispapi registrar module:** Replaced our Javascript-based injection of additional fields into the contact
  information form in clientarea with a mechanism using Child Themes.

## 19.1.3 (2023-07-31)

### Bug Fixes

- **cnic dns addon:** disable Apply button while in progress 

## 19.1.2 (2023-07-31)

### Bug Fixes

- **cnic registrar module:** review registrar context in hooks 

## 19.1.1 (2023-07-31)

### Bug Fixes

- **cnic registrar module:** additional fields conditional requirements detection 

# 19.1.0 (2023-07-27)

### Features

- **cnic dns addon:** add ability to bulk apply templates to multiple domains 

## 19.0.16 (2023-07-26)

### Bug Fixes

- **cnic registar module:** fix issue with additional fields update in `_SaveContactDetails` 

## 19.0.15 (2023-07-26)

### Bug Fixes

- **cnic registrar module:** domain Sync to map Active to Transferred Away 

## 19.0.14 (2023-07-26)

### Bug Fixes

- **ispapi registrar module:** add X-AT-DISCLOSE = 0 in contact data updates (auto-hide contact data) 

## 19.0.13 (2023-07-25)

### Bug Fixes

- **cnic registrar module:** no PHP error when saving contact data in context of pending domains 

## 19.0.12 (2023-07-25)

### Bug Fixes

- **cnic domain search add-on:** Patched domain suggestion search ending in PHP error 

## 19.0.11 (2023-07-24)

### Bug Fixes

- **cnic registrar module:** fix transfer precheck on shopping cart 

## 19.0.10 (2023-07-24)

### Bug Fixes

- **cnic and ispapi registrar module:** beautifying the system activity logs 
- **ispapi registrar module:** getEPPCode for .NZ, .FI reviewed 
- **ispapi registrar module:** logging for renewal patched 

## 19.0.9 (2023-07-18)

### Bug Fixes

- **ispapi + cnic registrar module:** cleanup additional fields handling in \_GetDomainInformation 

## 19.0.8 (2023-07-14)

### Bug Fixes

- **cnic ssl addon:** patch ouput of Intermediate Cert + Root Cert for CNR 

## 19.0.7 (2023-07-13)

### Bug Fixes

- **cnic registrar module:** replace comma in additional field option labels (=new option for WHMCS) 

## 19.0.6 (2023-07-13)

### Bug Fixes

- **cnic domain importer:** do not include additional fields in import (auto-reg lookup of whmcs) 
- **cnic registrar module:** patch AdditionalFields' Class internal function call to $this context 

## 19.0.5 (2023-07-13)

### Bug Fixes

- **cnic registrar module:** patched issue related to domain status for DNS management 

## 19.0.4 (2023-07-13)

### Bug Fixes

- **cnic ssl addon:** works again with ispapi registrar module 

## 19.0.3 (2023-07-12)

### Bug Fixes

- **cnic registrar module:** review and cleanup of additional fields' required property detection 

## 19.0.2 (2023-07-11)

### Bug Fixes

- **cnic registrar module:** patch issue in field generator 

## 19.0.1 (2023-07-10)

### Bug Fixes

- **cnic registrar module:** cleanup additional fields tmp. workaround 

# 19.0.0 (2023-07-10)

### Features

- **cnic registrar module:** api-driven additional domain fields integration (no config required) 

### BREAKING CHANGES

- **cnic registrar module:** New API-driven way for Additional Domain Fields added. Therefore, a custom configuration via /resources/domains/additionalfields.php is no longer required for the cnic registrar module. It follows the HEXONET Brand in that regard with few improvements. The Integration itself in direction of additional domain fields is by this step fully API-driven and with no support effort (missing or wrong additional domain fields configuration) and it makes a custom configuration entirely superfluous. In addition, we have made auto-prefilling available for tax id, language, country related input fields and we made the fields 100% translatable via Language Override Files.
  If you're interested in adding your custom translation, add domains with TLDs of interests to your Shopping Cart and switch to the Shopping Cart Item's Configuration. There, add "&showtranslationkeys=1" to the URL and press enter. Instead of the texts, you'll now see the Translation Keys which can be used in the Language Override files for adding your custom translations. If you remove that URL parameter again, texts will be displayed as usual. The fallback will always be our default english texts in case a translation is not present. It allows for translating step by step.

## 18.0.3 (2023-07-07)

### Bug Fixes

- **cnic domain search engine addon:** fixed DB query issue preventing addon upgrade 

## 18.0.2 (2023-07-05)

### Bug Fixes

- **cnic domain search addon:** updated broken url in spotlight tlds section 

## 18.0.1 (2023-07-05)

### Bug Fixes

- **cnic ssl addon:** patch issue with missing dependency utopia/domains 

# 18.0.0 (2023-07-03)

### Features

- **cnic domain search addon:** Deprecating domain search v2 and introducing domain search v3 

### BREAKING CHANGES

- **cnic domain search addon:** In this release, we have deprecated Version 2 of our ISPAPI Domain Search addon. As a result, it is no longer accessible. We kindly ask you to remove the older version of our domain search addon and start with the Version 3. To take advantage of the new and improved Domain Search with exciting features, we recommend reading and following our updated public documentation.

## 17.2.26 (2023-07-03)

### Bug Fixes

- **cnic registrar module:** fix private nameservers page in client area not working 

## 17.2.25 (2023-06-28)

### Bug Fixes

- **ispapi registrar module:** improve additional fields injection theme compatibility (lagom) 

## 17.2.24 (2023-06-23)

### Bug Fixes

- **cnic registrar module:** remove additional fields for .SWISS Domain Transfers 

## 17.2.23 (2023-06-22)

### Bug Fixes

- **cnic registrar module:** patch .swiss transfers (consider lower-case parameter name) 

## 17.2.22 (2023-06-22)

### Bug Fixes

- **migrator addon:** abort migration if non-premium domain is premium on target registrar 

## 17.2.21 (2023-06-22)

### Bug Fixes

- **cnic registrar module:** missing .ES additional fields (Admin, Tech, Billing) for registrations 
- **cnic registrar module:** patch .SWISS Transfer (removing parameter CLASS = SWISS-GOLIVE) 
- **ispapi registrar module:** patch dns management activation via sync to rely on dnszone status 

## 17.2.20 (2023-06-16)

### Performance Improvements

- **cnic registrar module:** remove check for last version in registrar module overview 

## 17.2.19 (2023-06-16)

### Bug Fixes

- **cnic registrar module:** premium domain transfer support 

## 17.2.18 (2023-06-14)

### Bug Fixes

- **ispapi registrar module:** migrate connectivity check to \_config_validate 

## 17.2.17 (2023-06-14)

### Bug Fixes

- **cnic registrar module:** move connection validation to \_config_validate 

## 17.2.16 (2023-06-13)

### Bug Fixes

- **cnic registrar module:** use configured data for admin/tech/billing if not ＂Use Clients Details＂ 

## 17.2.15 (2023-06-12)

### Bug Fixes

- **cnic registrar module:** fix expirydate detection (consider api property renewaldate) 

## 17.2.14 (2023-06-09)

### Bug Fixes

- **cnic registrar module:** patched PHP Error in SaveContactDetails 

## 17.2.13 (2023-06-09)

### Bug Fixes

- **ispapi registrar module:** dNS Management 

## 17.2.12 (2023-06-07)

### Bug Fixes

- **ispapi registrar module:** restrict output of "Cancel Transfer", "Resend Transfer Approval Email" 

## 17.2.11 (2023-06-07)

### Bug Fixes

- **cnic + ispapi registrar module:** patch getConfigArray to consider custom admin folder name 

## 17.2.10 (2023-06-06)

### Bug Fixes

- **ispapi registrar module:** update .HK registration policies url 

## 17.2.9 (2023-06-05)

### Bug Fixes

- **ispapi registrar module:** generic field solution for google TLDs (X-ACCEPT-SSL-REQUIREMENT) 

## 17.2.8 (2023-06-02)

### Bug Fixes

- **cnic registrar module:** patch wrong output of eppcode with special chars 

## 17.2.7 (2023-06-02)

### Bug Fixes

- **ispapi registrar module:** patched expirydate for new regs (finalization-, failuredate n/a yet) 

## 17.2.6 (2023-05-31)

### Bug Fixes

- **cnic registrar module:** fix .SWISS additional domain fields binding to default WHMCS' fields 

## 17.2.5 (2023-05-31)

### Bug Fixes

- **ispapi registrar module:** contact information form & reviewed additional domain fields injection 

## 17.2.4 (2023-05-30)

### Bug Fixes

- **ispapi registrar module:** remove X-SE-ACCEPT-REGISTRATION-TAC from Contact Update 

## 17.2.3 (2023-05-24)

### Bug Fixes

- **cnic registrar module:** include contact data in .SI Transfer Request 

## 17.2.2 (2023-05-22)

### Bug Fixes

- **ispapi registrar module:** add missing namespace to class Carbon 

## 17.2.1 (2023-05-22)

### Bug Fixes

- **cnic registrar module:** add additional domain fields for .EUS 

# 17.2.0 (2023-05-22)

### Bug Fixes

- **ispapi registrar module:** patch pending contact verification output 
- **ispapi registrar module:** review `setPendingSuspension` integration for Registrant Verification 
- **ispapi registrar module:** review IRTP for 60d lock display and lock opt-out 

### Features

- **cnic registrar module:** add initial IRTP integration 

## 17.1.7 (2023-05-16)

### Bug Fixes

- **cnic registrar module:** trimming of contact data before use in api commands 

## 17.1.6 (2023-05-16)

### Performance Improvements

- **all registrar modules:** improve performance for Domain Registrations page in Admin Area 

## 17.1.5 (2023-05-16)

### Bug Fixes

- **ispapi registrar module:** fix for Creating DNS Zone as non-hidden internal 

## 17.1.4 (2023-05-10)

### Bug Fixes

- **cnic registrar module:** PHP Error fix in Domain Availability Check 

## 17.1.3 (2023-05-09)

### Bug Fixes

- **cnic registrar module:** support for .CAT domains in WHMCS 

## 17.1.2 (2023-05-05)

### Bug Fixes

- **cnic domain importer addon:** import: show original msg if no translation available 

## 17.1.1 (2023-05-05)

### Bug Fixes

- **cnic registrar module:** fix PHP Error in Aavailability Check , closes #249

# 17.1.0 (2023-05-03)

### Bug Fixes

- **cnic registrar module:** fix .app additional domain fields 
- **cnic registrar module:** fix not skipping contacts on transfer when using migrator 

### Features

- **cnic registrar:** show warning in DNS Management page if nameservers do not point to KeyDNS 
- **templates:** include child templates for improving DNS management 

## 17.0.17 (2023-05-02)

### Bug Fixes

- **ispapi registrar module:** DomainTransferSync > getContactDetailsWHMCS error fix 
- **ispapi registrar module:** function hook_transliterate conflict fix 

## 17.0.16 (2023-04-28)

### Bug Fixes

- **ispapi registrar module:** fix IRTP Lock output 

## 17.0.15 (2023-04-28)

### Bug Fixes

- **ispapi registrar module:** review .eu fields (country of citizenship dropped for companies) 

## 17.0.14 (2023-04-27)

### Bug Fixes

- **ispapi registrar module:** patch GetEPPCode implementation for .eu 

## 17.0.13 (2023-04-26)

### Bug Fixes

- **ispapi registrar module:** final patch for Transfer-related Buttons in Admin Area 

## 17.0.12 (2023-04-26)

### Bug Fixes

- **ispapi registrar module:** buttons related to Pending Transfer not showing 

## 17.0.11 (2023-04-24)

### Bug Fixes

- **ispapi registrar module:** patch Domain Sync for WHMCS7 (laravel query builder) 

## 17.0.10 (2023-04-24)

### Bug Fixes

- **ispapi registrar module:** patch system-internal transfer (USERTRANSFER) 

## 17.0.9 (2023-04-21)

### Bug Fixes

- **cnr + ispapi registrar module:** patch grace & redemption fees , closes #248

## 17.0.8 (2023-04-19)

### Bug Fixes

- **cleanup:** assets cleanup 

## 17.0.7 (2023-04-18)

### Bug Fixes

- **cnic registrar module:** keep additional fields related files unencrypted 

## 17.0.6 (2023-04-17)

### Bug Fixes

- **ispapi registrar module:** .dk sync: status cancelled requires active as true 

## 17.0.5 (2023-04-17)

### Bug Fixes

- **ispapi registrar module:** .dk domain sync: switch to cancelled in case of status PENDINGDELETE 

## 17.0.4 (2023-04-17)

### Bug Fixes

- **ispapi+cnic registrar module:** review output of Transfers (GetDomainInformation) 

## 17.0.3 (2023-04-14)

### Bug Fixes

- **cnic registrar:** revamped additional fields for \*.au tld 

## 17.0.2 (2023-04-14)

### Bug Fixes

- **cnic registrar module:** fix for Resend transfer email and cancel domain transfer buttons 
- **cnic registrar:** add required additional field for .app tld 

## 17.0.1 (2023-04-05)

### Bug Fixes

- **cnic registrar module:** avoid changing nameservers when activating dns zone 

# 17.0.0 (2023-04-05)

### Bug Fixes

- **cnic domain importer:** support CentralNic Reseller Module as Registrar in Dropdown List 
- **cnr registrar module:** patch integration of special admin area buttons 
- **cnr/ispapi registrar modules:** upgrade to v8.0.5 of connector library (curlopt settings patch) 

### Code Refactoring

- **hx reg mod:** replaced querydomainrepositoryinfo with querydomainoptions (categories) 

### Features

- **cnic registrar module:** show connectivity result in registrar module settings overview 
- **cnic registrar module:** support of domain restores 
- **cnic+ispapi registrar module:** add/review transfer precheck on shopping cart level 
- **cnic+ispapi registrar module:** added/reviewed injection of private nameservers listing 
- **cnic+ispapi registrar module:** added/reviewed injection of private nameservers listing 
- **cnr registrar module:** add "Cancel Domain Transfer" / "Resend Transfer Approval Email" buttons 
- **cnr registrar module:** added automatic/manual supension/unsuspension feature 
- **ispapi registrar module:** add explicit system activity logs for NS and DNSZone RRs updates 
- **ispapi registrar module:** auto post-transfer contact & nameserver update extended to all TLDs 

### BREAKING CHANGES

- **hx reg mod:** The internal data structure of TLD Settings got extended. Please execute the following SQL Query to avoid PHP issues: ``DELETE FROM `tbltransientdata` WHERE name LIKE "ispapiZoneInfo%"``
- **ispapi registrar module:** Post-Transfer Update is no longer only covering .com/.net/.cc/.tv, but all TLDs. In addition, it first updates contact data and then doing the nameserver update. Nameserver Data is now taken out of the order in WHMCS which is faster than looking this up from transfer request. The post processing got in addition moved into a hook and isn't any longer part of the TransferSync (Separation of Concerns).

## 16.15.23 (2023-03-31)

### Bug Fixes

- **ispapi registrar module:** dropped email check in contact data update mechanism after transfer 

## 16.15.22 (2023-03-31)

### Bug Fixes

- **cnic migrator addon:** drop whois data lookup; problematic in case of active id protection 

## 16.15.21 (2023-03-29)

### Bug Fixes

- **ispapi:** fix for requesting authcode for .de domains via whmcs 

## 16.15.20 (2023-03-27)

### Bug Fixes

- **cnic:** fallback to expiration date if paid date is not returned from API 

## 16.15.19 (2023-03-24)

### Bug Fixes

- **cnic:** set cancelled domains to default renewal mode in pre cron check 

## 16.15.18 (2023-03-24)

### Bug Fixes

- **cnic:** use correct expiration date in daily cron 

## 16.15.17 (2023-03-17)

### Bug Fixes

- **cnic migrator addon:** fix fieldnames consumed from GetClientsDetails 

## 16.15.16 (2023-03-17)

### Bug Fixes

- **cnic migrator addon:** auto-retry transfer without contact data to improve success rate 

## 16.15.15 (2023-03-16)

### Bug Fixes

- **cnic migrator addon:** patched whois data lookup for registrant & admin 

## 16.15.14 (2023-03-14)

### Bug Fixes

- **cnic migration addon:** added fallback to whmcs data in case Whois Data lookup fails 

## 16.15.13 (2023-03-06)

### Bug Fixes

- **ispapi registrar module:** migrate .AT whois disclose to hardcoded solution (non-ui solution) 

## 16.15.12 (2023-03-06)

### Bug Fixes

- **ispapi registrar module:** reviewed expirydate sync of domains in redemption 

## 16.15.11 (2023-03-03)

### Bug Fixes

- **ispapi registrar module:** in case of a restorable domain do only return "expired" in sync , closes #XAT-159107

## 16.15.10 (2023-03-03)

### Bug Fixes

- **migrator addon:** doing whois data lookup via localAPI; cnic: AddContact made optional 

## 16.15.9 (2023-03-03)

### Bug Fixes

- **cnr registrar module:** exclude transfer precheck in TransferDomain integration 
- **cnr registrar module:** fix ClientAreaHeadOutput to only invoke function if present 

## 16.15.8 (2023-03-03)

### Bug Fixes

- **cnic migrator addon:** .uk: do a push via losing registrar after initiating the transfer 
- **cnr registrar module:** review .uk transfer (action=request); requires Push at losing Registrar 
- **ispapi registrar module:** .uk transfers using action=request (waiting for Domain Release / Push) 

## 16.15.7 (2023-02-22)

### Bug Fixes

- **ispapi registrar module:** added missing additional domain fields for .boo 

## 16.15.6 (2023-02-15)

### Bug Fixes

- **ispapi registrar module:** extend messaging of .dk additional fields regarding email confirmation 

## 16.15.5 (2023-02-14)

### Bug Fixes

- **cnic registrar module:** fix transferlock handling 

## 16.15.4 (2023-02-14)

### Bug Fixes

- **dashboard widget:** show right versioning information after upgrade 

## 16.15.3 (2023-02-10)

### Bug Fixes

- **migration:** fix pagination issue in upcoming migrations table 

## 16.15.2 (2023-02-09)

### Bug Fixes

- **cnic registrar module:** fix .se additional fields for transfer 

## 16.15.1 (2023-02-09)

### Bug Fixes

- **cnic dns addon:** pHP error when loading hooks, added missing composer autoloader 

# 16.15.0 (2023-02-06)

### Features

- **cnr registrar module:** support premium domain names 

## 16.14.3 (2023-02-06)

### Bug Fixes

- **download links:** to latest software bundle archive patched 

## 16.14.2 (2023-02-03)

### Bug Fixes

- **registrars:** cleanup accidental inclusion of tpp wholesale. registrar module to be reviewed 1st 

## 16.14.1 (2023-02-03)

### Bug Fixes

- **ispapi registrar module:** added .coop additional fields for contact update 

# 16.14.0 (2023-01-30)

### Features

- **reg hx mod:** additionalfield ID Protection support for .AT TLD 

## 16.13.1 (2023-01-27)

### Bug Fixes

- **cnic pricing import:** clean code refactoring & patching & performance review 

# 16.13.0 (2023-01-26)

### Features

- **hx mod reg:** auto-unsuspension for renewed domains 

## 16.12.2 (2023-01-26)

### Performance Improvements

- **hx reg mod:** Dynamic TLD configuration, tldmap.json file deprecated 

## 16.12.1 (2023-01-25)

### Bug Fixes

- **cnr:** fix smarty error in renewal protection notification email 

# 16.12.0 (2023-01-23)

### Bug Fixes

- **hx registrar:** additional fields for .giving 
- **registration:** fix registration failing for some tlds not supporting transfer lock 

### Features

- **cnic:** hide transfer lock from Client Area if TLD does not support it 

# 16.11.0 (2023-01-20)

### Features

- **domain checker:** add possibility for subscribing to availability checks 

## 16.10.2 (2023-01-19)

### Bug Fixes

- **cnic:** add support for old WHMCS v7 

## 16.10.1 (2023-01-19)

### Bug Fixes

- **hx domainchecker:** add missing markup to renewal price for premium domains 
- **hx domainchecker:** update number of items in shopping cart 

# 16.10.0 (2023-01-10)

### Features

- **hooks:** support customs hooks by file /your/path/to/whmcs/resources/hooks_ispapi_custom.php 

## 16.9.1 (2023-01-06)

### Bug Fixes

- **ispapi registrar module:** identify and use right locale for additional domain fields translation 

# 16.9.0 (2023-01-04)

### Bug Fixes

- **tweak:** front-end and error messages improvements 

### Features

- **epp-csv:** bulk Import EPP Codes via CSV file 

## 16.8.5 (2023-01-03)

### Bug Fixes

- **assets:** review mechanism for browser cache update 

## 16.8.4 (2022-12-08)

### Bug Fixes

- **release process test:** automated publishing to WHMCS Marketplace 

## 16.8.3 (2022-12-08)

### Bug Fixes

- **release process test:** automated publishing on WHMCS Marketplace 

## 16.8.2 (2022-12-08)

### Bug Fixes

- **ispapi registrar module:** patch bug with connected web apps 

## 16.8.1 (2022-12-06)

### Bug Fixes

- **statistics data:** only submit cnic/ispapi addons in use (for customer support improvements) 

# 16.8.0 (2022-12-01)

### Bug Fixes

- **domain search:** fadeIn/-Out transfer button in search field based on input value 
- **domain search:** patch CSS of toggles (for mobile devices) 
- **ispapi registrar module:** patch output of connectivity result in module settings (WHMCS 8.6) 
- **ispapi registrar module:** web apps cfg (file-based solution not working in corner cases) 

### Features

- **domain search:** configurable transfer button in search field 

# 16.7.0 (2022-11-30)

### Bug Fixes

- **aftermarket domains:** consider registrar module setting in ISPAPI Domain Checker 
- **aftermarket domains:** review aftermarket premium domains to display with label "AFTERMARKET" 

### Features

- **aftermarket domains:** configuration option added to registrar module (by default: off) 

## 16.6.5 (2022-11-30)

### Bug Fixes

- **domain search:** fixed issue with aftermarket pricing detection (non-premium class) 
- **domain search:** fixed issue with currency detection and upgrade function 
- **domain search:** update item count of shopping cart button 
- **helper library:** patched db communication wrapper 

## 16.6.4 (2022-11-29)

### Bug Fixes

- **php8 support:** replacing mktime() with time() 

## 16.6.3 (2022-11-29)

### Bug Fixes

- **php8 support:** patched compatibility of DB Interactivity + Transactions 

## 16.6.2 (2022-11-23)

### Bug Fixes

- **domain-import:** premium domains import pricing fix 
- **premium price detection:** for corner cases (probably just affecting the OT&E) patched 

## 16.6.1 (2022-11-21)

### Bug Fixes

- **widget:** quota usage Infinity (INF) percentage fix 
- **widget:** quota usage Infinity (INF) percentage fix 

# 16.6.0 (2022-11-18)

### Features

- **statistics:** extended statistics data functionality 

# 16.5.0 (2022-11-15)

### Features

- **domain checker:** support language overrides 

## 16.4.1 (2022-11-14)

### Bug Fixes

- **cnicmigration:** fix email template paths 

# 16.4.0 (2022-11-14)

### Features

- **dashboard widget:** total request/query limit quota shown on Hexonet (Ispapi) widget 

## 16.3.7 (2022-11-14)

### Bug Fixes

- **license:** changes to our LICENSE and COPYRIGHTS 

## 16.3.6 (2022-11-13)

### Bug Fixes

- **migration:** failure message is now displayed correctly 

## 16.3.5 (2022-11-11)

### Bug Fixes

- **widget:** widget styling fixes for Windows OS users 

## 16.3.4 (2022-11-10)

### Bug Fixes

- **ioncube:** php version encoding bundling - fixes corrupt files 
- **widgets:** widget error fixed, index.tpl not found 

## 16.3.3 (2022-11-10)

### Bug Fixes

- **translations:** patching additional fields translation (different lang used that we don't ship) 

## 16.3.2 (2022-11-09)

### Bug Fixes

- **ioncube:** fixed corrupt files issue by separating archives for php versions 

## 16.3.1 (2022-11-09)

### Bug Fixes

- **ioncube:** encoding order fix higher to lower 

# 16.3.0 (2022-11-08)

### Bug Fixes

- **ioncube:** support for php 8.1 and 7.4 

### Features

- **hexonet registrar module:** post-transfer activation of DNS Management added 

## 16.2.3 (2022-11-07)

### Bug Fixes

- **tld-eu:** remove unnecessary parameter that prevented .eu transfers 

## 16.2.2 (2022-11-07)

### Bug Fixes

- **autoloading:** autoloading fixes when modules are deactivated 

## 16.2.1 (2022-11-07)

### Bug Fixes

- **migrator:** Fix for migrator when fetching domain status 

# 16.2.0 (2022-11-07)

### Bug Fixes

- **cnicmigration:** fix link to documentation 
- **ispapi registrar module:** extend TLD Mapping (.edu.mx <-> EDUMX) 

### Features

- **cnicmigration:** show warning if email templates have not been configured 
- **cnicssl:** add ability to download certificates 

## 16.1.3 (2022-10-20)

### Bug Fixes

- **cnr registrar module:** patch autoloading of function in hooks.php 

## 16.1.2 (2022-10-20)

### Bug Fixes

- **hx registrar module:** patch autoloading of function in hooks.php 

## 16.1.1 (2022-10-20)

### Bug Fixes

- **ispapi registrar module:** nameserver update patched 

# 16.1.0 (2022-10-20)

### Bug Fixes

- **cnic-ssl:** fix several issues and add PHP 8.1 compatibility 

### Features

- **precheck addons:** automatically precheck addons on cart level page, feature added 

## 16.0.3 (2022-10-19)

### Bug Fixes

- **gulp:** updated encryption files list 

## 16.0.2 (2022-10-19)

### Bug Fixes

- **domainchecker:** default categories import fix, build-release workflow fix, gulp config updated 
- **ispapi domain search:** fix multi-year terms dropdown order (10Y now after 9Y) 

## 16.0.1 (2022-10-19)

### Bug Fixes

- **tld-import:** skip tlds with no pricing 

# 16.0.0 (2022-10-18)

### chore

- **restructuring:** in direction of a software bundle 

### BREAKING CHANGES

- **restructuring:** Restructuring of all repositories into a single repository. Offering several benefits to us and our resellers.

# 16.0.0 (2022-10-18)

### chore

- **restructuring:** in direction of a software bundle 

### BREAKING CHANGES

- **restructuring:** Restructuring of all repositories into a single repository. Offering several benefits to us and our resellers.
