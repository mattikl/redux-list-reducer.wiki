## TODO

* [ ] real world example (expected D&D behavior with `hover`, saving to API, use localStorage as DB)
* [x] error handling & safety checks
* [x] validate `params`
* [x] a version that uses ImmutableJs
* [x] example app: editing of players using `toggleProperty`

### Questions

* what to do to errors inside the reducer?
* should `undefined` be an acceptable state for listreducer denoting that the state has not yet been retrieved from an API?
* should `Immutable.Record` be used instead of `Immutable.Map`? How would the user initialize the state in this case? With some helpers from listreducer?