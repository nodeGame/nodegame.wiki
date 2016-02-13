- status: complete
- version: 1.x _Development_
- follows from: [Views](Views-v1)

## Overview

Matching players is a new feature supported only in the development
version of nodeGame for the moment. The api is limited to matching
players into _pairs_. A default round robin algorithm is already
implemented, but custom matches can be plugged into the api easily, as
explained below.

### Matcher API example

First, import the Matcher class into your code.

```javascript
var Matcher = node.Matcher;
var matcher = new Matcher();
```

Then select the algorithm to generate the matches and additional
options (`roundrobin` is the only option for now).

```javascript
matcher.generateMatches('roundrobin', 4); 
```

Then set the ids of the players in your game. By default, the ids are
randomly assigned, but other assignment rules can be defined.

```javascript
matcher.setIds([ 'a', 'b', 'c', 'd' ])
```

Then match the ids of the players into the round robin tournament
selected before.

```javascript
matcher.match();
// The whole tournament schedule is defined as follow:
[ 
  // Round 1.
  [ ['a', 'b'], ['c', 'd'] ],
  // Round 2.
  [ ['c', 'b'], ['a', 'd'] ],
  // Round 3.
  [ ['c', 'a'], ['b', 'd'] ]
] 
```

Call getMatch to receive the next match.

```javascript
matcher.getMatch(); // Returns ['a', 'b']g
matcher.getMatch(); // Returns ['c', 'd']
matcher.getMatch(); // Returns ['c', 'b']
// When all the matches are exhausted null will be returned
```

### Matcher API advanced

#### Round robin get specific matches

It is possible to request specific matches by passing parameters to
the `getMatch` method.

```javascript
matcher.getMatch(1,1); // ['c', 'b']
matcher.getMatch(3,1); // null
```

#### Round robin get all matches of a round

It is possible to get all the matches of a round by leaving out the
second parameter to `getMatch`

```javascript
matcher.getMatch(1); // [ ['c', 'b'], ['a', 'd'] ]
```

#### Round robin get all matches of a round as key-value pairs

To get all the matches of a round in one object use the
`getMatchObject` method, with or without the round parameter.

```javascript
matcher.getMatchObject(); // {a: 'b', c: 'd' }
matcher.getMatchObject(1); // { c: 'b', a: 'd' }
```

#### Round robin tournaments with odd number of participants

The round robin scheduler accept two options: the number of players
and a configuration object. Available options for the configuration
objects are:

  - `bye`: 100 (Default: -1)
  - `skypBye`: true/false (Default: false)

When creating tournaments with an odd number of participants, one
player will be unpaired in each round, that is for that round he/she
will receive a _bye_. The `bye` option controls the symbol used to
create the tournament schedule for dummy players. The `skypBye`
options controls whether or not to include pairs with dummy players in
the final schedule.

#### Round robin tournaments with custom id assignment

By default, the specified ids will be randomly placed into the
tournament schedule. However, if a special assignment is required, it
is possible to specify an assigner callback

```javascript
matcher.setAssignerCb(function(ids) {
    return [ ids[1], ids[2], ids[0] ];
});
```

The assigner callback is called before performing a matching. The
order of the ids inside the array returned by the functions determines
how the players are assigned to the schedule.


#### Round robin tournaments with missing id

In case less ids than tournament participants are set, participants
without an id get assigned the same id, by default equal to 'bot'. To
change the default assignment

```javascript
matcher.init({ missingId: 'miss' });
```

## Next Topics

* Next:
  [Learn how to implement client types for your game](Client-Types-v1)
