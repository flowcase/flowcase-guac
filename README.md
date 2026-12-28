# flowcase-guac

The Docker image Flowcase uses to connect to RDP and VNC machines. It runs `guacd` and a small web server
([server.js](server.js)) with a viewer page ([public/vnc.html](public/vnc.html)).

Flowcase starts one container per connection and passes a secret in `GUAC_KEY`. The server uses it to decrypt the
connection details in the token.

The protocol work is done by [guacamole-lite](https://github.com/vadimpronin/guacamole-lite). See its
[advanced configuration](https://github.com/vadimpronin/guacamole-lite/blob/master/docs/advanced-configuration.md) for
the options in `server.js`.
