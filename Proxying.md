Make sure that you've read the [configuration wiki page](Configuration) first.

It is possible to set different proxies for different URL schemes in Amfora. These proxies need to be specified in the config file's `[proxies]` section in the following manner:

```toml
https = "example.com:1966"
http = "example.com:1966"
gopher = "example.com:1967"
```

Port 1965 is assumed if no port is specified. HTTP and HTTPS are treated as separate protocols and thus you need to specify proxies for both separately.

Note that Amfora also allows specifying external handlers for different URL schemes in the `[url-handlers]` section of the config file. More information regarding them can be found in the [Handling Other URL Schemes](Handling-Other-URL-Schemes). The proxy settings override these settings. 

## Known Proxies
The following are some of the X-to-Gemini proxies that exist. Feel free to make an issue or contact me to get more added to this list.

- [Duckling](https://github.com/LukeEmmet/duckling-proxy): A HTTP/HTTPS to Gemini proxy
- [Agena](https://tildegit.org/solderpunk/agena): A Gopher to Gemini proxy
