# State of Valhalla (JEP 401 Edition)
## Part 1: The Road to Valhalla {.subtitle}

#### Brian Goetz {.author}
#### December 2026 {.date}

> _This is the first of several documents describing the current State of
> Valhalla.  

## Background

[_Project Valhalla_][valhalla] got its official start in 2014, with the goal of
bringing more flexible flattened data types to JVM-based languages, in order to
restore alignment between the programming model and the performance
characteristics of modern hardware.  (It got its unofficial start much earlier;
the designers of Java wanted to include value types in the initial version of
the language.)  As of this writing, Project Valhalla has previewed its first
major JEP, [Value Classes and Objects][jep401].  (If you want to compare with
where we started, see our [founding document][values0].)

Java has eight built-in types (primitives) that model the most common simple
values -- numbers, characters, and booleans.  Their programming model and
runtime characteristics are well suited to the way these types are typically
used, but they differ from objects in almost every way.   Primitives are
stripped down to the minimum, and tailored for specificity and performance;
objects have more affordances and are tailored for generality and
expressiveness.  

The broad rift between primitives and objects makes for an uneasy coexistence.
Primitives have the runtime behavior (and linguistic support like operators and
conversions) that we expect from basic types such as `int` and `boolean`;
objects have the generality and affordances that we need for modeling complex
domains.  But the rift between them causes tensions for the language and its
users. This may have been a pragmatic (and to some degree, necessary) compromise
in 1995, but the costs of this compromise remain to this day.  

While it might seem a nice idea to "just get rid of primitives", doing so would
break everyone's code (and mental model.)  But also, many of the differences
between primitives and objects are there for a good reason; it is just that the
gap between them is wide and inflexible.  So Project Valhalla aims to do the
next best thing -- to narrow this gap and make it more navigable, so that
programmers don't have to choose between the extremes of good abstraction and
good runtime characteristics.

## Flatness and density

The divide between primitives and objects pervades the Java platform and its
use.  The JVM type system offers eight primitive types (`int`, `long`, etc.),
objects (heterogeneous aggregates with identity), and arrays (homogeneous
aggregates with identity).  This set of building blocks is flexible -- you can
model anything you need to.  Data that does not fit neatly into the available
primitive types, such as complex numbers, 3D points, tuples, decimal values,
strings, etc., can be easily modeled with objects.  However, objects are
allocated in the heap (unless the VM can prove they are sufficiently narrowly
scoped and unaliased), require an object header (historically, two machine
words, but reduced through [Project Lilliput][lilliput]), and are typically
referred to via a memory indirection (pointer).  

An array of `int` values has the following memory layout:

![Layout of array of ints](ints.png){ width=100% }

This layout is both _flat_ (cache-efficient) and _dense_ (memory-efficient).
Each 32 bit integer takes only 32 bits of storage, and each integer is adjacent
in memory to the next and so we get the benefit of cache locality and
prefetching.  Unfortunately, if the data being stored is anything other than a
primitive, things fall off a cliff.  For example, an array of XY point objects
has the following memory layout:

![Layout of XY points](xy-points.png){ width=100% }

This layout is neither flat (we have to traverse a pointer to access each data
element) nor dense (significant storage is taken by headers and pointers.)  
When the Java Virtual Machine was designed in the early 1990s, flatness was less
of a concern; the cost of a memory fetch was comparable in magnitude to
computational operations such as addition.  But with the multi-level memory
caches and instruction-level parallelism of today's CPUs, a single cache miss
may cost as much as 1000 arithmetic issue slots -- a huge increase in relative
cost.  As a result, the pointer-rich layouts favored by the JVM, which involves
many indirections between small islands of data, is no longer an ideal match for
today's hardware.  

What we would like is the ability to get a flat and dense layout that looks more
like this, without compromising abstraction or type safety: 

![Flattened layout of XY points](flattened-points.png){ width=60% }

This layout, like that of `int[]`, is both flatter (no indirections) and denser
(no headers or pointers) than the previous version.  One of the key questions
that Project Valhalla must answer is: _what kind of code will we ask users to
write to get this layout?_

We do know what we are _not_ going to do: augment the language with memory
layout directives.  This would go against both the spirit of Java and the
historical experience of programming languages; we don't want a repeat of C's
`register` keyword.  Instead, we prefer to approach the problem by enabling
users to give up unneeded degrees of semantic freedom that, in turn, can enable
the runtime to offer better memory layout and performance.  (We have used this
principle before; if you opt out of mutability with the `final` keyword, not
only do you get more safety and predictability, but the JVM can reward you with
better constant folding and propagation.)

