Dhall has some design choices that are worth documenting.

# Comparisons

There are no comparison operators in the language, except for equality on Booleans.  The is in intentional choice to push users to model their domain data as more powerful types (such as unions) rather than rely on conditionals.

# Text Manipulation

The only text manipulation allowed is concatenation, to avoid trying to treat text as having structure.  If a user needs structure, there are structured data types.

# Arithmetic

There is no arithmetic on integers or floating point numbers.  Natural numbers support only addition and multiplication.  This is because these operations are well-defined at all points, whereas division or subtraction of naturals are not.