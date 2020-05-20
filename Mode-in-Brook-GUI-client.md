### Mode

* `Global`
    
    * All your request will go through the proxy

* `White List`(default) will read:
    
    * White List URL
    * White CIDR List URL
    
    > If read failed, no error message, then will use hard-code white list data by [blackwhite](https://github.com/txthinking/blackwhite)
     
* `Black List` will read:
    
    * Black List URL
    * Black CIDR List URL

    > If read failed, no error message, then will use hard-code black list data by [blackwhite](https://github.com/txthinking/blackwhite)

* `TCP-Only`

    * All TCP request will go through the proxy
    * You can play this mode with [mitmproxy](https://github.com/mitmproxy/mitmproxy)

### Other

* List: https://github.com/txthinking/blackwhite