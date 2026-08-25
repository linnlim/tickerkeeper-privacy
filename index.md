# Privacy Policy for TickerKeeper

**Last updated:** August 2026

This privacy policy describes what information TickerKeeper accesses,
stores, and transmits, and how. TickerKeeper is a Windows desktop app,
published by Linn Lim, for tracking stock ticker prices across multiple
timeframes.

## Summary

TickerKeeper does not have user accounts, does not use analytics or
telemetry, does not display ads, and does not sell or share data with
third parties. Everything the app stores lives on your own device. The
only data that leaves your device is the ticker symbols you choose to
track, sent to Yahoo Finance solely to retrieve price data for them.

## Information the app stores locally

When you add a ticker symbol to your watchlist, TickerKeeper stores the
following on your device only:

- The ticker symbols you choose to track
- Historical and current price data for those tickers (open, high, low,
  close, volume) across the timeframes you view
- The time you've configured for the optional daily auto-update feature

This data is stored in a local SQLite database and CSV files, in
`%LOCALAPPDATA%\TickerKeeper` on your device. It is never uploaded,
synced, or transmitted to Linn Lim, Microsoft, or any server other than
Yahoo Finance (see below). You can permanently delete this data at any
time by removing the `%LOCALAPPDATA%\TickerKeeper` folder or
uninstalling the app.

TickerKeeper does not collect or store your name, email address, contact
list, location, or any other personally identifying information. It does
not require or support a user account or sign-in of any kind.

## Information sent to third parties

**Yahoo Finance.** To retrieve stock price data, TickerKeeper sends the
ticker symbols you've added to your watchlist to Yahoo Finance's public
market data service (via the open-source `yfinance` library). This is
necessary for the app's core function of displaying price data. No other
information about you or your device is included in these requests
beyond what's inherent to any standard web request (e.g. your IP
address, which Yahoo Finance would receive from any request you make to
it, in or outside this app). TickerKeeper does not control Yahoo
Finance's own data practices; see
[Yahoo's privacy policy](https://legal.yahoo.com/us/en/yahoo/privacy/index.html)
for how they handle that.

**PyPI (Python Package Index).** TickerKeeper periodically checks
pypi.org to see whether a newer version of the `yfinance` library is
available, so it can keep working as Yahoo Finance's data service
changes over time. This is a simple version-check request; it does not
include any of your watchlist data or personal information.

**Desktop notifications.** TickerKeeper may show a Windows desktop
notification (e.g. to let you know a scheduled data update finished, or
failed). These notifications are generated and displayed entirely by
Windows' own local notification system — nothing about their content is
sent anywhere.

**Windows Task Scheduler.** If you turn on the optional Daily
Auto-Update feature, TickerKeeper registers a scheduled task with
Windows' built-in Task Scheduler so it can fetch fresh data once a day.
This is a local operating system feature; no data about this schedule
leaves your device.

## Data retention and deletion

All app data is stored locally and remains on your device until you
delete it yourself, either by:

- Removing individual tickers from within the app (deletes their stored
  data and CSV files), or
- Deleting the `%LOCALAPPDATA%\TickerKeeper` folder directly, or
- Uninstalling the app (Windows may prompt to also remove app data,
  depending on your settings)

Linn Lim, as the developer, has no access to any data stored by
TickerKeeper on your device — there is no server-side copy.

## Children's privacy

TickerKeeper is not directed at children and does not knowingly collect
information from children. As described above, the app does not collect
personal information from any user of any age.

## Changes to this policy

This policy may be updated if TickerKeeper's data practices change (for
example, if a future version adds an optional feature that transmits
additional data). Material changes will be reflected in an updated
"Last updated" date above.

## Contact

Questions about this privacy policy or TickerKeeper's data practices can
be sent to: **linnlim123@gmail.com**