### Flattening is not only for heap storage

Flattening is not only about layout in the heap; we can also flatten on the
stack.  In the absence of heroic JVM optimizations, when one method passes a
`Point` to another today, it passes a pointer, and the callee dereferences the
pointer to access the object's state.  We would like to flatten suitable objects
in the calling convention, where a `Point` can be instead passed as its `x` and
`y` fields (by value, on the stack or in registers), and flatten local uses of
`Point` by shredding them into their fields rather than allocating them on the
heap.  In some cases, these on-stack optimizations can yield even more
significant performance improvements than heap flattening.

## The rift doesn't only harm performance

We've seen how the rift between primitives and objects has performance
consequences; it also has other consequences.  As an object-oriented language,
the separation between primitives and objects embodies a significant compromise:
an OO language would like to start from the premise of "everything is an
object".  But, as Java is specified today, an `int` is not an object; it is
something special and magical (and so are its arrays), and this non-uniformity
ripples throughout the language, libraries, and runtime.

The compromise made in 1995 was that _everything the user can define_ is an
object.  These eight built-in types are not objects, and we cannot define new
ones like them.  It was surely a forced move at the time; compilation and
runtime technology was not up to the challenge of optimizing away the cost of
modeling numbers as objects, and if there was not a ready path to good numeric
performance, Java might never have seen widespread adoption.  It didn't seem so
bad at the time, and we've been able to accomplish great things despite it, but
it is an ongoing tax on everyone; language and library designers have to deal
with the peculiar exceptions of the primitives and their arrays, and users often
feel the need to choose between the safety and generality of objects and the
performance of primitives.  

When generics came along in 2004, it got slightly better -- and also worse.
Autoboxing papered over some of the visible seams (though at a significant cost
to the complexity of overload resolution), so we could freely use an `int` where
an `Integer` was expected and vice-versa.  But this addressed only the surface
problem, not the underlying rift; the set of places where we had to be aware of
the difference between primitive and reference types grew, because primitives
could not be used as generic type parameters.  Again, this was a pragmatic
compromise -- and the only way known at the time to add generics to Java without
massive compatibility pain -- but the ongoing tax only grew larger.

It got worse again when lambdas came along in 2014.  Lambdas build heavily on
generics, so many of the consequences faced by generics were inherited by
lambdas.  This rippled into the libraries: `java.util.function` suffers a
combinatorial explosion of hand-specialized versions (`IntPredicate`,
`IntToLongFunction`), rather than being able to parameterize more general types
(`Predicate<int>`, `Function<int, long>`).  The goal of generics is to abstract
over representational differences, but the primitive-reference divide resisted
such abstraction.

### The costs of boxing

Java's eight built-in primitive types are not objects; when primitives need to
interact in the world of objects, they do so by converting to their reference
companion types (boxes).  Primitives don't implement interfaces like
`Comparable` -- their boxes do.  `Object` is the top type -- but only for
reference types.  So primitives cannot directly participate in generics or
dynamically typed libraries such as reflection (where everything is expressed as
`Object` or `Object[]`) -- they can only do so through their boxes.

