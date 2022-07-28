**implicit_vmix.F**

This subroutine solves the vertical mixing using implicit methods.

Dependencies

* inverse
* multip
* max_min_tracer
* dgetrf
* dgetri

If C(:) is the one-dimension array and A(:,:) is the square matrix containing the geometry of the problem such as
the coefficient of mixing, grid spacing etc., then the mixed array of C(:) is taken as
C(:) = (C:) x inverse(A)


