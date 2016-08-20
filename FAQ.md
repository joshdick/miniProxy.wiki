## I have the error "Call to undefined function mb_detect_encoding()"

You need to install the mbstring library:
`apt install php-mbstring` or `apt install php7.0-mbstring`

Then restart apache: `service apache2 restart`