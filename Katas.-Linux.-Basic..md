# Terminal: basics

Print content of the directory in human readable view as list including hidden files and directories but excepting current and parent directories (`.` and `..`)

<details>
<summary>Solution</summary>

`ls -lAh`
</details>

## [Hotkeys](https://habr.com/ru/companies/lanit/articles/537596/)
Bash terminal works in emacs mode by default.

_As Meta key used Alt or Esc._

Move forward by one word: __Meta-f__

Move backward by one word: __Meta-b__

If you want to type some special character of some key (e.g. <tab> symbol by pressing Tab key or <enter> symbol by pressing Enter key) then you should press __Ctrl-y__ then press any special key. References: [habr](https://habr.com/ru/companies/lanit/articles/537596/#:~:text=Ctrl%2Dv%20%E2%80%93%20%D0%B2%D0%B2%D0%BE%D0%B4%20%D1%81%D0%BB%D0%B5%D0%B4%D1%83%D1%8E%D1%89%D0%B5%D0%B3%D0%BE%20%D1%81%D0%B8%D0%BC%D0%B2%D0%BE%D0%BB%D0%B0), [youtube](https://youtu.be/nRDtJ6JkGIk?si=RASDzAs_tn9YcvFI&t=1143).

Cut one word backward: __Ctrl-w__

Paste from buffer: __Ctrl-y__ (works in coupling with __Meta-y__, which extract from buffer previous value instead of last one)

Undo last change: __Ctrl-___ (i.e. __Ctrl+Shift+-__)

***

# Ввод / вывод

1. Create `file.txt` that contains "Hello World!" in one line command

<details>
<summary>Solution</summary>

```
cat > file.txt << TEXT
Hello World!
TEXT
```
</details>

#### Перенаправление ввода/вывода

Download `interacter.py` [here](https://disk.yandex.ru/d/5UH9cKaSt0H5kw) or [here](https://stepik.org/media/attachments/course73/interacter.py).

1. Create `input.txt` with several names (capitalized names are correct, not capitalized names are incorrect).
2. Run `interacter.py` with reading input from `input.txt`, writing output to `output.txt`, and writing errors to `err.txt`.
3. Run `interacter.py` one more time with reading input from `input.txt` but with writing output with appending to the end of file `output.txt`, and writing errors with appending to the end of file `err.txt`.

<details>
<summary>Solution</summary>

`interacter.py <input.txt >output.txt 2>err.txt`

`interacter.py <input.txt >>output.txt 2>>err.txt`
</details>

#### pipe (конвейер)

1. Create `names.txt` with several names.
2. Build pipe of routing names from `names.txt` to the `interacter.py` then routing the result of program execution to some viewer.

<details>
<summary>Solution</summary>

`cat names.txt | interacter.py | less`

or

`cat names.txt | interacter.py 2>err.txt | cat`
</details>

# Скачивание файлов из интернета

#### wget

1. Скачать картинку с сохранением оригинального имени с главной страницы http://www.channelate.com/ в директорию `~/Pictures`. Также, скачать в тихом режиме.
1. Скачать картинку с переименованием с главной страницы http://www.channelate.com/ в директорию `~/Pictures`.
1. Начать качать большой файл ([пример большого файла](https://simkaget.vsimk.com/get2/mp4_kinosimka.tv_KeyLDmdjFEldenX16/NeOtpuskajBD__Kinosimka.RU.mp4)), оборвать соединение. Докачать файл с того места, где прервалось соединение.
1. Завести текстовый файл с ссылками на несколько файлов, проверить их доступность, не скачивая их.
1. С сайта http://www.channelate.com/, рекурсивно скачать только картинки с расширением `png`, с уровнем вложенности 2.

<details>
<summary>Solution</summary>

`wget -P ~/Pictures <link>`

`wget -O ~/Pictures/my_image.png <link>`

`wget <link_to_big_file>` break connection `wget -c <link_to_big_file>`

`wget -i <file_with_links> --spider`

`wget -r -l 2 -A png <link>`
</details>

# Работа с архивами

Files for exercises:

[war_and_peace_12.txt](https://github.com/HuntMark/my-katas/files/9044981/war_and_peace_12.txt)

[war_and_peace_34.txt](https://github.com/HuntMark/my-katas/files/9044983/war_and_peace_34.txt)

#### zip

1. Create archive of two files with `zip`.
1. Extract archive with `unzip`.

<details>
<summary>Solution</summary>

`zip <archive_name> <file1> <file2>`

`unzip <archive_name>`

</details>

#### gzip

1. Create archive of any file with `gzip`.
1. Extract archive with `gunzip`.

<details>
<summary>Solution</summary>

`gzip <file>`

`gunzip <file>`

</details>

#### tar+gzip

1. Create archive of two files with `tar`.
1. Extract archive with `tar`.
1. Create archive of two files with `tar+gzip`.
1. Extract archive with `tar+gunzip`.

<details>
<summary>Solution</summary>

`tar -cvf <archive_name> <file1> <file2>`

`tar -xvf <archive_name>`

`tar -zcvf <archive_name> <file1> <file2>`

`tar -zxvf <archive_name>`

</details>

# Files searching by names and content

Files for exercises:
* [hamlet.txt](https://github.com/HuntMark/my-katas/files/9090422/hamlet.txt)
* [love_of_life.txt](https://github.com/HuntMark/my-katas/files/9090425/love_of_life.txt)
* [martin_eden.txt](https://github.com/HuntMark/my-katas/files/9090534/martin_eden.txt)

#### find, grep

1. Find "hamlet.txt" in `~/Downloads` directory.
1. Find all text files in `~/Downloads` directory.

<details>
<summary>Solution</summary>

`find ~/Downloads -name "hamlet.txt"`

`cd ~/Downloads`

`find -name "*.txt"`

</details>

1. Find "world" word in the "love_of_live.txt"
1. Count "wolf" word in the "love_of_live.txt"
1. Count "love" word in all text files of the directory
1. Count "death" word in all text files of the directory

<details>
<summary>Solution</summary>

`grep "world" jack_london/love_of_live.txt`

`grep -c "wolf" jack_london/love_of_live.txt`

`grep -r -c "love" jack_london/`

`grep -r -c "death" jack_london/`
</details>

1. Download "hamlet.txt" by `wget`
1. Pack with `tar+gzip`
1. Unpack with `gunzip`
1. Write lines with "love" word to "love.txt" file by pipeline

<details>
<summary>Solution</summary>

`wget <link>/hamlet.txt`

`tar -zcvf hamlet.tar.gz hamlet.txt [--remove-files]`

`tar -zxvf hamlet.tar.gz [&& rm hamlet.tar.gz]`

`grep "love" hamlet.txt > love.txt`
</details>