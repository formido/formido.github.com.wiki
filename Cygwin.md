* **/.ec2/bin/ec2-describe-instances: line 10: /Documents: No such file or directory (or something similar)**

Spaces are not allowed in `EC2_HOME` no matter how you quote it. Just give up.

* **/WINDOWS/system32/bin/java: No such file or directory**

The `ec2-cmd` bash script is where all the java invocations are sent off from. It's short, and it's clear from the embedded comments that these tools were intended to work with cygwin. Unfortunately, there's a bug. You set your `JAVA_HOME` in your shell's startup script, say `.bash_login`, but then in `ec2-cmd` it appends `/bin/java` to find the executable. If your java is the native windows java at, say, `/Windows/system32/java`, then home is `/Windows/system32` and this becomes `/Windows/system32/bin/java` and that's a failure. So, edit the script at line 61 to take out `bin`.

* **File not found: 'pk-PRIVATEKEY.pem'**

Make sure your `EC2_CERT` and `EC2_PRIVATE_KEY` are set to absolute paths and there are no spaces in the them.