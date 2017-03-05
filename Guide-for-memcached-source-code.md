## memcached.h/memached.c
Some critical call stacks:
* event_handler -> driver_machine -> try_read_command -> process_command.