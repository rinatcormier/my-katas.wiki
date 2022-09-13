# Server connection

`ssh <login>@<server-host> -p port` - connect to the server.

There are 2 ways connect to the server:
* via login/password
* via public/private keys pair

Public and private keys store in `~/.ssh` directory by default.

`ssh-keygen` - generate public/private keys pair.

`ssh-add` - inform a system about new generated keys.

`cat ~/.ssh/.id_rsa.pub` - watch default public key.

`nano ~/.ssh/authorized_keys` - add/edit authorized keys (on the server side).

See also:
* [Основы SSH](https://www.youtube.com/watch?v=sbVYRf_6Hvg)
* [SSH Tutorial - Crash Course](https://www.youtube.com/watch?v=UnM4QAumuCQ)

# Copy from/to a server

`scp -P port login@server_address:path1 path2` - copy from a server (path1) to a client (path2)

`scp -P port path1 login@server_address:path2` - copy from a client (path1) to a server (path2)

#### Install packages on the server

`sudo apt-get install <program>` - install program

`sudo apt-get remove <program>` - remove program

`sudo apt-get update` - update references on packages

`sudo apt-get upgrade` - update installed packages

`sudo apt-get install --only-upgrade <program>` - upgrade only one package (program)

# Program execution control

`jobs` - list executing programs

`fg %<job_number>` - continue executing program by number in foreground

`bg %<job_number>` - continue executing program by number in background

`ps` - show processes

`top` - show processes in real time

`top -u <username>` - show processes in real time by username

# Multithreaded applications

`free -g` - show RAM in Gb

`nproc` - show count of CPU cores

`lscpu` - show detailed information about processor

# tmux

#### Terminal

`Ctrl + Shift + T` - open new tab in terminal

`Alt + <number>` - select tab by number

`Ctrl + Shift + W` - close current tab

#### tmux

`tmux` - run `tmux`

`Ctrl + B` - switch to **control mode**

`Ctrl + B, C` - open new tab

`Ctrl + B, <number_of_tab>` - go to the tab by number

`Ctrl + B, N/P` - go to the next/previous tab

`Ctrl + B, X` - close current tab

`Ctrl + B, D` - temporarily exit from `tmux`

`tmux attach / tmux a` - go to the active tmux session

`tmux list-sessions` - list ran tmux apps

`Ctrl + B, PgUp` - switch to history mode, use `PgUp`, `PgDown`, and arrows to move in history mode. `Esc`/`Ctrl + C` exit from history mode.

`Ctrl + B, <comma>` - rename current tab

`Ctrl + B, "` - split tab by horizontal line

`Ctrl + B, %` - split tab by vertical line