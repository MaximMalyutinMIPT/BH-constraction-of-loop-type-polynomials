# Loop-type Berglund–Hübsch Calabi–Yau Orbifolds: Classification and Construction

This repository contains two Wolfram Mathematica files for computing the complete classification of loop-type polynomials and implementing the algorithm for constructing Berglund–Hübsch (BH) Calabi–Yau (CY) orbifolds and their mirror pairs, accompanying the paper **"Loop-type Berglund–Hübsch Calabi–Yau orbifolds: classification and a three-generation candidate"**.

## Files in this repository

### 1. `CompleteClassification`
The file `CompleteClassification` implements the algorithm for finding the complete set of loop-type polynomials satisfying the CY condition. The algorithm itself is described in Section 4 (*"Complete classification of loop-type polynomials"*) of the paper *"Loop-type Berglund–Hübsch Calabi–Yau orbifolds: classification and a three-generation candidate"*. 

The code finds all **216** loop-type polynomials. Note that this set includes both the original polynomials (defined by the exponent matrix $A$) and their transposed counterparts (defined by the matrix $A^T$), which define the mirror orbifolds in the Berglund–Hübsch construction. All resulting mirror pairs are presented in Table A.1 and Table A.2 of the paper.

### 2. `Algorithm`
The file `Algorithm` implements the algorithm for constructing CY orbifolds and their mirror pairs for loop-type polynomials. To obtain the data—namely, the Euler characteristic (via the Vafa formula), the number of generations (via invariant deformations), and the number of singlets—one should use the module `Req[A, k, d, B]`, where:
* `A` is the exponent matrix of the polynomial,
* `k` are the weights of the weighted projective space,
* `d` is the sum of the weights `k` of the projective space,
* `B` is the inverse matrix of `A`.

To output the Euler characteristic via the Vafa formula, the number of generations via invariant deformations, or the number of singlets, place `chi`, `Ng`, or `n`, respectively, at the end of the module `Req[A, k, d, B]`. All obtained data match the results presented in Table A.1 and Table A.2 of the paper.
