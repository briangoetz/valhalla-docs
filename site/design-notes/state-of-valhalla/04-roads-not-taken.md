# State of Valhalla (JEP 401 Edition)
## Part 4: Roads not taken {.subtitle}

#### Brian Goetz {.author}
#### December 2026 {.date}

# Valhalla: Roads not taken

In the [last installment][previous], we saw that in order to provide more
flatness and density than JEP 401 delivers, we will have to deal with some form
of relaxation of atomicity safety -- and in order to do that, we will have to
deal with some form of null restriction.  This installment recaps some of the
directions we explored and decided not to pursue further.  (As usual, this list
of possible directions is incomplete, and the reasons given here for dropping
any given direction are meant to be evocative rather than exhaustive.)

The approach we took was a natural one: identify the impediments to flattening
and density (e.g., identity, nullity, atomicity, etc), and factor them each into
properties that can be independently controlled.  JEP 401 was very successful
with this for identity, so it was an obvious move to try to continue in this
direction.

## Exploration: null restriction

The obvious next "knob" to explore was null restriction.  Many developers are
familiar with explicitly nullable or non-nullable types in other languages,
frequently denoted with the type modifiers `?` and `!`, and have surely thought
"why don't we 'just' add that to Java." When it became clear that Valhalla was
going to have to confront nullity in some way or other in order to expose more
opportunities for flattening, it seemed an obvious opportunity to kill two birds
with one stone -- more flattening, more type safety.  (Spoiler: it did not work
out that way.)

Adding non-nullable types to the language looks at first like the sort of "give
up something, get something" approach that has worked so well for JEP 401; by
giving up the ability for a reference to hold null, not only do we get semantic
benefits that improve safety, but we also expose opportunities to improve
performance.  It also felt at first like it was leaning into one of Java's
strengths -- static type safety.  

Assume for the remainder of this section that the type `String!` denotes "a
reference to a `String`, but must not be null", and similarly, the type
`String?` denotes "a reference to a `String`, for which `null` is an expected
and intended value."  What happens next?  

### Compatibility and its consequences

One of the primary benefits of a null-aware type system is that an API can be
explicit when a given API expects null or not.  If we had this capability, we
would surely want API owners to use it -- both new APIs and existing ones. Which
means that adding nullity markers should be source- and binary-compatible,
otherwise existing APIs would be reluctant or unable to join the nullity party.

The only credible way to make adding nullity markers binary compatible is for
`String` and `String!` and `String?` to translate them to the same thing in the
classfile, which is `Ljava/lang/String;` (more erasure for the erasure gods!)
This gives us binary compatibility, but creates the possibility of "null
pollution" in the same way that erased generics introduce the risk of heap
pollution: variables whose compile-time type suggests they are null-free may
still find themselves holding null at runtime, just as a `List<String>` may find
itself holding an `Integer`.  

Just as the need for binary compatibility limits how much we can trust the
contents of a variable at run time, the need for source compatibility limits how
much we can enforce at compile time.  If we were designing a null-aware type
system from scratch, then assigning directly from a `String?` to a `String!`
would almost surely be a compile-time error.  But if adding nullity markers must
be source compatible, then we can at best only issue a warning here.  (Suppose a
client has code `g(f())`, and the maintainer of `f` added `?` to its return
type and the maintainer of `g` added `!` to its parameter type.  Rejecting
assignment from `String?` to `String!` means we should also now reject the
composition `g(f())` of these, but that would mean that adding those null
markers was not source-compatible.) 

While a scheme like this might still be an acceptable compromise to get the
benefit of capturing intent with respect to nullity, we should be clear that we
have already given up one of the more fundamental benefits we had hoped to get
from a null-aware type system: static type safety.

### Dynamic null checks

We may not be able to have both compatibility and static type safety, but we can
have _dynamic_ null checks.  If a method is declared: 

    void m(String! s) { ... }

we can introduce a synthetic null _check_ on entry to the method.  This doesn't
prevent us from writing bad programs the way static checking does, but it does
allow us to detect bugs in such programs earlier, closer to to where the error
occurs.  Similarly, we can (with some help from the VM) enforce that nulls not
be _written_ to heap fields or arrays of null-restricted types.  This is a
useful feature, but it is probably not what most developers have in mind when
they say "why don't you just add bangs to Java."

Still, null checking on variables (especially parameters) can be quite valuable.
Marking a parameter as non-nullable makes code easier to read and reason about,
enables tools to generate better API documentation, and enables the compiler to
introduce dynamic checks.  (Let's keep this in mind for later: null restriction
is possibly more suited to  _variables_ than for _types_.)

### Generics

