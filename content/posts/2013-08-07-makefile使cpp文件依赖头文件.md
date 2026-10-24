---
title: makefile使cpp文件依赖头文件
author: kamus
date: 2013-08-07T12:00:10+00:00
wpid: 974
categories:
  - Tech Articles
  - Unix / Linux
tags:
  - make
  - makefile

---
读代码时发现目前工程中的makefile文件中有一个问题或bug，.即cpp文件没有和该.cpp文件include的头文件建立依赖性。这个危害是，当头文件被修改后，受影响的.cpp文件对应的.o文件不会被重新创建。

&nbsp;

而目前的代码中大量使用C++模板，模板的实现全部写在.h文件中.

我做了个实验，修改了单件模板的实现文件 SingletonHolder.h。虽然这个修改影响了大量include了SingletonHolder.h的.cpp文件，但它们对应的.o全被没有被重新编译。

&nbsp;

解决方法是用g++编译器提供的 -MM 选项。这个选项会让g++在把.cpp依赖的头文件(除系统头文件)全部列出来。具体的使用方法可以查阅手册。思路是，把cpp文件和头文件的依赖性写入到.d文件，在主makefile文件中include所有的.d文件。

&nbsp;

以tcpd工程为列，修改后的makefile如下(亦见附件)，该makefile可以检查到.cpp依赖的头文件被修改，使得重新生成目标文件。

&nbsp;

&nbsp;

include ./makefile.def

SRCS = $(wildcard *.cpp)

OBJS = $(patsubst %.cpp,%.o,$(SRCS))

\# 每个.cpp都对应一个.d文件，.d文件由g++ -MM生成，列出了.cpp依赖的头文件.

DEPENDENCIES = $(subst .cpp,.d,$(SRCS))

TARGET = tcpd

OK = [\\e[1m\\e[32m][1] OK [\\e[m][2]

FAILURE = [\\e[1m\\e[31m][3] FAILURE [\\e[m][2]

all:$(TARGET)

&nbsp;

\# 使包含.d文件，.d文件指定了.o文件依赖哪些头文件。

\# 如果不是make clean 就include所有的.d文件。

ifneq "$(MAKECMDGOALS)" "clean"

&nbsp; -include $(DEPENDENCIES)

endif

&nbsp;

\# 此函数生成.d文件，参考g++的 -MM -MF -MT选项

#$(call make-depend,source-file,object-file,depend-file)

define make-depend

&nbsp; g++ -MM -MF $3 -MT $2 $(CXXFLAGS) $(CPPFLAGS) $(TARGET_ARCH) $1

endef

&nbsp;

&nbsp;

$(TARGET):$(OBJS)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; @echo -ne Linking $(TARGET) &#8230;

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; @$(CXX) $(C_FLAGS)&nbsp; $(INC) -fPIC -o $@ $^ $(LIB) && echo&nbsp; -e $(OK) || echo -e $(FAILURE)

&nbsp;

%.o:%.cpp

#如果.cpp文件被修改，就重新生成.d文件.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; $(call make-depend, $<,$@,$(subst .o,.d,$@))

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; @echo -ne Compiling $<&nbsp; &#8230;

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; @$(CXX) $(C_FLAGS)&nbsp; $(INC) -fPIC -c -o $@ $< && echo&nbsp; -e $(OK) || echo -e $(FAILURE)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

clean:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; @rm -f *.o

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; @rm -f ./$(TARGET)

&nbsp;

install:clean all

#&nbsp;&nbsp;&nbsp;&nbsp; strip $(TARGET)

&nbsp;

&nbsp;

&nbsp;

 [1]: file:///\\e[1m\e%5b32m
 [2]: file:///\\e[m
 [3]: file:///\\e[1m\e%5b31m