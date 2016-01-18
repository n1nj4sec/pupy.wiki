# The server
To start the server, you can simply start pupysh.py on the correct port with the correct transport
```bash
./pupysh.py -h
usage: pupysh [-h] [--log-lvl {DEBUG,INFO,WARNING,ERROR}] [--version]
                  [--transport {obfs3,tcp_ssl_proxy,tcp_cleartext,tcp_ssl,tcp_base64,scramblesuit,tcp_cleartext_proxy}]
                  [--port PORT]

Pupy console

optional arguments:
  -h, --help            show this help message and exit
  --log-lvl {DEBUG,INFO,WARNING,ERROR}, --lvl {DEBUG,INFO,WARNING,ERROR}
                        change log verbosity
  --version             print version and exit
  --transport {obfs3,tcp_ssl_proxy,tcp_cleartext,tcp_ssl,tcp_base64,scramblesuit,tcp_cleartext_proxy}
                        change the transport ! :-)
  --port PORT, -p PORT  change the listening port

```