##### Send PostgreSQL query #####

<kbd>C-c C-c</kbd> sends block.

<kbd>C-c C-b</kbd> sends buffer.

##### Connect PostgreSQL to inferior process #####

`M-x sql-set-sqli-buffer`

##### Get PostgreSQL syntax highlighting #####

`M-x sql-set-product`

##### Create a PostgreSQL inferior process #####

`M-x sql-postgres`

##### Indent region in python-mode #####

<kbd>C-c ></kbd> - Shift the region 4 spaces to the right

<kbd>C-c <</kbd> - Shift the region 4 spaces to the left

##### Shell command on region ######

Feeds region to command and replaces region with result. For example, selection some compacted JSON, then hit <kbd>C-u M-|</kbd> and it will be replaced by pretty-printed JSON.

##### Enable using non-SSL ajax from skewer-mode on SSL pages in Chrome #####

    open -a Google\ Chrome --args --disable-web-security \
        --allow-running-insecure-content \
        --allow-file-access-from-files

##### Rewrap comments #####

0. Case-by-case: <kbd>M-q</kbd> for `fill-paragraph`.

0. [Automatically everywhere: ](http://stackoverflow.com/questions/2214199/how-to-use-emacs-to-write-comments-with-proper-indentation-line-length-and-wra)

##### Iterate private SQL gist

0. <kbd>M-x sql-postgres</kbd> to open a new database session.
0. Open a `.sql` buffer.
0. <kbd>M-x sql-set-product</kbd> and type `postgres`.
0. <kbd>M-x sql-set-sqli-buffer</kbd> and choose the buffer name, possibly the default `*SQL*`.
0. Send commands with <kbd>sql-send-region</kbd> or <kbd>C-c C-r</kbd>.