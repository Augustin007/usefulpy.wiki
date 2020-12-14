CLASSES:
    
    class basenum(builtins.object)
     |  basenum(strint, base=10)
     |  
     |  Stores numbers of different bases
     |  
     |  Methods defined here:
     |  
     |  __add__(self, other)
     |      return self+other
     |  
     |  __eq__(self, other)
     |      return self==other
     |  
     |  __float__(self)
     |      return float(self)
     |  
     |  __ge__(self, other)
     |      return self>=other
     |  
     |  __gt__(self, other)
     |      return self>other
     |  
     |  __init__(self, strint, base=10)
     |      __init__ for basenum class:
     |      >>> x = basenum('3a2', 16)
     |      >>> x
     |      3a2₁₆
     |      >>> y = x/2
     |      >>> y
     |      1d1₁₆
     |      >>> float(x)
     |      930.0
     |      >>> int(y)
     |      465
     |      >>>
     |  
     |  __int__(self)
     |      return int(self)
     |  
     |  __le__(self, other)
     |      return self<=other
     |  
     |  __lt__(self, other)
     |      return self<other
     |  
     |  __mul__(self, other)
     |      return self*other
     |  
     |  __ne__(self, other)
     |      return self!=other
     |  
     |  __radd__(other, self)
     |      return self+other
     |  
     |  __repr__(self)
     |      IDLE representation
     |  
     |  __rmul__(other, self)
     |      return self*other
     |  
     |  __rsub__(other, self)
     |      return self-other
     |  
     |  __rtruediv__(other, self)
     |      return self/other
     |  
     |  __str__(self)
     |      return str(self)
     |  
     |  __sub__(self, other)
     |      return self-other
     |  
     |  __truediv__(self, other)
     |      return self/other
     |  
     |  convert(self, base)
     |      return a basenum of another base with same value
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  ----------------------------------------------------------------------
     |  Data and other attributes defined here:
     |  
     |  __hash__ = None

    class eq(builtins.object)
     |  eq(text, var=None)
     |  
     |  Methods defined here:
     |  
     |  __add__(self, other)
     |  
     |  __call__(self, num)
     |      Call self as a function.
     |  
     |  __eq__(self, other)
     |      Return self==value.
     |  
     |  __init__(self, text, var=None)
     |      creates a function from text that can be solved for a single
     |      variable while slower compared to a regular function, it has the ability to
     |      create this from *input* which is what makes it useful
     |  
     |  __mul__(self, other)
     |  
     |  __radd__(self, other)
     |  
     |  __repr__(self)
     |      Return repr(self).
     |  
     |  __rmul__(self, other)
     |  
     |  __rsub__(self, other)
     |  
     |  __rtruediv__(self, other)
     |  
     |  __str__(self)
     |      Return str(self).
     |  
     |  __sub__(self, other)
     |  
     |  __truediv__(self, other)
     |  
     |  makeEq(self)
     |  
     |  makeParameter(self)
     |  
     |  solve(self, value)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  ----------------------------------------------------------------------
     |  Data and other attributes defined here:
     |  
     |  __hash__ = None



    class Expression(builtins.object)
     |  Methods defined here:
     |  
     |  acceptType(number)
     |  
     |  getTypes()
     |  
     |  is_negative(num)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  ----------------------------------------------------------------------
     |  Data and other attributes defined here:
     |  
     |  ExpressionTypes = (<class 'usefulpy.mathematics.algebraicsolver.Expres...
     |  
     |  addExpression = <class 'usefulpy.mathematics.algebraicsolver.Expressio...
     |  
     |  cosExpression = <class 'usefulpy.mathematics.algebraicsolver.Expressio...
     |  
     |  divExpression = <class 'usefulpy.mathematics.algebraicsolver.Expressio...
     |  
     |  expExpression = <class 'usefulpy.mathematics.algebraicsolver.Expressio...
     |  
     |  lnExpression = <class 'usefulpy.mathematics.algebraicsolver.Expression...
     |  
     |  logExpression = <class 'usefulpy.mathematics.algebraicsolver.Expressio...
     |  
     |  mulExpression = <class 'usefulpy.mathematics.algebraicsolver.Expressio...
     |  
     |  rootExpression = <class 'usefulpy.mathematics.algebraicsolver.Expressi...
     |  
     |  sinExpression = <class 'usefulpy.mathematics.algebraicsolver.Expressio...
     |  
     |  tanExpression = <class 'usefulpy.mathematics.algebraicsolver.Expressio...
     |  
     |  varTypes = (<class 'usefulpy.mathematics.algebraicsolver.var'>, <class...
    
    class FrozenError(builtins.Exception)
     |  FrozenError(source='')
     |  
     |  Method resolution order:
     |      FrozenError
     |      builtins.Exception
     |      builtins.BaseException
     |      builtins.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, source='')
     |      Initialize self.  See help(type(self)) for accurate signature.
     |  
     |  __str__(self)
     |      Return str(self).
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  ----------------------------------------------------------------------
     |  Static methods inherited from builtins.Exception:
     |  
     |  __new__(*args, **kwargs) from builtins.type
     |      Create and return a new object.  See help(type) for accurate signature.
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from builtins.BaseException:
     |  
     |  __delattr__(self, name, /)
     |      Implement delattr(self, name).
     |  
     |  __getattribute__(self, name, /)
     |      Return getattr(self, name).
     |  
     |  __reduce__(...)
     |      Helper for pickle.
     |  
     |  __repr__(self, /)
     |      Return repr(self).
     |  
     |  __setattr__(self, name, value, /)
     |      Implement setattr(self, name, value).
     |  
     |  __setstate__(...)
     |  
     |  with_traceback(...)
     |      Exception.with_traceback(tb) --
     |      set self.__traceback__ to tb and return self.
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from builtins.BaseException:
     |  
     |  __cause__
     |      exception cause
     |  
     |  __context__
     |      exception context
     |  
     |  __dict__
     |  
     |  __suppress_context__
     |  
     |  __traceback__
     |  
     |  args
    
    class irrational(builtins.object)
     |  irrational(value)
     |  
     |  represents irrational number for expression
     |  
     |  Methods defined here:
     |  
     |  __abs__(self)
     |  
     |  __eq__(self, other)
     |      Return self==value.
     |  
     |  __float__(self)
     |  
     |  __ge__(self, other)
     |      Return self>=value.
     |  
     |  __gt__(self, other)
     |      Return self>value.
     |  
     |  __init__(self, value)
     |      Initialize self.  See help(type(self)) for accurate signature.
     |  
     |  __int__(self)
     |  
     |  __le__(self, other)
     |      Return self<=value.
     |  
     |  __lt__(self, other)
     |      Return self<value.
     |  
     |  __ne__(self, other)
     |      Return self!=value.
     |  
     |  __str__(self)
     |      Return str(self).
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  ----------------------------------------------------------------------
     |  Data and other attributes defined here:
     |  
     |  __hash__ = None
     |  
     |  conversions = {'e': 2.718281828459045, 'pi': 3.141592653589793, 'tau':...

    class quaternion(builtins.object)
     |  quaternion(a=None, b=None, c=None, d=None)
     |  
     |  A quaternion class
     |  
     |  Methods defined here:
     |  
     |  __abs__(self)
     |      return abs(self)
     |  
     |  __add__(self, other)
     |      return self+other
     |  
     |  __complex__(self)
     |      return complex(self) if j and k are empty
     |  
     |  __eq__(self, other)
     |      return self==other
     |  
     |  __float__(self)
     |      return float(self) if i, j, and k are empty
     |  
     |  __floordiv__(self, other)
     |  
     |  __gcd__(self)
     |      findgcd(self.real, self.i, self.j, self.k)
     |  
     |  __ge__(self, other)
     |      return self>=other
     |  
     |  __gt__(self, other)
     |      return self>other
     |  
     |  __init__(self, a=None, b=None, c=None, d=None)
     |      __init__ for quaternion class:
     |      >>> quaternion(1, 2, 3, 4)
     |      (1+2i+3j+4k)
     |      >>> quaternion(1+3j)
     |      (1+3i)
     |      >>>
     |  
     |  __int__(self)
     |      return int(self) if i, j, and k are empty
     |  
     |  __le__(self, other)
     |      return self<=other
     |  
     |  __lt__(self, other)
     |      return self<other
     |  
     |  __mul__(self, other)
     |      return self*other
     |  
     |  __ne__(self, other)
     |      return self != other
     |  
     |  __radd__(other, self)
     |      return self+other
     |  
     |  __repr__(self)
     |      IDLE representation
     |  
     |  __rfloordiv__(other, self)
     |  
     |  __rmul__(other, self)
     |      return self*other
     |  
     |  __rsub__(other, self)
     |      return self-other
     |  
     |  __rtruediv__(other, self)
     |      return self/other
     |  
     |  __str__(self)
     |      str(self)
     |  
     |  __sub__(self, other)
     |      return self-other
     |  
     |  __truediv__(self, other)
     |      return self/other
     |  
     |  converse(self)
     |      return the mathematical converse of self:
     |      >>> x = quaternion(1, 1, 5)
     |      (1+1i+5j)
     |      >>> x.converse()
     |      1-1i-5j
     |      >>>
     |  
     |  floor(self)
     |  
     |  gcd(self, other)
     |  
     |  rgcd(self, other)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  ----------------------------------------------------------------------
     |  Data and other attributes defined here:
     |  
     |  __hash__ = None
                       
    class var(builtins.object)
     |  var(name, value=None)
     |  
     |  represents a variable
     |  
     |  Methods defined here:
     |  
     |  Value(self)
     |  
     |  __abs__(self)
     |  
     |  __eq__(self, other)
     |      Return self==value.
     |  
     |  __float__(self)
     |  
     |  __ge__(self, other)
     |      Return self>=value.
     |  
     |  __gt__(self, other)
     |      Return self>value.
     |  
     |  __init__(self, name, value=None)
     |      Initialize self.  See help(type(self)) for accurate signature.
     |  
     |  __int__(self)
     |  
     |  __le__(self, other)
     |      Return self<=value.
     |  
     |  __lt__(self, other)
     |      Return self<value.
     |  
     |  __ne__(self, other)
     |      Return self!=value.
     |  
     |  __repr__(self)
     |      Return repr(self).
     |  
     |  __str__(self)
     |      Return str(self).
     |  
     |  assign(self, value)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  ----------------------------------------------------------------------
     |  Data and other attributes defined here:
     |  
     |  __hash__ = None
     |  
     |  names = {}

FUNCTIONS

    ceil(x, /)
        Return the ceiling of x as an Integral.
        
        This is the smallest integer >= x.
    
    comb(n, k, /)
        Number of ways to choose k items from n items without repetition and without order.
        
        Evaluates to n! / (k! * (n - k)!) when k <= n and evaluates
        to zero when k > n.
        
        Also called the binomial coefficient because it is equivalent
        to the coefficient of k-th term in polynomial expansion of the
        expression (1 + x)**n.
        
        Raises TypeError if either of the arguments are not integers.
        Raises ValueError if either of the arguments are negative.
    
    copysign(x, y, /)
        Return a float with the magnitude (absolute value) of x but the sign of y.
        
        On platforms that support signed zeros, copysign(1.0, -0.0)
        returns -1.0.
    
    dist(p, q, /)
        Return the Euclidean distance between two points p and q.
        
        The points should be specified as sequences (or iterables) of
        coordinates.  Both inputs must have the same dimension.
        
        Roughly equivalent to:
            sqrt(sum((px - qx) ** 2.0 for px, qx in zip(p, q)))
    
    erf(x, /)
        Error function at x.
    
    erfc(x, /)
        Complementary error function at x.
    
    exp(x, /)
        Return e raised to the power of x.
    
    expm1(x, /)
        Return exp(x)-1.
        
        This function avoids the loss of precision involved in the direct evaluation of exp(x)-1 for small x.
    
    fabs(x, /)
        Return the absolute value of the float x.
    
    factorial(x, /)
        Find x!.
        
        Raise a ValueError if x is negative or non-integral.
    
    floor(x, /)
        Return the floor of x as an Integral.
        
        This is the largest integer <= x.
    
    fmod(x, y, /)
        Return fmod(x, y), according to platform C.
        
        x % y may differ.
    
    frexp(x, /)
        Return the mantissa and exponent of x, as pair (m, e).
        
        m is a float and e is an int, such that x = m * 2.**e.
        If x is 0, m and e are both 0.  Else 0.5 <= abs(m) < 1.0.
    
    fsum(seq, /)
        Return an accurate floating point sum of values in the iterable seq.
        
        Assumes IEEE-754 floating point arithmetic.
    
    gamma(x, /)
        Gamma function at x.
    
    gcd(*integers)
        Greatest Common Divisor.
    
    hypot(...)
        hypot(*coordinates) -> value
        
        Multidimensional Euclidean distance from the origin to a point.
        
        Roughly equivalent to:
            sqrt(sum(x**2 for x in coordinates))
        
        For a two dimensional point (x, y), gives the hypotenuse
        using the Pythagorean theorem:  sqrt(x*x + y*y).
        
        For example, the hypotenuse of a 3/4/5 right triangle is:
        
            >>> hypot(3.0, 4.0)
            5.0
    
    isclose(a, b, *, rel_tol=1e-09, abs_tol=0.0)
        Determine whether two floating point numbers are close in value.
        
          rel_tol
            maximum difference for being considered "close", relative to the
            magnitude of the input values
          abs_tol
            maximum difference for being considered "close", regardless of the
            magnitude of the input values
        
        Return True if a is close in value to b, and False otherwise.
        
        For the values to be considered close, the difference between them
        must be smaller than at least one of the tolerances.
        
        -inf, inf and NaN behave similarly to the IEEE 754 Standard.  That
        is, NaN is not close to anything, even itself.  inf and -inf are
        only close to themselves.
    
    isfinite(x, /)
        Return True if x is neither an infinity nor a NaN, and False otherwise.
    
    isinf(x, /)
        Return True if x is a positive or negative infinity, and False otherwise.
    
    isnan(x, /)
        Return True if x is a NaN (not a number), and False otherwise.
    
    isqrt(n, /)
        Return the integer part of the square root of the input.
    
    lcm(*integers)
        Least Common Multiple.
    
    ldexp(x, i, /)
        Return x * (2**i).
        
        This is essentially the inverse of frexp().
    
    lgamma(x, /)
        Natural logarithm of absolute value of Gamma function at x.
    
    log1p(x, /)
        Return the natural logarithm of 1+x (base e).
        
        The result is computed in a way which is accurate for x near zero.
    
    log2(x, /)
        Return the base 2 logarithm of x.
    
    modf(x, /)
        Return the fractional and integer parts of x.
        
        Both results carry the sign of x and are floats.
    
    nextafter(x, y, /)
        Return the next floating-point value after x towards y.
    
    perm(n, k=None, /)
        Number of ways to choose k items from n items without repetition and with order.
        
        Evaluates to n! / (n - k)! when k <= n and evaluates
        to zero when k > n.
        
        If k is not specified or is None, then k defaults to n
        and the function returns n!.
        
        Raises TypeError if either of the arguments are not integers.
        Raises ValueError if either of the arguments are negative.
    
    pow(x, y, /)
        Return x**y (x to the power of y).
    
    prod(iterable, /, *, start=1)
        Calculate the product of all the elements in the input iterable.
        
        The default start value for the product is 1.
        
        When the iterable is empty, return the start value.  This function is
        intended specifically for use with numeric values and may reject
        non-numeric types.
    
    remainder(x, y, /)
        Difference between x and the closest integer multiple of y.
        
        Return x - n*y where n*y is the closest integer multiple of y.
        In the case where x is exactly halfway between two multiples of
        y, the nearest even value of n is used. The result is always exact.
    
    sqrt(x, /)
        Return the square root of x.
    
    trunc(x, /)
        Truncates the Real x to the nearest Integral toward 0.
        
        Uses the __trunc__ magic method.
    
    ulp(x, /)
        Return the value of the least significant bit of the float x.

DATA

    Phi = 1.618033988749895
    constants = {'\x0ee': 2.718281828459045, '\x0ekappa': 3.30277563773199...
    digits = '0.123456789'
    e = 2.718281828459045
    fns = {}
    hasbeenwarned1 = False
    hasbeenwarned2 = False
    i = (1i)
    implied = 'im*'
    inf = inf
    j = (1j)
    k = (1k)
    kappa = 3.302775637731995
    lsigma = -0.41421356237309515
    mathfuncs = {r'\arccos': (<function acos>, (1,)), r'\arcsin': (<functi...
    nan = nan
    operations = '^+-*/'
    parenthesis = '()'
    phi = -0.6180339887498949
    pi = 3.141592653589793
    psi = 1.4655712318767682
    rho = 1.324717957244746
    sigma = 2.414213562373095
    tau = 6.283185307179586
    translations = {'**': '^', r'\cb\rt': r'\cbrt', r'\sq\rt': r'\sqrt', '...
    Φ = 1.618033988749895
    κ = 3.302775637731995
    π = 3.141592653589793
    ρ = 1.324717957244746
    ς = -0.41421356237309515
    σ = 2.414213562373095
    τ = 6.283185307179586
    φ = -0.6180339887498949
    ψ = 1.4655712318767682
