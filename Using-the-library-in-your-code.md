Source code example, interspersed with comment, using some features of the library:

    #include <td.h>
    #include <fcntl.h>

    int main
      (int argc, char* argv[])
    {
      td_t td;
      td_init_fd(&td, "/tmp/foo", TDFLG_CHECKSUM|TDFLG_DUPLKEYS|TDFLG_EXTEND, O_RDWR|O_CREAT|O_TRUNC, 0644);

This opens the dbm file on disk, much like any dbm does.