- status: incomplete _development version only_
- version: 3.x
- follows from: --

## Roles and Partners

Sometimes, even within the same [client type](Client-Types-v3), the
same step should behave differently depending on the _role_ that each
player assumes in that particular game step.

For example, in the same game step of an ultimatum game, one player is
making an offer (role = 'BIDDER') and the other one is waiting to
receive it (role = 'RESPONDENT').

It is possible to define roles and to automatically assign them (_only
matching in pairs supported_) as explained in the code example below.


### Logic code

Match the players in pairs so that each player meets his or her
partner once in the role of 'BIDDER' and once in the role of
'RESPONDENT.' If many rounds are played, the matching is repeated in
cycle.

```javascript
stager.extendStep('step1_bidder', {
    matcher: {
        // Available roles in this stage.
        // Will be automatically assigned according to the matching algorithm.
        roles: [ 'BIDDER', 'RESPONDENT', 'SOLO' ],
        // The matching algorithm: 'random' or 'roundrobin'.
        match: 'roundrobin',
        // If there are more rounds in the stage than possible
        // matches between players, specifies  what to do when
        // all matches are used.
        cycle: 'repeat_invert', // Or: 'repeat', 'mirror', 'mirror_invert'.
        // rounds: 2, // default: as many as required in stage
        // n: pl.size(),
        // skipBye: false // default
        // sayPartner: true // default
    }
});

### Player code

```javascript
stager.extendStep('step1_bidder', {
    roles: {
        BIDDER: {
            frame: 'bidder.html',
            cb: function() {
                // Make an offer of 50 to the RESPONDENT.
                node.say('OFFER', this.partner, 50);
            }
        },
        RESPONDENT: {
            init: function() {                    
                node.game.offerReceived = null;
            },
            frame: 'resp.html',
            cb: function() {
               // Do different stuff.
            }
        },
        SOLO: {
            frame: 'solo.html',
            cb: function() {
                // Do stuff if I am not matched with any one,
                // for example if the number of players is odd.
            }
        }
    }
});
```

```javascript

By default `role` and a `partner` are valid only within a step, unless
diversely specified.
        
```javascript
stager.extendStep('step2_respondent', {
    // Role and partner meaning:
    //   - falsy      -> delete (default),
    //   - true       -> keep current value,
    //   - string     -> as is (must exist),
    //   - function   -> must return null or a valid role name
    role: function() { return this.role },
    partner: function() { return this.partner },
    roles: {
        RESPONDENT: {
            timeup: function() {
                node.game.resTimeup();
            },
            cb: function() {                
                // Say to BIDDER the offer was rejected.
                node.say('REJECT', this.partner);
            }
        },
        BIDDER: {
            cb: function() {
                // Do stuff.
            }
        },
        SOLO: {
            cb: function() {
                // Keep doing stuff alone...
            }
        }
    }
});
```

## Sources

* [MatcherManager](https://github.com/nodeGame/nodegame-client/blob/roles/lib/matcher/MatcherManager.js)
* [Matcher](https://github.com/nodeGame/nodegame-client/blob/roles/lib/matcher/Matcher.js)
* [Roler](https://github.com/nodeGame/nodegame-client/blob/roles/lib/matcher/Roler.js)
