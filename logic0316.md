```lean
theorem question1 (U) (A B C : U → Prop) :
    (∀ z, A z ∧ B z → C z) → ((∃ y, A y ∧ B y) → (∃ x, A x ∧ C x)) :=
assume h1,
assume h2,
exists.elim h2
(assume x,
 assume h3,
 exists.intro x
 (and.intro (and.left h3)
  (have h4: A x ∧ B x → C x, from h1 x,
   h4 h3
  )
 )
)

open classical
-- classical is required

theorem question3 (U) (P : U → Prop) :
    ¬ (∀ x, P x) → (∃ y, ¬ P y) :=
assume h1, by_contradiction $
assume h2,
h1
(assume x, by_contradiction $
 assume h3,
 h2 (exists.intro x h3)
)

theorem question4 (U) (P : U → Prop) (T : U → U → Prop) :
    (∀ x, P x → ∀ y, ¬ T y x) → (∀ x, ∀ y, T y x → ¬ P x) :=
assume h1,
assume u v : U,
have l1 : P u → ∀ y, ¬ T y u, from h1 u,
assume h2,
assume h3,
have l2 : ∀ y, ¬ T y u, from l1 h3,
(l2 v h2)
```