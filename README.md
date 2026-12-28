# CPP Modules

A collection of C++ learning modules (`CPP00`–`CPP09`), each containing a series of small exercises (`ex00`, `ex01`, …) with its own `Makefile`. Together they progress from basic classes and I/O through inheritance, polymorphism, exceptions, casts, templates, and the STL. All exercises are written in **C++98** (`-Wall -Wextra -Werror -std=c++98`).

## Modules

| Module | Exercises | Topics (from the exercise code) |
| --- | --- | --- |
| `CPP00` | ex00–ex02 | Namespaces, classes, member functions, I/O streams — including a `PhoneBook`/`Contact` program |
| `CPP01` | ex00–ex06 | Memory allocation, pointers and references, file streams — including a text-file search-and-replace tool (`edit`) |
| `CPP02` | ex00–ex02 | Ad-hoc polymorphism, operator overloading, Orthodox Canonical Form — a fixed-point number class (`Fixed`) |
| `CPP03` | ex00–ex02 | Inheritance — `ClapTrap`, `ScavTrap`, and `FragTrap` classes |
| `CPP04` | ex00–ex03 | Subtype polymorphism, abstract classes, interfaces — `Animal`/`Dog`/`Cat` with a `Brain` |
| `CPP05` | ex00–ex03 | Repetition and exceptions — `Bureaucrat` and form classes (`AForm`, `ShrubberyCreationForm`, `RobotomyRequestForm`, `PresidentialPardonForm`) |
| `CPP06` | ex01–ex02 | C++ casts and serialization (`Serialize`) |
| `CPP07` | ex00–ex02 | Templates — including a generic `iter` function |
| `CPP08` | ex00–ex02 | Templated containers, iterators, algorithms — including a `Span` class |
| `CPP09` | ex00–ex02 | STL containers in practice — including a `BitcoinExchange` program |

## Project Structure

```text
CPP00/
├── ex00/
├── ex01/          # PhoneBook
│   ├── Makefile
│   ├── main.cpp
│   ├── PhoneBook.cpp / phonebook.hpp
│   └── contact.cpp / contact.hpp
└── ex02/
CPP01/ … CPP09/    # same layout: one folder per exercise
```

Each exercise is self-contained: source/header files plus a `Makefile` that builds a single executable.

## Build & Run

Pick a module and exercise, then build with its `Makefile`:

```bash
cd CPP00/ex01
make
./phonebook
```

Other exercises follow the same pattern — `cd` into the exercise folder, run `make`, and execute the binary named in that exercise's `Makefile` (`NAME`). Standard targets `clean`, `fclean`, and `re` are available.

## Notes

- Exercises follow the Orthodox Canonical Form (default constructor, copy constructor, copy assignment operator, destructor) where classes are involved.
- No external libraries are used — only the C++98 standard library.
