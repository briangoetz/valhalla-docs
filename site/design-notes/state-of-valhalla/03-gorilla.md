# State of Valhalla (JEP 401 Edition)
## Part 3: The Memory Gorilla {.subtitle}

#### Brian Goetz {.author}
#### December 2026 {.date}

# Valhalla: beyond JEP 401

JEP 401 accomplishes a lot; it decouples the object model from its assumptions
about identity, making programs safer and enabling the runtime to optimize many
cases more effectively.  However, in our table of "primitives vs objects", it is
just a start, affecting only the first two rows.  

In the spectrum between primitives and objects, JEP 401's value objects are much
closer to objects.  They are still reference types, they are still nullable, and
they still offer strong atomicity guarantees.  So on the spectrum between
"programmable primitives" and "faster classes", JEP 401's value classes are much
closer to "faster classes".  

Still, from a performance perspective, value classes could be viewed as both
glass half full and glass half empty.  They offer significant optimization for
on-stack usage and calling convention of value objects, and heap flattening for
small nullable value objects (like Integer) in fields and arrays, and for larger
nullable value objects referred to by final fields.  But it does not yet deliver
all the heap flattening we'd like; we still cannot even flatten the canonical
example, an array of XY points.  So there's more work to do.  

## Plan A: better performance through semantic restrictions

One of Java's best performance tricks is not to bring performance into the
programming model at all, but instead provide the right set of semantic options
so that the runtime can reward programs that say clearly what they mean.  

A classic example of this is `final` fields.  Finality is a purely semantic
property; the programmer declares "this variable should not be mutated after
initialization", and the compiler and runtime assist with static and dynamic
assistance.  As a language feature, finality can be justified entirely on its
semantic benefits; programs with fewer possible states are easier to reason
about and therefore less error-prone.  But disavowing mutation can also unlock
better performance; final fields can be more liberally constant-folded.  The
trick for platform designers is finding the _right_ degrees of semantic freedom
to expose, those that are worthwhile and sensible purely on their semantics, but
that also can be exploited by the runtime to provide better execution.  This is
sometimes called the "give up something to get something" principle; allow users
to disavow unneeded degrees of freedom which in turns enables both safety and
performance benefits.  

JEP 401 is a pure "give up something to get something" move.  Previously, all
objects came with identity, whether that identity was essential, benign, or even
a source of subtle bugs.  JEP 401 lets classes that don't need identity disavow
it; not only does this make these classes safer, but it can also make them more
performant.  As a bonus, value classes do not significantly complicate the
process of class authorship; when we first are writing a class, we usually will
already had a pretty good idea of whether identity is needed.  So the ability to
opt out of object identity also does not significantly complicate the
programming model by demanding that authors make decisions up front that they
don't yet have enough information to make.  

To get to the rest of the heap flattening that Valhalla promised, we spent
considerable effort evaluating whether we could apply the "give up something to
get something" approach for the remaining impediments to flattening -- nullity
and atomicity -- but the resulting programming model was ... unsatisfying.  Plan
A works when the things we give up (mutability, identity) make our programs
_simpler_ and _safer_.  But to get the additional flatness we seek, we would
have to give up something (atomicity) that gives us _no semantic benefit_ and
makes our program _more complicated_ and _less safe_.  The sole purpose of
giving up atomicity is to get more performance.  This does not fit into Java's
tradition of "give up something to get something".  

Java has historically been very effective at virtualizing almost every aspect of
a program's relationship with the hardware, but sometimes the characteristics of
the hardware are so essential to the problem that they must be dealt with
directly.  The additional flatness we seek is one of those situations.  

## The memory gorilla

