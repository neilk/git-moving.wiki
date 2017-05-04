Welcome to the git-moving wiki!

Todo

## install language tokenizer

## fix diff algorithm thusly, with a model of characters that is normalized to spans

two passes for each animation
- we have a conceptual model of each char in: order, x, y, color, character
- when we do a diff, we do a pass which generates animations for each char
- conceptually, we calculate each character's delta in x, y, color, opacity 
- 2nd pass groups items where deltas are identical. ideally we should be able to group chats that are translating x, y similarly but retain same color as before. each has conceptual range of chars from c1 to c2
- in dom, iterate over all characters and split them into corresponding spans. may be necessary to split spans that already exist due to styling. change spans to absolute positioning
- animate them. in the "flying" animation, an entering span fades in from nothing, an exiting span disappears
- pass over dom again to "heal" it from all such animation spans (only ones left are needed for styling). may need to merge remaining spans. or, simply regenerate it from scratch