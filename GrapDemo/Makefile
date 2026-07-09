CC = gcc
CFLAGS = -Wall -Wextra -std=c11 -Iinclude
SRCS = src/main.c src/adjacency_matrix.c src/adjacency_list.c
OBJS = $(SRCS:.c=.o)
TARGET = bin/GrapDemo

.PHONY: all clean test

all: $(TARGET)

$(TARGET): $(OBJS)
	@mkdir -p bin
	$(CC) $(CFLAGS) -o $@ $(OBJS)

%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

clean:
	rm -f $(OBJS) $(TARGET)
	rm -rf build

test:
	@echo "Running tests..."
	./$(TARGET)
