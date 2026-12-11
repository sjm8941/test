TARGET = fltest_uarttest
OBJS = fltest_uarttest.o

CFLAGS += -c -Wall -g
LDFLAGS += -lpthread -lrt

all: $(TARGET)

$(TARGET): $(OBJS)
	$(CC) $^ $(LDFLAGS) -o $@  

%.o: %.c                  
	$(CC) $< $(CFLAGS) -o $@

.PHONY: all clean install

clean:
	$(RM) *.o $(TARGET)

install:
	cp $(TARGET) $(TOPDIR)/$(OK_LINUX_ROOTFS)/rootfs/usr/bin/
