TARGET=fltest_watchdog

OBJS=watchdog.o

CFLAGS+=-c -Wall -g

$(TARGET):$(OBJS)
	$(CC) $^ -o $@ 

%.o:%.c
	$(CC) $^ $(CFLAGS) -o $@

clean:
	$(RM) *.o $(TARGET) -r

install:
	cp $(TARGET) $(TOPDIR)/$(OK_LINUX_ROOTFS)/rootfs/usr/bin/
