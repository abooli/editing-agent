# Filler Word Detection

## Filler Word List

```javascript
const fillerWords_en = ['um', 'uh', 'ah', 'er', 'hmm', 'oh', 'well'];
```

## Deletion Boundary

```
WRONG: delete the filler word's own timestamp range (filler.start – filler.end)
       → may clip the tail of the previous word

RIGHT: delete from previous word's end to next word's start
       → (prevWord.end – nextWord.start)
```

## User Preference

Keep some "um"s as natural transitions — don't delete all of them.
