Welcome to the tec-Poker wiki!

Boolean formula represents the logic that determines which poker hand is present in a 5-card collection.

## Understanding Boolean Poker Hand Evaluation

The formula represents a complete decision tree that evaluates a poker hand as a single Boolean expression. It uses logical operators to determine whether a hand qualifies as any of the standard poker hand categories, from highest to lowest:

1. Straight Flush
2. Four of a Kind
3. Full House
4. Flush
5. Straight
6. Three of a Kind
7. Two Pair
8. One Pair
9. High Card

## Variables in the Formula

The formula uses these variables:
- `S_i`: Suit of card i (1=Hearts, 2=Diamonds, 3=Clubs, 4=Spades)
- `V_i`: Value of card i (1=Ace, 2-10=Number cards, 11=Jack, 12=Queen, 13=King)
- Cards are indexed from 1 to 5

## The Boolean Logic Structure

The formula is structured as a series of conditions connected by OR operators (∨), with each condition representing a specific hand type. The formula evaluates to TRUE if any hand type condition is met.

### Example: Straight Flush

```
((S_1 = S_2) ∧ (S_2 = S_3) ∧ (S_3 = S_4) ∧ (S_4 = S_5) ∧ 
 (((V_1 + 1 = V_2) ∧ (V_2 + 1 = V_3) ∧ (V_3 + 1 = V_4) ∧ (V_4 + 1 = V_5)) ∨ 
  ((V_1 = 1) ∧ (V_2 = 10) ∧ (V_3 = 11) ∧ (V_4 = 12) ∧ (V_5 = 13)) ∨
  ((V_1 = 1) ∧ (V_2 = 2) ∧ (V_3 = 3) ∧ (V_4 = 4) ∧ (V_5 = 5))))
```

This part checks for a straight flush by requiring:
- All cards are the same suit: `(S_1 = S_2) ∧ (S_2 = S_3) ∧ (S_3 = S_4) ∧ (S_4 = S_5)`
- AND the values form a sequence, with special cases for A-5 and 10-A straights

### Example: Four of a Kind

```
((V_1 = V_2) ∧ (V_2 = V_3) ∧ (V_3 = V_4) ∧ (V_1 ≠ V_5)) ∨
((V_1 = V_2) ∧ (V_2 = V_3) ∧ (V_1 = V_5) ∧ (V_1 ≠ V_4)) ∨
...
```

This part checks for four of a kind by considering all possible combinations of 4 identical values out of 5 cards.

## Complete Evaluation Process

The formula systematically checks for each hand type in order from highest to lowest. For example:
1. It first evaluates whether the hand is a straight flush
2. If not, it evaluates whether it's four of a kind
3. If not, it evaluates whether it's a full house
4. And so on...

## Why Boolean Logic for Poker Evaluation?

Using Boolean algebra provides several advantages:
1. **Formal Logic**: The formula encodes the complete decision process in formal logic
2. **Deterministic**: For any given hand, exactly one condition will evaluate to TRUE
3. **Algorithmic**: Can be translated directly into code for computer evaluation

## Application in Programming

While this algebraic representation is comprehensive, in actual programming implementations, programmers typically use more efficient algorithms rather than directly translating this formula. However, this Boolean representation serves as the mathematical foundation for those algorithms.

The formula can be quite lengthy because it must enumerate all possible card combinations for each hand type. For example, there are multiple ways to have "two pair" depending on which positions the paired cards occupy.



