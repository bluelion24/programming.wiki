'r' is a raw string which invalidates all python special characters such as \t \n
re.search(pattern, string, flags) searches anywhere for the FIRST match
re.match(pattern, string, flags) searches the beginning
bool(re.match(pattern, string, flags)) returns a boolean
re.search().start()
re.search().end()
