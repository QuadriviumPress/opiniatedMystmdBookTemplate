---
title: Interactive content
---

# Interactive content

MyST can render code cells and rich scientific content. This starter keeps the
toolchain lightweight, while leaving room to add Jupyter kernels or custom
plugins when your book needs them.

## A small example

```{card} Predict the output
:class: qp-prediction

Arrange dots in rows of one, two, three, and four. How many dots would you
need for ten rows? Make a prediction before reading the code.
```

`````{figure}
:label: fig:starter:triangles

````{grid} 1 2 2 2
```{grid-item}
![Six dots in three rows of one, two, and three dots](../images/triangle-3.svg)
```
```{grid-item}
![Ten dots in four rows of one, two, three, and four dots](../images/triangle-4.svg)
```
````

Adding a fourth row increases the total from six dots to ten.
`````

```{code-block} python
:caption: A short Python example

def triangular_number(n):
    return n * (n + 1) // 2

print(triangular_number(10))
```

The deployed site is also a Progressive Web App. After a reader visits pages,
the service worker retains them for offline reading. The offline screen covers
pages that have not yet been cached.

## Check the pattern

Problems use an `{exercise}` directive. The worked answer is a `{solution}`
dropdown bound to that label.

```{exercise}
:label: ex:starter:triangular

What is the tenth triangular number, using the function above?
```

```{solution} ex:starter:triangular
:label: sol:starter:triangular
:class: dropdown

`triangular_number(10)` is 55.
```

## Use the figures to check your reasoning

In {ref}`fig:starter:triangles`, each new row contributes one more dot than
the row above it. Draw two copies of the four-row triangle. Turn one upside
down and fit them together to make a rectangle.

```{exercise}
:label: ex:starter:rectangle

What are the dimensions of the rectangle? How does the same construction
explain the division by two in the code?
```

```{solution} ex:starter:rectangle
:label: sol:starter:rectangle
:class: dropdown

The rectangle has four rows of five dots. Each triangle contains half of
the 20 dots. For $n$ rows, each pair of complementary rows has $n+1$ dots,
so one triangle contains $n(n+1)/2$ dots.
```
