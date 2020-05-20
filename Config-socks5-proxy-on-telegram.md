
#### iOS:

1. Open Telegram
2. Settings->Data and Storage->Use Proxy->Add Proxy->Socks5, Server: `127.0.0.1` (or `::1`), Port: `1090`->Done
3. **Restart Telegram**

#### macOS/Windows:

1. Open Telegram
2. Settings->Data and Storage->Use Proxy->Add Proxy->Socks5, Server: `127.0.0.1` (or `::1`), Port: `1080`->Done
3. **Restart Telegram**

**Telegram has a bug: always connecting/waiting for network when you set proxy first time. Just Restart Telegram Client.**

https://github.com/txthinking/brook/wiki/Socks5-created-by-GUI-client