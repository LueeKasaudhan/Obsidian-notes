###### CC = compiler_name

`CC = gcc`

###### CFLAGS = flags_to_pass_to_compiler

`CFLAGS = $(pkg-config --cflags gtk+-3.0)`

these flags are passed to the compiler to tell it, how to compile my C code, we can also add -Wall, -Werror, -I (include files), -D (defined macros files) etc.

-I --> Include Paths
	- tell compiler where to find header files
	- e.g. we write `#include <gtk/gtk.h>` --> without adding the 
	  -I/usr/include/gtk-3.0/ --> the compiler woudn't know where to find the gtk header file.

-D --> Defines --> macros for preprocessor
	-  more on this later --> learn as we go

-O --> Optimization flags
	- how much compiler should optimize the code
		- 02 --> optimization for speed
		- 0s --> optimization for size
		- 00 --> disable optimization

-W --> warning control
	- Wall --> enables most warnings
	- Werror --> turns warnings as errors

Other flags -->
	-ggdb3
	-no-pie etc...

###### LIBS (-L & -l)

**-l** --> link library or which library to link
**-L** --> path of the library / where does the library to be linked exist

```
❯ pkg-config --libs gtk+-3.0
-lgtk-3 -lgdk-3 -lz -lpangocairo-1.0 -lcairo-gobject -lgdk_pixbuf-2.0 -latk-1.0 -lpango-1.0 -lcairo -lharfbuzz -lgio-2.0 -lgobject-2.0 -lglib-2.0
```

##### Makefile targets

```
target: dependencies
	command
```

target --> name of what you wanna build
dependencies --> files or the other targets which need to be build.
commamd --> command to build --> can be left empty if nothing needed to be build

```
clean:
        rm -f dwm ${OBJ} dwm-${VERSION}.tar.gz
```

the targets are the flags used with the make to tell the build system that which part to build, and when we do :-
make clean
it runs the `clean` target and the commands under it

```
install: all
        mkdir -p ${DESTDIR}${PREFIX}/bin
        cp -f dwm ${DESTDIR}${PREFIX}/bin
        chmod 755 ${DESTDIR}${PREFIX}/bin/dwm
        mkdir -p ${DESTDIR}${MANPREFIX}/man1
        sed "s/VERSION/${VERSION}/g" < dwm.1 > ${DESTDIR}${MANPREFIX}/man1/dwm.1
        chmod 644 ${DESTDIR}${MANPREFIX}/man1/dwm.1

all: dwm

dwm: ${OBJ}
        ${CC} -o $@ ${OBJ} ${LDFLAGS}

${OBJ}: config.h config.mk


```

here in the :-
make install
the `install` target depends upon the `all` target so the make will first run the all target, and the commands under the all target and recursively run it until all of the command are executed. Here it goes like this :-
`install --> all --> dwm --> $(OBJ) --> config.h--> dwm --> all --> install`

```
uninstall:
        rm -f ${DESTDIR}${PREFIX}/bin/dwm\
                ${DESTDIR}${MANPREFIX}/man1/dwm.1
```

Similar is the case with :-
`make uninstall`

**Note :-**
`all : dwm`
flag is given to the make like install, uninstall, dwm, etc..
then the make build system will run the all target, and recursively targets under those by default, until all of the commands are finished.


###### .PHONEY targets

when your target doesn't create actual files
e.g. install, clean, all, e.g.
put these in the `.PHONEY` section

`.PHONEY: all clean install uninstall`

###### pattern rules

```
.c.o:
        ${CC} -c ${CFLAGS} $<
```

**suffix rule** --> this one is the old style syntax used in the very old make versions.

```
%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@
```

**pattern rule** --> this one is the new style syntax used right now. More clear
		select all of the 

