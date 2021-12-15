> [A parse tree](https://dev.to/oyagci/generating-a-parse-tree-from-a-shell-grammar-f1) is what represents the syntactic structure of our commands and will allow us to easily perform those commands typed by the user.
> So we want to be able to translate something like this:
> `ls | cat -e`
> Into a shell job that we will be able to execute as a whole command.

1. Input --> Tokens
2. follow the rules to generate the parse tree


![42Projects - Minishell (1)](https://user-images.githubusercontent.com/62228465/144329974-e18b0bf3-9e5b-499d-9012-35b49442e418.jpeg)
[Shell syntax](https://pubs.opengroup.org/onlinepubs/009695399/utilities/xcu_chap02.html)