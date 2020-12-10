# Proxying
Make sure that you've read the [configuration wiki page](Configuration) first.

It is possible to set different proxies for different URL schemes in Amfora. These proxies need to be specified in the config file's `[proxies]` section in the following manner:

```toml
https = "example.com:1966"
http = "example.com:1966"
gopher = "example.com:1967"
```

Port 1965 is assumed if no port is specified. HTTP and HTTPS are treated as separate protocols and thus you need to specify proxies for both separately.

Note that Amfora also allows specifying external handlers for different URL schemes in the `[url-handlers]` section of the config file. More information regarding them can be found in the [Non-Gemini URLs wiki page](non-gemini-urls) The proxy settings override these settings. 

## Known Proxies
The following are some of the X to Gemini proxies that we are aware of. You are welcome to bring to our notice more proxies in order to make this list more comprehensive.

- [Duckling](https://github.com/LukeEmmet/duckling-proxy): A HTTP/HTTPS to Gemini proxy
- [Agena](https://tildegit.org/solderpunk/agena): A Gopher to Gemini proxy
