[Envelopes](https://en.wikipedia.org/wiki/Envelope_(music)) in Fugue are created with `env-gen`, which takes an envelope definition and gate and produces a control signal that can be used to control other operators.

```clojure
(def attack (ratom 0.3))
(def decay (ratom 0.5))
(def sustain (ratom 0.7))
(def release (ratom 1.2))
(def gate (keypress-gate "g"))
(def filter-env-amt (ratom 200))
(def filter-cutoff (ratom 400))

(let [envdef (adsr attack sustain decay release)
      filter-env (env-gen envdef gate)]
  (-> (saw 440)
      (filter filter-env)
      (out)))

;; ==> synthdef
```

Like other operators, the envelope definitions and env-gen can take any control signal as parameters.