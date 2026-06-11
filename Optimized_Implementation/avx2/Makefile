# This Makefile compiles the implementation in this directory.
.POSIX:

# Speed build (default). Notes:
#  - 'gcc' instead of 'c99': the strict-ISO c99 driver disables floating
#    point contraction (-ffp-contract=off), which blocks FMA generation
#    in the FFT code and costs ~35% on signing.
#  - '-march=native' lets the compiler use AVX2/FMA in plain C code, not
#    just in the intrinsics paths. Use -march=x86-64-v3 for distributable
#    binaries that should run on any AVX2-capable CPU.
#  - '-DHAWK_FMA=1' enables the FMA intrinsics path (see README caveat on
#    test-vector reproducibility).
# For a size-optimized build, run:  make CFLAGS_OPT="-Os" HAWK_FMA=
CC = gcc
CFLAGS_OPT = -O3 -march=native -DHAWK_FMA=1
CFLAGS = -Wall -Wextra -Wshadow -Wundef $(CFLAGS_OPT) -fdiagnostics-color=always
CXXFLAGS = --std=c++17 $(CFLAGS)
LIBS = -lm -lpthread

OBJ = build/hawk_kgen.o build/hawk_sign.o build/hawk_vrfy.o build/ng_fxp.o build/ng_hawk.o build/ng_mp31.o build/ng_ntru.o build/ng_poly.o build/ng_zint31.o build/sha3.o
PROGS = \
	bin/test_self bin/speed \
	bin/sig_size bin/skpk_size bin/nearest_plane

HEAD = hawk.h hawk_inner.h hawk_config.h sha3.h
NG_HEAD = ng_config.h ng_inner.h sha3.h

all: build bin $(PROGS)

build:
	-mkdir -p build
bin:
	-mkdir -p bin

clean:
	-rm -f $(OBJ) $(PROGS)

# Binaries:

# C
bin/test_self: tests/test_self.c $(OBJ)
	$(CC) $(CFLAGS) -o bin/test_self tests/test_self.c $(OBJ)
bin/speed: tests/speed.c $(OBJ)
	$(CC) $(CFLAGS) -o bin/speed tests/speed.c $(OBJ)

# C++
bin/sig_size: tests/sig_size.cpp $(OBJ)
	$(CXX) $(CXXFLAGS) -o bin/sig_size tests/sig_size.cpp $(filter-out build/hawk_sign.o,$(OBJ)) $(LIBS)
bin/skpk_size: tests/skpk_size.cpp $(OBJ)
	$(CXX) $(CXXFLAGS) -o bin/skpk_size tests/skpk_size.cpp $(filter-out build/hawk_kgen.o,$(OBJ)) $(LIBS)
bin/nearest_plane: tests/nearest_plane.cpp $(OBJ)
	$(CXX) $(CXXFLAGS) -o bin/nearest_plane tests/nearest_plane.cpp $(filter-out build/hawk_kgen.o,$(OBJ)) $(LIBS)

# Object files:
build/hawk_kgen.o: hawk_kgen.c $(HEAD)
	$(CC) $(CFLAGS) -c -o build/hawk_kgen.o hawk_kgen.c
build/hawk_sign.o: hawk_sign.c $(HEAD) modq.h
	$(CC) $(CFLAGS) -c -o build/hawk_sign.o hawk_sign.c
build/hawk_vrfy.o: hawk_vrfy.c $(HEAD)
	$(CC) $(CFLAGS) -c -o build/hawk_vrfy.o hawk_vrfy.c
build/ng_fxp.o: ng_fxp.c $(NG_HEAD)
	$(CC) $(CFLAGS) -c -o build/ng_fxp.o ng_fxp.c
build/ng_hawk.o: ng_hawk.c $(NG_HEAD)
	$(CC) $(CFLAGS) -c -o build/ng_hawk.o ng_hawk.c
build/ng_mp31.o: ng_mp31.c $(NG_HEAD)
	$(CC) $(CFLAGS) -c -o build/ng_mp31.o ng_mp31.c
build/ng_ntru.o: ng_ntru.c $(NG_HEAD)
	$(CC) $(CFLAGS) -c -o build/ng_ntru.o ng_ntru.c
build/ng_poly.o: ng_poly.c $(NG_HEAD)
	$(CC) $(CFLAGS) -c -o build/ng_poly.o ng_poly.c
build/ng_zint31.o: ng_zint31.c $(NG_HEAD)
	$(CC) $(CFLAGS) -c -o build/ng_zint31.o ng_zint31.c
build/sha3.o: sha3.c $(NG_HEAD)
	$(CC) $(CFLAGS) -c -o build/sha3.o sha3.c
