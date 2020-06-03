# Custom type shapes with @dfu.shape

Many types in DFU use custom type rendering in the generated documentation. This page describes the syntax of the `@dfu.shape` template strings, and describes which types they should apply to.

## Shape template strings

The `@dfu.shape` tag is a block-level tag whose sole argument is a template string. For example,

```
@dfu.shape "(%0) %.->. %^1"
```

The form of a template string is composed of literal characters, which are rendered unchanged in the documentation, and substitutions. Valid substitutions are

- `%###`: The number `###` is the index of a type parameter to the documented type. This substitution is
replaced with the corresponding actual type argument.
- `%^###`: This substitution only has meaning for _witness types_. That is, those that extends `K1` or `K2`.
When the witness type is used in an `App` type, this substitution is replaced with the actual type argument
of the `App` type with the index `###`.
- `%.LinkName.`: A link to the documented type is attached to the text `LinkName` (which may be any string). The special text `Type` inserts the name of the type, and the special text `Mu` inserts the name of the enclosing type. In all other cases the text is rendered literally.
- `[`, `]`: These characters are replaced with the characters `<`, `>`, respectively.

The entire template string may optionally be quoted. Quoting the template string is never required, but it may prevent an IDE from trying to format the template string.

### Examples

Below are some examples of template strings and their rendered form.

```java
public interface FunctionType<A, B> {
  /** @dfu.shape "(%0) %.->. %^1" */
  public interface ReaderMu<A> {}
}

// FunctionType.ReaderMu<S> ==> (S) -> _
// App<FunctionType.ReaderMu<S>, R> ==> (S) -> R

/** @dfu.shape %.Type. %0 */
public interface Functor<F, Mu> {
  /** @dfu.shape %.Mu. %^1 */
  public interface Mu {}
}

// Functor<T, ?> ==> Functor T
// Functor.Mu ==> Functor _
```

## Types that use custom rendering

The following type hierarchies use custom rendering (link location underlined).

- Functions. Function types of the form `Function*<T..., R>` are rendered as <code>(T...) <u>-&gt;</u> R</code>
- Type classes. Type classes are interfaces that extend `Kind1` or `Kind2`. The form `TypeClass<F, C..., Mu>` is rendered as <code><u>TypeClass</u>&lt;C...&gt; F</code>

Examples:
- `FunctionType<A, B>` should render as `(A) -> B`
- `CartesianLike<T, C, Mu>` should render as `CartesianLike<C> T`
- `DataResult<R>` should not use custom rendering

`Mu` nested types use the same custom rendering as their enclosing types, with type parameters not present in the Mu type using `%^###` substitutions.

Examples:
- `FunctionType<A, B>.ReaderMu<A>` should render as `(A) -> _`
- `CartesianLike<T, C, Mu>.Mu<C>` should render as `CartesianLike<C> _`
- `DataResult<R>.Mu` should render as `DataResult<_>`