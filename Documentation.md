### Vector addition
#### `template <typename T> T operator+( const T& vec1, const T& vec2 )`
Takes and arbitrary vector type and performs a vector addition and returns a new vector object with the result.

### Vector subtraction
#### `template <typename T> T operator-( const T& vec1, const T& vec2 )`

### Scalar multiplication
#### `template <typename T, typename U> T operator*( const T& vec, U scalar )`

### Scalar multiplication
#### `template <typename U, typename T> T operator*( U scalar, const T& vec )`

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
