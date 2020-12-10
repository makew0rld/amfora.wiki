Welcome to the Amfora wiki, the official documentation for Amfora. 

You can launch Amfora by just calling `amfora` or `amfora <url>` on the terminal. You might need to use `amfora.exe` on Windows. 

## Using the app

### Link Navigation
You can navigate between links in the following manners:
- Start link highlighting by pressing <kbd>Enter</kbd> or <kbd>Tab</kbd>. Now you can use <kbd>Tab</kbd> and <kbd>Shift-Tab</kbd> to move to the next or previous link and then use <kbd>Enter</kbd> to visit the highlighted link. You can alternatively press <kbd>Ctrl-T</kbd> to open the highlighted link in a new tab.
- Use the number keys to quickly access links 1-10 in a page.
- Press <kbd>Spacebar</kbd> to open the bottom bar and then enter a number corresponding to a link on the page and press <kbd>Enter</kbd> to visit the link. Alternatively, type `new:N` where N corresponds to a link on the page to open the link in a new tab.

## Configuration
Amfora's config file is written in the intuitive [TOML](https://toml.io/en/) configuration file format. Amfora's user-specific configuration file is located at `~/.config/amfora/config.toml` by default. If the `$XDG_CONFIG_HOME` variable is set then the configuration file can be found at `$XDG_CONFIG_HOME/amfora.config.toml`. 

On Windows, the configuration file can be found at `%APPDATA%\amfora\config.toml`, which usually expands to `C:\Users\<username>\AppData\Roaming\amfora\config.toml`.

The default config file can be viewed at [default-config.toml](https://github.com/makeworld-the-better-one/amfora/blob/master/default-config.toml).

### Client Certificate Configuration
Amfora has basic support for client certificates with plans to eventually let users generate certificates within Amfora itself. At present, the client certificate needs to be created using `OpenSSL` and this can be done using the following command:

```sh
openssl req -new -subj "/CN=username" -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -days 1825 -nodes -out cert.pem -keyout key.pem
```

Replace the word `username` with a username for the service the cert is being used for.

The certificate and key file created can be renamed and moved to a location of your choice. You can only have one client certificate per domain. In order to specify your client certificate for a particular domain, you'll need to make additions to the `[auth]` section of your config file. The following is an example where a certificate and a key file are specified for `astrobotany.mozz.us`. The certificate and key file are located at `~/.local/share/amfora/` in this example. 

```toml
[auth]
# Authentication settings

[auth.certs]
# Client certificates
# Set domain name equal to path to client cert
# "example.com" = "mycert.crt"
"astrobotany.mozz.us" = "~/.local/share/amfora/astrobotany-cert.pem"

[auth.keys]
# Client certificate keys
# Set domain name equal to path to key for the client cert above
# "example.com" = "mycert.key"
"astrobotany.mozz.us" = "~/.local/share/amfora/astrobotany-key.pem"
```

## Keybindings
Note that you can view all these keybindings within amfora in the help menu which can be brought up using <kbd>?</kbd> and can be exited with <kbd>Esc</kbd>. 

| Key								| Action									|
|:-------------------------------------------------------------:|:------------------------------------------------------------------------------|
|<kbd>?</kbd>							|Bring up the help menu 							|
|<kbd>Esc</kbd>							|Exit the help menu	 							|
|Arrow keys, <kbd>h</kbd>/<kbd>j</kbd>/<kbd>k</kbd>/<kbd>l</kbd>|Scroll and move the page 							|
|<kbd>Pg Up</kbd>, <kbd>u</kbd>					|Go up a page in a document							|
|<kbd>Pg Dn</kbd>, <kbd>d</kbd>					|Go down a page in a document							|
|<kbd>g</kbd>							|Go to top of document								|
|<kbd>G</kbd>							|Go to bottom of document							|
|<kbd>Tab</kbd>							|Navigate to next link/item in a popup						|
|<kbd>Shift-Tab</kbd>						|Navigate to the previous link/item in a popup					|
|<kbd>b</kbd>, <kbd>Alt-Left</kbd>				|Go back in history								|
|<kbd>f</kbd>, <kbd>Alt-Right</kbd>				|Go forward in history								|
|<kbd>Spacebar</kbd>						|Open bar at the bottom, type an URL, link number or search term		|
|<kbd>Numbers</kbd>						|Go to links 1-10 respectively							|
|<kbd>e</kbd>							|Edit current URL								|
|<kbd>Enter</kbd>						|Select current item in a popup, start link highlighting in a page		|
|<kbd>Shift-Number</kbd>					|Go to a specific tab								|
|<kbd>Shift-0</kbd>, <kbd>)</kbd>				|Go to a last tab								|
|<kbd>F1</kbd>							|Previous tab									|
|<kbd>F2</kbd>							|Next tab									|
|<kbd>Ctrl-H</kbd>						|Go home									|
|<kbd>Ctrl-T</kbd>						|New tab, if a link is selected then the link will be opened in a new tab	|
|<kbd>Ctrl-W</kbd>						|Close tab, presently only the right most tab can be closed 			|
|<kbd>Ctrl-R</kbd>, <kbd>R</kbd>				|Reload page, discarding cached version or following resizing of terminal	|
|<kbd>Ctrl-B</kbd>						|View bookmarks									|
|<kbd>Ctrl-D</kbd>						|Add, edit, or remove a bookmark for the current page				|
|<kbd>Ctrl-S</kbd>						|Save the current page to your downloads					|
|<kbd>Ctrl-A</kbd> | View subscriptions
|<kbd>Ctrl-X</kbd> | Add or update a subscription |
|<kbd>Ctrl-Q</kbd>, <kbd>q</kbd>				|Quit										|
|<kbd>Ctrl-C</kbd>						|Hard quit, can be used in the middle of downloading or when a popup is open	|

