Basic implementation:

```c++
    template<typename T>
    int partition(vector<T>& xs, int start, int end) {
        T pivot = xs[start];  // (a)
        int left = start - 1;
        int right = end + 1;
        while(true) {
            do {++left;} while(xs[left] < pivot);  // (b)
            do {--right;} while(xs[right] > pivot);  // (c)
            if(left >= right) return right;  // (d)
            swap(xs[left], xs[right]);  // (e)
        }
    }
```

Notes:
1. In (a) it is important to select `left` as pivot, so in (b) and (c) we don't need boundary checks - pivot naturally guards boundaries.
    - after the first `while` iteration, (e) ensures that pivot is to the right of `left` and some `x < pivot` is to the left of `right`.
2. In (d) returns right, and not left, because `left` was incrementing and stopped where `xs[left] >= pivot`. 
    - If `xs[left] == pivot`, then `right` decrementing stopped at `xs[right] == pivot` and `left == right`, and everything to the left of `right` is `< pivot`. 
    - If `xs[left] > pivot`, then `right` decrementing stopped at `xs[left-1] < pivot`, and so everything left of `right` is `< pivot` again. 
    - In any case every element in `xs[start..right]`, including both endpoints, is `<= pivot`, but it's not guaranteed that `pivot` is in `xs[start..right]`.
