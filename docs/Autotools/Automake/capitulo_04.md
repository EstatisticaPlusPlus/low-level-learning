---
title: "4. Bibliotecas"
---

# 4. Bibliotecas

Nos capítulos anteriores, todo o código ia parar direto
dentro do executável. Neste capítulo vamos separar as
funções trigonométricas numa biblioteca estática,
`libtrig.a`, e deixar o programa que a consome `trig-demo`,
num diretório separado.

# 4.1. Estrutura

A estrutura que trabalharemos seguirá bem similar a do
capítulo anterior:

```
$ tree
.
├── configure.ac
├── demo
│   ├── main.c
│   └── Makefile.am
├── include
│   └── trig.h
├── m4
├── Makefile.am
└── src
    ├── approximations.c
    ├── approximations.h
    ├── cos_approx.c
    ├── cos_system.c
    ├── Makefile.am
    ├── sin_approx.c
    └── sin_system.c

5 directories, 12 files
```

O diretório `m4/` está vazio. Ele existe para evitar
possíveis erros durante a execução das ferramentas.

# 4.2. Arquivos

## 4.2.1. configure.ac

```
$ cat configure.ac
AC_INIT([libtrig], [0.1])

AC_CONFIG_SRCDIR([src/sin_system.c])
AC_CONFIG_MACRO_DIRS([m4])
AM_INIT_AUTOMAKE([foreign])

AC_PROG_CC
AC_PROG_AR
AC_PROG_RANLIB

AC_SEARCH_LIBS([sin], [m])
AC_SEARCH_LIBS([cos], [m])

AC_CHECK_FUNCS([sin cos])

AM_CONDITIONAL([HAVE_SIN], [test "x$ac_cv_func_sin" = "xyes"])
AM_CONDITIONAL([HAVE_COS], [test "x$ac_cv_func_cos" = "xyes"])

AC_CONFIG_HEADERS([config.h])
AC_CONFIG_FILES([
                 Makefile
                 src/Makefile
                 demo/Makefile
                 ])

AC_OUTPUT
```

A estrutura do `configure.ac` também se mantem próxima ao
que vimos anteriormente, com algumas mudanças:


- `AC_CONFIG_MACRO_DIRS([m4])`: diz ao `aclocal` onde procurar
  macros `.m4` customizadas. 
- `AC_PROG_AR`: descobre o utilitário `ar`, usado para empacotar
  os arquivos objeto em `.a`.
- `AC_PROG_RANLIB`: descobre o `ranlib`, usado para gerar o
  índice de símbolos da biblioteca. O Automake exige essa macro
  quando há um `_LIBRARIES` no projeto.
- `AC_CONFIG_FILES` agora lista três arquivos: o `Makefile`
  raiz, `src/Makefile` e `demo/Makefile`


## 4.2.2. Makefile.am

```
$ cat Makefile.am
AUTOMAKE_OPTIONS = subdir-objects
SUBDIRS = src demo

trigincludedir = $(includedir)/trig
triginclude_HEADERS = include/trig.h
```

- `SUBDIRS = src demo`: agora há dois subdiretórios. A
  ordem importa: `src` precisa ser compilado antes de `demo`,
  já que o demo linka contra `libtrig.a`. O `make` respeita
  a ordem listada.
- `trigincludedir = $(includedir)/trig`: define uma variável
  de diretório de instalação nova. O prefixo `trig` casa
  com o prefixo `triginclude` da linha seguinte. O valor é
  `$(includedir)/trig`, ou seja, `/usr/local/include/trig`
  por padrão.
- `triginclude_HEADERS = include/trig.h`: instala
  `include/trig.h` no diretório `trigincludedir`. O resultado
  é `$(includedir)/trig/trig.h`.

Essa é a parte instalável do projeto. `make install` põe a
biblioteca em `$(libdir)`, via `lib_LIBRARIES`, e o header
em `$(includedir)/trig/`.

## 4.2.3. src/Makefile.am

```
$ cat src/Makefile.am
lib_LIBRARIES = libtrig.a

libtrig_a_SOURCES = trig_internal.h


if HAVE_SIN
libtrig_a_SOURCES  += sin_system.c
else
libtrig_a_SOURCES  += sin_approx.c
endif

if HAVE_COS
libtrig_a_SOURCES  += cos_system.c
else
libtrig_a_SOURCES  += cos_approx.c
endif

AM_CPPFLAGS = -I$(top_srcdir)/include
```

Aqui está a mudança do capítulo:

- `lib_LIBRARIES = libtrig.a`: declara uma biblioteca
  estática chamada `libtrig.a`, instalada em `$(libdir)`. O
  prefixo `lib` segue a mesma lógica do `bin` visto antes: é
  o diretório de instalação.
- `libtrig_a_SOURCES`: o nome da variável, deriva do nome
  da biblioteca trocando `.` por `_`. Como a biblioteca se
  chama `libtrig.a`, a variável é `libtrig_a_SOURCES`.
- `if HAVE_SIN … else … endif` e o mesmo para `HAVE_COS`:
  iguais ao capítulo anterior, agora aplicados a uma
  biblioteca em vez de a um programa. As condicionais
  escolhem qual implementação entra em `libtrig.a`.
