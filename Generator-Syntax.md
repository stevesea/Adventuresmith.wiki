# Overview

Most generators in the app are completely driven by data files rather than code ( the only exceptions: SWN Worlds and Factions, and Freebooters Characters).

The generator files are YaML syntax, which should be easy for humans to edit and any text editor will work well. Here's a simple example:


A couple nice YaML references (note: the first two include syntax related to other systems that aren't applicable): 
* http://docs.ansible.com/ansible/YAMLSyntax.html
* https://github.com/planetjekyll/quickrefs/blob/master/YAML.md
* http://www.yaml.org/refcard.html

The template language used is Mustache, the implementation used is jmustache. You can do strange and wonderful things with templates, and likely break the app. 

There's some non-standard Mustache syntax and behavior, but it felt cleaner and easier to read than the alternatives I explored. Some differences will wait for advanced examples (recursion, state, variables, etc), but one oddity you'll run into right away is how I use Mustache partials for custom functions (e.g. `{{>roll: 3d6+2}}` or `{{>pickN: 3 forms}}`)

I learn best by following examples. So the bulk of this document is going to be example driven.

# Adventuresmith-cli Installation 

If you're working on a translation, or creating a new generator, you can just run a command-line application to test your generator rather than setting up an Android development environment.

## Prerequisites: Java 7 or 8

## Download

The latest version of the cli should be released here https://github.com/stevesea/Adventuresmith/releases/latest

* download adventuresmith-cli.zip to your desktop
* Unzip it wherever is convenient for you

Contents of the zip file:
```
\---adventuresmith-cli
    +---bin
    |       # shell and .bat scripts to run adventuresmith
    | 
    |       adventuresmith-cli
    |       adventuresmith-cli.bat
    |
    +---examples
    |       # sample adventuresmith generators
    | 
    |       items.meta.yml
    |       items.yml
    |       magic.meta.yml
    |       magic.yml
    |       spells.fr.yml
    |       spells.meta.fr.yml
    |       spells.meta.yml
    |       spells.yml
    |       wizard_names.yml
    |
    \---lib
            # adventuresmith-cli and its dependencies 
            adventuresmith-cli.jar
            adventuresmith-core.jar
            .....

```

# Overly Simple Example

```
---
templates:
- "{{male_name}}"
- "{{female_name}}"

tables:
  male_name:
  - Bob
  - Roger
  female_name:
  - Sally
  - Margaret
```

What does the above mean?
* templates is a Rangemap (more on that later) containing one or more templates that'll be evaluated when the generator is run. In this example, we're as likely to select a male name as a female name.
* tables is a Map of Rangemaps. In this example, we create two tables 'male_name' and 'female_name'. 

When the generator is run, a single item from 'templates' is chosen. All entries in 'tables' are added to the generator context and the template is evaluated. Any keys in the mustache template will be looked up in the context.


I save that to file 'overly_simple_example.yml'.

Here's usage information for the 'run' command of adventuresmith-cli:
```
> .\bin\adventuresmith-cli run -h
usage: adventuresmith-cli run [-h] [-l L] [-i N] [-o OUT] FILE

positional arguments:
  FILE                   generator input file

optional arguments:
  -h, --help             show this help message and exit
  -l L, --locale L       generator(s) will  be  run  in  the  given  locale
                         (default: en_US)
  -i N, --iterations N   number of iterations (default: 1)
  -o OUT, --out OUT      Output file  to  which  generator  output  will be
                         written. If none given, will be output to console
```

I decide to run the generator ten times by adding `-i 10` to the commandline: 

```
> .\bin\adventuresmith-cli run -i 10 overly_simple_example.yml 
INFO  Running generator: tmp.yml
Sally
Margaret
Bob
Roger
Margaret
Roger
Bob
Margaret
Roger
Roger
```

# Generator File Schema
## Rangemaps
In terms of YaML syntax, Adventuresmith Rangemaps are just lists of Strings, and each string can be prefixed 
with an IntRange. Overlapping ranges are not permitted and will be flagged as errors.
Holes in the accumulated set of ranges are also not permitted, and will be flagged as errors

### example 1:

the following two rangemaps are equivalent

```
    tables:
       heritage_ex1:
       - 1..3, human    # ranges should be of form X..Y, where X and Y are integers, and X<=Y
       - 4, halfling    # ranges can be a single entry. this becomes range X..X
       - dwarf          # or none.  This becomes X=last line's max+1 ... X..X
       - 6, elf

       heritage_ex2:
       - human
       - human
       - human
       - halfling
       - dwarf
       - elf
```
### example 2 - string spanning multiple lines, 

```
    reveal:
    - |
      1..3,
      The workings of a ritual or spell
      <br/>
      <br/><strong><small>Magical Effect:</small></strong> {{magic}}
      <br/><strong><small>Limit:</small></strong> {{limit}}
    - "4, An artifice or technique lost to antiquity"
    - "5, The workings or secrets of a mysterious object"
    - "6, The history of a people <small>({{people}})</small>"
    - "7, The weakness/motive/origins/lair of an established threat"
    - "8, The hazards/secrets/history/location of a mysterious place"
    - "9, The true nature of an origin (the one you first rolled, or another)"
    - "10, The location/powers/history/secrets of a major arcana"
    - "11, The truth about a person/event/creature of legend"
    - "12, A resource that might be exploited"
```

## Required & Optional Elements

### `templates` (required)

Templates is a Rangemap, and is the only required element of a generator .yml file. In the above example, if I wanted female names to happen more frequently, I could do something like:
```
templates:
- "1, {{male_name}}"
- "2..4, {{female_name}}"
```

### `tables`

asdfasdf

## Mustache Partials Reference


# Examples
```
---
templates:
- "{{"
```
    


    