Why are we even concerned about flatness?  Because today's hardware rewards
access to flatter memory layouts, and we want to collect that reward.  So let's
talk a bit about what memory does and doesn't do.  

 - Memory access has an inherently small transaction size; on today's hardware,
   that is typically 64 bits.  At or below this transaction size, atomic access
   is cheap or free; above this transaction size, atomic access quickly becomes
   expensive or impossible.  
 - While in the past we've seen processors graduate from 32-bit transaction
   sizes to 64, it seems unlikely in the near term that atomic 128 bit access
   will becomes as cheap as 64 is today.  (Even if we did, it would almost
   surely come with an bump in the alignment requirements, hurting our density
   goals.)
 - Memory is organized as groups of such transactional units, the smallest of
   which is a cache line -- typically 64 bytes.  (Larger groupings include
   slowly changing virtual memory mappings.)  Things in the same group, or
   sometimes in adjacent groups (prefetch), are cheaper to access together than
   things in different groups.
 - Pointers are available, but random access is expensive.
 - Memory is shared between processors, which is both a blessing and a curse.
   Shared memory is the easiest and cheapest way to share data between
   computational activities, but coordinating access to shared mutable state is
   anything but easy.  
 - Memory is designed to prioritize speed of access in the common cases, and
   leaves avoiding hazards like data races to the layers above it, whether that
   be the VM, the language, or the programmer.

Memory has behaved this way since before there was Java, and while the
parameters may change slowly over time, we are unlikely to see significant
changes in this behavior soon.  The shape of hardware memory is the 800lb
gorilla in the room, and while you can entertain it with stories about
abstraction and invariants and virtualized language axioms, it doesn't care.  We
can sometimes convince it to do amazing tricks, but if we ask it to do something
it can't, it will make us sorry.  We cannot virtualize the lowest-level
properties of memory without taking a big performance hit.  And right now, the
gorilla stands at the entrance of the Bifrost, guarding the way to Valhalla.  

![Gorilla guarding the Bifrost](gorilla.png)

### Dances with gorillas

We can see the gorilla's influence in several key decisions from Java's early
history.  Java guarantees that reads and writes of variables are atomic with
respect to each other for object references, and for six of the eight primitive
types, but for the 64-bit primitive types (long and double) the runtime is
allowed to access them as if they were two 32-bit values (see JLS 17.7,
Non-Atomic Treatment of `double` and `long`.)  This means that, in the presence
of a data race, a reader could see the high 32 bits of one write and the low 32
bits of another.  This may seem oddly inconsistent with Java's overall design,
which consistently prioritizes safety.  But the gorilla gave us a choice of "all
64 bit arithmetic will be slow, or broken concurrent programs might be wrong in
some additional ways".  The original Java designers made a pragmatic tradeoff
here, allowing some broken programs to be slightly more broken so that correct
programs could be significantly faster.  (Happily, the 32 bit transaction size
has since given over to 64 bits, making this particular issue is mostly moot in
practice, but we face the same tradeoff today in our quest for larger flattened
values.)

Similarly, Java embraced concurrency from day 1, and provided a reasonable
toolkit for coordinating concurrent access to shared resources (`synchronized`,
`volatile`, `wait`, `notify`, etc), but users are left to their own to exclude
bad programs through proper use of these tools.  Why would Java be so insistent
on type safety and memory safety, but then completely dump the safety problem in
the user's lap when it comes to concurrency?  Because the gorilla sleeps where
it wants; it gives us tools for preventing data races, but not tools for
detecting them.  The alternatives understood at the time (such as STM) were
risky and expensive, so once again we made the pragmatic choice to do it the
gorilla's way.  

Valhalla exists because of the gorilla; we are seeking more flatness because
over time, the gorilla has increasingly rewarded locality and punished random
access.  But more flatness means we bump into another of the gorilla's
preferences: that we can have cheap atomicity for small things but not for big
things.  If we want more flattening than the gorilla wants to give us, that
comes either at the cost of atomicity or access cost.  So we have to find a way
to frame choices about atomicity in the programming model in a way that Java
programmers can reason about, or at least not be too badly surprised by.

## Atomicity

Atomicity failures, or "tearing" as it is colloquially known, is a specific
hazard that can occur in incorrectly synchronized concurrent programs, when a
single variable is laid out such that it require multiple memory accesses to
read or write all of its state.  The Java Memory Model currently permits tearing
in one specific situation: when a a mutable heap variable (field or array
element) of type `long` or `double` is accessed with a data race (when
two or more threads access the same variable, at least one of those accesses is
a write, and the accesses are not ordered with a _happens-before_ relation such
as that afforded by proper use of `synchronized` or `volatile`; see JCiP Ch.
16 or JLS Ch. 17 for more details.)  This means tearing cannot happen when a
variable is final, or when the program accessing it is single-threaded, or when
the program accessing it is correctly synchronized.  Even under race, the JMM
prohibits us from observing an "out of thin air" value.  

