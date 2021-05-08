1) NULL 指针

    delete NULL 指针会发生什么？ 啥也不会发生，delete会兼容NULL

    NULL->XXX 会发生什么？   直接coredump掉

2) NULL ， nullptr ， 0 的区别