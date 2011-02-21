##How do the various logging calls behave in common test suites while run by rebar?##

    io:format("io~n"),
    ct:print("ct~n"),
    error_logger:error_msg("error_logger~n"),
    test_server:format("test_server~n"),

Output for all of them is redirected to the logfile and only shown to the user if the test fails.

##How do the various logging calls behave in common test suites?##

Untested, but I believe io:format goes to the logfile, error_logger shows to user, and test_server:format depends on your current urgency setting as mentioned in the docs for that call. Not sure at all how this differs based on if the calls is in the suite module itself or part of the system under test.