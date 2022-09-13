# Server connection

1. Connect to some remote server (e.g. Yandex Cloud Virtual Machine).

<details>
<summary>Solution</summary>

`ssh <my-login>@<server-host> [-p <port>]`
</details>

1. Generate public/private keys pair with name `my-exercise'
1. Inform the system about generated pair
1. Run Yandex Cloud's VM with Linux and add an authorized key `my-exercise.pub`
1. Connect to the remote server

<details>
<summary>Solution</summary>

`cd ~/.ssh`

`ssh-keygen`

`ssh-add ~/.ssh/my-exercise`

`ssh <my-login>@<server-host>`
</details>

# Copy from/to a server

1. Connect to the remote server by `ssh` (remote server can be hosted on Yandex Cloud, AWS, Heroku and so on)
1. Create new text file `server_file.txt` in `~/scp_server` directory of the server
1. Exit to client
1. Create new text file `client_file.txt` in `~/scp_client' directory of the server
1. Copy `server_file.txt` from the server to the client by `scp`
1. Copy `client_file.txt` from the client to the server by `scp`

<details>
<summary>Solution</summary>

`ssh <login>@<host>`

`mkdir -p ~/scp_server && touch ~/scp_server/server_file.txt`

`exit`

`mkdir -p ~/scp_client && touch ~/scp_client/client_file.txt`

`scp <login>@<host>:~/scp_server/server_file.txt ~/scp_client`

`scp ~/scp_client/client_file.txt <login>@<host>:~/scp_server`
</details>

#### Install packages on the server

1. Connect to the server via `ssh`
1. Update references on packages
1. Install `filezilla` program
1. Upgrade only `filezilla`
1. Upgrade all installed packages
1. Remove `filezilla` program

<details>
<summary>Solution</summary>

`ssh <login>@<host>`

`sudo apt-get update`

`sudo apt-get install filezilla`

`sudo apt-get install --only-upgrade filezilla`

`sudo apt-get upgrade`

`sudo apt-get remove filezilla`
</details>

# Program execution control

