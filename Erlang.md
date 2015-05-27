# Stop a `heart`-restarted node

1. Start a second node and connect to the first node: https://www.ejabberd.im/interconnect-erl-nodes
2. Kill the first node: `init:stop().`

##### How do the various logging calls behave in common test suites while run by rebar? #####

    io:format("io~n"),
    ct:print("ct~n"),
    error_logger:error_msg("error_logger~n"),
    test_server:format("test_server~n"),

Output for ct, error_logger, and test_server is redirected to the logfile and only shown to the user if the test fails. I think. Output for io:format, I have no idea. Sometimes it shows up sometimes not. WTF?

##### How do the various logging calls behave in common test suites? #####

Untested, but I believe io:format goes to the logfile, error_logger shows to user, and test_server:format depends on your current urgency setting as mentioned in the docs for that call. Not sure at all how this differs based on if the calls is in the suite module itself or part of the system under test.

##### How do you prevent data structures from being truncated in io:format calls? #####

    rp(term()) 

[[http://stackoverflow.com/questions/5415221/erlang-show-all-registered-process]]

##### How do you use rebar to releases and hot code upgrades? #####

[[http://www.metabrew.com/article/erlang-rebar-tutorial-generating-releases-upgrades]]

##### How can you parse query strings with multibyte utf8 characters? #####

[[https://github.com/mochi/mochiweb/issues/33]]

##### How can I manage log output across a distributed cluster? #####

[[http://www.stackoverflow.com/questions/4939263/controlling-log-output]]

##### How can I fold data with a list comprehension? #####

[[http://erlanganswers.com/web/mcedemo/VersionedVariables.html#folding]]