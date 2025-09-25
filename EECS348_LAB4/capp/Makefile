# This is a comment line
CC = gcc
# CFLAGS will be the options passed to the compiler.
CFLAGS = -Wall

# Default target
all: main

# Build main executable (linking main.o and isOdd.o)
main: main.o isOdd.o
	$(CC) main.o isOdd.o -o main

# Compile main.c to main.o
main.o: main.c isOdd.h
	$(CC) $(CFLAGS) -c main.c

# Compile isOdd.c to isOdd.o
isOdd.o: isOdd.c isOdd.h
	$(CC) $(CFLAGS) -c isOdd.c

# Clean up object files and executables
clean:
	rm -f *.o main
