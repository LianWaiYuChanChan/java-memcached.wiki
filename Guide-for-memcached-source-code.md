## memcached.h/memached.c
Some critical call stacks:
* event_handler -> driver_machine -> try_read_command -> process_command.
* process_get_command -> item_get -> do_item_get -> assoc_find