1. Install [fastqc](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/), then download [current_date_and_time.py.tar.gz](https://github.com/MarkHuntDev/my-katas/files/9504261/current_date_and_time.py.tar.gz) and extract script with `tar+gzip` command
1. Download and extract file [reads.fastq.gz](https://github.com/MarkHuntDev/my-katas/files/9504223/reads.fastq.gz)
1. Run `current_date_and_time.py` in background with routing output and error output to `time.log` file
1. Run `fastqc` with `reads.fastq` file in background with routing output and error output to `report.log` file
1. List running jobs
1. Run `fastqc` job in foreground
1. Suspend execution of foreground job
1. List running jobs again
1. Run suspended job in background
1. List running jobs

<details>
<summary>Solution</summary>

`sudo apt update`

`sudo apt install fastqc`

`wget https://github.com/MarkHuntDev/my-katas/files/9504261/current_date_and_time.py.tar.gz && tar -xzvf current_date_and_time.py.tar.gz`

`wget https://github.com/MarkHuntDev/my-katas/files/9504223/reads.fastq.gz && gunzip reads.fastq.gz`

`./current_date_and_time >> time.log 2>> time.log &`

`fastqc reads.fastq >> report.log 2>> report.log &`

`jobs`

`fg %<number_of_fastqc_job>`, then `Ctrl+Z`, then `jobs` again

`bg %<number_of_suspended_job>` then `jobs`
</details>

1. Download [current_date_and_time.py.tar.gz](https://github.com/MarkHuntDev/my-katas/files/9504261/current_date_and_time.py.tar.gz) and extract script with `tar+gzip` command
1. Run `current_date_and_time.py` in background with routing output and error output to `time.log` file
1. Show processes
1. Show processes in real time
1. Show processes in real time by username
1. Kill process of `current_date_and_time.py` politely, then run it again
1. Kill process of `current_date_and_time.py` forcibly (with option `-9`)

<details>
<summary>Solution</summary>

`wget https://github.com/MarkHuntDev/my-katas/files/9504261/current_date_and_time.py.tar.gz && tar -xzvf current_date_and_time.py.tar.gz`

`./current_date_and_time >> time.log 2>> time.log &`

`ps`

`top`

`top -u <username>`

`kill <pid>`

`./current_date_and_time >> time.log 2>> time.log &`

`kill -9 <pid>`
</details>

# Multithreaded applications

1. Show RAM in Gb
1. Show quantity of CPU cores
1. Show detailed information about CPU

<details>
<summary>Solution</summary>

`free -g`

`nproc`

`lscpu`
</details>

1. Download and extract [bowtie2](https://stepik.org/media/attachments/course73/programs/bowtie2-2.1.0-linux-x86_64.zip)
1. Download files [reference.fasta](https://stepik.org/media/attachments/course73/reference.fasta) and [reads.fastq.gz](https://stepik.org/media/attachments/course73/reads.fastq.gz)
1. Run `bowtie2-build ref.fasta index >> bowtie.log 2>> bowtie.log`
1. Then `bowtie2 -x index -U reads.fastq >> bowtie.log 2>> bowtie.log &`
1. Show processes and watch CPU used by `bowtie2`
1. Run `bowtie2 -x index -U reads.fastq -p 4 >> bowtie.log 2>> bowtie.log &`
1. Show processes and watch CPU used by `bowtie2`

# tmux

For completing current exercises you have to install tmux - `sudo apt update && sudo apt install tmux -y`

1. Open `tmux`, then open two new tabs. There must be three tabs.
1. Go to the tab by number `0`
1. Go to the next tab, go to the previous tab
1. Close current tab
1. Temporarily exit from `tmux`
1. List all `tmux` sessions
1. Back to the `tmux` session
1. Create temporary directory in home directory
1. Download [current_date_and_time.py.tar.gz](https://github.com/MarkHuntDev/my-katas/files/9504261/current_date_and_time.py.tar.gz) and extract script with `tar+gzip` command
1. Run `current_date_and_time.py` in background with routing output and error output to `time.log` file
1. List current jobs, select job with `current_date_and_time.py` script for foreground execution
1. Temporarily exit from `tmux`, then back again, execute `current_date_and_time.py` script in background
1. Switch to the history mode, move by history of commands, exit from history mode
1. Rename all `tmux` tabs according to template `tab[<number_of_tab>]`
1. Download and extract [bowtie2](https://stepik.org/media/attachments/course73/programs/bowtie2-2.1.0-linux-x86_64.zip)
1. Download files [reference.fasta](https://stepik.org/media/attachments/course73/reference.fasta) and [reads.fastq.gz](https://stepik.org/media/attachments/course73/reads.fastq.gz)
1. Split tab by horizontal line
1. Show processes in real time
1. Switch to the top tab
1. Run `bowtie2-build ref.fasta index >> bowtie.log 2>> bowtie.log`
1. Then `bowtie2 -x index -U reads.fastq >> bowtie.log 2>> bowtie.log &`
1. Run `bowtie2 -x index -U reads.fastq -p 4 >> bowtie.log 2>> bowtie.log &`
1. Switch to the bottom tab, split by vertical line
1. Show processes in real time, switch to the left pane of the tab
1. Go to the foreground mode for `current_date_and_time.py` script
1. Go to the right pane of the tab, kill `current_date_and_time.py` proccess


<details>
<summary>Solution</summary>

`tmux`

`Ctrl + B, C`, `Ctrl + B, C`

`Ctrl + B, 0`

`Ctrl + B, N`

`Ctrl + B, P`

`Ctrl + B, X`

`Ctrl + B, D`

`tmux list-sessions`

`tmux a`

`mkdir ~/linux_katas && cd ~/linux_katas`

`wget <url> && tar -xzvf <gzip_file>`

`./current_date_and_time.py >> time.log 2>> time.log &`

`jobs`

`fg %<job_number>`

`Ctrl + B, D`

`tmux attach`

`Ctrl + Z`, `bg`

`Ctrl + B, PgUp`, `PgUp, PgDown, <arrows>`, `Esc/Ctrl + C`

`Ctrl + B, <comma>`

`wget <link> && wget <reference_files> && unzip <zip_file> && gunzip <gzip_file>`

`Ctrl + B, "`

`top -U <username>`

`Ctrl + B, <arrow_top>`

`bowtie2-build ref.fasta index >> bowtie.log 2>> bowtie.log`

`bowtie2 -x index -U reads.fastq >> bowtie.log 2>> bowtie.log &`

`bowtie2 -x index -U reads.fastq -p 4 >> bowtie.log 2>> bowtie.log &`

`Ctrl + B, <arrow_bottom>`, `Ctrl + B, %`

`top -U <username>`, `Ctrl + B, <arrow_left>`

`jobs`

`fg %<job_number>`

`Ctrl + B, <arrow_right>`, `ps`, `kill <pid>`

</details>