- `AM_CPPFLAGS = -I$(top_srcdir)/include`: acrescenta o
  diretório `include/` do projeto ao caminho de busca por
  headers, para que os `.c` possam `#include "trig.h"`.
  `$(top_srcdir)` é o diretório raiz do projeto. O prefixo
  `AM_` significa “vale para todos os alvos deste
  `Makefile`”; o equivalente por alvo seria
  `libtrig_a_CPPFLAGS`.

## 4.2.4. demo/Makefile.am

Agora, o `Makefile` que servirá para compilar o programa
que consumirá a biblioteca criada.

```
$ cat demo/Makefile.am
bin_PROGRAMS = trig-demo

trig_demo_SOURCES = main.c
trig_demo_LDADD = $(top_builddir)/src/libtrig.a
trig_demo_CPPFLAGS = -I$(top_srcdir)/include
```

- `bin_PROGRAMS = trig-demo`: o nome do programa é
  `trig-demo`, com hífen.
- `trig_demo_SOURCES = main.c`: só o `main.c`, as funções
  trig vêm da biblioteca.
- `trig_demo_LDADD = $(top_builddir)/src/libtrig.a`: linka
  contra `libtrig.a`. `$(top_builddir)` é o diretório de
  build do projeto (onde o `configure` foi executado).
- `trig_demo_CPPFLAGS = -I$(top_srcdir)/include`: mesmo papel
  do `AM_CPPFLAGS` do `src/`, para que `main.c` ache
  `trig.h`. Aqui usamos a versão por alvo porque `demo`
  só tem um alvo.

## 4.2.5. include/trig.h

```
$ cat include/trig.h
#ifndef TRIG_H
#define TRIG_H

#ifdef __cplusplus
extern "C" {
#endif

double trig_sin(double t);
double trig_cos(double t);

const char *trig_sin_impl();
const char *trig_cos_impl();

#ifdef __cplusplus
}
#endif

#endif // !TRIG_H
```

O header público. Os blocos `extern "C"` fazem a interface
ser consumível por código C++ sem *name mangling*. De resto,
a implementação é exatamente igual a anterior.

## 4.2.6. demo/main.c

```
$ cat demo/main.c
#include "trig.h"
#include <stdio.h>

int main(int argc, char *argv[]) {
    double angles[] = {0, 3.14159 / 4, 3.14159 / 2, 3.14159};

    printf("Using %s\n", trig_sin_impl());
    printf("Using %s\n", trig_cos_impl());

    for (int i = 0; i < sizeof(angles) / sizeof(*angles); i++) {
        printf("sin(%f) = %f\t", angles[i], trig_sin(angles[i]));
        printf("cos(%f) = %f\n", angles[i], trig_cos(angles[i]));
    }

    return 0;
}
```

A mesma lógica do capítulo anterior, mas agora chamando
`trig_*` e sem `config.h`. O programa não precisa saber se
a biblioteca foi construída com `HAVE_SIN`/`HAVE_COS`, só a
biblioteca se importa com isso.

## 4.2.7. src/sin_system.c, cos_system.c, sin_approx.c, cos_approx.c

```
$ cat src/sin_system.c
#include "trig.h"
#include <math.h>

const char *trig_sin_impl() { return "system sin"; }
double trig_sin(double t) { return sin(t); }
```

```
$ cat src/cos_system.c
#include <math.h>

#include "trig.h"

const char *trig_cos_impl() { return "system cos"; }
double trig_cos(double t) { return cos(t); }
```

```
$ cat src/sin_approx.c
#include "trig.h"

const char *trig_sin_impl() { return "approximation sin"; }
double trig_sin(double t) { return t - ((t * t * t) / 6); }
```

```
$ cat src/cos_approx.c
#include "trig.h"

const char *trig_cos_impl() { return "approximation cos"; }
double trig_cos(double t) { return 1 - ((t * t) / 2); }
```

Em geral, as funções estão iguais a do capítulo anterior,
diferença é o prefixo `trig_sin` em vez de `sin_func`,
`trig_sin_impl` em vez de `sin_impl_name`. As condicionais
do `src/Makefile.am` decidem quais entram em `libtrig.a`.

# 4.3. Compilação

O fluxo é o mesmo: `autoreconf -fi`, `./configure`, `make`.

