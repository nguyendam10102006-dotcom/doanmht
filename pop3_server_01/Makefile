# Bien dich: make
CXX      ?= g++
CXXFLAGS ?= -std=c++17 -O2 -pthread
LDLIBS   =
ifeq ($(OS),Windows_NT)
LDLIBS  += -lws2_32
CXXFLAGS += -DWIN32_LEAN_AND_MEAN -DNOMINMAX
endif
SRCS     = $(wildcard *.cpp)
OBJS     = $(SRCS:.cpp=.o)

pop3server: $(OBJS)
	$(CXX) $(CXXFLAGS) -o $@ $(OBJS) $(LDLIBS)

%.o: %.cpp
	$(CXX) $(CXXFLAGS) -c $< -o $@

clean:
	rm -f $(OBJS) pop3server pop3server.exe

.PHONY: clean
