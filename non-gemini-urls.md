# Handling Non-Gemini URLs
Make sure that you've read the [configuration wiki page](Configuration) first.

Amfora allows you to set the command to be run when following links that are non-Gemini URLs. This is done by specifying the URL scheme and the command to be run in the `[url-handlers]` section of the config file. The following is an example:

```toml
[url-handlers]
ftp = "filezilla"
# You can set any scheme to "off" or "" to disable handling it, or
# just leave the key unset.
#
# DO NOT use this for setting the HTTP command.
# Use the http setting in the "a-general" section above.
#
# NOTE: These settings are override by the ones in the proxies section.

# This is a special key that defines the handler for all URL schemes for which
# no handler is defined.
other = "off"
```

To disable handling a scheme, you can set it to `"off"` or to just `""`. You can alternatively leave the key unset. The `other` key is a special key that defines the handler for all URL schemes that have no handler defined. It is set to `"off"` in the default config file. 

Note that this section is not meant for setting a command to be run for HTTP as that is handled in the `[a-general]` section, in the same manner as schemes are handled here. 

Also note that the settings in this section are overridden by the ones in the `[proxies]` section. More information regarding this can be found in the [proxying wiki page](Proxying). 
