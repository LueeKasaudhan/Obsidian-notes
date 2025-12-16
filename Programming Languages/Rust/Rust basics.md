when we only write `println `--> rust compiler call the function `println`
but when we use the `println! `--> rust compiler calls the `macro`
the use of the ! symbol is used to call the macro.

**in rust macros don't always follow the same rules as functions.**

cargo --> build system for rust like make or cmake is for C.

first create a project with the command :-

`cargo new project_name`

cd into the folder.

do whatever the changes you want to do into the main.rs file inside the src folder or do whatever the hell you want.
the **cargo.toml** file is the build which the cargo build system will **use to compile the projects.**
it has **multiple sections like "projects" and 'dependencies' etc.**
when making a complex projects we will have to edit the cargo.toml file according to our needs.

to build the project run this :-

`cargo build`

it will create multiple folders and files ---> discussed later.

after building it the binary created is present the target/debug/binary_name folder.
you can directly run it from there or the more convenient way to do is to run this:-

`cargo run`

cargo check ---> quickly checks that the code compiles but does'nt generate the executable binary.

`cargo check `--> faster than 'cargo build'.



