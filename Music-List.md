### What is Music

Music is a part of brook protocol, and it is optional.<br/>
Music can obfuscate/camouflage as another protocol/feature.<br/>
**It is interesting that you can define your own camouflage content**<br/>
If you specify a music on your server, you must specify same music on your client.<br/>
The client will send the music data(we call it song) first to server.<br/>
A music can be one of the builtin musics or a http(s) url or a file url.

### Builtin Music List

| Music | Created At | Updated At |
| --- | --- | --- |
| `chinamobile_sdc` | 20170316 | **20170316** |
| `chinaunicom_iread ` | 20170316 | **20170316** |
| `chinaunicom_sales ` | 20170316 | **20170316** |

### URL Music

#### http(s) music

* ep: `http://domain.com/uri`
* Brook will `GET` the url and use its response body as music.

#### file music

* ep: `file:///path/to/a/file`
* Brook will use the file content as music.