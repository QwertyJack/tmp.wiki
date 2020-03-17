```lean
theorem Equivalence1 (A B : Prop) :
    (A → B) → (¬ A ∨ B) :=
-- classical should be used
assume h,
or.cases_on (classical.em A)
(assume a : A,
 or.intro_right _ $ h a
) $
 assume na : ¬ A,
 or.intro_left _ na


theorem Equivalence2 (A B : Prop) :
    (¬ A ∨ B) → (A → B) :=
assume h,
assume a,
h.cases_on
(false.elim ∘ absurd a
-- assume blabla, false.elim (absurd a blabla)
) $ id
```