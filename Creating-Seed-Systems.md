In this section, we'll delve into .seed files, which serve as the foundation for all Seed systems. The .seed file in a given Seed project does everything that the .asd file does in ASDF packages, along with implementing the input and output processes that define how a Seed system works. In other words, the .seed file format expresses a superset of the functions accessed through the .asd format.

### The format in brief

This is the basic format of the .seed file:

```
(sprout :demo :system (:description "This is the system package's title."
                                    :author "Somebody" :license "MIT") 
	:package ((:use :common-lisp)(:export))
        :branches nil)
```

Each .seed file contains an invocation of the (sprout) macro. The first argument is the name of the system, :demo in this case, followed by a list of parameters. The :system parameter defines the ASDF package that this system expressed. The contents of this system are used (along with some other sources of information) to populate the .asd file in the system's home directory, thus providing for the system to be packaged, built and run via ASDF.

The :package parameter defines the content of the package.lisp file in the system's home directory, which defines the package via the (defpackage) macro. The compiler literally connects 'defpackage to the beginning of the expression to create the package.lisp file.

The :branches parameter is where it gets interesting. The example above contains a nil value for branches, resulting in a Seed system that's impossible to interact with. That's not very interesting, so let's go into greater depth.