Generics were designed with the assumption that reference types are always
nullable.  This undermines our ability to say "now that we have null-restricted
types, we can just use these as generic type arguments", because some generic
classes have assumptions about nullity that would interfere with this.

To be clear, _most_ generic types do not have this problem; consider a simple
`Box` class:

    class Box<T> { 
        boolean isEmpty() { ... }
        void putIn(T value) { ... }
        T getOut() throws NoSuchElementException { ... }
    }

This class will only let you take out what you have previously put in, so if
what you put in is a `T`, what you take out will also be a `T`.  If you
instantate a `Box<String!>`, then the argument to `putIn` will be converted to
`String!` before calling `putIn`, and if it is null, will be rejected before
being put in the box.  If null is outside the value set of `T`, you won't get
nulls out.  This generic class is entirely well behaved when instantiated with
null-restricted type arguments.

Unfortunately, some generic types, such as `Map` and `Optional`, are not as
well-behaved.  `Map` takes advantage of the fact that `null` is a convenient
universal sentinel, when all possible instantiations of `V` include null: 

    interface Map<K, V> { 
        V get(K k);
        ...
    }

When presented with a key that is not in the map, `Map::get` returns `null`. But
if we have a `Map<String!, String!>`, then `null` is not a valid member of the
value set of `V`, and therefore returning `null` from `get` would be unsound.
`Map`, as currently written, is not compatible with null-restricted type
arguments.  This was not a problem when `Map` was written, but if we try to
introduce non-nullable reference types, we break the underlying assumption that
type variables are nullable, and all the code that was written with it.

`Optional` has a related problem in the other direction.

    class Optional<T> { 
        T orElse(T alternative) { ... }
        ...
    }

    Optional<String!> o = ...
    String? s = o.orElse(null);

This code will NPE before we can even call `Optional::orElse`, because the
parameter `null` cannot be converted to `String!`.  And yet, this is a totally
reasonable program to want to write.  

This problem is not insurmountable; there are obvious extensions to the language
that would allow such classes to be written in a fully parametric way: we can
allow `?` to be used on type variables and let `Map::get` return `V?`, at the
cost of some additional complexity.  But existing generic code would then have
to be updated to use this feature.  

So if we want to extend the types system to include null-restricted types, what
do we do about the possibility of generic classes that make contrary assumptions
about null?  Do we let clients instantiate `Map<String!, String!>`, and hope
they do not call `Map::get` before the author of `Map` gets around to updating
the API to reflect the new linguistic assumptions?  Or do we not allow clients
to instantiate generics with null-restricted types until the generic class opts
into an affirmative declaration of null-parametricity?  We could legitimately
choose either direction, but whichever we did, half the audience is likely to be
unhappy. 

### Arrays

The area with the greatest potential for exposing more flatness and density in
Java data structures is arrays, so surely null restriction must play nicely with
arrays.  

Just as `String!` and `String?` must erase to the same thing as `String`,
similarly `String![]` and `String?[]` must erase to the same things as
`String[]`.  But this is much more confusing; a putatively null-free `String`
can be cheaply null-checked and then we can have confidence about converting it
to a `String!`.  But ensuring that an array contains no nulls is much more
expensive, and as arrays are identity objects we cannot simply convert them to
an array of another type the way we do with scalars.  The effect of this is that
null restriction can at best be a _dynamic_ property of the array, one that is
set when the array is created, and having a variable of type `String![]` is at
best a statement of hope.  (As a side cost, the syntax of multi-dimensional
arrays is confusing; no one wants to have to think about types like
`String![]?[]![]`.)

### Emotional Java

So supposing we trudged forward, what would happen?  People would do a lot of
work to add `!` markers to their APIs, would have grand style debates about
where to use and not use `!`, and at the end of this big wave of churn, we would
likely find that most parameters and return types of most methods get a `!`.
And what does that tell us about the rest of the parameters?  Unfortunately,
nothing yet; in a method like:

    String m(String! a, int b) { ... }

what can we conclude from the fact that the return type has no `!`?  Sadly,
nothing; it could mean that nulls are expected here, but could also mean the
author forgot to annotate the return type.  So before we can reliably reason
about nullity, and without subjecting clients and maintainers to endless digging
and guessing, all the parameters and return types not marked with `!` will also
have to be marked with `?`.  The result might be called "Emotional? Java!", and
it is not a language that will make any Java developer happy.  So we would go
through a long and painful process of marking our code, during that process we
would still be unsure about any partially marked code, and then when we get to
fully marked code, we won't like the result!

The root of this problem is, of course, that Java picked the wrong default
(again.)  Most variables of type `String` are not intended to hold null;
intentionally-nullable is the exception, not the rule.  Some languages have had
the luxury of starting fresh with the benefit of hindsight and declaring
`String` to mean "non-nullable String" from day 1, meaning that developers only
have to mark the relatively few places where null is expected.

