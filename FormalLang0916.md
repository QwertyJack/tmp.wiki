```txt
Prob 1

Let A is the former and B is the latter.

(a) No. r1r1r1r1r2r1 is in B but not in A.
(b) No. r1r2r2 is in A but not in B.
(c) No. empty string is in B but not in A.
(d) Yes. A is all strings that contains at least one r2 or one r1; B is the same.
(e) Yes. Let's prove all strings s is in A. Consider the length of the string `s`:
  0: s = empty. s is in r1*r2* obviously.
  1: s = r1 or s = r2. s is in r1*r2* obviously.
  >=2: if s contains both r1 and r2, then s must contains r2r1 or r1r2, so s is in A.
       if s contains only r1 or only r2, then s is in r1*r2*. Also s is in A.
(f) Yes. r1* is contained in (r1 + r2)*, so that B contains A. Let's prove A contains B,
  which is all stirngs s that contains at least one r2. Consider the first place X in s where
  s2 occurs, then location [0, X) in s must be s1, so that s[0, X] is in r1*r2, then s is in A.
(g) No. r2r2 is in A not in B.

===

Prob 2

(a) (b + ab*a)ab*

q0 = q1a + q0b = q1ab*
q1 = q1b + q0a = q1b + q1ab*a = q1(b + ab*a) = (b + ab*a)*

Then we have q0 = (b + ab*a)ab*

(b) a*

q2 / q3 has no in-edge and both of them are not final state nor initial stat,
so that we can remove both q2 and q3.

q0 = e
q1 = q0a + q1a + q3a = (q0a)a* = a*

target = q0 + q1 = e + a* = a*

(c) e + ab + abaa(ba)*

q3 has no out-edge and q3 is not a final state neither initial stat, so we can remove q3 safely.

q0 = e
q1 = q0a = a
q4 = q1b = ab
q2 = q4a + q5b = aba + q5b
q5 = q2a = abaa + q5ba = abaa(ba)*

s = q0 + q4 + q5 = e + ab + abaa(ba)*

===

Prob 3

(1) NFA: --> ((q0))
    DFA: --> ((q0))

(2) NFA: --> ((q0)) -
                ^   |
                |----
    DFA: --> ((q0)) -
                ^   |
                |----
(3) NFA: --> (q0) --a-> ((q1))
    DFA: --> (q0) --a-> ((q1))
(4) NFA: --> (q0) --0-> ((q1))
               |----1-> ((q2))
    DFA: --> (q0) --0-> ((q1))
               |----1->
                          /--- e ----
(5)                       v          \
    NFA: --> (q0) --e-> (q1) --00-> (q2) --e-> ((q3))
               |                                 ^
               ----------------------------------/  

    DFA: --> ((q0)) --00---
               ^          |
               |-----------
                                      /--- e ---
(6)                                  v          \
    NFA: --> (q0) --a--> (q1) --e-> (q1) --b-> (q2) --e-> ((q3))
                           |                                 ^
                           ----------------------------------/
    DFA: --> (q0) --a--> ((q0)) --b--
                            ^       |
                            |--------

```