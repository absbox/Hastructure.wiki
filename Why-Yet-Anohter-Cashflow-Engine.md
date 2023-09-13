structured finance involves hundreds of data types to reflect the real world transaction.

The tooling to model these types is a huge challenge. I've tried to pilot with Python or Clojure unfortunately, neither of them works as expected .

Even through both of them are elegant in some way and easy to model the real world objects, but dynamic typing is disaster when trying to introduce more types. The drawback can be tackled if more people was involved, but unfortunately it is not realistic for this non-profit library.

The only option remains is a strictly static typed language.

* C++/Java is too verbose on the grammar wise, people will spend much of time reading the code per-se while failed to focus on the business logic.

`Haskell` 's fantastic typing mechanism and pattern matching is perfect to handle hundreds of types in structured finance world . Its concise syntax would free user's energy and focus on business logic. 

BTW:  learning `Haskell` is easy ,don't be scared !
