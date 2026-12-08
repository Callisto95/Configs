# VLC

## SFTP not loading the file

This is because VLC sees `sftp://[server]/some/path/on/server.mp4` as "look up the server".
However, when using a KIO SFTP connection, VLC gets handed the URL `sftp://sshconfigname/some/path/on/server.mp4` and so it tries to resolve `sshconfigname` as if it was a server address.
This fails, as it doesn't load `.ssh/config`.

The workaround is removing `sftp` from `X-KDE-Protocols` in its `.desktop` file.
