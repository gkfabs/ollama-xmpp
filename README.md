# Ollama Xmpp Client

A python script to discuss with ollama through a jabber client.

### Installation

```Bash
 python3 -m venv venv
 source venv/bin/activate
 python3 -m pip install -r requirements.txt
```

### Run

```Bash
 python3 ./src/main.py --xmpp_host **xmpp hostname** --xmpp_password **xmpp user password**
```

Only some accounts may talk to the bot (others are ignored and their contact
requests refused):

```Bash
 python3 ./src/main.py ... --allowed_jids me@example.org,partner@example.org
```
