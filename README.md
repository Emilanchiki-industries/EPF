# Description

> **for contributors**: [rules](./CONTRIBUTING.md)

**E**milanchiki **P**osix **F**ramework - is a framework designed to simple and quicker write POSIX scripts while still having access to underlying lightweight shell syntax.

> Name was originated from joining my one Emily and Lana (my girlfriend's name).

## What is it not?

It's not a new language which should be used instead of shell. It's an addition on top of existing shell built-ins and external commands to make life easier.

## Goals

While modern shells like Nushell or PowerShell are type-safe and work with structured data POSIX shell is not. This it our attempt to fill this gap, despite other people already trying to do the same thing but from different perspectives. This framework should be all-in-one portable solution for the following things:

- bold string manipulation support
- type-safe data structures
- file parsing (like INI ones, TlDr and Markdown ones)
- and much more

When it comes to work with shell user should have a tool which gives all of that at once without any "load this first, then that" in our opinion. We really appeciate other people trying to write shell libraries which intersect or might with our provided functionality. Shells should be accessible for everyone. At the same time we are not trying to replace any other tools existing already, we are motivated by a wish providing our own perspective on what ideal shell library should be. Try different solutions and compare, be open-minded!

## Roadmap

- **in progress**: functions for manipulating simple strings like Shell language has by default (we call them raw strings)
- **planned**: type safe primitives like integers and lists where assigned value is checked and therefore type safety is guaranteed
- **planned**: Liquid for Jekyll generation from pipelines written
- and much more

## Principles

This section will explain some of library principles we consider essential and may expand as time goes on:

### Fail-fast by design

If any of input parameters is invalid to process any operation corresponding function fails:

```sh
print Emily | raw_string_slice A 2
```

Here `raw_string_slice` will fail with:

```text
raw_string_slice call error: argument from which is A should be a raw integer value
```

as the first `from` parameter should be a raw integer (just a simple string containing just integer).

> As a sidenote parameters which must always be correctly given to a function are not marked with `[no-error-throw]`, any other do.

### Pipelines are the way to go

Instead of modifying input, assigning it to a variable and then repeating this loop we built out API in a fluent-API style where instead of methods chains like in C# we chaing operations via pipelines:

```sh
print 1 | raw_string_prepend '[' | raw_string_append ']'
```

### Conditional pipelines as a basic primitive

Instead of forcing user to write if-s manually we add functions which accept validations functions which check input and if and only if they succeed then we modify input according to the desired action otherwise not. In simple terms, we can ask our library prepend specific string just if an input is a raw integer:

```sh
print 1 | raw_string_prepend_if is_raw_integer_value 'integer: '
```

As `1` is a raw integer we get `integer: 1` in the result. At contrary if we change `1` to something like `Emily` we end up with unmodified version of the string.

> `is_raw_integer` is a function which returns $success error code if a given raw string is an integer, otherwise it returns $invalid_argument code.

### Clear documentation out of the box

Documentation of our functions should not only explain what they do, but what input they accept, what types they are and whether they are validated or not.

```sh
# Prepend a raw string to a piped in one if an input matches condition specified by a function
#
# Signature: {[no-error-throw] input: RawString} | raw_string_prepend_if {function: RawString} {[no-error-throw] content: RawString} -> "{content}{input}": RawString
# Return: can be ignored
# [public member]
raw_string_prepend_if() {
```

In the example above `raw_string_prepend_if` function accepts pipeline input noted as `{[no-error-throw] input: RawString}` meaning that it doesn't matter what it is and it's not checked, first function parameter which should be a raw string representing valid function identifier (not an external command), and a string referred to as `content` which is prepended just if `function` given the first argument returns true against `input`.

> To workaround requirement regarding the first `function` argument in case you need to call an executable wrap it in your function.

This leads us to the following code where we conditionally prepend a label to a string depending on the input value:

```sh
print true |
    raw_string_prepend_if is_raw_boolean_value 'boolean: ' |
    raw_string_prepend_if is_raw_integer_value 'integer: ' |
    raw_string_prepend_if is_raw_float_value 'float: ' |
    raw_string_append_new_line
```

### One framework - one file

Yes, we clearly understand that writting everything in one file makes it harder to edit but for now we follow this rule to make it easier for users to download our library: just point to it with `wget` and `curl` and get. Despite us doing it now we might change it in the future when it becomes unbearable to manage our code this way. In this situation we will likely split our framework into different parts like:

- **epf.sh**: the core functionality dealing with raw string, integers and other things
- **epf-typed.sh**: the typed part of framework where inputs are always validated before modifying existing values
- **epf-color.sh**: color manipulation related part of framework where fluent API is designed on top of `epf-typed.sh` to permit easy color manipulations
- and much more

## Linting

To make it easier to develop this framework and in general write EPF-framework conformant programs we added documentation coloring via [Highlight](https://marketplace.visualstudio.com/items?itemName=fabiospampinato.vscode-highlight) extension and Regex-based linting via [Dryer Lint](https://marketplace.visualstudio.com/items?itemName=pwintz.dryer-lint). Currently we don't have a full-fledged library-focused LSP to catch all errors but we provide some niceties to simplify development.

![Linting](./Linting.png)

> When installing Dryer Lint switch to pre-release version which we use.
