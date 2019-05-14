This page centrally documents some commonly cited design decisions that come up
in various feature requests and language proposals.  However, note that these
decisions are not set in stone and we're open to changing our minds.  The
purpose of this page is not to bless any particular design decisions but rather
to make them easier to discover so that you don't learn about them late in the
language design process.

These decisions usually fall into one of the following categories:

* Artifacts of the language's minimalist origin

  The original author of the language (Gabriel Gonzalez) added very few starting
  features to the language, mainly because it's easier to add features than to
  take them away.  If you see a missing feature, maybe that's just because the
  language started out cautious and perhaps now's the time to shake things up.

* Promoting strongly-typed programming idioms

  Dhall promotes use of the type system to make "invalid states
  unrepresentable".  Not only do we add support for strongly typed programming
  idioms, but we also avoid adding support for language features which promote
  weakly typed idioms.  In other words, we strive to design the language so that
  best practices are the path of least resistance and preferably the only
  available path.

* Marketing

  In this context, "marketing" doesn't mean advertising, but rather means
  designing the language around a specific use case (i.e. market) in order to
  gain mainstream traction and adoption.

  Dhall's current "marketing" focuses on displacing YAML (especially in the
  context of ops-related tools) and some language features are tailored towards
  that use case.  Sometimes we'll turn down a feature request if it adds
  complexity to the language without getting us any closer to displacing YAML.

## Comparisons

There are no comparison operators in the language, except for equality on Booleans.  This is an intentional choice to push users to model their domain data as more powerful types (such as unions) rather than rely on conditionals.

## Text Manipulation

The only text manipulation allowed is concatenation, to avoid trying to treat text as having structure.  If a user needs structure, there are structured data types.

## Arithmetic

There is no arithmetic on integers or floating point numbers.  Natural numbers support only addition and multiplication.  This is because these operations are well-defined at all points, whereas division or subtraction of naturals are not.