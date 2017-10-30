### Find more tips [here.](https://github.com/learnbyexample)
### Matching any alphabet, number, hexadecimal number etc becomes cumbersome if every character has to be individually specified
### So, there's a shortcut, using - to construct a range (has to be specified in ascending order)

** Note that behavior of range will depend on locale settings
* See [ASCII](https://ascii.cl/) codes table for reference
* [ArchWiki](https://wiki.archlinux.org/index.php/locale) - locale
* Linux: [Define Local and Language Settings](https://www.shellhacks.com/linux-define-locale-language-settings/)


>$ # filter lines made up entirely of digits, at least one

>$ printf 'cat5\nfoo\n123\n42\n' | sed -nE '/^[0-9]+$/p'

>123

>42


>$ # filter lines made up entirely of lower case alphabets, at least one

>$ printf 'cat5\nfoo\n123\n42\n' | sed -nE '/^[a-z]+$/p'

>foo


>$ # filter lines made up entirely of lower case alphabets and digits, at least one

>$ printf 'cat5\nfoo\n123\n42\n' | sed -nE '/^[a-z0-9]+$/p'

>cat5

>foo

>123

>42