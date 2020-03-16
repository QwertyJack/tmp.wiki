```
section question1

variable U : Type
variables A B C : U → Prop

theorem question1 : (∀ z, A z ∧ B z → C z) → ((∃ y, A y ∧ B y) → (∃ x, A x ∧ C x)) :=
assume l1 : ∀ z, A z ∧ B z → C z,
assume l2 : ∃ y, A y ∧ B y,
exists.elim l2
(assume t : U,
 assume l3 : A t ∧ B t,
 exists.intro t (and.intro (and.left l3) (l1 t l3))
)

end question1

section question4

variable U : Type
variables P : U → Prop
variables T : U → U → Prop

theorem question4 : (∀ x, P x → ∀ y, ¬ T y x) → (∀ x, ∀ y, T y x → ¬ P x) :=
assume l1 : ∀ x, P x → ∀ y, ¬ T y x,
assume u v : U,
have l2 : P u → ∀ y, ¬ T y u, from l1 u,
assume l3 : T v u,
assume l4 : P u,
have l5 : ∀ y, ¬ T y u, from l2 l4,
(l5 v l3)

end question4
```