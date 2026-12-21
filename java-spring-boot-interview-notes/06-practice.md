# Coding practice and mock interview

| Exercise | Approach | Cases to cover |
| --- | --- | --- |
| First and last target positions in a sorted array | Binary search for the first element at least the target and the first greater than it. Time O(log n), space O(1). | Empty input, every element matches, target missing. |
| Merge and sort three integer arrays descending | Concatenate primitive streams, sort once, and reverse the result in place. Time O(n log n) for a comparison sort. | Empty arrays, negative values, duplicates. |
| Remove English vowels and reverse remaining text | Filter English vowels case-insensitively and reverse the retained sequence. Time O(n). | Empty input, all vowels, mixed case. Agree on Unicode requirements. |
| Convert an integer to Roman numerals | Greedily consume descending value-symbol pairs including IV, IX, XL, XC, CD, and CM. | Confirm the usual accepted range 1–3999. |
| Count words and rank the most common | Use a frequency map, then sort by count and a deterministic tie-breaker. For small k use a bounded heap. | Case normalization, punctuation, ties, k greater than distinct count. |

## Binary search walkthrough

```java
static int[] findRange(int[] sorted, int target) {
    int first = boundary(sorted, target, false);
    if (first == sorted.length || sorted[first] != target) {
        return new int[] {-1, -1};
    }
    return new int[] {first, boundary(sorted, target, true) - 1};
}

static int boundary(int[] sorted, int target, boolean strictlyGreater) {
    int low = 0;
    int high = sorted.length;
    while (low < high) {
        int mid = low + (high - low) / 2;
        if (sorted[mid] < target || (strictlyGreater && sorted[mid] == target)) {
            low = mid + 1;
        } else {
            high = mid;
        }
    }
    return low;
}
```

## 45-minute mock interview

- **10 minutes** Explain a mutable map key bug, then choose a safe shared map update.
- **10 minutes** Trace a Spring MVC request and explain how a same-object call affects transaction propagation.
- **10 minutes** Diagnose a paginated endpoint with N+1 selects and rising connection acquisition time.
- **10 minutes** Implement and test a binary search boundary with duplicates.
- **5 minutes** Describe one project decision, the alternatives considered, and how you measured the outcome.
