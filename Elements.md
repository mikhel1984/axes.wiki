# Main elements of schema

**Axes** creates optical matrices according sequence of elements. Each element must be represented as (_type_ _value1_ [_value2_]), where _value2_ is optional. There are several elements that can be used in program now:
* (T dist [n]) - free space propagation, dist - distance, n - refractive index
* (R rad)      - surface, rad - radius of curvature
* (P f)        - thin lens, f - focus distance 
* (Q rad)      - reflective surface, rad - radius of curvature
* (M m00 m01 m10 m11) - arbitrary matrix

In **Axes** you can write elements from object to image in natural way (while in optics you have to write matrices from image to object for getting the right result). 