## Project setup

### Less compiler

Installation:

```bash
npm install -g less
```

Directory:

`%USERPROFILE%\AppData\Roaming\npm\node_modules\less`

Compiler:

`%USERPROFILE%\AppData\Roaming\npm\lessc.cmd`

## Server Restart

Usually the server crashes between 146 and 275 days. After that you need to take the following actions:

```bash
kill -n 9 <pid of glassfish main process>
service glassfish start
```

**kill alternative:**

```bash
htop
<select glassfish main process>
<F9>
<9>
```

[Login Credentials](https://docs.google.com/spreadsheets/d/1fRCzgDbzKcRNsLJQe9GZT0A8h36Icei65_UHsWRpZ3I/)