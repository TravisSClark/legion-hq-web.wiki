The big and imminent change w 2.6 and beyond are the new cards. Let's figure out the best way to track them moving forward. 

There are 3 overall approaches which make sense to me (other ideas welcome, of course):

### Painful, perfect data entry for full backwards compatibility

In our cards, make history look like this:

...
history :[ 
  { "v": "2.6.0", "points":55, "notes": "New card. Added keyword, lost keyword" },
{ "v": "2.5.6", "points":60},
{ "v": "2.4.0", "added": true}
]

And thus, with markup like this, you could let a user pick *any* Legion version and build for it. 

Pros:
Badass

Cons: 
Pain in the ass


### Make new cards entries for new cards, toggle then on new/old mode. See the llb-merge branch

### Add new cards to existing ones
Could be as "simple" as adding a URL value to the history approach above, though stuff like keywords gets tricky there



### Other things to think on impacted by a new/old toggle besides cards.json:

The points chips used for displaying a unit's cost, pulling the right points in for calc (OK solve for this on llb-merge)

Changing keyword definitions


### More stuff to think about re cards

Do we want to pull in the LegionPFP data and allow LHQ to display card and weapon stats? (We sort of have derelict code for this idea in places on the app and cards.json)

Would be good to see if there's stuff to clean out and restructure. E.g. remove or hierarch card stats not relevant to listbuilding dep on what we decide for card stats
Remove 'id' as a redundant field.
Remove 'prevCost' or other values that aren't in use or are ambiguous, e.g. 'What version(s) does prevCost refer to?'

Helper scripts - e.g. get dinged for bad upgrade/keyword names at build time. Get dinged for adding "Detachment" keyword without a target id for it, etc