Of course, some will still suggest that we should "just" flip the default, even
though it would either break nearly all the Java code in existence, or would
effectively fork the language.  And while the end result might be desirable,
migrating an ecosystem to a different and incompatible default is no small task.
(`C#` is currently going through an experiment in whether it is possible to
migrate their ecosystem to non-null-by-default, allowing the nullity default to
be set on a per-module basis; we are watching with interest to see how this
plays out.)  And we must also bear in mind that nullity is a "side quest" for
Valhalla; we're only talking about it now because it is an impediment to
flattening. "Break all the Java code in the world" or "rebuild the entire
ecosystem" is pretty expensive for a side quest.

### Doesn't even get us that much flattening 

If the purpose of engaging in this side quest is to get more flattening, we
should also remember that null restriction alone buys us relatively little; it
only makes a difference when a value class wraps something whose footprint is
otherwise exactly the memory bus size, such as a `long`.  To get flattening
below that, we don't need it; above that, we still also have to engage with
atomicity.  (Null restriction on its own does help with density in more cases.)

## Summary: nullity control

The above is just a sketch of some of the problems we encountered with just one
of the null-restriction alternatives we explored.  Wherever we looked, the
outcome felt the same: these are not the droids we are looking for.  While any
one of these concerns might have been surmountable or something we could "just
live with", at some point the evidence was overwhelming: the payoff was too weak
for the degree of complexity, invasiveness, or incompleteness.  The resulting
language features promised more than they delivered; they were pervasive
throughout the language; they were disruptive for the ecosystem; and the end
result was unpleasant to use. 

Emotional? Java! was unpleasant to use for both a shallow and a deeper reason.
The shallow reason is obvious enough: the code was gummed up with nullity sigils
everywhere.  But more importantly: 

> Nullity is not important enough to warrant so much shelf space.

Sure, errant nulls are annoying, but are far from the biggest problem faced by
Java developers.  But having nullity infect every type use is too much "cure"
for a mild "disease"; having to think about "should it be null" at every turn
adds more mental load than it is worth.  (And, as we'll see in the next section,
it got worse.)

## Exploration: atomicity control

As we saw in the [previous installment][previous], if we want to flatten value
above 64 bits, we will have to do it the gorilla's way, and allow some degree of
relaxation of atomicity.  From the beginning, the core question of Valhalla has
been: if we want to achieve a flatter and denser layout, what code do we ask
users to write?  

We showed that in order to get the flattening we want for larger values, we need
to give up both nullability and atomicity.  Opting out of atomicity is unlike
any other language feature we've ever done; it is purely about choosing _less
safety_ in the hopes of maybe getting better performance.  But if we factor
nullity out into its own independent "knob", it is almost a forced move to then
try to factor atomicity out into its own knob too, and as language features go,
"make this object non-atomic" is a worse feature than even C's ill-fated
`register` keyword.  But we're getting ahead of ourselves, let's enumerate some
possibilities.  (Spoiler: they are all terrible (pun intended.))

### Why not "just" let everything tear?

One obvious possibility is just to say "let it all tear"; that all value classes
disavow ASUR (Atomicity Safety Under Race, as defined in the [previous
installment][previous]).  This might seem superficially attractive at first, as
it doesn't require introducing explicit support for atomicity, and one can
imagine being comforted by "atomicity failures only happen in programs that are
already broken (have data races)" or "users are already used to dealing with
non-thread-safe classes like `ArrayList`, this just means value classes are in
that boat too." 

Unfortunately, this would be a very confusing signal for Java developers.  It
took a long time for Java developers to truly appreciate how immutability is the
best path to thread safety (and other benefits); the legendary `@PLT_Hulk` once
joked that the entirety of "Java Concurrency in Practice" could be replaced with
the single sentence "Always make everything immutable".  And one of the benefits
of value classes is "automatic immutability."  To have this come at a
thread-safety cost would undermine this valuable and hard-won lesson.  

Further, atomicity failures are, subjectively, surprising and terrifying to most
Java developers; while plenty of things can already go wrong in incorrectly
synchronized programs, Java developers seem to put this hazard in a "new and
scarier" category -- and they're not wrong.  

Allowing value classes to "just tear" puts developers in a difficult situation;
disavowing identity should make classes safer, but if the only way to disavow
identity is to also disavow ASUR, this is just trading one safety hazard for a
much worse one.  Worse, the surprising bad behavior would only happen when such
a class is used in a null-restricted context, making yet another tenuous,
confusing linkage.  We surely do not want developers to have to reason about
"value classes give up identity, and are still thread-safe when nullable, but
become not safe (despite immutability!) when null-restricted".  And we don't
want developers to have to reason about _more_ categories and degrees of
thread-safety.  This is not the way to get to the flatness and density that
Valhalla wants, nor is it consistent with Java's focus on safety.  Finally,
giving up ASUR for all value classes means that no value class can truly defend
its invariants.  

