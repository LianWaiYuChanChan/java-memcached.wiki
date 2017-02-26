* printf "set mykey 0 60 4\r\ndata\r\n" | netcat -t 127.0.0.1 8081
* printf "get mykey\r\n" | netcat -t 127.0.0.1 8081