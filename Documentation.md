### Vector addition
#### `template <typename T> T operator+( const T& vec1, const T& vec2 )`

Takes two arbitrary *two dimensional* sfml vector types (e.g. sf::Vector2f) and performs a vector addition and returns a new vector object with as the result.

```c++
sf::Vector2f vec1(1, 2);
sf::Vecotr2f vec2(2, 3);
auto result = vec1 + vec2; // result = (3, 5)
```

### Vector subtraction
#### `template <typename T> T operator-( const T& vec1, const T& vec2 )`

Takes two arbitrary *two dimensional* sfml vector types (e.g. sf::Vector2f) and performs a vector subtraction and returns a new vector object with as the result.

```c++
sf::Vector2f vec1(3, 4);
sf::Vecotr2f vec2(2, 2);
auto result = vec1 - vec2; // result = (1, 2)
```

### Scalar multiplication
#### `template <typename T, typename U> T operator*( const T& vec, U scalar )`
#### `template <typename U, typename T> T operator*( U scalar, const T& vec )`

Takes two arbitrary *two dimensional* sfml vector types (e.g. sf::Vector2f) and performs a scalar multiplication and returns a new vector object with as the result.

```c++
sf::Vector2f vec(3, 2);
auto result1 = vec * 3; // result = (9, 6)
auto result2 = 3 * vec;
```

### Returns the dot product of two given vectors
#### `template <typename T> double operator*( const T& vec1, const T& vec2 )`

### Returns the square of a given value
#### `template <typename T> inline T sqr( T value )`

### Converts radians to degrees
#### `template <typename T> inline double radToDeg( T radians )`

### Converts degrees to radian
#### `template <typename T> inline double degToRad( T degree )`

### Returns the length of a given vector
#### `template <typename T> inline double getLength( const T& vec )`

### Returns a inverted vector
#### `template <typename T> inline T getInverted( const T& vec )`

### Inverts a given vector in-place
#### `template <typename T> inline T& invert( T& vec )`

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
