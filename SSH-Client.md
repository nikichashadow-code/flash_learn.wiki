# SSH Client

The SSH client connects to a remote host and provides an interactive shell for
running commands on that host.

## Create a connection

In the app, open **SSH Client** and add a connection profile. Enter:

| Field | What to enter |
|---|---|
| Name | A label to identify the connection |
| Host | The server's hostname or IP address |
| Port | The SSH port; usually `22` |
| Username | The account name on the server |
| Password | Enter when prompted, or choose whether to save it |

Save the profile, then select it to connect. A saved profile can be reused
without entering the connection details again.

## Run commands

After connecting, enter a command and submit it to run it on the remote host.
Use **Disconnect** when finished. The `clear` command clears the app's displayed
terminal output.

Commands run on the remote server, not in the local terminal simulator. Use
care: commands may change or delete files and affect the remote system.

## Password storage

Connection profiles are stored on the device. If you choose to save a password,
it is stored with that profile in local app preferences. For better security,
leave password saving disabled, especially on a shared or untrusted device.
Anyone with access to an unlocked device and its app data may be able to access
saved connection information.

## Troubleshooting

- Verify the host, port, username, and password.
- Confirm that the server is online and accepts SSH connections from the
  device's network.
- Check that the server firewall permits the configured SSH port.
- If the connection drops, reconnect and check the server's network stability.
