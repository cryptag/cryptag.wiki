* Don't include commas (`,`) in `Backend` names

* If your app needs to track the previous version of something (e.g., a document), and doing so by client-stated chronological order is insufficient (perhaps because multiple people are updating a document in real-time), tag the new version of the Row with `prevversionrow:${id_of_the_previous_version}`

* (TODO: Possible add similar comment here about `lastseenrow:...` that is useful for, say, chat rooms)