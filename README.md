# IRC - Internet Relay Chat Server
*This project has been created as part of the 42 curriculum by tmilin.*

## Description

**IRC** is a 42 project that consists of building a fully functional **IRC server**. The server handles multiple simultaneous clients using non-blocking I/O and the `poll()` system call, without any forking or threading.

Clients connect using **Telnet** or any IRC-compatible client _(not auto settings)_. Once connected, they must authenticate with a password, set a nickname and username, then interact through channels or private messages.

### Architecture

The server is built around a single `poll()` loop that monitors all connected file descriptors — the server socket and all client sockets — for incoming data. All sockets are set to non-blocking mode with `fcntl()`.

Two main data structures drive the server:

- `std::map<int, Client>` - maps each file descriptor to its `Client` object
- `std::map<std::string, Channel>` - maps each channel name to its `Channel` object

Each incoming message is parsed line by line (split on `\n`, stripped of `\r`) and dispatched to the appropriate command handler.

### Authentication flow

When a client connects, it must provide the correct server password before any other command is accepted. Once authenticated, it must set both a nickname (`NICK`) and a username (`USER`) before being able to join channels or send messages.

### Commands implemented

| Command | Description |
|---|---|
| `NICK <name>` | Set or change nickname |
| `USER <name>` | Set username (must be unique) |
| `JOIN #chan [key]` | Join or create a channel |
| `MSG #chan <text>` | Send a message to a channel |
| `PRIVMSG #user <text>` | Send a private message to a user |
| `INVITE #chan #user` | Invite a user to a channel |
| `KICK #chan #user [comment]` | Remove a user from a channel (operator only) |
| `TOPIC #chan [text]` | View or change the channel topic |
| `MODE #chan <modes>` | Change channel modes (operator only) |
| `GUIDE` | Display the list of available commands |
| `QUIT` / `EXIT` | Disconnect from the server |

### Channel modes (`MODE`)

| Mode | Effect |
|---|---|
| `+i` / `-i` | Enable / disable invite-only |
| `+t` / `-t` | Restrict / unrestrict topic modification to operators |
| `+k <pass>` / `-k` | Set / remove a channel key (password) |
| `+l <n>` / `-l` | Set / remove user limit |
| `+o <user>` / `-o <user>` | Grant / revoke operator status |

### Operators

The first client to join a channel automatically becomes its operator. Operators can kick users, invite users, change the topic, and manage channel modes. An operator cannot be kicked by another operator.

---

## Instructions

### Compilation

```bash
make        # Compile the server
make clean  # Remove object files
make fclean # Remove object files and binary
make re     # fclean + compile
```

### Running the server

```bash
./ircserv <port> <password>
```

Example:

```bash
./ircserv 6667 mypassword
```

The port must be between 1024 and 65535.

### Connecting with Telnet

```bash
telnet 127.0.0.1 6667
```

- Once connected, type the server password.
- View of what you can see after typing the password:

```JS
🔒Please enter the correct password to be autothentified by the server🔒

NICK <name> - set nickname.✨
USER <name> - set username.🌟
JOIN #chan - join a channel.🪢
MSG #chan <text> - send a message to a channel.💬
PRIVMSG #user <text> - send a private message to another client.📨
INVITE #chan #user - invite a client to the channel.🫂
KICK #chan #user - get out the user of the channel.👺
TOPIC #chan [text] - view or modify the topic of the channel.☂️
MODE #chan (options : +/- i, t, k, o, l) - modify channel rules.👾
QUIT/EXIT - disconnect.🫡
GUIDE - refresh this guide.💡
```

### Testing with nc

```bash
nc 127.0.0.1 6667
```

`nc` (netcat) was used to verify raw message parsing, edge cases, and protocol conformance.

---

## Resources

### IRC Protocol

- [RFC 1459 — Internet Relay Chat Protocol](https://datatracker.ietf.org/doc/html/rfc1459)
- [RFC 2812 — IRC Client Protocol](https://datatracker.ietf.org/doc/html/rfc2812)
- [Modern IRC documentation](https://modern.ircdocs.horse/)

### Networking (C/C++)

- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/) - the reference for socket programming in C
- [poll() man page](https://man7.org/linux/man-pages/man2/poll.2.html)
- [fcntl() man page](https://man7.org/linux/man-pages/man2/fcntl.2.html)

### Tools

- [Telnet manual](https://linux.die.net/man/1/telnet)
- [Netcat (nc) manual](https://linux.die.net/man/1/nc)

### AI usage

- **Architecture clarification** - understanding how to structure a non-blocking multi-client server around `poll()` without threads.

_AI was used strictly as a learning. All code was written, and tested personally._