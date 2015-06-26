Source code example, interspersed with comment, using some features of the library:

    
    #include <td.h>
    #include <fcntl.h>
    #include <stdio.h>

    int main
      (int argc, char* argv[])
    {
      td_t td;
      td_open(&td, "/tmp/foo", TDFLG_CHECKSUM|TDFLG_DUPLKEYS|TDFLG_EXTEND, O_RDWR|O_CREAT|O_TRUNC, 0644);
    

This opens the dbm file on disk, much like any dbm does; this file now contains the necessary administration data to receive data. Now let's insert a key/value pair:

    
      {
        tdt_t key = { "foo", 3 }, value = { "bar", 3 };
        td_put(&td, &key, &value, 0);
      }
    

Is the simplest form. Mind you that no return values have been checked so far (for clarity's sake, but don't you forget to do that!). We can get and delete that value:

    
      { // getting
        char buf[ 32 ];
        tdt_t key = { "foo", 3 }, value = { buf, 32 };
        if (td_get(&td, &key, &value, 0) == 0) {
          fprintf(stderr, "Found value for 'foo' and it is: '%-.*s'\n", value.size, value.data);
        }
      }
      { // deleting
        tdt_t key = { "foo", 3 };
        td_del(&td, &key, 0, 0);
      }
    