### Why not "just" mark some value classes as non-atomic?

Many of the arguments in the previous section appealed to being a "bad lumping",
so it is reasonable to ask "what if we allowed some value classes to be marked
as `non-atomic`."  

This is better, but not all that much better.  This means that clients of a
class inherit whatever choice the class author made about the
atomicity-vs-flattenability tradeoff.  But what guidance can we give the class
authors about how to make that tradeoff?  Very little, because they often don't
know exactly how the class is going to be used.  And library authors who dont
opt into non-atomicity will surely get negative feedback from _someone_ about
"because you didn't make this choice, now my object won't flatten."  The likely
equilibrium here is that "lore" would develop that "you should always declare
value classes as `non-atomic`", which just dumps us back into the previous (bad)
choice.  

### Why not "just" mark variables as non-atomic?

If the class author does not know how the class will be used, surely the client
does.  So what if we treated `non-atomic` as a storage modifier, like
`volatile`?  This is better (since atomicity _is_ a storage property), but has a
different problem: clients can now break encapsulation that the class author
reasonably assumed it was in control of.  Suppose a class has a representational
invariant:

    value record LongRange(long start, long end) { 
        LongRange { 
            if (start > end)
                throw new IllegalArgumentException();
        }
    }

The author of this class may reasonably expect that they have done enough to
protect the representational invariant, but if a client could simply declare a
variable of type `LongRange` to be `non-atomic`, then clients could subvert
representational issues that class authors should be able to control.  

### Why not "just" do both?  

Both of the previous two approaches suffered from the same problem: that
relaxing atomicity means relaxing encapsulation, and that neither the class
author nor the client have all the information needed to ensure that this is
safe.  Classes are powerful abstractions, and we want to preserve this power.
But we also want to maintain a safe-by-default posture, and at the same time,
allow judicious, informed relaxation of atomicity where there is a clear
benefit.  This is a tricky balance.  

Which brings us to the next obvious idea, which is "two party consent": that the
class author can opt into the potential for, but not the requirement for,
non-atomicity, and the client can request, but not demand, non-atomicity.  This
is at least workable from a linguistic perspective, but unfortunately leads to a
terrible language to program in.  So let's try writing the code to compose a
flattenable values into a larger flattenable value:

    non-atomic value record ComplexDouble(double re, double im) { }

    // composing while preserving flattenability
    non-atomic value record ComplexPath(non-atomic ComplexDouble! from, 
                                        non-atomic ComplexDouble! to) { }

    // client
    non-atomic ComplexPath! path = ...

This example is about as simple as it gets, and yet is awful in so many ways. If
we thought Emotional? Java! was bad, this is worse; the endless parade of loud
markers for concerns we would prefer recede into the background (both nullity
and atomicity) is tedious for both writers and readers.  Worse, it is also
error-prone; forgetting any one of those bangs or `non-atomic` could prevent us
from getting the runtime properties we were hoping for.  And if a reader does
notice one of them is "missing", it is hard to tell whether it was a deliberate
choice or a mistaken omission.  But most importantly, it works against a
fundamental principle of language design, which is that languages should do
everything they can to encourage composition.  Having to reassert the properties
you need at every compositional step results in uglier and more error-prone
code.  

## Summary: atomicity control

Just as with nulls, what started with a sensible idea -- let's let developer opt
out of atomicity where needed, while remaining safe by default -- again spiraled
into something fairly unpleasant and unsatisfying.  While the result was not
intrinsically unworkable, and some of the challenges we have raised so far (and
these were just the highlights) are potentially individually surmountable, it
quickly becomes clear that in the aggregate, the costs are just too high and the
benefits too weak:

> Atomicity is not important enough to warrant so much shelf space.

So, are we cooked?  Not quite, but we may have to change directions.  Our
conclusion is that we've been attacking the problem the wrong way, trying to
invent a grand unified object model where each identifiable behavior is captured
in a single "knob", and let runtime characteristics like layout emerge from the
combination of knob settings.  This might be flexible and principled, but in
this case didn't make for a pleasant programming experience.

If there is a route out of this situation, it must strike a tricky balance: if
user abstractions are to opt out of nullability and atomicity, as primitives do,
we cannot do so sneakily, but also, we don't want programmers having to think
about them all the time either.  

In the next installment, we'll offer an alternative to the independent-knobs
approach explored here, one which draws more directly on the experience of Java
and other languages.  

[previous]: 03-gorilla.html