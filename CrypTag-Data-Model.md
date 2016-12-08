Big picture: data is stored in Rows, and each Row is tagged with several tags (generally 5-10).

- **TagPairs**
  - Each TagPair consists of a _PlainTag_ and a _RandomTag_
  - A _PlainTag_ is human-readable, human-meaningful, and often human-created (e.g., "type:password")
  - A _RandomTag_ is a randomly-generated string (e.g., "b0u5mxpzq") that is paired with a _PlainTag_

- **Rows**
  - A Row consists of _data_ and one or more _RandomTags_
  - In most cases, a Row's filename is made up of several dash-separated _RandomTags_ (e.g., "go05xs0wv-lm8h37784-4w9dd4jm6-1r2aj7jsr-dyavuh7jn-5tj69nrqc-51jydlqk3")