```
$ autoreconf -fi
configure.ac:7: installing './compile'
configure.ac:5: installing './install-sh'
configure.ac:5: installing './missing'
demo/Makefile.am: installing './depcomp'
$ ./configure
checking for a BSD-compatible install... /usr/bin/install -c
checking whether sleep supports fractional seconds... yes
checking filesystem timestamp resolution... 0.01
checking whether build environment is sane... yes
checking for a race-free mkdir -p... /usr/bin/mkdir -p
checking for gawk... gawk
checking whether make sets $(MAKE)... yes
checking whether make supports nested variables... yes
checking xargs -n works... yes
checking whether UID '1000' is supported by ustar format... yes
checking whether GID '1000' is supported by ustar format... yes
checking how to create a ustar tar archive... gnutar
checking for gcc... gcc
checking whether the C compiler works... yes
checking for C compiler default output file name... a.out
checking for suffix of executables...
checking whether we are cross compiling... no
checking for suffix of object files... o
checking whether the compiler supports GNU C... yes
checking whether gcc accepts -g... yes
checking for gcc option to enable C23 features... none needed
checking whether gcc understands -c and -o together... yes
checking whether make supports the include directive... yes (GNU style)
checking dependency style of gcc... gcc3
checking for ar... ar
checking for ranlib... ranlib
checking for library containing sin... -lm
checking for library containing cos... none required
checking for sin... yes
checking for cos... yes
checking that generated files are newer than configure... done
configure: creating ./config.status
config.status: creating Makefile
config.status: creating src/Makefile
config.status: creating demo/Makefile
config.status: creating config.h
config.status: executing depfiles commands
$ make
make  all-recursive
make[1]: Entering directory '/home/kdu/sync-dir/pdfs/ufrj/extensao/epp/autotools/automake/04 - Libraries'
Making all in src
make[2]: Entering directory '/home/kdu/sync-dir/pdfs/ufrj/extensao/epp/autotools/automake/04 - Libraries/src'
gcc -DHAVE_CONFIG_H -I. -I..  -I../include   -g -O2 -MT sin_system.o -MD -MP -MF .deps/sin_system.Tpo -c -o sin_system.o sin_system.c
mv -f .deps/sin_system.Tpo .deps/sin_system.Po
gcc -DHAVE_CONFIG_H -I. -I..  -I../include   -g -O2 -MT cos_system.o -MD -MP -MF .deps/cos_system.Tpo -c -o cos_system.o cos_system.c
mv -f .deps/cos_system.Tpo .deps/cos_system.Po
rm -f libtrig.a
ar cr libtrig.a sin_system.o  cos_system.o
ranlib libtrig.a
make[2]: Leaving directory '/home/kdu/sync-dir/pdfs/ufrj/extensao/epp/autotools/automake/04 - Libraries/src'
Making all in demo
make[2]: Entering directory '/home/kdu/sync-dir/pdfs/ufrj/extensao/epp/autotools/automake/04 - Libraries/demo'
gcc -DHAVE_CONFIG_H -I. -I..  -I../include   -g -O2 -MT trig_demo-main.o -MD -MP -MF .deps/trig_demo-main.Tpo -c -o trig_demo-main.o `test -f 'main.c' || echo './'`main.c
mv -f .deps/trig_demo-main.Tpo .deps/trig_demo-main.Po
gcc  -g -O2   -o trig-demo trig_demo-main.o ../src/libtrig.a -lm
make[2]: Leaving directory '/home/kdu/sync-dir/pdfs/ufrj/extensao/epp/autotools/automake/04 - Libraries/demo'
make[2]: Entering directory '/home/kdu/sync-dir/pdfs/ufrj/extensao/epp/autotools/automake/04 - Libraries'
make[2]: Leaving directory '/home/kdu/sync-dir/pdfs/ufrj/extensao/epp/autotools/automake/04 - Libraries'
make[1]: Leaving directory '/home/kdu/sync-dir/pdfs/ufrj/extensao/epp/autotools/automake/04 - Libraries'
```

O `make` agora passa por dois subdiretórios, na ordem de
`SUBDIRS`.

Executando:

```
$ ./demo/trig-demo
Using system sin
Using system cos
sin(0.000000) = 0.000000	cos(0.000000) = 1.000000
sin(0.785397) = 0.707106	cos(0.785397) = 0.707107
sin(1.570795) = 1.000000	cos(1.570795) = 0.000001
sin(3.141590) = 0.000003	cos(3.141590) = -1.000000
```

# 4.4. Instalação

Com `make install`, tipicamente `sudo make install`, o
projeto instala:

- `libtrig.a` em `$(libdir)` — via `lib_LIBRARIES`
- `trig-demo` em `$(bindir)` — via `bin_PROGRAMS`
- `trig.h` em `$(includedir)/trig/` — via `trigincludedir` +
  `triginclude_HEADERS`

Outros programas no sistema podem então fazer:

```c
#include <trig/trig.h>
```
e linkar com `-ltrig`.

Para desinstalar, `make uninstall`.

Caso queira testar a instalação sem poluir o seu sistema,
basta acrescentar `--prefix=` na execução do `./configure`.

# 4.5. Testando o outro caminho

Como no capítulo anterior, dá para forçar o ramo das
aproximações passando variáveis de cache ao `configure`:

```
$ make distclean
$ ./configure ac_cv_func_sin=no ac_cv_func_cos=no
$ make
$ ./demo/trig-demo
Using approximation sin
Using approximation cos
sin(0.000000) = 0.000000	cos(0.000000) = 1.000000
sin(0.785397) = 0.704652	cos(0.785397) = 0.691575
sin(1.570795) = 0.924833	cos(1.570795) = -0.233698
sin(3.141590) = -2.026110	cos(3.141590) = -3.934794
```

Agora `libtrig.a` contém `sin_approx.o` e `cos_approx.o` em
vez das versões de sistema, e o `trig-demo` reflete isso.

