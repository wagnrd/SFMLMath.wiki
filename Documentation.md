### General Notes

Even though the requirements are set to C++17 you can use it with C++11 as well. But it is highly recommended to use it with a C++17 compiler to exploit the *mandatory copy elision* to eliminate the need of copying while returning a newly generated object, which makes your code a lot more efficient.

If you don't have *Boost* and don't want to install it, you can just change the declaration of `PI` with your own implementation to get rid of this dependency.

### Vector addition
#### `template <typename T> T operator+( const T& vec1, const T& vec2 )`

Takes two *two-dimensional* sfml vector objects (e.g. `sf::Vector2f`) and performs a vector addition and returns a new vector object of the same vector type as the result.

```c++
sf::Vector2f vec1(1, 2);
sf::Vecotr2f vec2(2, 3);
auto result = vec1 + vec2; // result: (3, 5)
```

### Vector subtraction
#### `template <typename T> T operator-( const T& vec1, const T& vec2 )`

Takes two *two-dimensional* sfml vector objects (e.g. `sf::Vector2f`) and performs a vector subtraction and returns a new vector object of the same vector type as the result.

```c++
sf::Vector2f vec1(3, 4);
sf::Vecotr2f vec2(2, 2);
auto result = vec1 - vec2; // result: (1, 2)
```

### Scalar multiplication
#### `template <typename T, typename U> T operator*( const T& vec, U scalar )`
#### `template <typename U, typename T> T operator*( U scalar, const T& vec )`

Takes a *two-dimensional* sfml vector object (e.g. `sf::Vector2f`) and an arbitrary scalar object and performs a scalar multiplication and returns a new vector object of the same vector type as the result.

```c++
sf::Vector2f vec(3, 2);
auto result1 = vec * 3; // result: (9, 6)
auto result2 = 3 * vec;
```

### Dot product
#### `template <typename T> double operator*( const T& vec1, const T& vec2 )`

Takes two *two-dimensional* sfml vector objects (e.g. `sf::Vector2f`) and returns the dot product. The return type is `double` to avoid narrowing conversions.

```c++
sf::Vector2f vec1(4, 2);
sf::Vector2f vec2(1, 3);
auto result = vec1 * vec2; // result: ()
```

### sqr
#### `template <typename T> inline T sqr( T value )`

Takes a scalar object of an arbitrary type and returnes the squared result of the same type.

```c++
auto result = sf::sqr(5); // result: 25
```

### radToDeg
#### `template <typename T> inline double radToDeg( T radians )`

Takes a scalar object of an arbitrary type and converts the radians input value to degrees. The return type is `double` to avoid narrowing conversions.

```c++
auto degValue = sf::radToDeg(1.57); // degValue: 90 degrees
```

### degToRad
#### `template <typename T> inline double degToRad( T degree )`

Takes a scalar object of an arbitrary type and converts the degrees input value to radians. The return type is `double` to avoid narrowing conversions.

```c++
auto radValue = sf::degToRad(90); // radValue: 1.57 degrees
```

### Returns the length of a given vector
#### `template <typename T> inline double getLength( const T& vec )`

Takes a *two-dimensional* sfml vector object (e.g. sf::Vector2f) and returns the length of the given vector. The return type is `double` to avoide narrowing conversions.

```c++
sf::Vector2f vec(2, 2);
auto length = sf::getLength(vec); // length: 2.828427125
```

### getInverted
#### `template <typename T> inline T getInverted( const T& vec )`

Takes a *two-dimensional* sfml vector object (e.g. sf::Vector2f) and returns an object of the same vector type. The result is the inverted version of the input vector, while keeping the original input vector as it is (because it is `const`). It inverts the values in both axises.

```c++
sf::Vector2f vec(2, -1); // won't be altered
auto invertedVec = sf::getInverted(vec); // invertedVec: (-2, 1)
```

### Inverts a given vector in-place
#### `template <typename T> inline T& invert( T& vec )`

Takes a *two-dimensional* sfml vector object (e.g. sf::Vector2f) and returns an object of the same vector type. The result is the inverted version of the input vector, while keeping the original input vector as it is (because it is `const`). It inverts the values in both axises.

```c++
sf::Vector2f vec(2, -1); // won't be altered
auto invertedVec = sf::getInverted(vec); // invertedVec: (-2, 1)
```

### Returns a normalized vector
#### `template <typename T> inline T getNormalized( const T& vec )`

### Normalizes a given vector in-place
#### `template <typename T> inline T& normalize( T& vec )`

### Returns the angle of a given vector from 0 to 360° depending its direction on the unit circle
#### `template <typename T> inline double getRotationAngle( const T& vec )`

### Returns the angle in degrees between two given vectors
#### `template <typename T> inline double getAngleBetween( const T& vec1, const T& vec2 )`

### Returns a vector rotated with a given angle in degrees
#### `template <typename T> inline void getRotated( const T& vec, double angle )`

### Rotates a vector in-place with a given angle in degrees
#### `template <typename T> inline T& rotate( T& vec, double angle )`
