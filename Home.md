Welcome to the chatter wiki!

So the design goals of 'chatter':

    o A purely web based tool
    o Fixed width font to allow copy/pastes of preformatted text (like 'ls -la' and ps(1) reports)
    o Simple as possible config: single script, no separate config files
    o Depend on web server for user/password access control (e.g. .htpasswd)
    o Multiple users can chat with each other
    o Script has no dependencies on special ("non-default") perl modules or external tools
    o Works with the top browsers (Firefox/Safari)
    o Limited features (don't want to get to crazy with features)

The designed use was for me to be able to offer realtime support
to remote customers with Unix and DOS based command line tool issues
who don't have (or can't have) remote desktop services enabled due to
local security concerns, yet allow web based traffic.
