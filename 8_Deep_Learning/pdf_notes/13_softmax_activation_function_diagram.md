# Softmax Activation Function

## Purpose

Softmax is used in the **output layer** for **multi-class classification**, where exactly one class must be picked. It turns raw scores into probabilities that add up to 1.

## Formula

```
Softmax(yᵢ) = e^(yᵢ) / (e^(y₀) + e^(y₁) + ... + e^(yₙ₋₁))
```

- `yᵢ` is the raw score for class `i`
- `n` is the number of classes
- `e` is Euler's number (about 2.718)

## Diagram

```mermaid
flowchart LR
    C["Cat: -1"] --> E
    D["Dog: 0"] --> E
    M["Monkey: 3"] --> E
    H["Horse: 5"] --> E

    subgraph S["Softmax layer"]
        direction TB
        E["1. Calculate e^y"] --> A["2. Add all: 169.8666"]
        A --> V["3. Divide each by the total"]
    end

    V --> PC["Cat: 0.2%"]
    V --> PD["Dog: 0.6%"]
    V --> PM["Monkey: 11.8%"]
    V --> PH["Horse: 87.4% (prediction)"]
```

## Worked example

Raw scores: Cat = -1, Dog = 0, Monkey = 3, Horse = 5

### Step 1: Raise e to the power of each score

```
Cat:    e^(-1) =   0.3679
Dog:    e^0    =   1.0000
Monkey: e^3    =  20.0855
Horse:  e^5    = 148.4132
```

### Step 2: Add them all

```
0.3679 + 1.0000 + 20.0855 + 148.4132 = 169.8666
```

### Step 3: Divide each value by the total

| Class | Calculation | Probability | Percent |
|---|---|---|---|
| Cat | 0.3679 / 169.8666 | 0.0022 | 0.2% |
| Dog | 1.0000 / 169.8666 | 0.0059 | 0.6% |
| Monkey | 20.0855 / 169.8666 | 0.1182 | 11.8% |
| **Horse** | 148.4132 / 169.8666 | **0.8737** | **87.4%** |

### Step 4: Pick the highest probability

The probabilities add up to 1 (100%). **Horse** is the prediction.

## Sigmoid or softmax?

| Problem | Output activation |
|---|---|
| Binary classification | Sigmoid |
| Multi-class (exactly one class) | Softmax |
| Multi-label (several can be true) | Sigmoid on each output |
