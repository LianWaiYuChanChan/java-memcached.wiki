## memcached.h/memached.c
Some critical call stacks:
* event_handler -> driver_machine -> try_read_command -> process_command.
* process_get_command -> item_get -> do_item_get -> assoc_find

## 看懂memcached的必备知识
* pthread: https://hanbingyan.github.io/2016/03/07/pthread_on_linux/ 

## 官方资料
* https://github.com/memcached/memcached/wiki/UserInternals 关于内存的组织结构。
