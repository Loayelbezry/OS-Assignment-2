# OS Assignment 2

C programs from Lab 5 of Operating Systems (CSE233), Alamein University.

## Description

This project has the Lab 5 examples about process creation, the linker and the loader:

- process_creation.c - creates a child process using fork()
- file1.c and file2.c - two files that are compiled and linked together
- simple_program.c - a simple program used with ldd

The explanation of each file and the answers about the linker and loader are in answers.txt.

## Installation

You need gcc and make:

    sudo apt install gcc make

## Usage

Compile everything:

    make

Run the programs:

    ./process_creation
    ./output_program
    ./simple_program

Check the libraries of the simple program:

    ldd simple_program

Delete the compiled files:

    make clean

## Support

If something doesn't work, open an issue on this repository.

## Contributing

This is a university assignment so I am not accepting contributions.

## Authors

Loay Elbezry (ID: 24100430)

## License

This project uses the MIT License. See the LICENSE file.

## Project status

Finished.
