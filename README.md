# my-mobileconfig

## Learned

### 2026-12-19 17:37  #FROM:,rollout/2026-12-19_153433_my-mobileconfig_keychain-look-horse/horse.me.log@d81900c760

`security find-internet-password` / `find-generic-password` asked for ATTRIBUTES only (no `-w`), as the user, on a
Mac running macOS 26.5.1, for the 14 active mail, CardDAV and CalDAV accounts that have no parent account:

- By host and user, as an internet password: found for 1 of 14 -- an SMTP account of Mail's, in
  `System.keychain` (protocol `smtp`), not the login keychain.
- As a generic password by the user name alone: an item in the login keychain for 5 (one CalDAV, one CardDAV, one
  SMTP, two IMAP). Which item that is stays unknown: the lookup printed no service, and a match by user name alone
  can be another program's item -- one IMAP account's user name also matched a file-share (`smb`) internet item.
- Nothing by any of the four lookups for 8: four SMTP and two IMAP accounts of Mail's, and the IMAP and SMTP
  account added in System Settings.
- So most accounts' passwords are not in a file keychain under their host and user: `find-internet-password -s
  <host> -a <user>` alone would give one password in 14.

### 2026-12-19 13:55  #FROM:,rollout/2026-12-18_155653_my-mobileconfig_accounts-keys-look-horse/horse.me.log@fa5b8e1fdd

A probe of `~/Library/Accounts/Accounts4.sqlite`, Mail's `MailData` folder and Mail's preferences on a Mac
running macOS 26.5.1, run as the user, printing key names and value types only:

- Reading the database, `~/Library/Mail/V10/MailData` and
  `~/Library/Containers/com.apple.mail/Data/Library/Preferences/com.apple.mail.plist` raised no error.
- Each account row names its type (`com.apple.account.IMAP`, `SMTP`, `CardDAV`, `CalDAV`, `SubscribedCalendar`,
  `AppleAccount`), its parent, whether it is active, and its owner. Mail's own accounts are owned by
  `com.apple.mail`, and those added in System Settings by `com.apple.Internet-Accounts-Settings.extension`.
  iCloud's IMAP, SMTP, CalDAV and CardDAV accounts are children of the `AppleAccount` (`auth=parent`).
- An IMAP account keeps its aliases in its own `EmailAliases`: an array of
  `{DisplayName (sometimes missing), EmailAddresses (an array of 3-key dicts), IsEnabled, IsPrimary}`.
  One account held 29 of them.
- IMAP links to its SMTP account through `SendingAccountIdentifier`. Some SMTP accounts have no
  `IdentityEmailAddress`, and one has no `AuthenticationScheme` either. So the link is the identifier, never
  the address.
- An IMAP or SMTP account of Mail's own carries `Hostname`, `PortNumber`, `SSLEnabled` and `SSLIsDirect`.
  iCloud's IMAP has no `Hostname`: the `AppleAccount`'s data holds `imapHostname` and `smtpHostname`.
- `ACPropertyFullName` (the sender's name) sits on most of Mail's own IMAP accounts, but not all of them.
- CardDAV carries `AccountURL`, `Hostname`, `PortNumber`, `userName`, `useSSL` and `PrincipalInfo`. CalDAV carries
  `Hostname`, `PortNumber`, `SSLEnabled` and `CalDAVPrincipals`. One CardDAV account was inactive.
- Calendars subscribed by URL are `SubscribedCalendar` accounts, children of a CalDAV account, with
  `subscription_url` and `title`.
- `MailData` holds no `Accounts.plist`. Mail's preferences hold `AccountOrdering`, an array of 5.