It may seem crazy at first that Java would allow this, but as discussed above,
this was a pragmatic tradeoff in the age of 32 bit CPUs; banning tearing of
64-bit primitives would have dramatically increased the cost of all 64 bit
arithmetic.  Fast numeric computation _is_ important, the vast majority of
numeric code at the time was single-threaded, and, importantly, programs with
data races are _already broken_.  The cost of this tradeoff is that those
already-broken programs exhibit some even more surprising failure modes than
they otherwise might.  

Non-atomicity is surely scary, but one of the reasons developers find it so
disturbing is that it illustrates just how few places Java tolerates "undefined
behavior", chooses performance over safety, or lets the characteristics of the
underlying hardware visibly leak through into our programs.  But sometimes you
have to do it the gorilla's way.

### What do other languages do about this?

Other languages allow tearing to a much greater degree than Java does,
essentially allowing all large-enough composites to tear (where "large enough"
is usually hardware-specific.)  This is consistent with the choices these
languages make about other performance-safety tradeoffs, and also consistent
with their willingness to let the same program have different semantics on
different hardware.

 - `C` and `C++` treat tearing as a developer concern rather than a language
   concern. Creating a `struct` or `class` that is larger than the memory bus
   size (the largest size of memory access that is atomic relative to other
   similar accesses), and concurrently accessing them from multiple threads, is
   considered _undefined behavior_ and leaves the results undefined.  (The
   typical implementation is a either a field-by-field copy or a `memcpy`, but a
   compiler would be free to do much worse.)

 - Go's memory model explicitly allows all reads of arrays, structs, or complex
   numbers to tear: 

> A read of an array, struct, or complex number may by implemented as a read of
> each individual sub-value (array element, struct field, or real/imaginary
> component), in any order. Similarly, a write of an array, struct, or complex
> number may be implemented as a write of each individual sub-value, in any
> order.  

Further, Go allows values larger than the memory bus to be torn when accessed
through data races, going so far as to allow arbitrary memory corruption:

> For performance reasons, implementations may instead treat larger operations
> as a set of individual machine-word-sized operations in an unspecified order.
> This means that races on multiword data structures can lead to inconsistent
> values not corresponding to a single write. When the values depend on the
> consistency of internal (pointer, length) or (pointer, type) pairs, as can be
> the case for interface values, maps, slices, and strings in most Go
> implementations, such races can in turn lead to arbitrary memory corruption.  

 - Rust prevents data races in "safe" Rust through its ownership model, and so
   "tearing under race" is not relevant in "safe" Rust code.  But "unsafe" Rust
   code has the same issues with tearing as C and Go.

The language closest to Java, C#, allows you to declare an abstraction as either
a class or a as a struct.  Instances of classes are accessed through references,
as in Java, and offer similar atomicity guarantees to Java; instances of structs
are accessed directly, and can tear under race.

### Atomicity safety under race (ASUR)

The phrase "tearing" is an evocative description of a hazard that can happen in
racy programs.  We'd like to recast this hazard in terms of a semantic safety
property which can be characterized by the Java Memory Model.  We define a new
memory consistency property, _atomicity safety under race_ (ASUR), to describe
when a racy read of a variable is guarantee to observe a value that was put
there by a previous write.  Currently, the JMM guarantees ASUR for all accesses
other than to 64-bit primitive mutable variables (and the JMM also severely
limits the form of ASUR failures in this case.)  Informally, ASUR means that
reads and writes of a variable are guaranteed to behave as if the entire state
of that variable is read and written atomically with respect to another.  

### Atomicity and value objects

Since value objects can be arbitrarily large, we now again face the same problem
with larger value objects that the Java designers faced with `long` and
`double`: the tradeoff betwen more efficient layouts for correct programs, and
more surprising failure modes for incorrect ones.  But this time, there's a big
difference, because value objects are objects, and we have to deal with the
enormous power of classes as an abstraction mechanism.  When the only types at
risk for tearing were `long` and `double`, we could take into account the
specifics of those types, and it was a relatively short list of exceptions to
keep in one's head.  Any combination of 64 bits encodes a valid `long` (for
better or worse). But consider a class like:

    value record Range(long low, long high) { 
        Range { 
            if (low > high) 
                throw new IllegalArgumentException();
        }
    }

