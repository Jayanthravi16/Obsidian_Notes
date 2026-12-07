Parser - bottom up and top down

bottom up it is of 3 types 
- shift reduce
- operator precedence
- lr (further divided into 3)

top down 
- ll (1) parsing

## SLR 

Simple Left to Right 

- augmented grammar
- LR (0) items (Canonical LR(0) Collection )
- Follow sets 
- Action and Goto Parsing
- Stack to Perform shift reduce

## Grammar
S -> CC
C -> cC
C -> d

## Augmented Grammar 

S' -> S
S -> CC
C -> cC
c -> d

## LR(0) items

**closure or goto function** : it is created by placing a dot '.' at the different position in the production.

S -> .CC
C -> .cC
C -> .d


## Grammar 2

E -> E + T / T
T -> T * F/F
F -> (E)/ id

**sol** : 
E' -> E
E -> E + T
E -> T
T -> T * F
T -> F
F -> (E)
F -> id



	
