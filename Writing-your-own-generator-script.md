Ninja is not supposed to be written by hand. And it is painful to write your `.ninja` files by hand. This is a tutorial on writing your own ninja generator. Of course it is recommended to use something like cmake or meson but, sometimes these options are too bloated, slow and/or big for your use case

Note that writing your own genrator script will mean a lot of portability issues.

From now on the script will be refered to as a `configure` script because such a script generally also generates `config.h`(or equivalent for other programming languages).

# General Idea
A simple `configure` script looks like this

1. Read and process options, environment variables etc.
2. Generate `config.h` or equivalent(we won't be talking about this)
3. Set environment variables(because ninja does not support environment variables).
4. Read a `<file>.ninja.in` and append it into the `<file>.ninja`
5. Generate the `build` statements that would be too painful to write by hand. eg. `build src/<file>.o: src/<file>.cpp` for all files inside src/
6. Repeat step 4 several times if you have multiple ninja files

# Explanation
## Processing environment variables
you might be wondering why you need to "process" environment variables. the reason is the user might not set the environment variables while running `configure`. And some values for the environment variables may break your code(your c code may not run on `tcc` for example).

## Setting environment variables
Ninja does not support the use of environment variables. So they have to be set by the configure script. Somewhat like this
``` ninja
cflags = <value of $CFLAGS>
cxx = <value of $CXX>
```
also, doing it in the `configure` script lets you "process" the environment variables as ninja is not turing complete(not a bug btw)

## Read a `<file>.ninja.in` and append it to `<file>.ninja`
The `.in` file should contain all the `rule` instructions, the `default` instruction and the `build` instructions that don't need to be genrated by `configure` such as `test`,`distribute`,`install`,`all` etc. The main reason is so that its easier to write. Its really painful to embed rules within you ninja configure script. For example, here is a very simple `build.ninja.in` for a hello world program
``` ninja
# rule for c++ compiler
rule cxx
 command = $cxx -c $in -o $out

# rule to run commands
rule run
 command = ./$in

# rule to link all the .o files
rule link
 command = $cxx $in -o $out

# set some build rules
build test: run hello

build all: phony test # we may have multiple things for all

default all
```

# Writing a `configure` script
TODO: add an example for python
## Shell
A shell script is the most straightforward way of writing a configure script. It does have portability issues tho. So if you use a configure script in POSIX shell, It may not work on windows. And a window batch script may not run on a POSIX system.

### Read and process options, environment variables etc
You can process options in shell using `getopt` or `getopts`. And the processing of environment variables is also quite straightforward.

### Working with environment variables
This is almost trivial in shell scripts
``` bash
echo "# environment variables" >> build.ninja
echo "cxx = $CXX" >> build.ninja
```

### append `<file>.ninja.in` to `<file>.ninja`
Also somewhat simple in bash.
``` bash
for f in build.ninja src/build.ninja
do
  cat "$f.in" >> $f
done
```
But some shells do not lets you use variables for stream redirection so you need to manually specify for each file if you want your shell script to be more portable
``` bash
cat build.ninja.in >> build.ninja
cat src/build.ninja.in >> src/build.ninja
```

### Generate `build` statements that would be too painful to write by hand
Here is an example.  

for all c++ files write a `build` statement like this: `build <file.o>: cxx <file>.cpp
``` bash
# loop through sources to generate build rules
sources="$(find -regex .\*.cpp\$)"
for f in $sources
do
	obj=$(echo $f | sed "s/.cpp\$/.o/")

	echo "Adding build rule for $obj..."
	echo "build $obj: cxx $f" >> build.ninja
done
echo "" >> build.ninja
```
There are also some rules that would be too long to write and too hard to maintain such as the rule for compiling the main source file. here is an example for a hello world program
``` bash
objs=$(echo $sources | sed "s/.cpp/.o/g")
echo "# build rule to link everything" >> build.ninja
echo "build hello: link $objs" >> build.ninja
```