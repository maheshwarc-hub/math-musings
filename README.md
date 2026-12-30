# math-musings
A collection of mathematical curiosities, deceptively simple problems, and explorations in mathematical and computational reasoning.

## Explorations

- [001 — The Modulo Challenge](001-modulo-challenge.md)
- [002 — Ellipse Modeling for Cost-Constrained Routing](#002--ellipse-modeling-for-cost-constrained-routing)

## 002 — Ellipse Modeling for Cost-Constrained Routing

Can a simple geometric shape help solve a complex engineering optimization problem?

Given two fixed points A and B, find an intermediate point P such that the total cost of traveling from A to P and then to B equals a predefined value C. When cost is measured in Euclidean distance units, this becomes an ellipse:

**d(A, P) + d(P, B) = C**

With A and B as the two foci, every point on the ellipse satisfies the same total cost constraint.

**[Try the interactive ellipse playground](https://maheshwarc-hub.github.io/math-musings/ellipse-modeling/)** — drag P along the ellipse, change the desired cost, and watch the distances update in real time.

Interestingly, this classical geometric concept also has applications in semiconductor physical synthesis optimization. My co-inventor, Sabya Das, and I explored an application of this modeling approach in our patent:

[US10540463B1 — Placement of delay circuits for avoiding hold violations](https://patents.google.com/patent/US10540463B1/en), issued January 21, 2020.

The playground illustrates classical ellipse mathematics, not an implementation of the patented invention.
