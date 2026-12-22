# (c)2018 ogi-it, Ognian Tschakalov

#VERSION = 0.01

# CC, CFLAGS, CPPFLAGS, LDFLAGS and LDLIBS may be set by the user, e.g. by
# distributions. Set STATIC to an empty value to build a dynamically linked
# executable.
CFLAGS  ?= -Wall -g
STATIC  ?= -static

override CPPFLAGS += -D_REENTRANT -DVERSION="\"$(VERSION_STRING)\"" -I.
override CFLAGS   += -ffunction-sections
override LDFLAGS  += -Wl,--gc-sections $(STATIC)
override LDLIBS   += -lm

OBJ = sdmon.o json.o json-builder.o
BIN = sdmon

$(BIN): $(OBJ)
	$(CC) $(CFLAGS) $(LDFLAGS) -o $(BIN) $(OBJ) $(LDLIBS)

%.o: %.c
	$(CC) $(CPPFLAGS) $(CFLAGS) -c $<

.PHONY: clean
clean:
	rm -rf $(BIN) $(OBJ)
