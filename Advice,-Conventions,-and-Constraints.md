* Don't include commas (`,`) in `Backend` names

* If your app needs to track the previous version of something (e.g., a document), and doing so by client-stated chronological order is insufficient (perhaps because multiple people are updating a document in real-time), tag the new version of the Row with `prevversionrow:${id_of_the_previous_version}`

* (TODO: Possible add similar comment here about `lastseenrow:...` that is useful for, say, chat rooms)

* It is never useful to strip off the `id:` from an ID-tag to get just the UUID; _always handle the ID-tag as a whole_, never the UUID by itself