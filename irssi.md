You can connect using the irssi command: `/connect -ssl irc.gitter.im 6697 YOUR_GITTER_TOKEN`

![](https://i.imgur.com/HgNyQcH.png)

*YOUR_GITTER_TOKEN* is something like `a8mf85676e54a56dbef3f4148781802143b3e8c3`

If you want to save this configuration and automatically connect, run the following commands
```irssi
/network add -nick YOUR_GITHUB_NAME gitter
/server add -network gitter -auto -ssl irc.gitter.im 6697 YOUR_GITTER_TOKEN
/connect gitter
/save
```