```
def poker_hand_to_boolean_formula():
    """
    This function returns a comprehensive Boolean formula for evaluating poker hands.
    The formula is represented as a single algebraic equation.
    
    Variables:
    - S_i: Suit of card i (1=Hearts, 2=Diamonds, 3=Clubs, 4=Spades)
    - V_i: Value of card i (1=Ace, 2-10=Number cards, 11=Jack, 12=Queen, 13=King)
    - We consider 5 cards (i ∈ {1,2,3,4,5})
    """
    
    # The formula below evaluates to TRUE if the hand matches any valid poker hand
    # Hand types are ordered from highest to lowest value
    
    formula = """
    # Complete Boolean Formula for Poker Hand Evaluation:
    
    IsPokerHand =
    
    # Straight Flush (same suit AND sequential values)
    ((S_1 = S_2) ∧ (S_2 = S_3) ∧ (S_3 = S_4) ∧ (S_4 = S_5) ∧ 
     (((V_1 + 1 = V_2) ∧ (V_2 + 1 = V_3) ∧ (V_3 + 1 = V_4) ∧ (V_4 + 1 = V_5)) ∨ 
      ((V_1 = 1) ∧ (V_2 = 10) ∧ (V_3 = 11) ∧ (V_4 = 12) ∧ (V_5 = 13)) ∨
      ((V_1 = 1) ∧ (V_2 = 2) ∧ (V_3 = 3) ∧ (V_4 = 4) ∧ (V_5 = 5))))
    
    ∨ # OR
    
    # Four of a Kind (four cards with same value)
    ((V_1 = V_2) ∧ (V_2 = V_3) ∧ (V_3 = V_4) ∧ (V_1 ≠ V_5)) ∨
    ((V_1 = V_2) ∧ (V_2 = V_3) ∧ (V_1 = V_5) ∧ (V_1 ≠ V_4)) ∨
    ((V_1 = V_2) ∧ (V_1 = V_4) ∧ (V_1 = V_5) ∧ (V_1 ≠ V_3)) ∨
    ((V_1 = V_3) ∧ (V_3 = V_4) ∧ (V_3 = V_5) ∧ (V_1 ≠ V_2)) ∨
    ((V_2 = V_3) ∧ (V_3 = V_4) ∧ (V_3 = V_5) ∧ (V_1 ≠ V_2))
    
    ∨ # OR
    
    # Full House (three of a kind AND a pair)
    (((V_1 = V_2) ∧ (V_2 = V_3) ∧ (V_4 = V_5) ∧ (V_1 ≠ V_4)) ∨
     ((V_1 = V_2) ∧ (V_2 = V_4) ∧ (V_3 = V_5) ∧ (V_1 ≠ V_3)) ∨
     ((V_1 = V_2) ∧ (V_2 = V_5) ∧ (V_3 = V_4) ∧ (V_1 ≠ V_3)) ∨
     ((V_1 = V_3) ∧ (V_3 = V_4) ∧ (V_2 = V_5) ∧ (V_1 ≠ V_2)) ∨
     ((V_1 = V_3) ∧ (V_3 = V_5) ∧ (V_2 = V_4) ∧ (V_1 ≠ V_2)) ∨
     ((V_1 = V_4) ∧ (V_4 = V_5) ∧ (V_2 = V_3) ∧ (V_1 ≠ V_2)) ∨
     ((V_2 = V_3) ∧ (V_3 = V_4) ∧ (V_1 = V_5) ∧ (V_1 ≠ V_2)) ∨
     ((V_2 = V_3) ∧ (V_3 = V_5) ∧ (V_1 = V_4) ∧ (V_1 ≠ V_2)) ∨
     ((V_2 = V_4) ∧ (V_4 = V_5) ∧ (V_1 = V_3) ∧ (V_1 ≠ V_2)) ∨
     ((V_3 = V_4) ∧ (V_4 = V_5) ∧ (V_1 = V_2) ∧ (V_1 ≠ V_3)))
    
    ∨ # OR
    
    # Flush (all same suit)
    ((S_1 = S_2) ∧ (S_2 = S_3) ∧ (S_3 = S_4) ∧ (S_4 = S_5) ∧
     ¬(((V_1 + 1 = V_2) ∧ (V_2 + 1 = V_3) ∧ (V_3 + 1 = V_4) ∧ (V_4 + 1 = V_5)) ∨ 
        ((V_1 = 1) ∧ (V_2 = 10) ∧ (V_3 = 11) ∧ (V_4 = 12) ∧ (V_5 = 13)) ∨
        ((V_1 = 1) ∧ (V_2 = 2) ∧ (V_3 = 3) ∧ (V_4 = 4) ∧ (V_5 = 5))))
    
    ∨ # OR
    
    # Straight (sequential values, not all same suit)
    (¬(S_1 = S_2 = S_3 = S_4 = S_5) ∧
     (((V_1 + 1 = V_2) ∧ (V_2 + 1 = V_3) ∧ (V_3 + 1 = V_4) ∧ (V_4 + 1 = V_5)) ∨ 
      ((V_1 = 1) ∧ (V_2 = 10) ∧ (V_3 = 11) ∧ (V_4 = 12) ∧ (V_5 = 13)) ∨
      ((V_1 = 1) ∧ (V_2 = 2) ∧ (V_3 = 3) ∧ (V_4 = 4) ∧ (V_5 = 5))))
    
    ∨ # OR
    
    # Three of a Kind (three cards with same value, not full house)
    (((V_1 = V_2) ∧ (V_2 = V_3) ∧ (V_1 ≠ V_4) ∧ (V_1 ≠ V_5) ∧ (V_4 ≠ V_5)) ∨
     ((V_1 = V_2) ∧ (V_2 = V_4) ∧ (V_1 ≠ V_3) ∧ (V_1 ≠ V_5) ∧ (V_3 ≠ V_5)) ∨
     ((V_1 = V_2) ∧ (V_2 = V_5) ∧ (V_1 ≠ V_3) ∧ (V_1 ≠ V_4) ∧ (V_3 ≠ V_4)) ∨
     ((V_1 = V_3) ∧ (V_3 = V_4) ∧ (V_1 ≠ V_2) ∧ (V_1 ≠ V_5) ∧ (V_2 ≠ V_5)) ∨
     ((V_1 = V_3) ∧ (V_3 = V_5) ∧ (V_1 ≠ V_2) ∧ (V_1 ≠ V_4) ∧ (V_2 ≠ V_4)) ∨
     ((V_1 = V_4) ∧ (V_4 = V_5) ∧ (V_1 ≠ V_2) ∧ (V_1 ≠ V_3) ∧ (V_2 ≠ V_3)) ∨
     ((V_2 = V_3) ∧ (V_3 = V_4) ∧ (V_2 ≠ V_1) ∧ (V_2 ≠ V_5) ∧ (V_1 ≠ V_5)) ∨
     ((V_2 = V_3) ∧ (V_3 = V_5) ∧ (V_2 ≠ V_1) ∧ (V_2 ≠ V_4) ∧ (V_1 ≠ V_4)) ∨
     ((V_2 = V_4) ∧ (V_4 = V_5) ∧ (V_2 ≠ V_1) ∧ (V_2 ≠ V_3) ∧ (V_1 ≠ V_3)) ∨
     ((V_3 = V_4) ∧ (V_4 = V_5) ∧ (V_3 ≠ V_1) ∧ (V_3 ≠ V_2) ∧ (V_1 ≠ V_2)))
    
    ∨ # OR
    
    # Two Pair (two different pairs)
    (((V_1 = V_2) ∧ (V_3 = V_4) ∧ (V_1 ≠ V_3) ∧ (V_1 ≠ V_5) ∧ (V_3 ≠ V_5)) ∨
     ((V_1 = V_2) ∧ (V_3 = V_5) ∧ (V_1 ≠ V_3) ∧ (V_1 ≠ V_4) ∧ (V_3 ≠ V_4)) ∨
     ((V_1 = V_2) ∧ (V_4 = V_5) ∧ (V_1 ≠ V_4) ∧ (V_1 ≠ V_3) ∧ (V_4 ≠ V_3)) ∨
     ((V_1 = V_3) ∧ (V_2 = V_4) ∧ (V_1 ≠ V_2) ∧ (V_1 ≠ V_5) ∧ (V_2 ≠ V_5)) ∨
     ((V_1 = V_3) ∧ (V_2 = V_5) ∧ (V_1 ≠ V_2) ∧ (V_1 ≠ V_4) ∧ (V_2 ≠ V_4)) ∨
     ((V_1 = V_3) ∧ (V_4 = V_5) ∧ (V_1 ≠ V_4) ∧ (V_1 ≠ V_2) ∧ (V_4 ≠ V_2)) ∨
     ((V_1 = V_4) ∧ (V_2 = V_3) ∧ (V_1 ≠ V_2) ∧ (V_1 ≠ V_5) ∧ (V_2 ≠ V_5)) ∨
     ((V_1 = V_4) ∧ (V_2 = V_5) ∧ (V_1 ≠ V_2) ∧ (V_1 ≠ V_3) ∧ (V_2 ≠ V_3)) ∨
     ((V_1 = V_4) ∧ (V_3 = V_5) ∧ (V_1 ≠ V_3) ∧ (V_1 ≠ V_2) ∧ (V_3 ≠ V_2)) ∨
     ((V_1 = V_5) ∧ (V_2 = V_3) ∧ (V_1 ≠ V_2) ∧ (V_1 ≠ V_4) ∧ (V_2 ≠ V_4)) ∨
     ((V_1 = V_5) ∧ (V_2 = V_4) ∧ (V_1 ≠ V_2) ∧ (V_1 ≠ V_3) ∧ (V_2 ≠ V_3)) ∨
     ((V_1 = V_5) ∧ (V_3 = V_4) ∧ (V_1 ≠ V_3) ∧ (V_1 ≠ V_2) ∧ (V_3 ≠ V_2)) ∨
     ((V_2 = V_3) ∧ (V_4 = V_5) ∧ (V_2 ≠ V_4) ∧ (V_2 ≠ V_1) ∧ (V_4 ≠ V_1)) ∨
     ((V_2 = V_4) ∧ (V_3 = V_5) ∧ (V_2 ≠ V_3) ∧ (V_2 ≠ V_1) ∧ (V_3 ≠ V_1)) ∨
     ((V_2 = V_5) ∧ (V_3 = V_4) ∧ (V_2 ≠ V_3) ∧ (V_2 ≠ V_1) ∧ (V_3 ≠ V_1)))
    
    ∨ # OR
    
    # One Pair (just one pair)
    (((V_1 = V_2) ∧ (V_1 ≠ V_3) ∧ (V_1 ≠ V_4) ∧ (V_1 ≠ V_5) ∧ 
      (V_3 ≠ V_4) ∧ (V_3 ≠ V_5) ∧ (V_4 ≠ V_5)) ∨
     ((V_1 = V_3) ∧ (V_1 ≠ V_2) ∧ (V_1 ≠ V_4) ∧ (V_1 ≠ V_5) ∧ 
      (V_2 ≠ V_4) ∧ (V_2 ≠ V_5) ∧ (V_4 ≠ V_5)) ∨
     ((V_1 = V_4) ∧ (V_1 ≠ V_2) ∧ (V_1 ≠ V_3) ∧ (V_1 ≠ V_5) ∧ 
      (V_2 ≠ V_3) ∧ (V_2 ≠ V_5) ∧ (V_3 ≠ V_5)) ∨
     ((V_1 = V_5) ∧ (V_1 ≠ V_2) ∧ (V_1 ≠ V_3) ∧ (V_1 ≠ V_4) ∧ 
      (V_2 ≠ V_3) ∧ (V_2 ≠ V_4) ∧ (V_3 ≠ V_4)) ∨
     ((V_2 = V_3) ∧ (V_2 ≠ V_1) ∧ (V_2 ≠ V_4) ∧ (V_2 ≠ V_5) ∧ 
      (V_1 ≠ V_4) ∧ (V_1 ≠ V_5) ∧ (V_4 ≠ V_5)) ∨
     ((V_2 = V_4) ∧ (V_2 ≠ V_1) ∧ (V_2 ≠ V_3) ∧ (V_2 ≠ V_5) ∧ 
      (V_1 ≠ V_3) ∧ (V_1 ≠ V_5) ∧ (V_3 ≠ V_5)) ∨
     ((V_2 = V_5) ∧ (V_2 ≠ V_1) ∧ (V_2 ≠ V_3) ∧ (V_2 ≠ V_4) ∧ 
      (V_1 ≠ V_3) ∧ (V_1 ≠ V_4) ∧ (V_3 ≠ V_4)) ∨
     ((V_3 = V_4) ∧ (V_3 ≠ V_1) ∧ (V_3 ≠ V_2) ∧ (V_3 ≠ V_5) ∧ 
      (V_1 ≠ V_2) ∧ (V_1 ≠ V_5) ∧ (V_2 ≠ V_5)) ∨
     ((V_3 = V_5) ∧ (V_3 ≠ V_1) ∧ (V_3 ≠ V_2) ∧ (V_3 ≠ V_4) ∧ 
      (V_1 ≠ V_2) ∧ (V_1 ≠ V_4) ∧ (V_2 ≠ V_4)) ∨
     ((V_4 = V_5) ∧ (V_4 ≠ V_1) ∧ (V_4 ≠ V_2) ∧ (V_4 ≠ V_3) ∧ 
      (V_1 ≠ V_2) ∧ (V_1 ≠ V_3) ∧ (V_2 ≠ V_3)))
    
    ∨ # OR
    
    # High Card (no other hand type)
    ((V_1 ≠ V_2) ∧ (V_1 ≠ V_3) ∧ (V_1 ≠ V_4) ∧ (V_1 ≠ V_5) ∧
     (V_2 ≠ V_3) ∧ (V_2 ≠ V_4) ∧ (V_2 ≠ V_5) ∧
     (V_3 ≠ V_4) ∧ (V_3 ≠ V_5) ∧ (V_4 ≠ V_5) ∧
     ¬(S_1 = S_2 = S_3 = S_4 = S_5) ∧
     ¬(((V_1 + 1 = V_2) ∧ (V_2 + 1 = V_3) ∧ (V_3 + 1 = V_4) ∧ (V_4 + 1 = V_5)) ∨ 
        ((V_1 = 1) ∧ (V_2 = 10) ∧ (V_3 = 11) ∧ (V_4 = 12) ∧ (V_5 = 13)) ∨
        ((V_1 = 1) ∧ (V_2 = 2) ∧ (V_3 = 3) ∧ (V_4 = 4) ∧ (V_5 = 5))))
    """
    
    # The single-line version of the formula (without comments and newlines)
    single_line_formula = """
    IsPokerHand = ((S_1 = S_2) ∧ (S_2 = S_3) ∧ (S_3 = S_4) ∧ (S_4 = S_5) ∧ (((V_1 + 1 = V_2) ∧ (V_2 + 1 = V_3) ∧ (V_3 + 1 = V_4) ∧ (V_4 + 1 = V_5)) ∨ ((V_1 = 1) ∧ (V_2 = 10) ∧ (V_3 = 11) ∧ (V_4 = 12) ∧ (V_5 = 13)) ∨ ((V_1 = 1) ∧ (V_2 = 2) ∧ (V_3 = 3) ∧ (V_4 = 4) ∧ (V_5 = 5))))) ∨ ((V_1 = V_2) ∧ (V_2 = V_3) ∧ (V_3 = V_4) ∧ (V_1 ≠ V_5)) ∨ ((V_1 = V_2) ∧ (V_2 = V_3) ∧ (V_1 = V_5) ∧ (V_1 ≠ V_4)) ∨ ((V_1 = V_2) ∧ (V_1 = V_4) ∧ (V_1 = V_5) ∧ (V_1 ≠ V_3)) ∨ ((V_1 = V_3) ∧ (V_3 = V_4) ∧ (V_3 = V_5) ∧ (V_1 ≠ V_2)) ∨ ((V_2 = V_3) ∧ (V_3 = V_4) ∧ (V_3 = V_5) ∧ (V_1 ≠ V_2)) ∨ (((V_1 = V_2) ∧ (V_2 = V_3) ∧ (V_4 = V_5) ∧ (V_1 ≠ V_4)) ∨ ((V_1 = V_2) ∧ (V_2 = V_4) ∧ (V_3 = V_5) ∧ (V_1 ≠ V_3)) ∨ ((V_1 = V_2) ∧ (V_2 = V_5) ∧ (V_3 = V_4) ∧ (V_1 ≠ V_3)) ∨ ((V_1 = V_3) ∧ (V_3 = V_4) ∧ (V_2 = V_5) ∧ (V_1 ≠ V_2)) ∨ ((V_1 = V_3) ∧ (V_3 = V_5) ∧ (V_2 = V_4) ∧ (V_1 ≠ V_2)) ∨ ((V_1 = V_4) ∧ (V_4 = V_5) ∧ (V_2 = V_3) ∧ (V_1 ≠ V_2)) ∨ ((V_2 = V_3) ∧ (V_3 = V_4) ∧ (V_1 = V_5) ∧ (V_1 ≠ V_2)) ∨ ((V_2 = V_3) ∧ (V_3 = V_5) ∧ (V_1 = V_4) ∧ (V_1 ≠ V_2)) ∨ ((V_2 = V_4) ∧ (V_4 = V_5) ∧ (V_1 = V_3) ∧ (V_1 ≠ V_2)) ∨ ((V_3 = V_4) ∧ (V_4 = V_5) ∧ (V_1 = V_2) ∧ (V_1 ≠ V_3))) ∨ ((S_1 = S_2) ∧ (S_2 = S_3) ∧ (S_3 = S_4) ∧ (S_4 = S_5) ∧ ¬(((V_1 + 1 = V_2) ∧ (V_2 + 1 = V_3) ∧ (V_3 + 1 = V_4) ∧ (V_4 + 1 = V_5)) ∨ ((V_1 = 1) ∧ (V_2 = 10) ∧ (V_3 = 11) ∧ (V_4 = 12) ∧ (V_5 = 13)) ∨ ((V_1 = 1) ∧ (V_2 = 2) ∧ (V_3 = 3) ∧ (V_4 = 4) ∧ (V_5 = 5))))) ∨ (¬(S_1 = S_2 = S_3 = S_4 = S_5) ∧ (((V_1 + 1 = V_2) ∧ (V_2 + 1 = V_3) ∧ (V_3 + 1 = V_4) ∧ (V_4 + 1 = V_5)) ∨ ((V_1 = 1) ∧ (V_2 = 10) ∧ (V_3 = 11) ∧ (V_4 = 12) ∧ (V_5 = 13)) ∨ ((V_1 = 1) ∧ (V_2 = 2) ∧ (V_3 = 3) ∧ (V_4 = 4) ∧ (V_5 = 5))))) ∨ (((V_1 = V_2) ∧ (V_2 = V_3) ∧ (V_1 ≠ V_4) ∧ (V_1 ≠ V_5) ∧ (V_4 ≠ V_5)) ∨ ((V_1 = V_2) ∧ (V_2 = V_4) ∧ (V_1 ≠ V_3) ∧ (V_1 ≠ V_5) ∧ (V_3 ≠ V_5)) ∨ ((V_1 = V_2) ∧ (V_2 = V_5) ∧ (V_1 ≠ V_3) ∧ (V_1 ≠ V_4) ∧ (V_3 ≠ V_4)) ∨ ((V_1 = V_3) ∧ (V_3 = V_4) ∧ (V_1 ≠ V_2) ∧ (V_1 ≠ V_5) ∧ (V_2 ≠ V_5)) ∨ ((V_1 = V_3) ∧ (V_3 = V_5) ∧ (V_1 ≠ V_2) ∧ (V_1 ≠ V_4) ∧ (V_2 ≠ V_4)) ∨ ((V_1 = V_4) ∧ (V_4 = V_5) ∧ (V_1 ≠ V_2) ∧ (V_1 ≠ V_3) ∧ (V_2 ≠ V_3)) ∨ ((V_2 = V_3) ∧ (V_3 = V_4) ∧ (V_2 ≠ V_1) ∧ (V_2 ≠ V_5) ∧ (V_1 ≠ V_5)) ∨ ((V_2 = V_3) ∧ (V_3 = V_5) ∧ (V_2 ≠ V_1) ∧ (V_2 ≠ V_4) ∧ (V_1 ≠ V_4)) ∨ ((V_2 = V_4) ∧ (V
```

