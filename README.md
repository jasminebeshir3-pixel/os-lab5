# OS Lab 5 - Process Management, Linker & Loader


This is my assignment for the Operating Systems course (CSE233) at Alamein International University. It's based on Lab 5 about process management and the linker and loader.

## What's in this repo

- `process_creation.c`: creates a child process using fork()
- `file1.c` and `file2.c`: two files that get linked together into one program
- `simple_program.c`: a small program I checked with ldd
- `Makefile`: builds and runs everything
- `answers.txt`: my explanation of each example, the linker, and the loader
- `os-lab5.pdf`: screenshots of me compiling and running everything

## How to use it

You need gcc and make. On Ubuntu or WSL:

```
sudo apt install build-essential
```

Then clone the repo and run:

```
git clone https://github.com/jasminebeshir3-pixel/os-lab5.git
cd os-lab5
make
make run
```

`make clean` deletes the compiled files.

For the background process part of the lab I used these commands in the terminal:

```
sleep 300 &
jobs
ps aux | grep sleep
kill -STOP <PID>
kill -CONT <PID>
kill <PID>
```

## Author

Jasmine Beshir

## License

MIT License. Check the `LICENSE` file.
