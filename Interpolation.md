Problem: given a set of points:

[[img/points_small.png|Input points]]

Need to construct a function that contains given points.  

There are infinite number of solutions. 2 example solutions that satisfy our conditions:

[[img/linear_small.png]] 
[[img/cubic_small.png]]

This is what interpolation all about. Interplotaion is a construction of a function that contains predefined set of points in 2d and 3d (actually any D but we work only with 2 and 3). This is not a strict math definition. For strict definition check [Wikipedia article](http://en.wikipedia.org/wiki/Interpolation). 
There are infinite number of ways to build interpolation functions. `incanter-interpolation` module provides following kinds of interpolation: linear spline, polynomial, cubic spline, cubic hermite spline, B-spline, linear least squares.

## Table Of Contents

* [API](#API)
* [interpolate](#interpolate)
  * [Linear](#Linear)
  * [Polynomial](#Polynomial)
  * [Cubic](#Cubic)
  * [Cubic hermite](#Cubic-hermite)
  * [Linear least squares](#Linear-least-squares)
* [interpolate-parametric](#interpolate-parametric)
  * [Linear](#Linear-param)
  * [Polynomial](#Polynomial-param)
  * [Cubic](#Cubic-param)
  * [Cubic hermite](#Cubic-hermite-param)
  * [Linear least squares](#Linear-least-squares-param)
  * [B-spline](#B-spline-param)
  * [Common options](#Common-options-param)
* [interpolate-grid](#interpolate-grid)
  * [Bilinear](#Bilinear-grid)
  * [Polynomial](#Polynomial-grid)
  * [Bicubic](#Bicubic-grid)
  * [Bicubic hermite](#Bicubic-hermite-grid)
  * [Linear least squares](#Linear-least-squares-grid)
  * [B-surface](#B-surface-grid)
  * [Common options](#Common-options-grid)

<a name="API"/>
## API

There are 3 public functions in `incanter.interpolation` namespace:

```clojure
(interpolate points type & options)

(interpolate-parametric points type & options)

(interpolate-grid points type & options)
```

See next parts of the tutorial for detail description. 

<a name="interpolate"/>
## interpolate

`interpolate` builds a function *f(x) = y* based on input points *(x, y)*.  

It supports following kinds of interpolation: `:linear, :polynomial, :cubic, :cubic-hermite, :linear-least-squares`.  

Basic usage:

```clojure
(require '[incanter.interpolation :refer :all])
            
(def ^:dynamic points [[0 0] [1 3] [2 0] [5 2] [6 1] [8 2] [11 1]])

(def interp (interpolate points :linear))

(interp 0)   ; 0.0
(interp 0.5) ; 1.5
```

Define function for plotting function as well as input points:

```clojure
(require '[incanter
           [charts :as charts]
           [core :as core]])
           
(defn plot [fn]
  (-> (charts/function-plot fn 0 11)
      (charts/add-points (map first points)
                         (map second points))
      (core/view)))
```

<a name="Linear"/>
### Linear

Linear interpolation is the simplest kind of interpolation here. It's basically connects all points using straight lines. [Wikipedia article.](http://en.wikipedia.org/wiki/Linear_interpolation)

```clojure
(plot (interpolate points :linear))
```
[[img/linear.png]]

<a name="Polynomial"/>
### Polynomial

Polynomial interpolation builds a polynomial of degree n-1 that contains all input points. [Wikipedia article.](http://en.wikipedia.org/wiki/Polynomial_interpolation)

```clojure
(plot (interpolate points :polynomial))
```

[[img/polynomial.png]]

Polynomial interpolation is pretty unstable when n is not small. Let's use updated `points` vector with 3 new points:

```clojure
(binding [points [[0 0] [1 3] [2 0] [3 3] [4 2] [5 2] [6 1] [7 4] [8 2] [11 1]]]
  (plot (interpolate points :polynomial)))
```

[[img/polynomial_unstable.png]]

You can see that function has large negative values at the right side. Don't use polynomial interpolation for large n or choose xs for your points very carefully (you can use [Chebyshev nodes](http://en.wikipedia.org/wiki/Chebyshev_nodes)).

<a name="Cubic"/>
### Cubic

Cubic spline is a piece-wise function that consists of cubic polynomials. Every pair of neighbours polynomials has same values on common border as well as first and second derivatives. 

```clojure
(plot (interpolate points :cubic))
```

[[img/cubic.png]]

Cubic spline can be little customised by specifying boundaries conditions:  
1 Natural conditions (default). Second derivatives on left and right ends of a function are equals to 0.  
```clojure
(interpolate points :cubic :boundaries :natural)
; which is equilavent to 
(interpolate points :cubic)
```
<br/>
2 Closed conditions. First and second derivates on the left end of a function equal to first and second derivatives on the right end. It can help to create "loop" effect. You'll see looped function in `interpolate-parametric` section.

```clojure
(plot (interpolate :cubic :boundaries :closed))
```
[[img/cubic_closed.png]]

<a name="Cubic-hermite"/>
### Cubic hermite

Cubic Hermite spline similar to cubic spline. The difference is that it constructs function using values and first derivatives in given nodes. By default first derivatives are approximated and don't need to be passed explicitly. [Wikipedia article.](http://en.wikipedia.org/wiki/Cubic_Hermite_spline)

```clojure
(plot (interpolate points :cubic-hermite))
```

[[img/cubic_hermite.png]]

You can specify first derivatives explicitly:

```clojure
; left image
(plot (interpolate points :cubic-hermite 
                          :derivatives [1 1 1 1 1 1 1]))
            
; right image
(plot (interpolate points :cubic-hermite
                          :derivatives [-1 -1 -1 -1 -1 -1 -1]))
```

[[img/hermite_1.png]] [[img/hermite_minus_1.png]]

<a name="Linear-least-squares"/>
### Linear least squares 

Linear least squares (LLS) is not exactly interpolation but rather approximation of a set of points. LLS builds a linear combination of base functions such that sum of distances from input points to result function is minimal possible. [Wikipedia article.](http://en.wikipedia.org/wiki/Linear_least_squares_(mathematics))  
Example: let's approximate our points using quadratic polynomial.

```clojure
; define basis functions
; basis functions defined as a function that takes 1 argument x and returns n values
; we want to get quadratic polynomial - it means we need basis functions 1, x, x^2
(defn basis [x] [1 x (* x x)])

(plot (interpolate :linear-least-squares :basis basis))
```

[[img/lls_square.png]]

There are 2 built-in basis: polynomial and B-spline. Polynomial basis is 1, x, x^2, x^3, etc. About B-spline you can read in `interpolate-parametric` section. Example of usage:

```clojure
; approximate points using linear equation
; to do this we need 2 basis functions: 1 and x
; so use built-in polynomial basis with 2 first functions:
(plot (interpolate :linear-least-squares
                   :basis :polynomial :n 2))
```

[[img/lls_linear.png]]

<a name="interpolate-parametric"/>
## interpolate-parametric

`interpolate-parametric` builds a parametric function *f(t)*. This function defines a curve that contains input points. Function defined in range [0, 1].

It supports following kinds of interpolation: `:linear, :polynomial, :cubic, :cubic-hermite, :linear-least-squares, :b-spline`.


```clojure
(require '[incanter.interpolation :refer :all])

(def points [[0 10] [2 13] [4 10] [2 5] [0 0] [-2 5] [-4 10] [-2 13] [0 10]])

(def interp (interpolate-parametric points :linear))

(interp   0) ; [0 10]
(interp 0.5) ; [0  0]
(interp   1) ; [0 10]
```
Define function for plotting parametric function as well as input points:

```clojure
(require '[incanter
           [charts :as charts]
           [core :as core]])
           
(defn plot [fn]
  (-> (charts/parametric-plot fn 0 1)
      (charts/add-points (map first points)
                         (map second points))
      (core/view)))
```
<a name="Linear-param"/>
### Linear

```clojure
(plot (interpolate-parametric points :linear))
```
[[img/linear_parametric.png]]

<a name="Polynomial-param"/>
### Polynomial

```clojure
(plot (interpolate-parametric points :polynomial))
```

[[img/polynomial_parametric.png]]

Chebyshev nodes are used in parametric interpolation so result function is pretty stable. 

<a name="Cubic-param"/>
### Cubic

```clojure
; natural boundaries conditions (left image)
(plot (interpolate-parametric points :cubic))

; closed boundareis conditions (right image)
(plot (interpolate-parametric points :cubic :boundaries :closed))
```

[[img/cubic_parametric_natural_small.png]]
[[img/cubic_parametric_closed_small.png]]

<a name="Cubic-hermite-param"/>
### Cubic hermite

```clojure
(plot (interpolate-parametric points :cubic-hermite))
```

[[img/cubic_hermite_parametric.png]]

You can also use `:derivatives` option as in `interpolate`.

<a name="Linear-least-squares-param"/>
### Linear least squares 

```clojure
(plot (interpolate-parametric points :linear-least-squares :basis :polynomial :n 2)) 
```

[[img/lls_parametric.png]]

<a name="B-spline-param"/>
### B-spline

B-spline is another kind of approximation. It constructs smooth curve resembling input points. [Wikipedia article.](http://en.wikipedia.org/wiki/B-spline)

```clojure
(plot (interpolate-parametric points :b-spline))
```

[[img/b_spline.png]]

You can control "smoothness" by specifying spline degree:

```clojure
(doseq [degree [1 2 3 (count points)]]
  (plot (interpolate-parametric points :b-spline :degree degree)))
```
[[img/b_spline_1_small.png]] [[img/b_spline_2_small.png]]
[[img/b_spline_3_small.png]] [[img/b_spline_n_small.png]]  
<br/>
Default degree is 3.  
If degree is equals to number of points then B-spline becomes Bezier curve.

<a name="Common-options-param"/>
### Common options

You can change parameter range from [0, 1] to whatever you want by using `:range` options:

```clojure
(def interp (interpolate-parametric points :linear :range [-1 1]))

(interp -1) ; [0 10]
(interp  0) ; [0  0]
(interp  1) ; [0 10]
```

<a name="interpolate-grid"/>
## interpolate-grid

`interpolate-grid` is similar to `interpolate-parametric` but uses grid of points. It is defines function *f(x,y)* that defines surface. Default function range is [0, 1]x[0, 1].

It supports following kinds of interpolation: :bilinear, :polynomial, :bicubic, :bicubic-hermite, :linear-least-squares, :b-surface.

```clojure
(require '[incanter.interpolation :refer :all])

(def grid [[0 1 2]
           [3 4 5]
           [6 7 8]])

(def interp (interpolate-grid grid :bilinear))

(interp    0   0) ; 0.0
(interp    1   1) ; 8.0
(interp  0.5 0.5) ; 4.0
(interp 0.25   1) ; 6.5
```

Incanter has no support for viewing surfaces so there will be no function. For viewing was used [quil](http://github.com/quil/quil) with [HE_Mesh](http://hemesh.wblut.com/). Check [this](https://github.com/nbeloglazov/incanter-interpolation-examples/tree/master/surfaces) app.

Note that grid used in code examples and grid used in image examples are different.

<a name="Bilinear-grid"/>
### Bilinear

```clojure
(interpolate-grid grid :bilinear)
```

[[img/3d_bilinear.png]]

<a name="Polynomial-grid"/>
### Polynomial

```clojure
(interpolate-grid grid :polynomial)
```

[[img/3d_polynomial.png]]

<a name="Bicubic-grid"/>
### Bicubic

```clojure
(interpolate-grid grid :bicubic)
```

[[img/3d_bicubic-spline-natural.png]]

<a name="Bicubic-hermite-grid"/>
### Bicubic hermite

```clojure
(interpolate-grid grid :bicubic-hermite)
```

[[img/3d_bicubic-hermite.png]]

You cannot specify custom derivatives as in `interpolate` function. It's not hard to implement I just not sure what API should look like because it's neccessary to specify following matrices of derivatives: dx, dy, dxdy. If you have an idea or need this option - create an issue.

<a name="Linear-least-squares-grid"/>
### Linear least squares 

Following basis is used: 1, x, y, sin(x), cos(x), sin(y), cos(y)
```clojure
(interpolate-grid grid :linear-least-squares
                       :basis (fn [x y] [1 x y (Math/sin x) (Math/cos x) (Math/sin y) (Math/cos y)]))
```

[[img/3d_linear-least-squares.png]]

There is 1 built-in basis: polynomial: 1, x, y, x^2, xy, y^2, x^3, etc:

```clojure
(interpolate-grid grid :linear-least-squares
                       :basis :polynomial :n 5)
```

<a name="B-surface-grid"/>
### B-surface

```clojure
(interpolate-grid grid :b-surface)
```

[[img/3d_b-surface.png]]

`:degree` option is available.

<a name="Common-options-grid"/>
### Common options

By defaul surface is defined on range [0, 1]x[0, 1]. You can change it using `:x-range, :y-range` or `:xs, :ys` options.

`:x-range, :y-range` is similar to `:range` option in `interpolate-parametric` function. It allows to change range from [0, 1]x[0, 1] to whatever you want.

```clojure
(def grid [[0 1 2]
           [3 4 5]
           [6 7 8]])

(def interp (interpolate-grid grid :bilinear :x-range [0 10] :y-range [0 10]))

(interp  0  0) ; 0
(interp 10 10) ; 8 
```

`:xs, :ys` allows to specify points explicitly.

If grid has size 3x3 you have to specify 3 values for xs and 3 values for ys:

```clojure
(def interp (interpolate-grid grid :bilinear :xs [0 1 2] :ys [10 20 30]))

(interp 0 10) ; 0
(interp 2 30) ; 8
```