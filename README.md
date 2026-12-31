# my-mobileconfig

Apple configuration profiles for iPhone, iPad and Mac, built from the accounts and Wi-Fi networks on this Mac.

    my-mobileconfig list          what could go into a profile, numbered
    my-mobileconfig               at a terminal: pick, then write
    my-mobileconfig build wifi    every remembered Wi-Fi network, its password included
    my-mobileconfig build mail:me@example.org carddav
                                  one mail account and every CardDAV account
    my-mobileconfig build --profiles profiles.txt
                                  one profile per device group in the file

`list` shows four kinds: `wifi` (each remembered network), `mail` (a Mail.app account: its address, its aliases,
its incoming and its outgoing servers; `off in Mail` when it is switched off there), `carddav` and `caldav`. The
accounts are those of the Mac's main user: `MY_HOME` in `/LINKS/default/site.conf`, else the user running it. The
pick proposes every network and no account. If an editor line is rejected, the pick shows its line number.
Press `e` to reopen and correct the draft. `q` waits for a valid choice and `Q` asks before discarding the draft.
`my-mobileconfig -h` has the options and the pick's keys.

A mail payload holds one address and one outgoing server (Apple's keys, below), so `build` prints what is left to
add by hand on the phone -- the aliases and the other SMTP servers. A server authentication with no profile key is
written as a password, and named. An iCloud contacts or calendar account is left out (the phone gets it from its
Apple ID), and so is a calendar subscribed by URL.

Build reads Wi-Fi passwords from the login and the System keychain. A single-profile build skips networks
without readable passwords and names them, the reason beside `security`'s own exit status
(`keychain: no such item [security rc 44]`). For mail, CardDAV or CalDAV, the tool uses a password another
program keeps for the same server and user. If it finds none, the device asks for one at install.

**Profiles hold passwords in plain text.** The files are mode 0600 in the default private folder (0700).
AirDrop them to the intended devices. Avoid email and cloud folders. Delete the files after installation. An
interactive single-profile build offers to delete its file. The profiles are unsigned and unencrypted.

The profile stays installed. Removing it also removes the networks and accounts it brought.
A single-profile build uses `ID_PREFIX` as its identifier, so rebuilding it replaces the previous profile when
installed.

## Profiles for several device groups

In `profiles.txt`, write each device group in brackets, then one named selector per line. Use the names from
`my-mobileconfig list`. Blank lines and lines starting with `#` are ignored.

    [All devices]
    wifi:Home Network
    mail:personal@example.org

    [iPad and Macs]
    mail:work@example.org

`build --profiles profiles.txt` writes `all-devices.mobileconfig` and `ipad-and-macs.mobileconfig` in one private
temporary folder and labels each file with its intended devices. In this example, the iPhone gets the first file.
The iPad and Macs get both. Keep each target name stable when rebuilding. Its file name stem is appended to
`ID_PREFIX` so the two profiles can coexist and each rebuild replaces its own profile.

Both lists must resolve before the tool reads passwords. If no keychain gives a selected Wi-Fi network's password,
the command asks for it at the terminal: hidden, twice, once per network. It goes into the profiles and nowhere
else. Without a terminal, or when Return alone answers, the command stops before writing any profile.
A finished build prints the cleanup command for use after transfer and installation.

Before installing on a Mac, check System Settings > Internet Accounts for the selected accounts. macOS handling
of an account already present on the Mac has yet to be verified.

**Needs:** [my-mail](https://github.com/Tormen/my-mail) v0.33 or later for the mail part: its
`apple-mail --json` lists the Mac's Mail.app accounts. Without it Wi-Fi, CardDAV and CalDAV are still listed, and
the mail part says my-mail is missing.

Configuration (`--create-config` writes one; searched as every my-* tool's):

    ID_PREFIX="local.my-mobileconfig"   the base for profile and payload IDs
    SKIP_SSIDS="Guest-Free;eduroam"     networks never exported, ';'-separated

## Learned

### 2026-12-31 08:24  #FROM:`security find-generic-password` and `dump-keychain` (macOS 26.5.1)

- A saved Wi-Fi password is a generic item of kind `AirPort network password` in `/Library/Keychains/System.keychain`,
  its account the network's name.
- With no keychain named, both commands search the whole search list, the login and the System keychain: the same item
  answers there and with `System.keychain` named. So one lookup is enough.
- Reading the attributes (no `-w`) works without a dialog, for an item whose password a build did not get.

### 2026-12-19 19:41  #FROM:https://github.com/apple/device-management/blob/release/mdm/profiles/com.apple.mail.managed.yaml

Apple's schema for the mail payload (`com.apple.mail.managed`, several allowed in one profile):
- Required: `EmailAccountType` (`EmailTypeIMAP` or `EmailTypePOP`), `IncomingMailServerHostName`,
  `IncomingMailServerAuthentication`, `OutgoingMailServerHostName`, `OutgoingMailServerAuthentication`; an
  authentication is one of `EmailAuthNone`, `EmailAuthPassword`, `EmailAuthCRAMMD5`, `EmailAuthNTLM`,
  `EmailAuthHTTPMD5`.
- `EmailAddress` is ONE string ("If this string isn't present in the payload, the device prompts the user"), and
  there is one set of `OutgoingMailServer*` keys: a payload carries no aliases and no second SMTP server.
- Also `EmailAccountName`, `EmailAccountDescription`, `Incoming`/`OutgoingMailServerPortNumber`, `-UseSSL` (default
  false), `-Username`, and `IncomingPassword` / `OutgoingPassword` -- "Only use this in encrypted profiles".
  `OutgoingPasswordSameAsIncomingPassword` prompts once, on an interactive install only.

### 2026-12-19 19:41  #FROM:https://github.com/apple/device-management/blob/release/mdm/profiles/com.apple.carddav.account.yaml

`com.apple.carddav.account`: `CardDAVHostName` (required), `CardDAVPort`, `CardDAVUseSSL`, `CardDAVUsername`,
`CardDAVPrincipalURL`, `CardDAVAccountDescription`, `CardDAVPassword` ("Only use this in encrypted profiles").

### 2026-12-19 19:41  #FROM:https://github.com/apple/device-management/blob/release/mdm/profiles/com.apple.caldav.account.yaml

`com.apple.caldav.account`: the same keys with the `CalDAV` prefix, `CalDAVHostName` required, `CalDAVPassword`
with the same note.

### 2026-12-19 19:41  #FROM:https://github.com/apple/device-management/blob/release/mdm/profiles/com.apple.wifi.managed.yaml

`com.apple.wifi.managed`: every key this version writes exists -- `SSID_STR`, `Password`, `EncryptionType`,
`AutoJoin`, `HIDDEN_NETWORK`. `EncryptionType` `Any` allows WPA, WPA2, WPA3 and WEP.

### 2026-12-19 19:41  #FROM:https://developer.apple.com/documentation/devicemanagement/mail

Nothing: a JavaScript shell of 40 words, the content loads by script. So were `.../carddav`, `.../caldav` and
`.../wifi`, read at the same minute. None of the eight pages read says how long iOS keeps a downloaded, uninstalled
profile, or what Settings > General > VPN & Device Management shows of a password.

### 2026-12-19 19:30  #FROM:,rollout/2026-12-19_173552_my-mobileconfig_keychain-items-look-horse/horse.me.log@182974dd79

`security dump-keychain` (attributes only, no `-d`) of the login keychain (380 items) and `System.keychain` (144),
as the user, on a Mac running macOS 26.5.1, matched against the same 14 accounts by user (`acct`), host (`srvr`,
`svce`) and the account's identifier (in `svce`, `acct`, `labl`):
- No item names an account's identifier, and none is the account's own: macOS' Internet Accounts keep these
  passwords outside the two file keychains `security` reads (where instead is my guess: the data-protection
  keychain, unproven).
- What did match belongs to other programs: for the CalDAV and the CardDAV account a generic item of BusyCal's and
  of BusyContacts' (service `BusyCal - <host> (<user>)`, same host and user); for one SMTP account an internet item
  `smtp` labelled `CCC: <host>` in `System.keychain` -- Carbon Copy Cloner's by its label, and bb8c8b's one hit by
  host and user. By user name alone: BusyContacts' items of other hosts, smb, ssh, vnc and ftps shares, Claude
  Code's item (22 for one IMAP account whose user name is a common one).
- So no account's password comes from the keychain as the account's own; at most 3 of 14 from another program's
  copy.

### 2026-12-19 18:20  #FROM:,rollout/2026-12-19_180110_my-mobileconfig_mail-vs-my-mail-horse/horse.me.log@c297049bf4

`my-mail apple-mail --json` (my-mail v0.33) against `my-mobileconfig list` (0.1), on a Mac running macOS 26.5.1:

- my-mail: 7 accounts. list: 5 of them as mail items, 2 left out with a reason ("On My Device": no incoming server;
  an IMAP account with no address). None was missing, and list showed none that my-mail did not.
- 3 of the 5 listed accounts are switched off in Mail (`enabled` false); list marks them `off in Mail`.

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