Going through reference companion types is not all bad; the meaning of
`ArrayList<Integer>` is clear enough, and autoboxing lets us deal with such
types in a syntactically convenient way.  But there are sharp edges.  Objects
have identity, whereas primitives do not; boxing and unboxing do not fully paper
over this gap.  Each time we convert from `Integer` to `int` the identity is
lost, and when we convert from `int` to an `Integer`, a fresh (but accidental)
identity is created, which can inhibit valuable runtime optimizations.  While
`int` boxes to `Integer`, `int[]` cannot box to `Integer[]`.  And the
relationships between primitives and their corresponding wrappers are entirely
ad-hoc (they're even sometimes, but not always, spelled the same way!); you just
have to keep this in your head (and in your code).

Developers know that boxing is not only irregular, but also has a runtime cost;
absent heroic optimizations, boxing conversion entails heap allocation, and
using box types as fields entails indirection.  Boxes have the same problems as
we saw with points above, just with smaller payloads.  

### And the costs roll on 

At the library level, developers face further difficult choices.  The most
popular libraries in the JDK -- collections and streams -- are prime examples of
the tradeoffs that library designers have to navigate.  Collections reasonably
made the choice to avoid specializing for primitive types (there are libraries
in the ecosystem, such as `trove` or Eclipse Collections, that go the other way,
and that's fine too), and streams tried to walk a narrow line with hand-rolled
specializations for `int`, `long`, and `double`, but the existence of
`IntStream` at all is evidence of the contortions that library designers often
have to twist themselves into.  Worse, hand specialization begets more hand
specialization (`IntStream` gave rise to `IntToLongFunction` and
`PrimitiveIterator.OfInt`), and there are always calls for more ("where's my
`CharStream`?").  Finally, the mere existence of hand-specialized stream types
was a significant constraint on the design and implementation of the
`java.util.stream` library.

> _Library designers are too often faced with the bad choice between good memory
behavior and good abstraction._

This is not just a problem for library designers.  Too many Java developers have
been tempted to write an ad-hoc, hand-rolled equivalent of `ArrayList<int>`,
because `ArrayList<Integer>` was not (or was perceived as not) good enough for
the situation.  And this hand-rolled version was likely worse in every way other
than memory layout.  The tradeoff between good memory behavior and good
abstraction hits users as hard as it does library designers.

## Valhalla, principles and goals

The list of problems we've described is formidable, and there's no one move that
will address them all.  But they have a common root: the rift between primitives
and objects.  Valhalla may have started with the desire for flatter and denser
memory layouts, but Valhalla will achieve this through healing this rift --
within the constraints of compatibility.

Some of the differences between primitives and objects are relatively easily
bridged, and others are far more fundamental.  We will proceed, as usual, in
phases, chipping away at the many differences between primitives and objects:
identity, nullity, atomicity, initialization, declaration, and more.  

Even the first phase of this, [Value Classes and Objects][jep401], which allows
classes to disavow object identity, is a deep cut, affecting the `class` file
format, JVM, language, libraries, and user model. (In 2014, James Gosling
described Valhalla as "six Ph.D theses, knotted together"; this may have sounded
like an exaggeration at the time.)  But identity is only the first of many
differences between primitives and objects that will need to be aligned to fully
achieve our flatness and density goals.  

The broader ambition of Project Vahalla is: 

> Codes like a class, works like an int.

At the most basic level, this means that developers should be able to write
classes that offer the runtime characteristics of primitives, rather than having
to choose between the flexibility of objects and the efficiency of primitives.
But flatness and density are not the only interesting and desirable
characteristics of primitives; primitives are non-nullable (which is usually
what numeric code prefers), have a different initialization behavior
(initialized to zero and immediately usable, rather than initialized to null),
and support conversions and numeric operators.  Developers would like to be able
to code classes that work in these ways too.  

Where practical, we follow the approach of "give up something to get something",
where users can opt out of unneeded degrees of freedom to make programs simpler,
safer, and more optimizable.  

After [JEP 401][jep401], there is still much work left to do.  JEP 401 offers
significant improvements in stack flattening and calling convention
optimization, and heap flattening for small (nullable) objects, by allowing
classes to opt out of object identity.  To get more heap flattening, we have to
opt out of more: nullity and atomicity under race.  There is also [JEP
402][jep402], which addresses some of the remaining asymmetries with existing
primitives.  There are at least two phases of work for generics: first updating
the [generic programming model][jep-generics] to support genericity over
nullability (making it semantically sensible to talk about `List<int>`, but not
yet pushing the type information through layout and code specialization), and
then [pushing parametricity into the JVM][parametric-vm].  And we also need to
address how, and to what extent, primitive-like value classes will be able to
participate in conversion and numeric operators.  


[valhalla]: http://openjdk.org/projects/valhalla
[values0]: http://cr.openjdk.org/~jrose/values/values-0.html
[adventures]: https://www.youtube.com/watch?v=TkpcuL1t1lY
[adventures-slides]: http://cr.openjdk.org/~briangoetz/valhalla/Adventures%20in%20Parametric%20Polymorphism.pdf
[model3]: http://cr.openjdk.org/~briangoetz/valhalla/eg-attachments/model3-01.html
[jep-values]: https://openjdk.org/jeps/8277163
[jep401]: https://openjdk.org/jeps/401
[jep402]: https://openjdk.org/jeps/402
[jep-generics]: http://openjdk.org/jeps/8261529
[erasure]: ../in-defense-of-erasure.html
[lilliput]: https://openjdk.org/jeps/519
[part-2]: 
[parametric-vm]: https://cr.openjdk.org/~jrose/values/parametric-vm.pdf
[growing]: 
