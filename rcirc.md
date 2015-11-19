Put this in your `~/.emacs` file:
```elisp
(setq rcirc-server-alist
      '(("irc.gitter.im"
         :port 6697
         :encryption tls
         :user "your-user-name"
         :password "your-token" ; from https://irc.gitter.im/
         :channels ("#gitterHQ/irc-bridge" "#project/channel" "#etc")))) ; note: `#` required
```
Notes:
- This requires Emacs 24; Emacs 23 doesn’t have out-of-the-box support for SSL. The [Emacs wiki](http://www.emacswiki.org/emacs/rcirc) has a workaround that you can try.
- This overwrites your previous `rcirc-server-alist`; if you don’t want that, try appending to it instead with `(push '("irc.gitter.im" …) rcirc-server-alist)`.