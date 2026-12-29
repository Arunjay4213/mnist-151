# MNIST in 151 bytes

```python
from numpy import*
d=gradient
p=argmin([*b" u@(:&hIWY!Wra./QZK1I-ffSx{3*}skoQS+&zwO0z&SsG}].b%Sv~"]**c_[11:21]@fft.irfftn(X*d(d(X**.8))).T[:3,:3].flat)
```

`X` is one 28x28 uint8 image. `p` is the predicted digit. It gets 9,538 of the 10,000 MNIST test images right (95.38%).

## Constraints

- Plain Python, no golfing language
- Every byte counts: the import, the weights and the line breaks
- Raw pixels in, with no preprocessing outside the program
- No compressed or hidden code (`exec`, `eval`, unzipping)
- Printable ASCII and newlines only
- NumPy is the only import
- No weight files or other data

Needs 64-bit default integers (NumPy 2 on a 64-bit system), because the weights come from integer overflow.
