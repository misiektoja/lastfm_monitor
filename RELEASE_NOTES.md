# lastfm_monitor release notes

This is a high-level summary of the most important changes.

# Changes in 2.8.2 (01 Dec 2026)

Version **2.8.2** explains the **Last.fm Pro Required** error instead of reporting it as an unknown failure.

**Bug fixes**:

- **BUGFIX:** **Last.fm Pro Required error** - From 1 December 2026 Last.fm answers with error 33 when the account that owns the API key has no **Last.fm Pro**. Monitoring and **`--doctor`** showed Last.fm's raw message and suggested a rerun with `--debug`. The setup wizard saved such a key as unchecked. They now report `Last.fm requires a Pro subscription on the account that owns the API key` and tell you to subscribe on that account. Monitoring sends the error alert at once and the wizard asks for the credentials again. The **rejected-key** error no longer mentions Pro, because Last.fm reports a missing subscription with its own error. It now tells you where to copy the API key and shared secret

# Changes in 2.8.1 (22 Nov 2026)

Version **2.8.1** prepares you for the **Last.fm Pro requirement for API keys** that starts on **1 December 2026** and adds **Python 3.15** support. It also fixes a second Spotify pause that could stop your own music, webhook alerts lost to emoji in custom headers and the handling of notification channels that are not fully configured.

**Features and improvements**:

- **IMPROVE:** **Last.fm Pro requirement for API keys** - Last.fm [announced](https://support.last.fm/t/api-keys-will-require-pro-from-1st-december/121030) that from **1 December 2026** an API key works only while the account that owns it has **Last.fm Pro**. You use your own key with this tool, so your Last.fm account needs the subscription. The monitored user does not. The setup wizard, **`--set-lastfm-credentials`** and the rejected-key error now say so
- **IMPROVE:** **Python 3.15 support** - Last.fm Monitor is now tested on **Python 3.15** and PyPI lists it as a supported version. Python 3.9 is still the minimum

**Bug fixes**:

- **BUGFIX:** **No second Spotify pause on inactivity** - With **`-g`**, your Spotify client was paused when the tracked user stopped playing and again when they became inactive, which stopped any music you had started in between. It is now paused once. A **`SP_USER_GOT_OFFLINE_TRACK_ID`** finishing track still plays on inactivity
- **BUGFIX:** **Webhook alerts with emoji in custom headers** - An alert was lost when a **`WEBHOOK_HEADERS`** value built from a placeholder such as `{title}` held emoji or letters outside Latin-1. Such values are now sent RFC 2047 encoded and the alert is delivered. ntfy shows the original text. Other receivers see the encoded form
- **BUGFIX:** **Notification channels that cannot send** - A channel that is switched on but has a missing or invalid setting now shows as **`Unavailable`** in the startup summary, with the setting to fix. No email or webhook is attempted for it until then. **`Off`** means the channel is disabled
- **BUGFIX:** **Suggested commands** - The commands printed with error fixes and by **`--doctor`** keep the options you started with and show placeholders for private values. They are no longer altered when a path or username happens to match a saved credential. The guidance says which settings are saved and which options you must repeat on each run

# Changes in 2.8 (22 Sep 2026)

Version **2.8** sends the **new offline scrobbles** alert as HTML like every other alert and lines the HTML email up with the plain text so both separate the music and lyrics links the same way. It gives every monitoring failure alert one subject and body, follows it with a recovery alert when the failure clears and points network failures at a new **Connection Problems** guide. It also slows the friend and profile checks down while Last.fm refuses the pages they read and names that failure instead of reporting it as an unrecognised error, keeps the alert a failing check sends inside that check's report on screen and reports an alert channel that still holds the values from the sample configuration as unset.

**Features and improvements**:

- **NEW:** **HTML in the offline scrobbles alert** - The alert listing the tracks that showed up while the user was offline now carries an **HTML** part like every other alert, with each track title in **bold**. Mail clients that cannot show HTML fall back to the plain text, which is unchanged
- **IMPROVE:** **Failure alerts share one shape** - Every monitoring failure email and webhook uses the subject **`Last.fm Monitor error: <what went wrong> (user: <lastfm_username>)`** and lists the fix, the guide link, how many checks failed in a row, since when and when the next retry is. A **recovery alert** with the same routing follows when the failure clears, naming how long the outage lasted. A channel that **could not receive the failure alert** while the outage lasted is told about the failure and its end together, instead of hearing nothing at all. The **failed-check count** and the **Failing since** timestamp are bold in email and Discord so the scale and the start of an outage stand out. The **guide link** is clickable there. `-e` / `--no-error-notify` and `--no-webhook-error-notify` switch both off
- **IMPROVE:** **The active notice names the last activity inline** - When the user comes back online, the console prints the **last activity timestamp in parentheses** on the same line instead of on a separate `Last activity` line

**Bug fixes**:

- **BUGFIX:** **The HTML email separates its link blocks like the plain text** - The **music service** links and the **lyrics** links ran together in the HTML email while the plain text kept a blank line between them. Both now separate every block the same way, and a run with some of the link types switched off no longer leaves a doubled blank line in the plain text
- **BUGFIX:** **Last.fm website failures are named** - The follower, following and profile pages report their HTTP status as text, which no classification rule recognised, so a failing check printed the raw internal message followed by **`To fix: Re-run with --debug to see the technical cause`**. A nonstandard status such as **`HTTP 600`** now reports that Last.fm answered the website request with it, notes that music monitoring is unaffected and links the website tracking guide. A website **`503`** or **`429`** reads as the outage or the rate limit it is
- **BUGFIX:** **Friend and profile checks back off while they keep failing** - A lasting Last.fm website failure was retried every **`FRIENDS_RETRY_INTERVAL`** seconds whatever **`FRIENDS_CHECK_INTERVAL`** was set to, so a run configured to check every 3 hours kept requesting the refused pages every 90 seconds and printed the same error every tenth attempt. The wait now doubles after each failed attempt up to the regular check interval, the error is repeated at most once an hour and the report names when the next check is due. A check that ends the outage restarts the regular interval instead of running again on the next cycle
- **BUGFIX:** **Alert deliveries stay inside their report** - The hourly **`Monitoring degraded`** reminder closed its report before the error alert was sent, so **`Sending email notification to ...`** and its webhook equivalent landed under the separator and started a second, headless block. The reminder now closes below its delivery lines, keeping one check's report in one block
- **BUGFIX:** **Network failures point at the right page** - A timed-out or unreachable Last.fm request and a Last.fm server error ended with a **`Guide:`** link to **Verbose and Debug Output**, which explains the logging levels and says nothing about connection problems. Those reports now link to the new **Connection Problems** section, which explains the automatic retries and what to check if the failure continues. The file descriptor limit has its own section and a file the tool could not read or write links to the configuration file guide. A connection that times out or is refused without carrying a message is now recognised from the failure itself instead of being reported as an unexpected error
- **BUGFIX:** **Unset alert channels are reported as unset** - The verbose startup summary read the values the sample configuration ships as a real destination, so a run that had never been given a mail server printed **`Email transport: your_smtp_server_ssl:587`**, a recipient of **`your_receiver_email`** and a webhook provider of **`Discord`**. Those rows now read **`Not configured`** and the channel rollup above them reads **`Off (not configured)`** rather than naming alert types nothing could deliver

# Changes in 2.7 (18 Sep 2026)

Version **2.7** adds **guided setup**, a read-only **Doctor preflight check**, **profile change tracking** and **private SMTP password entry**. **Coloured output**, startup summaries and verbose/debug modes make monitoring easier to follow. Friend and profile tracking uses **Chrome impersonation** and defaults to **90-minute checks**. It also improves Spotify metadata recovery and protects saved history and credentials.

**Features and improvements**:

- **NEW:** **Guided setup** - `--setup` wizard collects the user, intervals, credentials, tracking, notifications and output files. Review or edit answers before saving and confirm replacements. Reruns preserve saved settings and move retained credentials to the private dotenv file. A first run without a saved target offers setup
- **NEW:** **Saved target** - Set `LASTFM_USERNAME` to start monitoring without arguments. A command-line username overrides it for that run
- **NEW:** **Profile change tracking** - `--track-display-name` and `--track-bio` watch the public display name and About Me text. Both are off by default. Tracked values persist across restarts, with optional email and webhook alerts
- **NEW:** **Doctor preflight check** - `--doctor` checks configuration, Last.fm access, optional Spotify integration, notifications and output destinations with suggested fixes. It writes no files and sends test notifications only after confirmation
- **NEW:** **Private SMTP password setup** - `--set-smtp-password` takes a hidden password and checks it with the mail server before saving. Guided setup also checks email credentials without sending a message
- **NEW:** **Clearer output and diagnostics** - Coloured output and a short startup summary show the active settings. `--verbose` adds operational updates and `--debug` adds technical traces. Secrets are redacted and logs retain the full summary. `--truncate N` limits screen width while logs retain full lines. It works without `wcwidth`, which improves Unicode width measurements
- **IMPROVE:** **Clearer errors and recovery** - Persistent outages produce hourly reminders and recovery notices. Temporary failures trigger error alerts after two minutes, while rejected credentials alert immediately. Failed monitoring-error alerts retry per channel without repeating successful deliveries
- **IMPROVE:** **Discord alerts match the email** - Discord now receives the same emphasis as the HTML email, with bold values and clickable links instead of plain text. ntfy keeps the plain body, since it would show the markers literally
- **IMPROVE:** **Documentation and verifiable downloads** - A [searchable guide](https://misiektoja.github.io/lastfm_monitor/) covers setup, usage and troubleshooting. Releases include checksums and signed build attestations
- **CONFIG CHANGE:** **Retired error aggregation settings** - `ERROR_500_NUMBER_LIMIT`, `ERROR_500_TIME_LIMIT`, `ERROR_NETWORK_ISSUES_NUMBER_LIMIT` and `ERROR_NETWORK_ISSUES_TIME_LIMIT` are ignored. Hourly outage reminders replace them. Existing configurations still load

**Bug fixes**:

- **BUGFIX:** **Restored friend and profile checks** - Website tracking uses the new `curl_cffi` dependency with Chrome impersonation. Browser challenges retain saved tracking data for retry. The default interval is now 90 minutes. Existing saved intervals still apply
- **BUGFIX:** **Spotify metadata recovery** - Repeated authentication failures or denied OAuth searches temporarily use web metadata instead of repeating failed queries. Permission failures retry after five minutes and rate limits respect the server's delay. `VERIFY_SSL` also covers Spotify token requests
- **BUGFIX:** **Protected history and readable follower alerts** - Damaged activity records are reported before replacement. Timestamps ahead of the clock are retained with corrected timing. Unusable friends lists rebuild without false change alerts and follower emails put each changed user on its own line
- **BUGFIX:** **Safer configuration loading** - Configuration files are read as settings instead of executed as Python. Plain values and references to other settings still work. Replace imports, function calls and calculations with plain settings
- **BUGFIX:** **Safer configuration and secret updates** - `--generate-config FILE` confirms replacement and creates a backup. Non-interactive replacement requires `--force`. Shell redirection with `>` bypasses these protections. Exported secrets work without a dotenv file. Command-line credentials and nonempty startup exports retain priority after `SIGHUP`. Change those values and restart to replace them. Reloads apply changed or removed file-owned secrets
- **BUGFIX:** **Safer alerts and output** - Webhook retries keep their original destination and credentials. Discord templates cannot enable mentions and invalid templates are rejected before delivery. Error messages redact credentials, including SMTP rejection replies. Webhooks refuse redirects and upstream text cannot clear or retitle the terminal. Emails accepted by the mail server no longer become false failures if closing the connection fails, avoiding duplicate retries

Smaller fixes and development changes are listed in the [full change history](https://github.com/misiektoja/lastfm_monitor/compare/v2.6.2...v2.7).

# Changes in 2.6.2 (04 Aug 2026)

**Bug fixes**:

- **BUGFIX:** Fixed indentation of ASCII log separators in summary screen

# Changes in 2.6.1 (04 Aug 2026)

Version **2.6.1** makes saved logs easier to read consistently across platforms and prevents Windows PowerShell from creating incompatible configuration files.

**Features and improvements**:

- **IMPROVE:** **Consistent log alignment** - Tabs are expanded to spaces when saved to log files so columns stay aligned in viewers that render tabs differently. Terminal output is unchanged
- **IMPROVE:** **Portable log separators** - The new `ASCII_LOG_SEPARATORS` setting controls whether separator-only lines saved to log files use ASCII hyphens. `"Auto"` enables them on Windows by default, `"On"` enables them on every operating system and `"Off"` preserves Unicode separators. Terminal separators stay Unicode. Log files and all other logged text remain UTF-8.
- **IMPROVE:** **UTF-8 configuration generation** - `lastfm_monitor --generate-config FILENAME` now writes the template directly to the specified file as UTF-8. In Windows PowerShell, it should be used instead of output redirection to avoid UTF-16 files and `null bytes` errors

# Changes in 2.6 (30 Jul 2026)

Version **2.6** adds independent **Discord and ntfy webhook notifications**, safer **private credential setup** and clearer **per-channel notification controls**.

**Features and improvements**:

- **NEW:** Added independent **Discord and ntfy webhook notifications** with per-event controls for active, inactive, monitored-track, every-song, loop, offline-entry, follower, following and monitoring-error alerts
- **NEW:** Added private **webhook URL setup** with `--set-webhook-url`, one-run provider and URL overrides plus `--send-test-webhook` for delivery checks
- **NEW:** Added **customizable Discord-format payloads** plus native ntfy topic delivery with protected-topic authentication and compact text-only alerts through `NTFY_SHORT`
- **NEW:** Added safe **Last.fm and Spotify credential setup** through `--set-lastfm-credentials` and `--set-spotify-credentials`, with atomic owner-only dotenv writes that keep secrets out of shell history and process listings
- **IMPROVE:** Added **bounded webhook retries**, automatic provider correction and per-channel duplicate suppression while keeping email and webhook delivery independent
- **IMPROVE:** Added compact **email and webhook category rollups** with short labels while extending `SIGHUP` secret reloads to webhook destinations and ntfy access tokens

# Changes in 2.5 (21 Jul 2026)

**Features and Improvements**:

- **NEW:** Added an anonymous Spotify web-player metadata backend that supplies the track information needed for duration lookup and automatic playback. This serves as an automatic fallback following optional OAuth app metadata.
- **NEW:** Added Spotify server-time retrieval and shipped the stable v61 TOTP cipher bytes for anonymous token generation, exposed as the `SPOTIFY_TOTP_VERSION` and `SPOTIFY_TOTP_SECRET_CIPHER_BYTES` config options so a future Spotify rotation can be patched from the config file without a code release

**Bug fixes**:

- **BUGFIX:** Restored Spotify track IDs and duration lookup without relying on Web API endpoints affected by Development Mode restrictions
- **BUGFIX:** Removed the restricted category request that falsely rejected otherwise valid OAuth app tokens
- **BUGFIX:** Matched localized Spotify artist aliases when the track title and album are exact matches

# Changes in 2.4.4 (05 May 2026)

**Features and Improvements**:

- **IMPROVE:** Hardened followers and followings scraping to avoid silent empty returns by adding retry and backoff plus structural parsing validation against Last.fm header counts

**Bug fixes**:

- **BUGFIX:** Prevented follower and following state corruption by persisting exactly the already-scraped sets instead of re-scraping during confirmation and baseline updates

# Changes in 2.4.3 (06 Feb 2026)

**Features and Improvements**:

- **IMPROVE:** Enhanced display of album information in notifications and outputs when album info is missing

# Changes in 2.4.2 (13 Jan 2026)

**Features and Improvements**:

- **IMPROVE:** Enhanced **Spotify track search logic** with improved matching to address recent Spotify API changes
- **NEW:** Implemented **Debug Mode** (`--debug` flag or `DEBUG_MODE` config option) - provides full technical logging and internal state changes

# Changes in 2.4.1 (12 Jan 2026)

**Features and Improvements**:

- **NEW:** Implement **consecutive checks** for confirming friend changes to **reduce false notifications** (configurable via `FRIENDS_CHANGE_COUNTER` and `FRIENDS_RETRY_INTERVAL`)
- **IMPROVE:** **Suppress repetitive error messages** for followers/followings tracking during transient outages
- **IMPROVE:** Better mechanism for scraping followers and followings

**Bug fixes**:

- **BUGFIX:** Ensure href and class attributes are properly validated during web scraping

# Changes in 2.4 (04 Jan 2026)

**Features and Improvements**:

- **NEW:** Added support for **tracking changes** in Last.fm user's **followers** and **followings** with console and email notifications (see `TRACK_FOLLOWINGS` / `--track-followings` and `TRACK_FOLLOWERS` / `--track-followers`)
- **NEW:** Added **Last.fm Wrapped tool** for generating Spotify Wrapped-style statistics (top artists, tracks, albums) from CSV data
- **NEW:** Separate check intervals for followers/followings tracking (independent from music polling intervals, see `FRIENDS_CHECK_INTERVAL` config option and `--friends-check-interval` flag)
- **NEW:** **Persistent state storage** in JSON files (`lastfm_{username}_followings.json` and `lastfm_{username}_followers.json`) to **track changes across restarts**
- **NEW:** **Web scraping implementation** for retrieving followers and followings (Last.fm API doesn't provide direct endpoints)
- **NEW:** Added **clickable Last.fm profile links** for added/removed users

**Dependencies**:

- **NEW:** Added **beautifulsoup4** dependency for **followers/followings tracking** functionality

# Changes in 2.3 (11 Nov 2025)

**Features and Improvements**:

- **NEW:** Added support for **Amazon Music**, **Deezer** and **Tidal** URLs in console and email outputs
- **NEW:** Added support for **AZLyrics**, **Tekstowo.pl**, **Musixmatch** and **Lyrics.com** lyrics services
- **NEW:** Added Last.fm track and album URLs in email notifications and console output
- **NEW:** Added configuration options to enable/disable music service URLs in console and email outputs (see `ENABLE_SPOTIFY_URL`, `ENABLE_LASTFM_URL`, `ENABLE_LASTFM_ALBUM_URL`, `ENABLE_APPLE_MUSIC_URL`, `ENABLE_YOUTUBE_MUSIC_URL`, `ENABLE_AMAZON_MUSIC_URL`, `ENABLE_DEEZER_URL` and `ENABLE_TIDAL_URL` config options)
- **NEW:** Added configuration options to enable/disable lyrics service URLs in console and email outputs (see `ENABLE_GENIUS_LYRICS_URL`, `ENABLE_AZLYRICS_URL`, `ENABLE_TEKSTOWO_URL`, `ENABLE_MUSIXMATCH_URL` and `ENABLE_LYRICS_COM_URL` config options)
- **NEW:** Added songs played count and session duration to email notifications and console output
- **NEW:** Added recent songs tracking in session with inclusion in inactivity emails, including skipped and continued track status (see `INACTIVE_EMAIL_RECENT_SONGS_COUNT` config option)
- **NEW:** Added support for user activity tracking for fresh Last.fm accounts with no tracks yet
- **NEW:** Added configurable option to use Last.fm or Spotify URL in "Last played:" / "Track:" field in HTML email notifications (see `USE_LASTFM_URL_IN_LAST_PLAYED` config option, defaults to True)
- **IMPROVE:** Redesigned track listing output (`-l` flag) to display tracks in a formatted table with proper column alignment
- **IMPROVE:** Standardized User-Agent header construction and added it to Spotify API requests and internet connectivity checks
- **IMPROVE:** Updated print statements and email body to consistently use "Spotify URL" instead of "Spotify search URL"

**Bug fixes**:

- **BUGFIX:** Prevented duplicate emails when songs on loop also match track/song alerts
- **BUGFIX:** Fixed missing album information handling by using default empty string

# Changes in 2.2 (18 Jun 2025)

**Features and Improvements**:

- **NEW:** Added display of last played track duration at startup when user is offline
- **NEW:** Added option to customize the path for OAuth app access token cache file with possibility to use in-memory only cache
- **IMPROVE:** Restored old SP_CLIENT_ID:SP_CLIENT_SECRET format for -z / --spotify-creds flag (more reliable in corner cases)
- **IMPROVE:** Updated captions shown for Apple and YouTube Music links

**Bug fixes**:

- **BUGFIX:** Added exception handling when retrieving Spotify access tokens to prevent crashes
- **BUGFIX:** Coerced artist, track and album to strings before sanitization

# Changes in 2.1.1 (13 Jun 2025)

**Bug fixes**:

- **BUGFIX:** Fixed config file generation to work reliably on Windows systems

# Changes in 2.1 (22 May 2025)

**Features and Improvements**:

- **NEW:** The tool can now be installed via pip: `pip install lastfm_monitor`
- **NEW:** Added support for external config files, environment-based secrets and dotenv integration with auto-discovery
- **NEW:** Added support for saving recent tracks to CSV when using `-l` with `-b`
- **IMPROVE:** Improved parsing of tracks file: supports CP1252 encoding, comment lines (starting with `#`) and ignores empty lines
- **IMPROVE:** Refactored comparison logic between listed and played tracks for better accuracy
- **IMPROVE:** Enhanced startup summary to show loaded config, dotenv and monitored tracks file paths
- **IMPROVE:** Simplified and renamed command-line arguments for improved usability
- **NEW:** Implemented SIGHUP handler for dynamic reload of secrets from dotenv files (previous handler for progress indicator has been assigned to SIGURG)
- **NEW:** Added configuration option to control clearing the terminal screen at startup
- **IMPROVE:** Changed connectivity check to use Last.fm Audio Scrobbler endpoint for reliability
- **IMPROVE:** Added check for missing pip dependencies with install guidance
- **IMPROVE:** Allow disabling liveness check by setting interval to 0 (default changed to 12h)
- **IMPROVE:** Improved handling of log file creation
- **IMPROVE:** Refactored CSV file initialization and processing
- **NEW:** Added support for `~` path expansion across all file paths
- **IMPROVE:** Refactored code structure to support packaging for PyPI
- **IMPROVE:** Enforced configuration option precedence: code defaults < config file < env vars < CLI flags
- **IMPROVE:** Updated horizontal line for improved output aesthetics
- **IMPROVE:** Removed short option for `--send-test-email` to avoid ambiguity

**Bug fixes**:

- **BUGFIX:** Fixed issue handling 'track songs' files encoded in Windows-1252/CP1252

# Changes in 2.0.1 (25 Mar 2025)

**Bug fixes**:

- **BUGFIX:** Fixes the issue with using the incorrect Spotify API endpoint for validation (it consistently returned a 401 error since the client credentials flow does not provide access to it)

# Changes in 2.0 (21 Mar 2025)

**Features and Improvements**:

- **NEW:** Added support for the Spotify Web API (client credentials flow) to address recent changes in the Spotify Web Player token endpoint; it requires the spotipy pip module (optional, only for Spotify-related features)
- **NEW:** Caching mechanism to avoid unnecessary Spotify token refreshes
- **IMPROVE:** Email notification flags are now automatically disabled if the SMTP configuration is invalid
- **IMPROVE:** Exception handling in few places
- **IMPROVE:** Code cleanup & linting fixes

# Changes in 1.9 (03 Nov 2024)

**Features and Improvements**:

- **NEW:** Support for YouTube Music search URLs

**Bug fixes**:

- **BUGFIX:** Fixed small bug with occasionally wrongly reported new offline entries

# Changes in 1.8 (15 Jun 2024)

**Features and Improvements**:

- **NEW:** Added new parameter (**-y** / **--send_test_email_notification**) which allows to send test email notification to verify SMTP settings defined in the script
- **IMPROVE:** Checking if correct version of Python (>=3.8) is installed
- **IMPROVE:** Possibility to define email sending timeout (default set to 15 secs)

**Bug fixes**:

- **BUGFIX:** Fixed "SyntaxError: f-string: unmatched (" issue in older Python versions
- **BUGFIX:** Fixed "SyntaxError: f-string expression part cannot include a backslash" issue in older Python versions

# Changes in 1.7 (07 Jun 2024)

**Features and Improvements**:

- **NEW:** Added new signal handler for SIGPIPE allowing to switch songs on loop email notifications
- **IMPROVE:** Better handling of situations when new offline entries show up just before user gets online
- **IMPROVE:** Switching offline entries notifications included in SIGUSR1 signal handler
- **IMPROVE:** Better way of checking for error strings (without case sensitivity) + some additional ones added to the list
- **NEW:** Support for float type of timestamps added in date/time related functions + get_short_date_from_ts() rewritten to display year if show_year == True and current year is different, also can omit displaying hour and minutes if show_hours == False

**Bug fixes**:

- **BUGFIX:** Escaping of exception error string fixed

# Changes in 1.6 (24 May 2024)

**Features and Improvements**:

- **NEW:** Suppressing repeating API or network related errors (check **ERROR_500_NUMBER_LIMIT**, **ERROR_500_TIME_LIMIT**, **ERROR_NETWORK_ISSUES_NUMBER_LIMIT** and **ERROR_NETWORK_ISSUES_TIME_LIMIT** variables)
- **IMPROVE:** Information about log file name visible in the start screen
- **IMPROVE:** Rewritten get_date_from_ts(), get_short_date_from_ts(), get_hour_min_from_ts() and get_range_of_dates_from_tss() functions to automatically detect if time object is timestamp or datetime

**Bug fixes**:

- **BUGFIX:** Fixed issues with sporadic broken links in HTML emails (vars with special characters are now escaped properly)
- **BUGFIX:** One very important space removed in the subject of active email notification

# Changes in 1.5 (18 May 2024)

**Features and Improvements**:

- **NEW:** Full support for real-time playing of tracked songs (**-g**) in Spotify client in **Linux**
- **NEW:** New way of playing tracked songs (**-g**) in Spotify client in **Windows**
- **NEW:** Rewritten code for playing tracked songs (**-g**) in Spotify client in **macOS**
- **IMPROVE:** Improvements for running the code in Python under Windows
- **IMPROVE:** Better checking for wrong command line arguments
- **IMPROVE:** Showing listened percentage for last listened track
- **IMPROVE:** Duplicate entries are counted now and displayed in the console & emails (more entries indicate higher chance of private mode)
- **IMPROVE:** pep8 style convention corrections

**Bug fixes**:

- **BUGFIX:** Fixed bug when **track_songs** functionality (**-g**) was not working without **-r**
- **BUGFIX:** Improved exception handling while processing JSON files
- **BUGFIX:** Better handling of Spotify HTTP requests exceptions when getting track ID and duration in spotify_search_song_trackid_duration()
- **BUGFIX:** Better handling of exceptions when listing tracks

# Changes in 1.4 (11 May 2024)

**Features and Improvements**:

- **NEW:** Possibility to fetch track duration from Spotify, instead of Last.fm which very often reports wrong duration (or none at all); if you enable **USE_TRACK_DURATION_FROM_SPOTIFY** to **True** in *[lastfm_monitor.py](lastfm_monitor.py)* file (or use **-r** / **--fetch_duration_from_spotify** parameter) and have SP_DC_COOKIE set in the script (or via new -z / --spotify_dc_cookie parameter) then the tool will try to get the track duration from Spotify; you will be able to tell if the track duration comes from Spotify as it has S* suffix at the end (e.g. 3 minutes, 42 seconds S*), while those coming from Last.fm have L* (e.g. 2 minutes, 13 seconds L*); you can disable showing the track duration marks (L*, S*) via **-q** / **--do_not_show_duration_marks** parameter; duration marks are not shown if the functionality to get track duration from Spotify is disabled
- **IMPROVE:** Function to search for Spotify track ID of the currently listened song (-g / --track_songs functionality) has been rewritten to also return track duration and to better detect proper song; previously sometimes wrong results were returned as we relied on the best single guess of Spotify; in this version we narrowed down the filters (specific artist, track, album) + we perform deterministic case insensitive search for the best fitting track out of the 5 search results, first by doing exact track name comparison and if it fails also sub-string one; once it fails we perform the search again without album name, so we do 4 different attempts to find the proper track
- **NEW:** Possibility to define SP_DC_COOKIE via command line argument (**-z** / **--spotify_dc_cookie**)
- **NEW:** The tool now counts and displays number of times the user paused music in the session, it is also included in email notifications
- **IMPROVE:** Fine-tuned different parameters and thresholds for detecting skipped songs and those played longer than its track duration

**Bug fixes**:

- **BUGFIX:** Spotify track ID was not returned for track names containing single apostrophe characters

# Changes in 1.3 (08 May 2024)

**Features and Improvements**:

- **NEW:** Possibility to define LASTFM_API_KEY via command line argument (-u / --lastfm_api_key)
- **NEW:** Possibility to define LASTFM_API_SECRET via command line argument (-w / --lastfm_shared_secret)
- **IMPROVE:** The artist and track are included in notification emails when informing how long the previous track was played
- **IMPROVE:** Email sending function send_email() has been rewritten to detect invalid SMTP settings
- **IMPROVE:** Strings have been converted to f-strings for better code visibility
- **IMPROVE:** Info about CSV file name in the start screen
- **IMPROVE:** Better calculations for how long the user played the previous track
- **IMPROVE:** Corrected HTML formatting for some notification emails

**Bug fixes**:

- **BUGFIX:** If user played only one track its "played for" time was always greater by LASTFM_ACTIVE_CHECK_INTERVAL than overall playing time

# Changes in 1.2 (30 Apr 2024)

**Features and Improvements**:

- **NEW:** Support for detection of songs listened on loop; if user plays the same song consecutively SONG_ON_LOOP_VALUE times (3 by default, configurable in the .py file) then there will be proper message on the console + you can get email notification (new -x / --song_on_loop_notification parameter); the alarm is triggered only once, when the SONG_ON_LOOP_VALUE is reached and once the user changes the song the timer is zeroed
- **IMPROVE:** Information about how long the user played the last song (after getting offline) is now put into the console & inactive email notification
- **IMPROVE:** More accurate calculations of how long the user played the song
- **IMPROVE:** Code related to string concatenation has been cleaned up

**Bug fixes**:

- **BUGFIX:** Fix for missing last track duration in inactive email notification
- **BUGFIX:** Fix for displaying wrong "played for" information in loop song email notifications

# Changes in 1.1 (25 Apr 2024)

**Features and Improvements**:

- **IMPROVE:** Better way of handling situations where historical Last.fm entries are not in sync and behind few songs; it happens very rarely, but it results in interpreting the current song as skipped and played on loop
- **IMPROVE:** Detection of wrongly set SP_DC_COOKIE variable (empty or default value) - it will prevent track_songs functionality (-g) from kicking in

# Changes in 1.0 (22 Apr 2024)

**Features and Improvements**:

- **NEW:** Support for showing how long user played the song and if it has been skipped
- **NEW:** Support for detecting if user listened for the song longer than its duration (for example due to seeking through it)
- **NEW:** Support for showing if user paused/resumed playback
- **NEW:** Support for detecting new tracks when user is offline
- **NEW:** Support for detecting Spotify private mode (not 100% accurate)
- **NEW:** Support for basic statistics for user's playing session (how many listened and skipped songs)
- **IMPROVE:** Additional search/replace strings to sanitize tracks for Genius URLs

**Bug fixes**:

- **BUGFIX:** Fix for "Object of type Track is not JSON serializable" error in some cases
