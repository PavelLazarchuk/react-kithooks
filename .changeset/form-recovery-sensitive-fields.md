---
'react-kithooks': minor
---

`useFormCrashRecovery` no longer writes secrets to disk by default. Fields whose name reads as a credential or payment secret (`password`, `passcode`, `pin`, `otp`, `cvv`/`cvc`, `cardNumber`/`ccNumber`, `token`, `secret`, `ssn`, `iban`, matched by whole words, acronyms included) are dropped from the draft at any depth, including inside a `Map`. In development the first draft that loses such a field logs a `console.warn`. Pass `sensitive: false` to keep the previous behavior, or a `(field) => boolean` to use your own check. A form value with a cycle no longer breaks saving.