`Range` takes advantage of one of the fundamental features of classes -- the
ability to reject bad configurations before the object is instantiated, by
checking invariants in the constructor.  Once an instance passes the
constructor, we would expect it to forever be in a valid state.  This is a
valuable property we don't want to give up!  But if a `Range` could be torn, it
is possible that a data race in one part of the code could expose malformed
ranges to other parts of the code.  This will likely seem, subjectively,
different from `long`.  Worse, from the outside, `Range` looks like an ordinary
class.  Asking users to keep track of which types have integrity and which don't
would add a great deal of cognitive load.  And having what looks like an
ordinary instance tear this way under race undermines the widespread and
valuable intuition that "immutable objects are always thread-safe."  While all
manner of bad things can happen under race, and tearing has been present in the
platform for a long time, encountering an invalid `Range` will strike many users
as a "new and different", and more disturbing, failure mode. 

### Atomicity and nullity

There is also a surprising connection between atomicity and nullability.  Under
JEP 401, small nullable value classes such as `Integer` can be freely flattened
by representing nullity as an additional boolean field; this works for classes
whose payload is strictly smaller than the memory bus size (in HotSpot on
typical hardware, 56 bits or less.)  However, we cannot scale this approach up
to value objects larger than the memory bus size, because of the data dependency
between the nullity channel and the payload channel; in this case, the tearing
enabled by a data race could break invariants guaranteed by the Java Memory
Model.  

To illustrate this linkage, consider a static field:

    value record StringHolder(String s) { }

    static /* mutable */ StringHolder x;

and two threads that are accessing it:

    // Thread 1                        // Thread 2
    x = new StringHolder("foo");
                                       x = null
    StringHolder y = x;
    if (y != null)
        println(y.s().length());

Under the JMM, this is allowed to either print 3 (the length of "foo") or print
nothing (the read of `x` in Thread 1 could produce either the value written by
Thread 1 (a reference to a `StringHolder` containing `"foo"`) or by Thread 2
(null)).  

Now, suppose that we tried to flatten `x` the same way we do with `Integer` --
with a synthetic boolean field.  Assume an object reference takes the full 64
bits, so the representation of a flattened `StringHolder` is a (boolean,
reference to String) pair, where a true value in the boolean field indicates the
`StringHolder` is non-null and therefore that we can use the `String` field.
Because the footprint of this is bigger than the memory bus size, reading or
writing a flattened `StringHolder` would have to be done in two separate
accesses. The assignment in Thread 1 writes (true, "foo") to `x`. The assignment
in Thread 2 writes (false, null) to `x`. (You might think that we could elide
the write to the `String` part, but this would cause other problems, including
keeping the old `String` reachable when it shouldn't be.)  

When Thread 1 reads `x` again, it can observe a torn value, such as (true,
null).  The `true` means that `y` is seen as non-null, so it would proceed to
try to invoke `String::length` on the `String` reference, which would then NPE.
This is not an outcome permitted by the JMM (nor would we want it to be.)  

This gives us a strong (if a little surprising) constraint: flattening nullable
object references above the memory bus size is not an option, _even if we were
willing to give up ASUR_.  It is not just a program invariant at risk here; it
is a Java invariant, and the program can't opt out of that.  

> Below the memory bus size, we can flatten nullable references while preserving
> ASUR; JEP 401 already does this.  Above the memory bus size, we cannot flatten
> nullable references *at all*; we can conceivably flatten non-nullable
> references if we sacrifice ASUR.

## So, what next?

JEP 401 is a huge step, but it is only a first step; we are not even yet at the
point where we can flatten our canonical example, an array of XY points.  But
JEP 401 is reaching the limit of what can be done without giving up some safety;
if we want more, we're going to have to confront giving up atomicity safety in
some way (which also means engaging constructively with nullity.)  But we also
have to do so without blowing big holes in the language, without substantially
increasing complexity for developers, without breaking everyone's code, without
invalidating people's intuition about the language, and without leaving traps
for maintainers who follow behind that brave soul who says "damn the gorillas,
full speed ahead!"  The next installment will cover some roads not taken.  
