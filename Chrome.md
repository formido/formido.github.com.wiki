##### Enable all-time cross-origin, plus non-SSL and file:// urls #####

    open -a Google\ Chrome --args --disable-web-security \
        --allow-running-insecure-content \
        --allow-file-access-from-files
